# How Start App

for finall step go to main file of project , for example `app.py`<br>
and import the first window you want to show to user or you want to have some conditions

make an instance from View class and give Controller class as constructor parameter
```python
import MainWindow

MainWindow.View(MainWindow.Controller)
```
or for checking some conditions

```python
import LoginWindow
import MainWindow
import UserData

if UserData.isLogin():
    MainWindow.View(MainWindow.Controller)
else:
    LoginWindow.View(LoginWindow.Controller)
```
run `app.py` <br>
and ENJOY making apps :)