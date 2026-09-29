The **Module Widget** illustrates the netlist's module hierarchy as a tree. The user can opt to or not to display gates and nets within this hierarchical tree; by default, gates and nets are hidden. The widget features helpful actions including, but not limited to, adding a child module or changing the module's displayed color.

![Module Widget](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget.png)

# Toolbar

The toolbar comprises the actions
* [Toggle net visibility (1)](https://github.com/emsec/hal/wiki/Module-Widget#1-toggle-net-visibility)
* [Toggle gate visibility (2)](https://github.com/emsec/hal/wiki/Module-Widget#2-toggle-gate-visibility)
* [Rename (3)](https://github.com/emsec/hal/wiki/Module-Widget#3-rename)
* [Delete module (6)](https://github.com/emsec/hal/wiki/Module-Widget#6-delete-module)
* [Search (7)](https://github.com/emsec/hal/wiki/Module-Widget#7-search-module)
* [Toggle expand all/collapse all (8)](https://github.com/emsec/hal/wiki/Module-Widget#8-toggle-expand--collapse)


![Module Widget Toolbar](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget_toolbar.png)

# Context menu

The context menu shown here gets triggered when a module is selected. The structure of the context menu for gates and nets is similar but some module specific actions are missing. The menu entries shown in the snapshot below are
* [To clipboard ... (9)](https://github.com/emsec/hal/wiki/Module-Widget#9-to-clipboard)
* [Change -> Module name (3)](https://github.com/emsec/hal/wiki/Module-Widget#3-rename)
* [Change -> Module type (4)](https://github.com/emsec/hal/wiki/Module-Widget#4-change-module-type)
* [Change -> Module color (5)](https://github.com/emsec/hal/wiki/Module-Widget#5-change-module-color)
* [Add child module (10)](https://github.com/emsec/hal/wiki/Module-Widget#10-add-child-module)
* [To selection ... (11)](https://github.com/emsec/hal/wiki/Module-Widget#11-to-selection)
* [Move to module … (12)](https://github.com/emsec/hal/wiki/Module-Widget#12-move-to-module)
* [To grouping ... (13)](https://github.com/emsec/hal/wiki/Module-Widget#13-to-grouping)
* [Focus module in Graph View (14)](https://github.com/emsec/hal/wiki/Module-Widget#14-focus-in-view)
* [Isolate module in new view (15)](https://github.com/emsec/hal/wiki/Module-Widget#15-isolate-in-view)
* [Delete module (6)](https://github.com/emsec/hal/wiki/Module-Widget#6-delete-module)

![Module Widget Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget_contextmenu.png)

## 1. toggle net visibility

By using this toggle button the user decides whether nets belonging to modules are shown within the hierarchical tree or whether nets are omitted. Nets are hidden by default.

## 2. toggle gate visibility

By using this toggle button the user decides whether gates are shown within the hierarchical tree or whether gates are omitted. Gates are hidden by default. In HAL every gate is assigned to a module.

## 3. rename

Opens an input dialog and changes the name of the (module / gate / net) item to the given input.

## 4. change module type

Opens an input dialog and changes the string declaring the type of the module to the given input. Gate types which are defined by gate library cannot be changed. 

## 5. change module color

Opens a color dialog and changes the displayed color of the module to the chosen color.

## 6. delete module

Deletes the selected module. Alternatively, the shortcut <kbd>Del</kbd> can be used while the widget is focused. All elements which were assigned to the deleted  module are assigned to the parent module of the deleted module. The only way to delete gates or nets is by Python commands.

## 7. search module

To find a specific module, a filter can be applied to the tree. Pressing the shortcut <kbd>CTRL</kbd> + <kbd>F</kbd> while the widget is focused or left-clicking the magnifying glass in the toolbar of the widget toggles the search bar. As a result, only modules matching the text in the search bar and the parent modules are shown in the tree. The search text is matched against the columns name, ID, and type. If gates or nets are visible in the tree, they are searched as well. The filter is only active when the searchbar is visible. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

## 8. toggle expand / collapse

When using this toggle button the tree gets either expanded so that all (module / gate / net) items become visible or collapsed to the top module.

## 9. to clipboard

The user can select to copy either the items name, id, or type (if applicable) to the clipboard. He can also copy an expression in Python code to access that item to clipboard.

## 10. add child module

Opens an input dialog and creates a new empty module with the chosen name as the child of the selected module.

## 11. to selection

The user can decide to add the current (module / gate / net) item to an existing selection (if any) or to replace the current selection with the chosen item.

## 12. move to module

Opens a module selection dialog and moves the selected (module / gate) item as child to the chosen module. This action is not available for nets and is only shown if exactly one module or gate is selected.

## 13. to grouping

The options are either to assign the selected (module / gate / net) item to a grouping using _Assign module to grouping_ (or _Assign gate to grouping_ / _Assign net to grouping_) - thus removing the previous assignment if any, in which case the action is labeled _Reassign …_ - or to remove the grouping assignment using _Remove module from grouping_ (or _Remove gate from grouping_ / _Remove net from grouping_), which is disabled if the item is not assigned to any grouping. When assigning, a grouping selection dialog opens and lets the user chose an existing group or create a new one.

## 14. focus in view

Focus on selected item in the [Graph View](Graph-View) if the current view contains (module / gate / net) item.

## 15. isolate in view

Creates a new view containing the selected (module / gate / net) in the [Graph View](Graph-View). If a view for the selected module already exists, that view is opened instead of creating a new one. If used on net all source and destination gates connected to that net will be shown in the new view as well. The new view is also added to the list of the [Views Widget](Views-Widget). Double-clicking an item in the tree triggers the same action.

# See also

- [Module](Module) — what the tree in this widget represents
- [Graph View](Graph-View) — where modules are drawn, folded, and unfolded
- [Views Widget](Views-Widget) — isolating a module in a view of its own
- [Dataflow Analysis](Dataflow-Analysis) — a common source of the modules that appear here
