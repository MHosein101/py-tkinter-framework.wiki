# `Controller.py` file

just define a `Controller` class and define any attribute and method you want

\* all methods that handle widgets events , has `event` argument

\*  menu items click handlers , do **NOT** have `event` argument

\*  hooks methods are optional

```python
# This importing is optional
from TkApp import *

# No need to inherite any class
class Controller:

    # This controller class dynamically has two attributes :
    # 1. self.view : View class that use this controller
    # 2. self.window : Window ofbect that created from TkWindow class and View class using it
    # and you can use them anywhere in this class

    # Window Hook (optional)
    def beforeCreate(self):
        # before to create window
        pass

    # Window Hook (optional)
    def beforeInit(self, window):
        # after create window and before to initialize widgets
        pass

    # Window Hook (optional)
    def beforeStart(self, viewClass, windowObject):
        # after initialize widgets and before start app
        pass

    # Window Hook (optional)
    def afterClose(self, viewClass, windowObject):
        # after app closed
        pass

    # Widget event handler
    def when_widget_event(self, event):
        # 'event' argument is require
        pass

    # Widget event handler with Extra arguments
    def when_widget_event_with_extra(self, event, arg1, arg2 , ...):
        # extra arguments are optional but if you have any
        # you should add them to this method arguments list
        pass

    # Menu item clicked
    def menu_item_click(self):
        # Do NOT have 'event' argument
        # but you have access to self.view and self.window attributes
        pass
```