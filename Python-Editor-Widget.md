The **Python Editor Widget** provides a light weight code editor for developing Python scripts. From within the widget, multiple scripts can be opened, edited, run and saved. The editor behaves like a standard text editor with functions like undo, copy and past but also supports some quality of life features such as auto indent, simple syntax highlighting, a code minimap as well as auto completion to some extent.

![Python Editor](https://github.com/emsec/hal/blob/master/wiki_images/python_editor/py_editor.png)

# Toolbar

The toolbar provides the actions [New Script (1)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#new-script), [Open Script (2)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#open-script), [Save (3)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#save), [Save as (4)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#save-as), [Execute Script (5)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#execute-script), [Toggle Minimap (6)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#toggle-minimap) and [Search (7)](https://github.com/emsec/hal/wiki/Python-Editor-Widget#search).

![Python Editor Toolbar](https://github.com/emsec/hal/blob/master/wiki_images/python_editor/py_toolbar.png)

## New script

Opens a blank script in a new tab.

## Open script

Opens an dialog to choose an existing python script from the hard disk. It will be opened in a new tab.

## Save

Saves the script in the currently opened tab if it was previously saved to or loaded from the hard disk. If the script in the currently selected tab was not saved yet this action is the same as [Save as](https://github.com/emsec/hal/wiki/Python-Editor-Widget#save-as).

## Save as

Saves the script in the currently opened tab to the hard disk. A dialog opens where the user has to choose the location where the script should be saved. Unless a different folder has been used before, the dialog starts in the `py/` folder of the current project.

## Execute script

Executes script in the currently opened tab. The script runs in a background thread, so the GUI stays responsive. While it is running, a bar showing "Executing script ..." is displayed underneath the editor; its _Abort_ button stops the script. The graph views are not updated until the script has finished.

Output and error messages (including tracebacks) are shown in the [Python Console Widget](Python-Console-Widget) and are also written to the _python_ channel of the [Log Widget](Log-Widget).

Scripts are executed in the same Python namespace (`__main__`) as the commands entered in the [Python Console Widget](Python-Console-Widget). Hence, variables, functions, and imports defined by a script remain available after it has finished, both to later scripts and to the console. Before each run, `netlist` and `gui` are (re-)assigned and the module `hal_py` is imported. Note that `hal_py` is imported as a module, i.e., its classes have to be accessed as, e.g., `hal_py.Gate`.

## Toggle minimap

Toggles the minimap.

## Search
Searches for text in the python script. Pressing the shortcut <kbd>CTRL</kbd> + <kbd>F</kbd> while the widget is focused or left-clicking the magnifying glass in the toolbar of the widget toggles the search bar. The filter is only active when the searchbar is visible. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

## Keyboard shortcuts

While the widget is focused, the following default shortcuts are available. They can be changed in the settings under _Keybindings: PyEditor_.

| Action | Default shortcut |
|---|---|
| New Script | <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>N</kbd> |
| Open Script | <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>O</kbd> |
| Save | <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>S</kbd> |
| Save as | <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>S</kbd> |
| Execute Script | <kbd>CTRL</kbd> + <kbd>R</kbd> |

# Tab context menu

Right-clicking a tab opens a context menu with the entries _Close_, _Close all_, _Close all others_, _Close all right_, _Close all left_, _Save_, _Save as_, and _Show in system explorer_ (only enabled if the script has been saved to a file).

# Scripts and projects

The open editor tabs are stored together with the project. Whenever the project is saved, every tab is written to disk: scripts that have not been saved to a file yet are stored as `.unnamed_tab<N>.py` in the `py/` folder of the project directory, scripts that are associated with a file are written to that file. The list of open tabs is stored in `pythoneditor.json` in the project directory, so the tabs are restored when the project is opened again.

# See also

- [Python Console Widget](Python-Console-Widget) — the interactive counterpart for one-off commands
- [Python GUI API](Python-GUI-API) — the GUI-specific functions available in scripts
- [Example Projects](Example-Projects) — projects that ship with scripts already open in this editor
