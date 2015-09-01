A misc action may perform any operations except for creating a virtual folder listing or resolving a playable URL. Such action cannot (and must not) have a `return` statement. The respective item in the upper level virtual folder must have **is_folder** property set to `False`.

Example:
```python
def misc_action(params):
    xbcmgui.Dialog().notification('Hello', 'Hello world!')
```
This action will show a pop-up message in Kodi.
