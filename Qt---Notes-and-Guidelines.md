## Basics

Basically, widgets hold layouts which hold widgets which hold layouts and so on...

It all starts with `QWidget` (seen in `ui.py`).
From there we have a layout (`QVBoxLayout` in `ui.py`) which holds widgets and so on.

## Guidelines

Each visual component should probably have its own class that implements some widget or layout.
Within each of those classes should house the view and controller portions.

- The view portion can be handled within `self.render()` which is called by the `__init__()` class constructor.
- The controller portion can be handled with other class methods, but we might want to separate things into another class if things get crowded.