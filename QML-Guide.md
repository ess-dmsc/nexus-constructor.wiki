The purpose of this guide is to explain how to program in "pure" QML that is independent of any interaction with C++/Python code. This entails a basic description of QML stuff such as Items, functions, layouts, etc.

## QML Validators

The input given to a `LabeledTextField` can be checked before it is accepted by using custom Python _Validators_. We define our Validator classes in `validators.py` and place their tests tested in `test_validators.py`  A Validator may return one of the following three inputs to inform QML if the input should be accepted:
- `Acceptable`
- `Intermediate`
- `Invalid`

An explanation of when to use these different return values can be found [here](https://doc.qt.io/qt-5/qvalidator.html).