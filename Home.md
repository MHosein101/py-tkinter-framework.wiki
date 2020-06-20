# What is `py-tkinter-framework` for ?
This is a simple framework for python tkinter .<br>
It will help you to organize your codes and write them more readable .

## Classes
This classes are a interface between your code and tkinter main functions

* **[TkWindow](/MHosein101/py-tkinter-framework/wiki/TkWindow)** <br>
  Main class that work with TK object itself
* **[TkCanvas](/MHosein101/py-tkinter-framework/wiki/TkCanvas)**<br>
  For drawing shapes
* **[TkAlert](/MHosein101/py-tkinter-framework/wiki/TkAlert)**<br>
  Easier way for showing diffrent alerts
* **[TkContainer](/MHosein101/py-tkinter-framework/wiki/TkContainer)**<br>
  Container of other widgets (tkinter Frame)
* **[TkGroup](/MHosein101/py-tkinter-framework/wiki/TkGroup)**<br>
  Group some widgets together with label (tkinter LabelFrame)
* **[AppWindow](/MHosein101/py-tkinter-framework/wiki/AppWindow)** <br>
  It is a abstract class and is for making views

\* note : every widget you add from `TkGroup` or `TkContainer` classes , are accessible from main `window` object in view class 