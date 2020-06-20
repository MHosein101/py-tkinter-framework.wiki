# `View.py` file

when you created the `View.py` file , you have to import `TkApp` package , then define a class and inherite from `AppWindow` class , and finally override required methods and attributes.

inside `View.py` file
```python
from TkApp import *

class View(AppWindow):
    
    # This attribute is require
    _window_props = ("window title",(50,50))
    
    def setupUi(self, window):
        # Add and configure widgets in window here 
        pass
        
    def setupPositions(self, window):
        # Set widgets positions in window here
        pass
        
    def setupEvents(self, window):
        # Add event listeners to widgets here
        pass
        
    def setupMenu(self):
        # Return window menu template
        return {}
``` 