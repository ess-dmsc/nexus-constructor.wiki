# Qt Tips and tricks 

This page contains definitions and examples of how to use several features in Qt for Python. 

Data can be passed around by Python and QML by using Properties, Signals, Slots and Roles. 

## QObjects

A QObject is the base class of everything in Qt, including abstract types like `QAbstractList`. You can inherit from QObject and use your own class directly in QML by registering a type on startup and using it in the QML like so: 

__Person.py__:
```python
from PySide2.QtCore import QObject, Signal, Property


class Person(QObject):
    def __init__(self):
        super().__init__()
        self.current_mood = "Happy"

    def mood_changed(self):
        pass

    def getMood(self):
        return self.current_mood

    def setMood(self, mood):
        self.current_mood = mood

    mood = Property(str, getMood, setMood, notify=mood_changed)

```

_Note: Lambdas could also be used for your "getter" and "setter" functions._

`Person` can be registered as part of a module by using `qmlRegisterType` where the application is started.

__main.py:__
```python 
from PySide2.QtWidgets import QApplication
from PySide2.QtQuick import QQuickView
from PySide2.QtCore import QUrl
from PySide2.QtQml import qmlRegisterType
from person import Person

VERSION_MAJOR = 1
VERSION_MINOR = 0

qmlRegisterType(Person, "MyModule", VERSION_MAJOR, VERSION_MINOR, "Person")

app = QApplication([])

view = QQuickView()
url = QUrl("view.qml")
view.setSource(url)
view.show()

app.exec_()

```

In the case there are multiple QML files involved, you can use a resource folder, but in this case we don't need to use that as we're only using one QML file: `view.qml`

todo: add view.qml 

## Properties


## Signals


## Slots


## Roles

