The **View Manager Widget** provides a on overview of all existing [views](https://github.com/emsec/hal/wiki/View). From within the widget, new views can be created and old ones can be (re)opened in the [Graph View](https://github.com/emsec/hal/wiki/Graph-View), duplicated, have their name changed, searched, and deleted.

![View Manager Location](https://github.com/emsec/hal/blob/master/wiki_images/view_manager/view_manager_location.png)

# Toolbar Actions

The toolbar on the top of the widget allows the actions [Create New View (1)](https://github.com/emsec/hal/wiki/View-Manager-Widget#create-new-view), [Open View (2)](https://github.com/emsec/hal/wiki/View-Manager-Widget#open-view), [Duplicate View (3)](https://github.com/emsec/hal/wiki/View-Manager-Widget#duplicate-view), [Rename View (4)](https://github.com/emsec/hal/wiki/View-Manager-Widget#rename-view), [Delete View (5)](https://github.com/emsec/hal/wiki/View-Manager-Widget#delete-view) and [Search View (6)](https://github.com/emsec/hal/wiki/View-Manager-Widget#search-view).

![View Manager Toolbar Actions](https://github.com/emsec/hal/blob/master/wiki_images/view_manager/view_manager_toolbar_actions.png)

# Context Menu Actions

Right clicking a view in the table opens the context menu. It allows the actions [Create New View (1)](https://github.com/emsec/hal/wiki/View-Manager-Widget#create-new-view), [Open View (2)](https://github.com/emsec/hal/wiki/View-Manager-Widget#open-view), [Duplicate View (3)](https://github.com/emsec/hal/wiki/View-Manager-Widget#duplicate-view), [Rename View (4)](https://github.com/emsec/hal/wiki/View-Manager-Widget#rename-view) and [Delete View (5)](https://github.com/emsec/hal/wiki/View-Manager-Widget#delete-view).

![View Manager Context Menu Actions](https://github.com/emsec/hal/blob/master/wiki_images/view_manager/view_manager_context_menu_actions.png)

# Create New View

Creates a new view. It’s added to the table and a new tab showing that view is added to the Graph View.

# Open View

Opens the selected view in the Graph View. If a tab showing that view is already shown in the Graph view that tab gets focused. Otherwise a new tab showing the selected view is added to the Graph View.

# Duplicate View

Duplicates the selected view. It’s added to the table and a new tab showing that view is added to the Graph View.

# Rename View

Opens a prompt to change the name of the selected view. The new name must be unique.

# Delete View

Deletes the selected view both from the table and the Graph View.

# Search View

To find a specific view, the table can be filtered. Pressing the shortcut _CTRL+F_ while the widget is focused or left clicking the magnifying glass in the toolbar of the widget toggles the search bar. Only views matching the text in the search bar are shown in the table. The views can be filtered by either name or timestamp. The filter stays active regardless of the search bar being visible or not. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

# Sort Views

By default, the views are ordered by time of creation. Earlier created views are shown further up the table. The order can be reversed by left clicking the _Timestamp_ header. Left clicking the _View Name_ header sorts the views alphabetically by its name.