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

## Example
```python
from TkApp import *

class View(AppWindow):
  _window_props = ("tk app title", (200,50))
  
  def setupUi(self, window):
    edit_data = TkGroup(window, "edit_data", { 
        "text" : "Edit Data Group" 
    })
    edit_data.newLabel("label_111", { 
        "text" : "Enter New Data" 
    })
    edit_data.newInput("new_data_input",{})
    edit_data.newButton("save_edit", { 
        "text" : "Save" 
    })

  def setupPositions(self, window):
    window.pack("edit_data", {
      "side" : PyTk.RIGHT ,
      "fill" : PyTk.BOTH
    })
    window.pack("label_111",{}})
    window.pack("new_data_input",{}})
    window.pack("save_edit",{}})

  def setupEvents(self, window):
    pass

  def setupMenu(self, window):
    return {}
```