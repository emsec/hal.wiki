The HAL GUI provides an easy interface for users to interact with the netlist. It provides a graphical representation of the netlist enabling the user to navigate through the sea-of-gates or even manipulate it during investigation. Providing a set of widgets, it gives access to all kinds of information about the netlist and its components. Additionally, it provides access to the Python API via an embedded Python editor and a respective shell.

![GUI](https://github.com/emsec/hal/blob/master/wiki_images/gui_overview/gui.png)

# Docking system

The left, right and bottom border of the HAL GUI provide buttons with the names of the widgets being written on. Click on one of these buttons to toggle their visibility. Click and drag the buttons to one of the borders to change their positions inside the HAL GUI. Each widget can be detached to form a separate windows instead of being incorporated in the docking system. To achieve this click the button in the top right corner of each widget. The detached windows offers a button in the same position to reattach it back into the docking system.  

# Concepts

The GUI uses three key concepts to guarantee easy interaction with the netlist. Described below are the concepts of [selections](Selection), [views](View) and [user interactions](#user-interactions). [Selections](Selection) and [views](View) are mainly used in the [Graph View](Graph-View). [User interactions](#user-interactions) are tracked internally to allow the user to revert certain actions by clicking the undo button on the upper left. Besides these abstract descriptions check the Graph View article [here](Graph-View) to see how these concepts are integrated in the workflow of the HAL GUI.

## Selections

A selection is a subset of [gates](Gate), [nets](Net), and [modules](Module) that are visible within the [Graph View](Graph-View). Selections are the basis for further operations like assignments to modules or groupings.

See [here](Selection) for more information on selections.

## Views

One of the key aspects of the GUI is the concept of views. A single view visualizes a subset of the [netlist's](Netlist) [gates](Gate), [nets](Net) and [modules](Module). The GUI can hold multiple views with each view showing a different subset of the netlist's components. For example, one view can show the complete netlist with all components present while another view only shows a couple of gates. It's possible to create these views, switch between them and modify them. Views are an important part of the [Graph View](Graph-View). For optimal use of views check the Graph View article [here](Graph-View).

## User interactions

Most interactions with the GUI are tracked internally. This allows the user to revert these actions by clicking the undo button on the upper left. These interactions include, among other things, [grouping](https://github.com/emsec/hal/wiki/Grouping) assignments, selecting elements in the [Graph View](Graph-View) and creating new [modules](Module). The user can record user interactions with macros by selecting _Macro > Start recording_ in the menu bar. After selecting _Macro > Stop recording_ in the menubar, the recorded macro will be saved as an `.xml` file. Macros can be played by selecting _Macro > Play macro_ in the menu bar. In case that HAL crashes, the user interactions are dumped into the file `hal_crashdump_signal<N>.xml` (with `<N>` being the signal number) in the current working directory. This file is useful in combination with the netlist for the developers to reproduce the crash.

# Widgets

The GUI is comprised of multiple widgets each with a specific purpose for helping the hardware reverse engineering process. Each paragraph below describes one of the available widgets. To see in-depth descriptions follow the linked wiki pages. 

## Graph view

The **Graph View** displays the [netlist's](https://github.com/emsec/hal/wiki/Netlist) components as a graph and offers several ways to interact with them. It allows to [create modules](https://github.com/emsec/hal/wiki/Graph-View#moving-elements-to-modules) as well as to [fold](https://github.com/emsec/hal/wiki/Graph-View#folding-modules) and [unfold](https://github.com/emsec/hal/wiki/Graph-View#unfolding-modules) them. [Groupings](https://github.com/emsec/hal/wiki/Grouping) can be [viewed and edited](https://github.com/emsec/hal/wiki/Graph-View#groupings). [The navigation feature](https://github.com/emsec/hal/wiki/Graph-View#navigating-the-graph) offers an easy way to follow a path through the graph on an element by element basis. Additionally the [Cone View](https://github.com/emsec/hal/wiki/Graph-View#cone-view) can reveal elements step by step that are connected to a starting point of interest to explore the graph and slowly reveal the structure of the netlist and its components.

See [here](Graph-View) for more detailed descriptions on the features offered by the Graph View.

![Graph View](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view.png)

## Views widget

The **Views Widget** provides an overview of all existing [views](https://github.com/emsec/hal/wiki/View). From within the widget, new views can be created and old ones can be (re)opened in the [Graph View](https://github.com/emsec/hal/wiki/Graph-View), duplicated, have their name changed, searched, and deleted.

See [here](Views-Widget) for more detailed descriptions on the features offered by the Views Widget.

![View Manager Location](https://github.com/emsec/hal/blob/master/wiki_images/views_widget/views_widget.png)

## Modules widget

The **Module Widget** illustrates the netlist's module hierarchy as a tree. The widget features helpful actions including, but not limited to, adding a child module or changing the module's displayed color.

![Module Widget](https://github.com/emsec/hal/blob/master/wiki_images/module_widget/modules_widget.png)

See [here](Module-Widget) for more detailed descriptions on the features offered by the Module Widget.

## Groupings widget

The **Groupings Widget** provides a table of all existing [groupings](https://github.com/emsec/hal/wiki/Grouping). From within the widget, new groupings can be created, selected in the [Graph View](https://github.com/emsec/hal/wiki/Graph-View), have their name or color changed and deleted.

See [here](Groupings-Widget) for more detailed descriptions on the features offered by the Groupings Widget.

![Groupings Widget](https://github.com/emsec/hal/blob/master/wiki_images/groupings_widget/groupings_widget.png)

## Selection details widget

The **Selection Details Widget** presents details on each of the [gates](Gate), [nets](Net) and [modules](Module) within the current [selection](Selection). Its main features are a [hierarchical tree](https://github.com/emsec/hal/wiki/Selection-Details-Widget#hierarchical-tree) of elements that are currently selected in the [GUI](GUI) and a [details section](https://github.com/emsec/hal/wiki/Selection-Details-Widget#element-details) delivering additional information on a single element of that selection.

See [here](Selection-Details-Widget) for more detailed descriptions on the features offered by the Selection Details Widget.

![Selection Details Widget](https://github.com/emsec/hal/blob/master/wiki_images/selection_details/selection_details.png)

## Python editor widget

The **Python Editor Widget** provides a light weight code editor for developing Python scripts. From within the widget, multiple scripts can be opened, edited, run and saved. The editor behaves like a standard text editor with functions like undo, copy and past but also supports some quality of life features such as auto indent, simple syntax highlighting, a code minimap as well as auto completion to some extent.

See [here](Python-Editor-Widget) for more detailed descriptions on the features offered by the Selection Python Editor Widget.

![Python Editor](https://github.com/emsec/hal/blob/master/wiki_images/python_editor/py_editor.png)

## Python console widget

The **Python Console Widget** provides an interactive console in which python code can be executed. The python console is connected to the hal python environment so that the [Python Core API](https://emsec.github.io/hal/pydoc/hal_py.html) and [Python GUI API](https://github.com/emsec/hal/wiki/Python-GUI-API) are accessible. Code completion and code suggestion via <kbd>Tab</kbd> are also supported to some extent.

See [here](Python-Console-Widget) for more detailed descriptions on the features offered by the Python Console Widget.

![Python Console](https://github.com/emsec/hal/blob/master/wiki_images/python_console/python_console.png) 

## Log widget

The **Log Widget** provides a live view of the HAL log. The information is split up into different channels depending on their category like _core_, _python_ or _gui_. The information can be filtered by selecting either a specific channel or the _all_ category in the drop-down list at the top left corner of the widget. The widget does not show channels in which nothing has been logged yet, so new channels may appear while using HAL.

See [here](Log-Widget) for more detailed descriptions on the features offered by the Log Widget.

![Log Widget](https://github.com/emsec/hal/blob/master/wiki_images/logger/logger.png)

# Python GUI API

The **Python GUI API** enables access to the HAL GUI through the [Python Console](https://github.com/emsec/hal/wiki/Python-Console-Widget) and through python scripts executed in the [Python Editor](https://github.com/emsec/hal/wiki/Python-Editor-Widget). The **Python GUI API** allows interacting with the current [selection](https://github.com/emsec/hal/wiki/Selection) of the [Graph View](https://github.com/emsec/hal/wiki/Graph-View). The python code can [retrieve](https://github.com/emsec/hal/wiki/Python-GUI-API#retrieve-items-and-item-ids) [gates](https://github.com/emsec/hal/wiki/Gate), [nets](https://github.com/emsec/hal/wiki/Net) and [modules](https://github.com/emsec/hal/wiki/Module) of the current selection as well as [select](https://github.com/emsec/hal/wiki/Python-GUI-API#select-items) and [deselect](https://github.com/emsec/hal/wiki/Python-GUI-API#deselect-items) items.

See [here](Python-GUI-API) for more detailed descriptions on the features offered by the Python GUI API.

# See also

- [Graph View](Graph-View) — the widget most of the work happens in
- [Selection](Selection) and [View](View) — the two concepts the whole GUI is organized around
- [Python GUI API](Python-GUI-API) — driving selections and views from a script
- [Settings](Settings) — themes, font sizes, and shortcuts
