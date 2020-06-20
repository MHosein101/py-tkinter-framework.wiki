# `TkCanvas` class
Help you to draw shapes in window

## Initialize
`canvas = TkCanvas(window, name_id)`<br>
`window` (TkWindow) object from TkWindow class<br>
`name_id` (String) unique string name for accessing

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

### `image(x1, y1, image, options)`
draw a image<br>
`x1` (Int) x axis point<br>
`y1` (Int) y axis point<br>
`image` (String) imahe path (should be svg file)<br>
`options` (Dictionary) key value pairs options (Optional)
