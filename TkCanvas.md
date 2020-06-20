# `TkCanvas` class
Help you to draw shapes in window

## Initialize
`canvas = TkCanvas(window, name_id, options)`<br>
`window` (TkWindow) object from TkWindow class<br>
`name_id` (String) unique string name for accessing<br>
`options` (Dictionary) key value pairs of options (Optional)<br>

## Methods

### `getBoard()`
return main object that created from tkinter `Canvas` class

### `line(coords, options)`
draw a line<br>
`coords` (Tuple) coordinates of line points `(x1, y1, x2, y2)`<br>
`options` (Dictionary) key value pairs options (Optional)

### `polygon(coords, options)`
draw a polygon<br>
`coords` (Tuple) coordinates of line points `(x1, y1, x2, y2, ...)`<br>
`options` (Dictionary) key value pairs options (Optional)

### `oval(coords, options)`
draw a oval<br>
`coords` (Tuple) coordinates of line points `(x1, y1, x2, y2)`<br>
`options` (Dictionary) key value pairs options (Optional)

### `arc(coords, options)`
draw a arc<br>
`coords` (Tuple) coordinates of line points `(x1, y1, x2, y2)`<br>
`options` (Dictionary) key value pairs options (Optional)

### `text(x1, y1, text, options)`
draw a text<br>
`x1` (Int) x axis point<br>
`y1` (Int) y axis point<br>
`text` (String) text to show<br>
`options` (Dictionary) key value pairs options (Optional)

## Example

```python
from TkApp import *

class View(AppWindow):
  _window_props = ("tk app title", (200,50))
    
  canvas = None  
  
  def setupUi(self, window):
    self.canvas = TkCanvas(window, "blue_board", {
      "bg" : "blue"
    })
    self.canvas.line((10,10,190,40),{
      "width" : 3.0 ,
      "fill" : "white"
    })

  def setupPositions(self, window):
    window.pack("blue_board", {
      "fill" : PyTk.BOTH ,
      "expand" : PyTk.YES
    })

  def setupEvents(self, window):
    pass

  def setupMenu(self, window):
    return {}
```