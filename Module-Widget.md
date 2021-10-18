The **Module Widget** illustrates the netlist's module hierarchy as a tree. The widget features helpful actions including, but not limited to, adding a child module or changing the module's displayed color.

![Module Widget](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget.png)

# Toolbar

The toolbar provides the action [Search Module (1)](https://github.com/emsec/hal/wiki/Module-Widget#search-module).

![Module Widget Toolbar](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget_toolbar.png)

# Available Actions

The context menu provides the actions [Isolate in View (1)](https://github.com/emsec/hal/wiki/Module-Widget#isolate-in-view), [Add Graph Selection to Module (2)](https://github.com/emsec/hal/wiki/Module-Widget#add-graph-selection-to-module), [Add Child Module (3)](https://github.com/emsec/hal/wiki/Module-Widget#add-child-module), [Change Module Name (4)](https://github.com/emsec/hal/wiki/Module-Widget#change-module-name), [Change Module Type (5)](https://github.com/emsec/hal/wiki/Module-Widget#change-module-type), [Change Module Color (6)](https://github.com/emsec/hal/wiki/Module-Widget#change-module-color) and [Delete Module (7)](https://github.com/emsec/hal/wiki/Module-Widget#delete-module).

![Module Widget Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget_contextmenu.png)

## Search Module

To find a specific module, a filter can be applied to the tree. Pressing the shortcut <kbd>CTRL</kbd> + <kbd>F</kbd> while the widget is focused or left-clicking the magnifying glass in the toolbar of the widget toggles the search bar. As a result, only modules matching the text in the search bar and the parent modules are shown in the tree. The filter is only active when the searchbar is visible. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

## Isolate in View

Opens a new view containing only the selected module in the [Graph View](Graph-View). The new view is also added to the list of the [Views Widget](Views-Widget).

## Add Graph Selection to Module

Adds the current [selection](Selection) to the module selected in the tree.

## Add Child Module

Adds a new module to the selected module as a child.

## Change Module Name

Opens an input dialog and changes the name of the module to the given input.

## Change Module Type

Opens an input dialog and changes the type of the module to the given input.

## Change Module Color

Opens a color dialog and changes the displayed color of the module to the chosen color.

## Delete Module

Deletes the selected module. All elements which were assigned to the deleted 
module are assigned to the parent module of the delete module.