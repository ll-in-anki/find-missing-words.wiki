## Basics

Basically, widgets hold layouts which hold widgets which hold layouts and so on...

It all starts with `QWidget` (seen in `ui.py`).
From there we have a layout (`QVBoxLayout` in `ui.py`) which holds widgets and so on.

Documentation:
- [All layouts and widgets](https://www.riverbankcomputing.com/static/Docs/PyQt5/api/qtwidgets/qtwidgets-module.html)
- [PyQt5 reference guide](https://www.riverbankcomputing.com/static/Docs/PyQt5/)
- [More on layouts](https://www.tutorialspoint.com/pyqt/pyqt_layout_management.htm)
- [More on widgets](https://www.tutorialspoint.com/pyqt/pyqt_basic_widgets.htm)

## Guidelines

> **Note:** may change soon with introduction of .ui files

Each visual component should probably have its own class that implements some widget or layout.
Within each of those classes there should be the presentation logic, at least.

- The presentation logic can be handled within `self.render()` (arbitrary name I used) which is called by the `__init__()` class constructor.
  - `self.render()` would create child widgets/layouts which would be added to the class (e.g. `self.addLayout(...)` or `self.addWidget(...)`)
- The business logic can be handled here, but we might want to separate things into another class if things get crowded. This is probably a good idea to do early anyway since we know the add-on will grow.

### Example
 
```py
# views/custom_widget.py

from aqt.qt import *

class CustomWidget(QWidget):
  def __init__(self):
    super().__init__()
    self.render()

  def render(self):
     self.layout = QVBoxLayout()
     self.button = QPushButton()
     self.button.clicked.connect(self.doSomething)
     self.layout.addWidget(self.button)
     self.addLayout(self.layout)

  def doSomething(self):
      # Biz logic
      pass
```

## Environment

- PyCharm users: clone [anki source](https://github.com/dae/anki) somewhere and open it in alongside addon project.
  - Go to Settings -> Project: <addon> -> Project Dependencies -> Check "anki" for your addon project's dependencies, leave anki dependencies blank.
- The [addon reloader](https://github.com/ll-in-anki/AnkiAddonReloader) allows you to refresh the addon with couple of clicks vs. restarting Anki
- Attach to the Anki process in your IDE/editor to help reduce debugging time significantly
  - Tutorials: [PyCharm (Linux-only)](https://github.com/ll-in-anki/anki-LL/wiki/Debugging:-Attach-PyCharm-to-Anki-Process), VS Code

Other links:

- [This discussion post](https://anki.tenderapp.com/discussions/add-ons/12396-add-on-development-environment-help-needed). 
- [This VS code guide](https://chrisk91.me/2018/02/13/Setting-up-VSCode-for-Anki-addon-development.html)

## Further Reading

- [Anki Addon Documentation](https://apps.ankiweb.net/docs/addons.html)

## Tools

 - Glutanimate's Anki Add-on Builder: 
[Github](https://github.com/glutanimate/anki-addon-builder), 
[Documentation](https://pypi.org/project/aab/)

