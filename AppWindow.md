# `AppWindow` class
This is an abstract class and your view class should inherite from it <br>
and ovrride this attributes and methods : 

## Attributes

### `_window_props` (Tuple)

fill it with two items : 

1. title (String)
1. width and height (Tuple)

example : `_window_props = ("my tkinter app", (200, 50))`


## Methods

### `setupUi(self, window)`
use `window` variable to setup any widget you need <br>
return nothing

### `setupPositions(self, window)`
set the widgets positions in window <br>
return nothing

### `setupEvents(self, window)`
add event listeners to widgets <br>
return nothing

### `setupMenu(self)`
return menu template<br>
example : 
```
return {
  "File" : [
    {  "type" : "command" , "options" : { "label" : "New" , ... } } ,
    {  "type" : "command" , "options" : {...} }
  ] ,
  "Edit" : [...]
}
```
supported values for `type` are : `command` , `radio` , `check` , `-` (separator)

## Example

```python
from TkApp import *

class View(AppWindow):
  _window_props = ("tk app title", (200,50))

  def setupUi(self, window):
    window.newLabel("label_1", {
      "text" : "Welcome To Tkinter App" ,
      "fg" : "white" ,
      "bg" : "black" ,
    })

  def setupPositions(self, window):
    window.pack("label_1", {
      "fill" : PyTk.BOTH ,
      "expand" : PyTk.YES
    })

  def setupEvents(self, window):
    window.onClick("label_1", self.getHandler("when_label_1_clicked"))

  def setupMenu(self, window):
    return {
      "File" : [
        { "type" : "check" , "options" : { "label" : "Auto Save"  } } ,
        { "type" : "-" } ,
        { "type" : "command" , "options" : { "label" : "Exit" , "command" : self.getHandler("when_menu_exit_clicked") } } ,
      ] ,
      "View" : [
        { "type" : "radio" , "options" : { "label" : "Window Minimize" } } ,
        { "type" : "radio" , "options" : { "label" : "Window Maximize" } } ,
        { "type" : "-" } ,
        { "type" : "radio" , "options" : { "label" : "FontSize 15" } } ,
        { "type" : "radio" , "options" : { "label" : "FontSize 20" } } ,
      ]
    }
```