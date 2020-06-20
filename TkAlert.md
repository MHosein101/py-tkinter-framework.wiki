# `TkAlert` class
Easily show diffrent alerts . all methods in this class are static methods

## Methods

### `TkAlert.Info(text, title)`
show information alert
`text` (String) alert body text<br>
`title` (String) alert windiw title (Optional)

### `TkAlert.Warning(text, title)`
show warningalert
`text` (String) alert body text<br>
`title` (String) alert windiw title (Optional)

### `TkAlert.Error(text, title)`
show error alert
`text` (String) alert body text<br>
`title` (String) alert windiw title (Optional)

### `TkAlert.YesNo(text, title)`
show alert dialog with `Yes` and `No` buttons
`text` (String) alert body text<br>
`title` (String) alert windiw title (Optional)
return boolean

### `TkAlert.OkCancel(text, title)`
show alert dialog with `Ok` and `Cancel` buttons
`text` (String) alert body text<br>
`title` (String) alert windiw title (Optional)
return boolean

### `TkAlert.RetryCancel(text, title)`
show alert dialog with `Retry` and `Cancel` buttons
`text` (String) alert body text<br>
`title` (String) alert windiw title (Optional)
return boolean