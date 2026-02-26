The **Module Widget** illustrates the netlist's module hierarchy as a tree. The user can opt to or not to display gates and nets within this hierarchic tree. The widget features helpful actions including, but not limited to, adding a child module or changing the module's displayed color.

![Module Widget](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget.png)

# Toolbar

The toolbar comprises the actions
* [Toggle net visibility (1)](https://github.com/emsec/hal/wiki/Module-Widget#1-toggle-net-visibility)
* [Toggle gate visibility (2)](https://github.com/emsec/hal/wiki/Module-Widget#2-toggle-gate-visibility)
* [Rename (3)](https://github.com/emsec/hal/wiki/Module-Widget#3-rename)
* [Delete module (6)](https://github.com/emsec/hal/wiki/Module-Widget#6-delete-module)
* [Search (7)](https://github.com/emsec/hal/wiki/Module-Widget#7-search-module)
* [Toggle expand all/collapse all (8)](https://github.com/emsec/hal/wiki/Module-Widget#8-toggle-expand-collapse)


![Module Widget Toolbar](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget_toolbar.png)

# Context Menu

The context menu shown here gets triggered when a module is selected. The structure of the context menu for gates and nets is similar but some module specific actions are missing. The menu entries shown in the snapshot below are
* [To clipboard ... (9)](https://github.com/emsec/hal/wiki/Module-Widget#9-to-clipboard)
* [Change -> Module name (3)](https://github.com/emsec/hal/wiki/Module-Widget#3-rename)
* [Change -> Module type (4)](https://github.com/emsec/hal/wiki/Module-Widget#4-change-module-type)
* [Change -> Module color (5)](https://github.com/emsec/hal/wiki/Module-Widget#5-change-module-color)
* [Add child Module (10)](https://github.com/emsec/hal/wiki/Module-Widget#10-add-child-module)
* [To selection ... (11)](https://github.com/emsec/hal/wiki/Module-Widget#11-to-selection)
* [Move to Module (12)](https://github.com/emsec/hal/wiki/Module-Widget#12-move-to-module)
* [To grouping ... (13)](https://github.com/emsec/hal/wiki/Module-Widget#13-to-grouping)
* [Focus module in Graph View (14)](https://github.com/emsec/hal/wiki/Module-Widget#14-focus-in-view)
* [Isolate module in new view (15)](https://github.com/emsec/hal/wiki/Module-Widget#15-isolate-in-view)
* [Delete Module (6)](https://github.com/emsec/hal/wiki/Module-Widget#6-delete-module)

![Module Widget Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget_contextmenu.png)

## 1. Toggle Net Visibility

By using this toggle button the user decides whether nets belonging to modules are shown within the hierarchic tree or whether nets are omitted.

## 2. Toggle Gate Visibility

By using this toggle button the user decides whether gates are shown within the hierarchic tree or whether gates are omitted. In HAL every gate is assigned to a module.

## 3. Rename

Opens an input dialog and changes the name of the (module / gate / net) item to the given input.

## 4. Change Module Type

Opens an input dialog and changes the string declaring the type of the module to the given input. Gate types which are defined by gate library cannot be changed. 

## 5. Change Module Color

Opens a color dialog and changes the displayed color of the module to the chosen color.

## 6. Delete Module

Deletes the selected module. All elements which were assigned to the deleted  module are assigned to the parent module of the deleted module. The only way to delete gates or nets is by Python commands.

## 7. Search Module

To find a specific module, a filter can be applied to the tree. Pressing the shortcut <kbd>CTRL</kbd> + <kbd>F</kbd> while the widget is focused or left-clicking the magnifying glass in the toolbar of the widget toggles the search bar. As a result, only modules matching the text in the search bar and the parent modules are shown in the tree. The filter is only active when the searchbar is visible. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

## 8. Toggle Expand / Collapse

When using this toggle button the tree gets either expanded so that all (module / gate / net) items become visible or collapsed to the top module.

## 9. To Clipboard ...

The user can select to copy either the items name, id, or type (if applicable) to the clipboard. He can also copy an expression in Python code to access that item to clipboard.

## 10. Add Child Module

Opens an input dialog and creates a new empty module with the chosen name as the child of the selected module.

## 11. To Selection ...

The user can decide to add the current (module / gate / net) item to an existing selection (if any) or to replace the current selection with the chosen item.

## 12. Move to Module ...

Opens a module selection dialog and moves the selected (module / gate / net) item as child to the chosen module.

## 13. To Grouping ...

The options are either to add the selected (module / gate / net) item to a new grouping - thus removing the previous assignment if any - or to remove any grouping assignments. When adding a grouping selection dialog opens and lets the user chose an existing group or create a new one.

## 14. Focus in View

Focus on selected item in the [Graph View](Graph-View) if the current view contains (module / gate / net) item.

## 15. Isolate in View

Creates a new view containing the selected (module / gate / net) in the [Graph View](Graph-View). If used on net all source and destination gates connected to that net will be shown in the new view as well. The new view is also added to the list of the [Views Widget](Views-Widget).
