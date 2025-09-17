The **Views Widget** provides an overview of all existing [views](https://github.com/emsec/hal/wiki/View). From within the widget, new views can be created and old ones can be (re)opened in the [Graph View](https://github.com/emsec/hal/wiki/Graph-View), duplicated, have their name changed, searched, and deleted.

The views can be organized as tree which provides some structure if there is a great number of views to be managed. To do so directory entries can be created. Directory entries can be nested at any level.

![View Manager Location](https://github.com/emsec/hal/blob/master/wiki_images/views_widget/views_widget.png)

# Widget Components
The widget itself comprises three components: a table listing all existing view including a timestamp of their creation, a toolbar at its top, and a context menu that is shown whenever right-clicking one of the view in the table.

## Table
The table is the center part of the views widget and provides an overview of all existing views as well as their time of creation. The table can be sorted by name as well as creation date and may also be searched using the dedicated search capabilities.

## Toolbar

The toolbar on the top of the widget facilitates the actions [Create New Directory (1)](https://github.com/emsec/hal/wiki/Views-Widget#create-new-directory), [Create New View (2)](https://github.com/emsec/hal/wiki/Views-Widget#create-new-view), [Open View (3)](https://github.com/emsec/hal/wiki/Views-Widget#open-view), [Duplicate View (4)](https://github.com/emsec/hal/wiki/Views-Widget#duplicate-view), [Rename View (5)](https://github.com/emsec/hal/wiki/Views-Widget#rename-view), [Delete View (6)](https://github.com/emsec/hal/wiki/Views-Widget#delete-view) and [Search View (7)](https://github.com/emsec/hal/wiki/Views-Widget#search-view) which are described in more detail below. When clicking on one of the buttons, the respective action is applied to the view currently selected within the table.

![View Manager Toolbar Actions](https://github.com/emsec/hal/blob/master/wiki_images/views_widget/views_widget_toolbar.png)

## Context Menu

Right clicking a view in the table opens the context menu. As does the toolbar, it provides access to the actions [Create New View (1)](https://github.com/emsec/hal/wiki/Views-Widget#create-new-view), [Open View (2)](https://github.com/emsec/hal/wiki/Views-Widget#open-view), [Duplicate View (3)](https://github.com/emsec/hal/wiki/Views-Widget#duplicate-view), [Rename View (4)](https://github.com/emsec/hal/wiki/Views-Widget#rename-view) and [Delete View (5)](https://github.com/emsec/hal/wiki/Views-Widget#delete-view).

![View Manager Context Menu Actions](https://github.com/emsec/hal/blob/master/wiki_images/views_widget/views_widget_context_menu.png)

# Available Actions

Overall, the view manager widget provides access to all the actions listed below. Some of them are available through the toolbar or the context menu, while others can only be accessed by operating on the table itself.

## Create New Directory
Creates a directory entry to organize views in a tree structure. The created directory is the default location when creating new views.
Directories can be nested to any level.

## Create New View

Creates a new view containing the folded top module of the current design. The view is automatically added to the table and a new tab showing that view is opened in the graph view.

## Open View

Opens the selected view in the graph view. If a tab showing that view is already open in the graph view, that tab receives focus. Otherwise, a new tab showing the selected view is added to the Graph View.

## Duplicate View

Duplicates the currently selected view. The new view added to the table and a tab showing that view is opened in the graph view.

## Rename View

Opens a prompt to change the name of the currently selected view. Views must have unique names, hence the user is responsible for choosing a name accordingly.

## Delete View

Deletes the selected view both from the table and the Graph View. It cannot be restored afterwards.

## Search View

To find a specific view, a filter can be applied to the table. Pressing the shortcut <kbd>CTRL</kbd> + <kbd>F</kbd> while the widget is focused or left-clicking the magnifying glass in the toolbar of the widget toggles the search bar. As a result, only views matching the text in the search bar are shown in the table. The views can be filtered by either their name or timestamp. The filter is only active when the searchbar is visible. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

## Sort Views

By default, the views are ordered by time of creation. Views created earlier are shown at the the top of the table. The order can be reversed by left clicking the _Timestamp_ header. Left clicking the _View Name_ header sorts the views alphabetically by their name.