# `TkWindow` class
This class is simple interface to work with `TK` object . and you will use this in View classes in abstract methods as `window` argument to add new widgets or set their positions and attach event handlers to widgets

## Data Access Methods

### `getWindow()`
return main window object that created with `TK` class

### `getWidget(name_id)`
`name_id` (String) unique string id for widget , to access widget with that in future<br>
return the widget object with `widget_id` string id

### `getWidgetsCount()`
return count of all widgets that added to window

## New Widgets Methods

### `newLabel(name_id, options)`
create new label<br>
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newButton(name_id, options)`
create new button<br>
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newText(name_id, options)`
create Message object (container of more text then labels)<br>
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newInput(name_id, options)`
create new Entry object (single line text input)<br>
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newTextbox(name_id, options)`
create multiline text input<br>
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newCheck(name_id, options)`
create new checkbox<br>
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newRadio(name_id, options)`
create radio button<br>
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newSpin(name_id, options)`
create selection box (from pre added options)<br>
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newList(name_id, options)`
create list box<br>
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

## Event Methods

### `onEvent(widget_name_id, event_name, event_listener, *args)`
link `event_listener` to widget with `widget_name_id` string id<br>
`widget_name_id` (String) unique string id for widget<br>
`event_name` (String) string code of event <br>
`event_listener` (Function) function that handle the event<br>
`args` (Dictionary Or Named Parameters) key value pairs options *(optional)* <br>
return window object

### `onClick(widget_name_id, event_listener, *args)`
when widget clicked<br>
`widget_name_id` (String) unique string id for widget<br>
`event_listener` (Function) function that handle the event<br>
`args` (Dictionary Or Named Parameters) key value pairs options *(optional)* <br>
return window object

### `onDblClick(widget_name_id, event_listener, *args)`
when widget double clicked <br>
`widget_name_id` (String) unique string id for widget<br>
`event_listener` (Function) function that handle the event<br>
`args` (Dictionary Or Named Parameters) key value pairs options *(optional)* <br>
return window object

### `onFocusIn(widget_name_id, event_listener, *args)`
when widget has focus<br>
`widget_name_id` (String) unique string id for widget<br>
`event_listener` (Function) function that handle the event<br>
`args` (Dictionary Or Named Parameters) key value pairs options *(optional)* <br>
return window object

### `onFocusOut(widget_name_id, event_listener, *args)`
when widget do not have focus<br>
`widget_name_id` (String) unique string id for widget<br>
`event_listener` (Function) function that handle the event<br>
`args` (Dictionary Or Named Parameters) key value pairs options *(optional)* <br>
return window object

### `onKeyPress(widget_name_id, event_listener, *args)`
when key board button pressed<br>
`widget_name_id` (String) unique string id for widget<br>
`event_listener` (Function) function that handle the event<br>
`args` (Dictionary Or Named Parameters) key value pairs options *(optional)* <br>
return window object

### `onEnter(widget_name_id, event_listener, *args)`
when mouse entered widget area<br>
`widget_name_id` (String) unique string id for widget<br>
`event_listener` (Function) function that handle the event<br>
`args` (Dictionary Or Named Parameters) key value pairs options *(optional)* <br>
return window object

### `onLeave(widget_name_id, event_listener, *args)`
when mouse leave widget area<br>
`widget_name_id` (String) unique string id for widget<br>
`event_listener` (Function) function that handle the event<br>
`args` (Dictionary Or Named Parameters) key value pairs options *(optional)* <br>
return window object

## Widgets Configuration Methods

### `windowConfig(options)`
change window configs<br>
`options` (Dictionary) key value pair of options<br>

### `config(widget_name_id, options)`
change widget configs<br>
`widget_name_id` (String) unique string id for widget<br>
`options` (Dictionary) key value pair of options<br>

## Positioning Methods

### `pack(widget_name_id, options)`
set widget position with pack method <br>
`widget_name_id` (String) unique string id for widget<br>
`options` (Dictionary) key value pair of options<br>

### `grid(widget_name_id, options)`
set widget position with grid method <br>
`widget_name_id` (String) unique string id for widget<br>
`options` (Dictionary) key value pair of options<br>

### `place(widget_name_id, options)`
set widget position with placemethod <br>
`widget_name_id` (String) unique string id for widget<br>
`options` (Dictionary) key value pair of options<br>

## Window Methods

### `minimize()`
minimize the window <br>

### `quit()`
exit from app <br>


