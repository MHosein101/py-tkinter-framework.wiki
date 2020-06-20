# `TkAlert` class
Easily show diffrent alerts . all methods in this class are static methods

## Methods

### `TkAlert.Info(text, title)`
show information alert<br>
`text` (String) alert body text<br>
`title` (String) alert windiw title (Optional)

### `TkAlert.Warning(text, title)`
show warningalert<br>
`text` (String) alert body text<br>
`title` (String) alert windiw title (Optional)

### `TkAlert.Error(text, title)`
show error alert<br>
`text` (String) alert body text<br>
`title` (String) alert windiw title (Optional)

### `TkAlert.YesNo(text, title)`
show alert dialog with `Yes` and `No` buttons<br>
`text` (String) alert body text<br>
`title` (String) alert window title (Optional)<br>
return boolean

### `TkAlert.OkCancel(text, title)`
show alert dialog with `Ok` and `Cancel` buttons<br>
`text` (String) alert body text<br>
`title` (String) alert window title (Optional)<br>
return boolean

### `TkAlert.RetryCancel(text, title)`
show alert dialog with `Retry` and `Cancel` buttons<br>
`text` (String) alert body text<br>
`title` (String) alert window title (Optional)<br>
return boolean