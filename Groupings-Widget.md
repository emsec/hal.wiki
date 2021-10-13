The **Groupings Widget** provides a table of all existing [groupings](https://github.com/emsec/hal/wiki/Grouping). From within the widget, new groupings can be created, selected in the [Graph View](https://github.com/emsec/hal/wiki/Graph-View), have their name or color changed and deleted.

![Groupings Widget](https://github.com/emsec/hal/blob/master/wiki_images/groupings_widget/groupings_widget.png)

# Widget Components

The widget itself comprises three components: a table listing all existing groupings with their id and color, a toolbar at its top, and a context menu that is shown whenever one of the groupings in the table is right-clicked.

## Table

The table is the center part of the **Grouping Widget** and provides an overview of all existing groupings as well as their id and color. The table can be sorted by name as well as id / color and may also be searched using the dedicated search capabilities.


## Toolbar

The toolbar on the top of the widget allows the actions [Create New Grouping (1)](https://github.com/emsec/hal/wiki/Groupings-Widget#create-new-grouping), [Toolbox (2)](https://github.com/emsec/hal/wiki/Groupings-Widget#toolbox), [Rename Grouping (3)](https://github.com/emsec/hal/wiki/Groupings-Widget#rename-grouping), [Change Grouping Color (4)](https://github.com/emsec/hal/wiki/Groupings-Widget#change-grouping-color), [Add Grouping to Selection (5)](https://github.com/emsec/hal/wiki/Groupings-Widget#add-grouping-to-selection), [Delete Grouping (6)](https://github.com/emsec/hal/wiki/Groupings-Widget#delete-grouping)  and [Search Grouping (7)](https://github.com/emsec/hal/wiki/Groupings-Widget#search-grouping) described in more detail below.

![Toolbar](https://github.com/emsec/hal/blob/master/wiki_images/groupings_widget/groupings_toolbar.png)

## Context Menu

Right clicking a grouping in the table opens the context menu. It allows the actions [Create New Grouping (1)](https://github.com/emsec/hal/wiki/Groupings-Widget#create-new-grouping), [Rename Grouping (2)](https://github.com/emsec/hal/wiki/Groupings-Widget#rename-grouping), [Change Grouping Color (3)](https://github.com/emsec/hal/wiki/Groupings-Widget#change-grouping-color), [Add Grouping to Selection (4)](https://github.com/emsec/hal/wiki/Groupings-Widget#add-grouping-to-selection) and [Delete Grouping (5)](https://github.com/emsec/hal/wiki/Groupings-Widget#delete-grouping).

![Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/groupings_widget/groupings_context_menu.png)

# Available Actions

Overall, the **Groupings Widget** provides access to all the actions listed below. Some of them are available through the toolbar or the context menu, while others can only be accessed by operating on the table itself.

## Create New Grouping

Creates a new, empty Grouping.

## Toolbox

Opens a context menu with the actions _Predecessor tree to new grouping_, _Successor tree to new grouping_, _Groupings by predecessor distance_ and _Groupings by successor distance_, which are described below. These actions are applied to a selected element in **Graph View**. The toolbox button is only available when the selection consists of a single element.

### Predecessor/successor tree to new grouping

Creates a new grouping and assigns all predecessors/successors to the grouping.

### Groupings by predecessor/successor distance

Creates a new grouping for each distance and assigns the predecessors/successors to the corresponding grouping. Each grouping represents the distance between the selected element and its predecessors/successors.

## Rename Grouping

Opens a prompt to change the name of the selected grouping. The new name must be unique. This action can also be triggered by double clicking the name of a grouping in the table.

## Change Grouping Color

Opens a color picker dialog to change the color of the selected grouping. The table and the Graph View are updated with the newly chosen color. This action can also be triggered by double clicking the color of a grouping in the table.

## Add Grouping to Selection

Adds all [gates](https://github.com/emsec/hal/wiki/Gate), [nets](https://github.com/emsec/hal/wiki/Net) and [modules](https://github.com/emsec/hal/wiki/Module) associated with the selected grouping to the current [selection](https://github.com/emsec/hal/wiki/Selection).

## Delete Grouping

Deletes the selected grouping. Gates, nets and modules associated with this grouping are not deleted.

## Search Grouping

To find a specific grouping, a filter can be applied to the table. Pressing the shortcut <kbd>CTRL</kbd> + <kbd>F</kbd> while the widget is focused or left-clicking the magnifying glass in the toolbar of the widget toggles the search bar. As a result, only groupings matching the text in the search bar are shown in the table. The groupings can be filtered by their name. The filter is only active when the searchbar is visible. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

## Sort Groupings

By default, the groupings are ordered by their name. The order can be reversed by left clicking the _Name_ header. Left clicking the _ID_ / _Color_ header sorts the groupings by their id / color.