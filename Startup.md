# How Start App

for finall step go to main file of project , for example `app.py`<br>
and import the first window you want to show to user or you want to have some conditions

make an instance from View class and give Controller class as constructor parameter
```python
import MainWindow

MainWindow.run()
```
or to check some conditions

```python
import LoginWindow
import MainWindow
import UserData

if UserData.isLogin():
    MainWindow.run()
else:
    LoginWindow.run()
```
run `app.py`