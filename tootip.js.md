$.widget("aui.tooltip", {
		options : {
			content : function() {
				return $(this).attr("title");
			},
			hide : true,
			// Disabled elements have inconsistent behavior across browsers
			items : "[title]:not([disabled])",
			position : {
				my : "left top+15",
				at : "left bottom",
				collision : "flipfit flipfit"
			},
			show : true,
			tooltipClass : null,

			// callbacks
			close : null,
			open : null
		},

		_create : function() {
			this.element.on("mouseover", this, this.open);

			// IDs of generated tooltips, needed for destroy
			this.tooltips = {};
			// IDs of parent tooltips where we removed the title attribute
			this.parents = {};

			if (this.options.disabled) {
				this._disable();
			}
		},
		_setOption : function(key, value) {
			var that = this;

			if (key === "disabled") {
				this[value ? "_disable" : "_enable"]();
				this.options[key] = value;
				// disable element style changes
				return;
			}

			this._super(key, value);

			if (key === "content") {
				$.each(this.tooltips, function(id, element) {
					that._updateContent(element);
				});
			}
		},
		_disable : function() {
			var that = this;

			// close open tooltips
			$.each(this.tooltips, function(id, element) {
				var event = $.Event("blur");
				event.target = event.currentTarget = element[0];
				that.close(event, true);
			});
			// remove title attributes to prevent native tooltips
			this.element.find(this.options.items).andSelf().each(
					function() {
						var element = $(this);
						if (element.is("[title]")) {
							element.data("aui-tooltip-title",
									element.attr("title")).attr("title", "");
						}
					});
		},
		_enable : function() {
			// restore title attributes
			this.element.find(this.options.items).andSelf().each(function() {
				var element = $(this);
				element.attr("disabled",false);
				if (element.data("aui-tooltip-title")) {
					element.attr("title", element.data("aui-tooltip-title"));
				}
			});
		},
		open : function(event) {
			var that = event.data, target = $(
					event ? event.target : this.element)
			// we need closest here due to mouseover bubbling,
			// but always pointing at the same event target
			.closest(that.options.items);

			if (!target.length) {
				return;
			}

			if (target.attr("title")) {
				target.data("aui-tooltip-title", target.attr("title"));
			}

			target.data("tooltip-open", true);

			// kill parent tooltips, custom or native, for hover
			if (event && event.type === "mouseover") {
				target.parents().each(function() {
					if (that.title) {
						$(that).uniqueId();
						that.parents[that.id] = {
							element : that,
							title : that.title
						};
						that.title = "";
					}
				});
			}

			that._updateContent(target, event);
		},
		// 更新Content信息
		_updateContent : function(target, event) {
			var content, contentOption = this.options.content, that = this;

			if (typeof contentOption === "string") {
				return this._open(event, target, contentOption);
			}
			content = contentOption.call(target[0]);
			if (content) {
				this._open(event, target, content);
			}
		},
		_open : function(event, target, content) {
			var tooltip, events = {}, delayedShow, positionOption = $.extend(
					{}, this.options.position);

			if (!content) {
				return;
			} 
			// 如果tooltip存在，修改content. 
			tooltip = this._find(target);
			if (tooltip.length) {
				tooltip.find(".aui-tooltip-content").html(content);
				return;
			}

			if (target.is("[title]")) {
				if (event && event.type === "mouseover") {
					target.attr("title", "");
				} else {
					target.removeAttr("title");
				}
			}
			tooltip = this._tooltip(target);
			addDescribedBy(target, tooltip.attr("id"));
			tooltip.find(".aui-tooltip-content").html(content);

			function position(event) {
				positionOption.of = event;
				if (tooltip.is(":hidden")) {
					return;
				}
				tooltip.position(positionOption);
			}

			tooltip.position($.extend({
				of : target
			}, this.options.position));

			tooltip.hide();

			this._show(tooltip, this.options.show);

			this._trigger("open", event, {
				tooltip : tooltip
			});

			events = {
				remove : function() {
					this._removeTooltip(tooltip);
				}
			};

			if (!event || event.type === "mouseover") {
				target.on("mouseleave", this, this.close);
			}
		},
		close : function(event) {
			var that = event.data, target = $(event ? event.currentTarget
					: that.element), tooltip = that._find(target); 
			if (that.closing) {
				return;
			}
			
			if (target.data("aui-tooltip-title")) {
				target.attr("title", target.data("aui-tooltip-title"));
			}

			removeDescribedBy(target);

			tooltip.stop(true);
			that._hide(tooltip, that.options.hide, function() {
				that._removeTooltip($(this));
			});

			target.removeData("tooltip-open");
			target.off("mouseleave");
			// Remove 'remove' binding only on delegated targets
			if (target[0] !== that.element[0]) {
				target.off("remove");
			}
			that.document.on("mousemove");

			if (event && event.type === "mouseleave") {
				$.each(that.parents, function(id, parent) {
					parent.element.title = parent.title;
					delete that.parents[id];
				});
			}

			that.closing = true;
			that._trigger("close", event, {
				tooltip : tooltip
			});
			that.closing = false;
		},
		// 生成Tooltip element
		_tooltip : function(element) {
			var id = $$.generateUUIDByControlName("tooltip"), tooltip = $(
					"<div>").attr({
				id : id,
				role : "tooltip"
			}).addClass(
					"aui-tooltip aui-tooltip-content "
							+ (this.options.tooltipClass || ""));
			$("<div>").addClass("aui-tooltip-content").appendTo(tooltip);
			tooltip.appendTo(this.document[0].body);
			this.tooltips[id] = element;
			return tooltip;
		},
		_find : function(target) {
			var id = target.data("aui-tooltip-id");
			return id ? $("#" + id) : $();
		},
		// 移除ToolTip
		_removeTooltip : function(tooltip) {
			tooltip.remove();
			delete this.tooltips[tooltip.attr("id")];
		},
		_destroy : function() {
			var that = this;

			// close open tooltips
			$.each(this.tooltips, function(id, element) {
				// Delegate to close method to handle common cleanup
				var event = $.Event("blur");
				event.target = event.currentTarget = element[0];
				that.close(event, true);

				// Remove immediately; destroying an open tooltip doesn't use
				// the hide animation
				$("#" + id).remove();

				// Restore the title
				if (element.data("aui-tooltip-title")) {
					element.attr("title", element.data("aui-tooltip-title"));
					element.removeData("aui-tooltip-title");
				}
			});
		}
	});
