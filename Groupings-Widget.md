The **Groupings Widget** provides a table of all existing [groupings](https://github.com/emsec/hal/wiki/Grouping). The purpose of groupings is to provide the option to group any number of modules, gates, and nets and highlight them with the grouping color. From within the widget, new groupings can be created, selected in the [Graph View](https://github.com/emsec/hal/wiki/Graph-View), have their name or color changed and deleted.

![Groupings Widget](https://github.com/emsec/hal/blob/master/wiki_images/groupings_widget/groupings_widget.png)

# Widget components

The widget itself comprises three components: a table listing all existing groupings with their id and color, a toolbar at its top, and a context menu that is shown whenever one of the groupings in the table is right-clicked.

## Table

The table is the center part of the **Grouping Widget** and provides an overview of all existing groupings as well as their id and color. The table can be sorted by name as well as id / color and may also be searched using the dedicated search capabilities.


## Toolbar

The toolbar comprises the actions
* [Create new grouping (1)](https://github.com/emsec/hal/wiki/Groupings-Widget#1-create-new-grouping)
* [Rename grouping (2)](https://github.com/emsec/hal/wiki/Groupings-Widget#2-rename-grouping)
* [Change grouping Color (3)](https://github.com/emsec/hal/wiki/Groupings-Widget#3-change-grouping-color)
* [Add grouping to selection (4)](https://github.com/emsec/hal/wiki/Groupings-Widget#4-add-grouping-to-selection)
* [Delete grouping (5)](https://github.com/emsec/hal/wiki/Groupings-Widget#5-delete-grouping)
* [Search grouping (6)](https://github.com/emsec/hal/wiki/Groupings-Widget#6-search-grouping)
* [Show grouping content (7)](https://github.com/emsec/hal/wiki/Groupings-Widget#7-show-grouping-content)

![Toolbar](https://github.com/emsec/hal/blob/master/wiki_images/groupings_widget/groupings_toolbar.png)

## Context menu

Right clicking a grouping in the table opens the context menu. Context menu entries are
* [Create new grouping (1)](https://github.com/emsec/hal/wiki/Groupings-Widget#1-create-new-grouping)
* [Rename grouping (2)](https://github.com/emsec/hal/wiki/Groupings-Widget#2-rename-grouping)
* [Select color for grouping (3)](https://github.com/emsec/hal/wiki/Groupings-Widget#3-change-grouping-color)
* [Add grouping to selection (4)](https://github.com/emsec/hal/wiki/Groupings-Widget#4-add-grouping-to-selection)
* [Delete grouping (5)](https://github.com/emsec/hal/wiki/Groupings-Widget#5-delete-grouping).
* [Show content (7)](https://github.com/emsec/hal/wiki/Groupings-Widget#7-show-grouping-content)

![Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/groupings_widget/groupings_context_menu.png)

# Available actions

Overall, the **Groupings Widget** provides access to all the actions listed below. Some of them are available through the toolbar or the context menu, while others can only be accessed by operating on the table itself.

## 1. create new grouping

Creates a new, empty Grouping.

## 2. rename grouping

Opens a prompt to change the name of the selected grouping. The new name must be unique. This action can also be triggered by double clicking the name of a grouping in the table.

## 3. change grouping color

Opens a color picker dialog to change the color of the selected grouping. The table and the Graph View are updated with the newly chosen color. This action can also be triggered by double clicking the color of a grouping in the table.

## 4. add grouping to selection

Adds all [gates](https://github.com/emsec/hal/wiki/Gate), [nets](https://github.com/emsec/hal/wiki/Net) and [modules](https://github.com/emsec/hal/wiki/Module) associated with the selected grouping to the current [selection](https://github.com/emsec/hal/wiki/Selection).

## 5. delete grouping

Deletes the selected grouping. Gates, nets and modules associated with this grouping are not deleted.

## 6. search grouping

To find a specific grouping, a filter can be applied to the table. Pressing the shortcut <kbd>CTRL</kbd> + <kbd>F</kbd> while the widget is focused or left-clicking the magnifying glass in the toolbar of the widget toggles the search bar. As a result, only groupings matching the text in the search bar are shown in the table. The groupings can be filtered by their name. The filter is only active when the searchbar is visible. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

## 7. show grouping content

Opens a popup to display the content of the grouping arranged as tree as in [module widget](https://github.com/emsec/hal/wiki/module-widget). For details concerning the context menu of this tree please refer to the linked page.

## Sort groupings

By default, the groupings are ordered by their name. The order can be reversed by left clicking the _Name_ header. Left clicking the _ID_ / _Color_ header sorts the groupings by their id / color.

# See also

- [Grouping](Grouping) — the concept behind the table, and its Python API
- [Selection](Selection) — assigning the current selection to a grouping
- [Graph View](Graph-View) — where grouping colours show up
