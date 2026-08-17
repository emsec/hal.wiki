The **Python Editor Widget** provides a light weight code editor for developing Python scripts. From within the widget, multiple scripts can be opened, edited, run and saved. The editor behaves like a standard text editor with functions like undo, copy and past but also supports some quality of life features such as auto indent, simple syntax highlighting, a code minimap as well as auto completion to some extent.

![Python Editor](https://github.com/emsec/hal/blob/master/wiki_images/python_editor/py_editor.png)

# Toolbar

The toolbar provides the actions [New File (1)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#new-file), [Open File (2)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#open-file), [Save (3)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#save), [Save as (4)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#save-as), [Execute Script (5)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#execute-script), [Toggle Minimap (6)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#toggle-minimap) and [Search (7)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#search).

![Python Editor Toolbar](https://github.com/emsec/hal/blob/master/wiki_images/python_editor/py_toolbar.png)

## New file

Opens a blank script in a new tab.

## Open file

Opens an dialog to choose an existing python script from the hard disk. It will be opened in a new tab.

## Save

Saves the script in the currently opened tab if it was previously saved to or loaded from the hard disk. If the script in the currently selected tab was not saved yet this action is the same as [Save as](https://github.com/emsec/hal/wiki/Python-Editor-Widget#save-as).

## Save as

Saves the script in the currently opened tab to the hard disk. A dialog opens where the user has to choose the location where the script should be saved.

## Execute script

Executes script in the currently opened tab.

## Toggle minimap

Toggles the minimap.

## Search
Searches for text in the python script. Pressing the shortcut <kbd>CTRL</kbd> + <kbd>F</kbd> while the widget is focused or left-clicking the magnifying glass in the toolbar of the widget toggles the search bar. The filter is only active when the searchbar is visible. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

# See also

- [Python Console Widget](Python-Console-Widget) — the interactive counterpart for one-off commands
- [Python GUI API](Python-GUI-API) — the GUI-specific functions available in scripts
- [Example Projects](Example-Projects) — projects that ship with scripts already open in this editor
