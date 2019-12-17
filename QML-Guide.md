*Note: this project no longer uses QML, however we kept this section in the wiki in case it is helpful to other developers.*

The purpose of this guide is to explain how to program in "pure" QML that is independent of any interaction with C++/Python code. This gives a basic overview to QML stuff such as Items, functions, layouts, etc.

## Sizing

Each item in QML has two sets of sizing properties.

- `width` and `height` are the actual on screen size of a component in pixels
- `implicitWidth` and `implicitHeight` are the recommended minimum/default size
a component should be in pixels
 
For some components (`Pane` and `Frame`), implicit sizes are calculated
automatically based on their padding values, and their assigned `contentWidth`
and `contentHeight` parameters.
 
Components with a set implicit size can be larger, for instance if they have
been anchored to other components that are wider.
```qml
Rectangle {
    id: rectangle1
    width: 200
}
Rectangle {
    implicitWidth: 100
    anchors.left: rectangle1.left
    anchors.right: rectangle1.right
}
```
A key use of the distinction between the types of width is used in the editor
windows. Each section has its own implicit minimum width. Their container is set
to use the largest implicit width as its actual width, and each component is
then anchored to the sides of the container so that they all appear the same
width.

Were just width properties to be used, a qml binding loop error would occur, as
width would be in a circular dependency with the width of its parent item.

## Positioning

### Anchors
### Layouts

Layouts can be used as an alternative to anchors for positioning items. The QML Layouts that allow all of its contents to be visible at the same time are:
- `GridLayout`
- `ColumnLayout`
- `RowLayout`

As Layouts are also QML Items, it is possible to place Layouts within Layouts. A "semi-GridLayout" can then be made by placing ColumnLayouts within RowLayouts and vice versa. This may he helpful when a ColumnLayout must contain multiple Items stacked on top of one another, but one of those Items also has multiple columns. In the case where the number of rows/columns is mostly consistent in the Layout then it is best to use a GridLayout instead.


```qml
Pane {
    id: aPane
    RowLayout {
        id: row
        anchors.fill: parent
    }
}
```

To make a Layout fill the space of its parent Item, we use `anchors.fill: parent`. 

Items can then be placed within a Layout without having to specify anchors because the order is determined automatically. There is an option to change the default order using the `layoutDirection` property.

A key advantage Layouts have over anchors is that it allows you to set the height/width of parent Item simply by using the height/width of its layout. In contrast, anchors may require summing the widths/heights of the individual Items in order to set the size of the window that contains these Items. Such code can become difficult to maintain and read when a window or a part of a window contains many different elements.

** may an example illustrating this should go here **

The `Layout.fillWidth` and `Layout.fillHeight` properties can be set in the Items contained in a Layout. 
When these properties are set to False the Item will have a fixed size set to the preferred Width/Height of the Layout. If these properties are set to True then the Item will become as wide/tall as possible. 

#### Spacer Items in a Row/Column Layout

To create "spacers" we can create an empty Item and set its `fillHeight` or `fillWidth` properties to True. If the other Items in the Layout have fixed sizes then the end result will be a spacer Item taking up all the remaining space. An example of this is shown below

```qml
ApplicationWindow {
    visible: true
    ColumnLayout {
        anchors.fill: parent
        Button {
            Layout.fillWidth: true
            text: "TopButton"
        }
        Item {
            // spacer item
            Layout.fillWidth: true
            Layout.fillHeight: true
        }
        Button {
            Layout.fillWidth: true
            text: "BottomButton"
        }
    }
}
```

In the above example, two buttons are pushed to the ends of the `ColumnLayout` by a central spacer Item.

#### GridLayout

The `GridLayout` places Items in a grid with a set number of rows/columns. By default, the `GridLayout` will arrange Items in a left-to-right, top-to-bottom order. Alternatively, you can decide where an Item will be placed in the grid by setting the `Layout.row` and `Layout.column` properties. Having an Item occupy multiple cells can be achieved by changing the `Layout.rowSpan` and `Layout.columnSpan` properties to a number greater than one.

## Functions

QML supports javascript functions to be declared and used. these can be called on activation or on signals like so: 

```qml
ComboBox {
  id: typePicker
  model: componentTypeModel
  textRole: "name"
  onActivated: updateBackend()
  Component.onCompleted: updateBackend()

  function updateBackend() {
    setupPane.selectedType = componentTypeModel.get(typePicker.currentIndex)
    pixelPane.checkFirstEnabled()
  }
}
```



## Singletons

Singletons can be used to create variables that can be shared across multiple QML files. This is useful when some result that is known in one file also needs to be accessed by another file. To create a Singleton we can simply create a new QML file in the */resources/Qtmodels/* directory and add the following:

```qml
pragma Singleton
import QtQuick 2.0
QtObject {
    property bool someBool: false
}
```

This is a basic Singleton with a single boolean called `someBool`. To make sure it can be accessed by other files we have to add its name to the */resources/Qtmodels/qmldir* file. After adding your new Singleton, the qmldir file might then look like this:

```qml
# qmldir
singleton ValidUnits ValidUnits.qml
singleton GeometryFileSelected GeometryFileSelected.qml
singleton MyNewSingleton MyNewSingleton.qml
```

Registering a Singleton involves using a statement in the form of `singleton [Singleton handle] [Singleton filename]`. Now we can access or change `someBool` from our other QML files by using `MyNewSingleton.someBool`. A change made in one file will also be recognised by other files and a Singleton can contain multiple properties of multiple types.

## States

QML States are...

## Custom Items

Creating custom items can be done by...

## Basic Validators

The input given to a `LabeledTextField` can be checked before it is accepted by using custom Python _Validators_. We define our Validator classes in `validators.py` and place their tests tested in `test_validators.py`  A Validator may return one of the following three inputs to inform QML if the input should be accepted:
- `Acceptable`
- `Intermediate`
- `Invalid`

An explanation of when to use these different return values can be found [here](https://doc.qt.io/qt-5/qvalidator.html).