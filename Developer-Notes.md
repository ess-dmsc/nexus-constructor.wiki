## Running unit tests

Unit tests are written to use [pytest](https://docs.pytest.org/en/latest/).
Once the dependencies have been installed, they can be run from a terminal in
the project's root directory by running the command `pytest`.

Test coverage can be checked by running the following from the **root** of the repository:
```
pytest --cov=nexus_constructor
```

## Linter

flake8 is used to check [pep8](https://www.python.org/dev/peps/pep-0008/?) 
compliance. It is installed via pip and can be run as `flake8` in the project's 
root directory. 

## Formatting 

[black](https://black.readthedocs.io/en/stable/) is used as a formatter for this codebase. 

It can be used from the CLI from the root directory like so: 

`black .`

or run on individual files with: 

`black <filename>` 

## Testing the UI

UI tests are being run through the [pytest-qt](https://pypi.org/project/pytest-qt/) framework. This does have its limitations but has caught out several errors that were only going to be found in production otherwise. 

A script for manually testing the UI's functionality can be found at [tests/UITests.md](tests/UITests.md)

## Building a distributable version

A distributable version of the app, with the required python interpreter and
libraries included can be built using [cx_Freeze](https://cx-freeze.readthedocs.io).
It is included in the project's requirements file, and these must be installed
in order to build the distributable. A build can be run with the following
command in the projects root directory:
```
python setup.py build_exe
```
This will create the executable and copy it's required files to the `build`
subdirectory

`cx_Freeze` is capable of building distributable versions for Windows, OS X, and
Linux, but can only do so from a machine running that operating system.

## PySide2 and Qt Widgets

We have switched over from using QML to widgets as it is much easier to use in pyside2. some of the bindings are not very convenient for QML and it also behaves strangely with stuff like the 3d view, where it was causing several errors which were not easily traceable about openGL. 

The approach we are taking with qt widgets is using UI files, then converting them to python, and then using them in the main code with the models. 

## JSON format

The NeXus Constructor supports two different json formats, each with a
different purpose.

Nexus FileWriter json stores an instrument's data in the format required by
[ESS-DMSC's Nexus Filewriter](https://github.com/ess-dmsc/kafka-to-nexus/)
to produce a standard compliant [nexus file](https://www.nexusformat.org/).
As a result, certain transformations are made to the data before it goes into
this format which cannot be reversed, making saving and reloading into the
nexus constructor from this format slightly lossy. This is mostly due to
floating point calculation inaccuracies, but also includes explicitly stating
the dependent transform in a parent if the model was implicitly using the last
one before exporting.

Each format has a package that contains methods for writing and parsing json.
These packages expose the following methods:

 - `generate_json(model: InstrumentModel)`
 produces a json string from the given model
 - `load_json_object_into_instrument_model(json_object: dict, model: InstrumentModel)`
 populates a model with data from a json_object, which can be obtained from the
 load methods in python's `json` package

## Custom Validators in the NeXus Constructor

This section describes the custom validators used in the NeXus constructor and their purpose. Creating custom validators requires a combination of QML and Python which is discussed [here](https://github.com/ess-dmsc/nexus-constructor/wiki/Qt-for-Python-Guide#qvalidators). An overview of QML validators in general can be found [here](QML-Guide#basic-validators).

### UnitValidator

The `UnitValidator` uses the `pint` library to check if a text input matches a valid unit of length. It will return `QValidator.Intermediate` and emit the `ValidationFailed` signal if:
- the input could not be converted to a known unit
- the input is a unit of time/volume/area/etc
- the input has no units and simply consists of a number
- the input has a magnitude other than 1 (e.g. "40 cm")

Some of these inputs are required because `pint` is flexible about what it regards as an acceptable physical quantity object. If given an empty string, `pint` will convert this to `1 dimensionless` instead of throwing an Exception. This behaviour can then cause problems if a `dimensionless` object is allowed to propagate further into the program and be passed to functions that assume it is a length. In light of this, some care may be required when using `pint` for checking lengths as you might assume it will reject inputs that it is actually able to accept. 

If the input passes all of the above checks then the `UnitValidator` will return `QValidator.Acceptable` and emit the `ValidationSuccess` signal.


## Python and QML

**Note: this is now outdated as we are using Qt Widgets, but we are keeping it here in case someone else finds it useful.**

The Developer Notes attempts to present a guide of the NeXus Constructor. This assumes you have some basic knowledge of how to create programs with Python + QML. If not, it might be best to examine the [QML](QML-guide) and [Qt for Python](#qt-for-python-guide) sections of the Wiki first.

### [Qt Source explorer (link)](https://code.woboq.org/qt5/)

The data classes that internally model an instrument's geometry are found in the
`nexus_constructor.data_model` module. The data that these classes contain is
then exposed to the QML interface through a series of model classes defined in
`nexus_constructor.qml_models`. These models create a set of named
properties, or Roles, that can be read and edited through the QML UI.

For these custom models to be accessible in QML, they need to be registered to a
module. This is done in `nexus_constructor/application.py` alongside the
class that loads the QML files.

To use a custom model and its properties, import its qml module, create an
instance, and use it as the model for a ListView component.
```qml
...
import MyModels 1.0

ListView {
    width: 100; height: 200

    model: InstrumentModel {}
    delegate: Text {
        text: name
    }
}
```

Methods in custom QML/python classes can be made callable using
[slot and signal annotations](https://wiki.qt.io/Qt_for_Python_Signals_and_Slots)
