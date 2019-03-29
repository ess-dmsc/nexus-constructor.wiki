Welcome to the NeXus Constructor wiki!

The NeXus Constructor is a GUI application for creating/visualising NeXus files containing geometry information.
It contains a 3D view of space in which components will be displayed according to their geometry information as well as transformations and pixel data. 

The program uses Qt-QML UI through the 'Qt for Python' (aka 'PySide2') bindings. It is an official set of bindings produced by Qt. Unfortunately documentation for it isn't easy to come by so we hope this wiki can help.

This wiki consists of three main sections:
- **Developer Notes** - a resource that aims to compile and explain noteworthy features (or quirks) of the program so that developers know what they're working with. Consult this to get a general view of the program. Contains some QML, some Python, some QML + Python, and some things that are unrelated to both QML and Python.
- **QML Guide** - a guide/tips and tricks resource for "pure" QML. Consult this if you are trying to do something that is purely concerned with the views and has no interaction with Python.
- **Qt for Python Guide** - a tutorial/tips and tricks resource for using QML with Python. Consult this if the issue you are addressing with involves (or might be benefited by) the views communicating with Python.

## Contents
- [Developer Notes](Developer-Notes)
   - [Python + QML](Developer-Notes#python-and-qml)
   - [JSON Formats](Developer-Notes#json-formats)
   - [Custom Objects](Developer-Notes#custom-objects)
   - [Custom Validators](Developer-Notes#custom-validators)
- [QML Guide](qml-guide)
   - [Sizing](QML-Guide#sizing)
   - [Positioning](QML-Guide#positioning)
   - [Functions](Qt-Guide#functions)
   - [Singletons](Qt-Guide#singletons)
   - [Custom Objects](Qt-Guide#custom-objects)
   - [Basic Validators](Qt-Guide#basic-validators)
- [Qt Guide](Qt-Guide)
   - [QObjects](Qt-Guide#qobjects)
   - [Properties](Qt-Guide#properties)
   - [Signals](Qt-Guide#signals)
   - [Slots](Qt-Guide#slots)
   - [Roles](Qt-Guide#roles)
   - [Custom Validators](Qt-Guide#custom-validators)

