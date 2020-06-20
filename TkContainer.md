# `TkContainer` class
work with tkinter `Frame` class

## Initialize
`section_1 = TkContainer(window, name_id, options)`<br>
`window` (TkWindow) object from TkWindow class<br>
`name_id` (String) unique string name for accessing<br>
`options` (Dictionary) key value pairs of options (Optional)<br>

## Data Access Methods

### `getContainer()`
return object that created from tkinter `Frame` class

### `getWidget(name_id)`
`name_id` (String) unique string id for widget<br>
return the widget object

### `getWidgetsCount()`
return count of all widgets that added to this container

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
    search_section = TkContainer(window, "search_sec")
    search_section.newInput("search_box",{ "width" : 100 , "fg" : "red" })

  def setupPositions(self, window):
    window.pack("search_sec", {
      "side" : PyTk.BOTTOM
    })

  def setupEvents(self, window):
    pass

  def setupMenu(self, window):
    return {}
```