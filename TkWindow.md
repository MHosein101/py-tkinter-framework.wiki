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
create new label
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newButton(name_id, options)`
create new button
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newText(name_id, options)`
create Message object (container of more text then labels)
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newInput(name_id, options)`
create new Entry object (single line text input)
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newTextbox(name_id, options)`
create multiline text input
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newCheck(name_id, options)`
create new checkbox
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newRadio(name_id, options)`
create radio button
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object

### `newSpin(name_id, options)`
create selection box (from pre added options)
`name_id` (String) unique string id for widget , to access widget with that in future<br>
`options` (Dictionary) key value pairs options <br>
return window object