# VTS Browser UI API
This module provides methods for user interface.

## General Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| getControl(&lt;String&gt; id) | [Control](#control-methods) | Get UI control. The map browser has these built in controls: "compass", "scale", "zoom", "layers" |
| addControl(&lt;String&gt; id, &lt;String&gt; html, &lt;Bool&gt; visible) | [Control](#control-methods) | Creates a new UI control. Content of the control is defined by an HTML string. |
| removeControl(&lt;String&gt; id) | null | Removes a UI control. |
| getMapElement() | [Element](#element-methods) | Returns the element used for displaying the map. This element is usable for listening for events (mouse, touch, ...). |

### Control Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| setVisible(&lt;Bool&gt; state) | [Control](#control-methods) | Set UI control visibility state. |
| getVisible() | Bool | Get UI control visibility state. |
| setHtml(&lt;String&gt; id, &lt;String&gt; html) | [Control](#control-methods) | Sets HTML content of the UI control. |
| getElement(&lt;String&gt; id) | [Element](#element-methods) | Get UI control element by HTML element id. |

## Element Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| setStyle(&lt;String&gt; key, &lt;String&gt; value) | [Element](#element-methods) | Sets element style. |
| getStyle(&lt;String&gt; key) | String | Returns element style. |
| setClass(&lt;String&gt; name) | [Element](#element-methods) | Sets element class. |
| getClass() | String | Returns element class. |
| hasClass(&lt;String&gt; name) | Bool | Returns whether element has class. |
| addClass(&lt;String&gt; name) | [Element](#element-methods) | Adds a class to element classes. |
| removeClass(&lt;String&gt; name) | [Element](#element-methods) | Removes a class from element classes. |
| on(&lt;String&gt; eventName, &lt;Function&gt; callback) | [Element](#element-methods) | Adds an event listener to the element. The event names are the same as DOM event names. Callback is called with [Event](event-methods) object as a parameter. Additional event names "drag", "dragstart", "dragend" can be used when dragging events are enabled by setDraggableState.  |
| once(&lt;String&gt; eventName, &lt;Function&gt; callback) | [Element](#element-methods) | Adds an event listener to the element. This event listener is automatically removed when the callback occurs.  |
| off(&lt;String&gt; eventName, &lt;Function&gt; callbak) | [Element](#element-methods) | Removes an event listener from the element.  |
| fire(&lt;String&gt; eventName, &lt;Object&gt; data) | [Element](#element-methods) | Calls an event listener with custom event data.  |
| setDraggableState(&lt;Bool&gt; state) | [Element](#element-methods) | Sets whether dragging events are enabled. Dragging events are: "drag", "dragstart", "dragend". |
| getDraggableState() | Bool | Returns whether dragging events are enabled. |
| getDraggingState() | DraggingState | Returns the state of dragging. |

## Event Methods
| Method | Returns | Description |
| -------- | -------- | -------- |
| getMouseButton() | String | Returns the name of mouse button used. Possible values are: "left", "right", "middle". This event method is supported for the following events: "mousedown", "mouseup". |
| getMouseCoords() | Array | Returns coordinates of the mouse cursor [X,Y]. This event method is supported for the following events: "mousedown", "mouseup", "mousemove", "dragstart", "dragend", "drag". |
| getDragDelta() | Array | Returns drag delta [DX,DY]. This event method is supported for the "drag" event. |
| getDragButton(&lt;String&gt; button) | Bool | Returns whether the mouse button is pressed. Possible button names are: "left", "right", "middle". This event method is supported for the following events: "dragstart", "dragend", "drag". |
| getWheelDelta() | Number | Returns wheel delta. This event method is supported for the "mousewheel" event. |
| getTouchesCount() | Number | Returns the number of interacting touches. This event method is supported for the following events: "touchstart", "touchend", "touchmove". |
| getTouchCoords(&lt;Number&gt; index) | Array | Returns the coordinates of the touch point [X,Y]. This event method is supported for the following events: "touchstart", "touchend", "touchmove". |
