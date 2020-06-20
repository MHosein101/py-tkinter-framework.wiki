# What is `py-tkinter-framework` for ?
This is a simple MVC framework for python tkinter .<br>
It will help you to organize your codes and write them more readable .

## Classes
This classes are a interface between your code and tkinter main functions

* **[TkWindow](/MHosein101/py-tkinter-framework/wiki/TkWindow)** <br>
  Main class that work with TK object itself
* **[AppWindow](/MHosein101/py-tkinter-framework/wiki/AppWindow)** <br>
  It is a abstract class and is for making views
* **[TkCanvas](/MHosein101/py-tkinter-framework/wiki/TkCanvas)**<br>
  For drawing shapes
* **[TkAlert](/MHosein101/py-tkinter-framework/wiki/TkAlert)**<br>
  Easier way for showing diffrent alerts
* **[TkContainer](/MHosein101/py-tkinter-framework/wiki/TkContainer)**<br>
  Container of other widgets (tkinter Frame)
* **[TkGroup](/MHosein101/py-tkinter-framework/wiki/TkGroup)**<br>
  Group some widgets together with label (tkinter LabelFrame)

\* note : every widget you add from `TkGroup` or `TkContainer` classes , are accessible from main `window` object in view class <br>
\* and you can access `tkinter` module as **`PyTk`** when you import `TkApp` package

now lets take a look at `View` and `Controller` classes
and note that this names are optional .

## How To Start

0. **[Structure](/MHosein101/py-tkinter-framework/wiki/Structure)** <br>
   how your project folder looks like
1. **[View](/MHosein101/py-tkinter-framework/wiki/View)**<br>
   define every visual items for window here
2. **[Controller](/MHosein101/py-tkinter-framework/wiki/Controller)** <br>
   control widgets events like click or focus , or menu item click , here
3. **Model** <br>
   this class is optional but put any code that is responsible for application data operation like create update delete 
   and read<br>
   **I have no idea about how to write models , its on your own**
4. **[Start Application](/MHosein101/py-tkinter-framework/wiki/Startup)** <br>
   finall step is to show first window of app to user