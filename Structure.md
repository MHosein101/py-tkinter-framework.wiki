# Your project structure

Imagine you have this project
```
/
- /app.py
```

when you want to add new window to app , do three thing : 

#### 1. Create new folder and give it a name of window

as example i create folder and call it `UsersList`

```
/
- /app.py
- /UsersList
```

#### 2. Create `View.py` and `Controller.py` files
\* you can also create `Model.py` but its optional and depends on your codes
```
/
- /app.py
- /UsersList
- - /View.py
- - /Controller.py
```
 
#### 3. Create `__init__.py` and import View and Controller classes from `View.py` and `Controller.py`
```
/
- /app.py
- /UsersList
- - /View.py
- - /Controller.py
- - /__init__.py
```
now `__init__.py` file : 

also you can have more files in this folder and encapsulate the exported classes with this file

```python
from UsersList.View import View
from UsersList.Contoller import Controller

# Create window
def run():
    View(Controller)
```