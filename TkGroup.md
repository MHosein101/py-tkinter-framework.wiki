# `TkGroup` class
work with tkinter `LabelFrame` class

## Initialize
`group_1 = TkGroup(window, name_id, options)`<br>
`window` (TkWindow) object from TkWindow class<br>
`name_id` (String) unique string name for accessing<br>
`options` (Dictionary) key value pairs of options (Optional)<br>

## Data Access Methods

### `getGroup()`
return object that created from tkinter `LabelFrame` class

### `getWidget(name_id)`
`name_id` (String) unique string id for widget<br>
return the widget object

### `getWidgetsCount()`
return count of all widgets that added to this group

## New Widgets Methods

#### They are same methods in [`TkWindow` New Widgets Methods](/MHosein101/py-tkinter-framework/wiki/TkWindow#new-widgets-methods).

## Positioning Methods

#### They are same methods in [`TkWindow` Positioning Methods](/MHosein101/py-tkinter-framework/wiki/TkWindow#positioning-methods).