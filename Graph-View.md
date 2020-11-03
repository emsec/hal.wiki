The **Graph View** displays the [netlists](https://github.com/emsec/hal/wiki/Netlist) components as a graph and offers several ways to interact with them. It allows to [create modules](https://github.com/emsec/hal/wiki/Graph-View#moving-elements-to-modules) as well as to [fold](https://github.com/emsec/hal/wiki/Graph-View#folding-modules) and [unfold](https://github.com/emsec/hal/wiki/Graph-View#unfolding-modules) them. [Groupings](https://github.com/emsec/hal/wiki/Grouping) can be [viewd and edited](https://github.com/emsec/hal/wiki/Graph-View#groupings). [The navigation feature](https://github.com/emsec/hal/wiki/Graph-View#navigating-the-graph) offers an easy way to follow a path through the graph on an element by element basis. Additionally the [Cone View](https://github.com/emsec/hal/wiki/Graph-View#cone-view) can reveal elements step by step that are connected to a starting point of interest to explore the graph and slowly reveal the structure of the netlist and its components.

![Graph View](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view.png)

# Overview

The **Graph View** shows the visual representation of the [netlist](https://github.com/emsec/hal/wiki/Netlist) as a graph. It illustrates all [gates](https://github.com/emsec/hal/wiki/Gate), [modules](https://github.com/emsec/hal/wiki/Module) and [nets](https://github.com/emsec/hal/wiki/Net) connecting them as individual graphical entities.

![Graph View Overview](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view_overview.png)

## Gate Information

[Gates](https://github.com/emsec/hal/wiki/Gate) display their name, their type, their input pins and their output pins.

![Gate Information](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view_gate_information.png)

The name can be changed by using the action _Change gate name_ in the context menu that opens when right clicking a gate in the **Graph View**.

## Module Information

[Modules](https://github.com/emsec/hal/wiki/Module) display their name, their type, their input ports and their output ports. For better distinction, a module color is automatically assigned to the graphical entity representing the module.

![Module Information](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view_module_information.png)

The name and type can be changed by using the action _Change module name_ / _Change module type_ in the context menu that opens when right clicking a module in the **Graph View**. The color can be changed in the [Modules Widget](https://github.com/emsec/hal/wiki/Module-Widget) via the action _Change module color_.

# Graph View Controls

This section describes some basic controls which are used to interact with the **Graph View** such as modifying the camera or open and close tabs containing graphs.  

## Open, switch and close views

### Opening new Views

New views can be created in several ways. To open a completely new view that shows the top module click the action [_New View_](https://github.com/emsec/hal/wiki/Views-Widget#create-new-view) in the toolbar of the [Views Widget](https://github.com/emsec/hal/wiki/Views-Widget).

Double clicking a module opens the unfolded module in a new view. Right clicking elements and selecting the action _Isolate in new View_ opens a new [Cone View](https://github.com/emsec/hal/wiki/Graph-View#cone-view).

Each new view is added to the Views Widget and a new tab is created in the **Graph View**.  

### Switching Views

Choose the desired tab in the tab bar on the top of the **Graph View** to switch to another view. Alternatively click the action [_Open View_](https://github.com/emsec/hal/wiki/Views-Widget#open-view) in the Views Widget toolbar or Views Widget context menu.

### Closing Views

Close a view by closing the tab on the top of the **Graph View**. The view is not lost but kept in the Views Widget. From there it can be reopened by right clicking it in the table and choosing the action _Open View_ in the context menu that opens or the in the toolbar.

## Camera Pan

The camera in the **Graph View** can be moved by simultaneously pressing <kbd>Shift</kbd>, left clicking in the view and moving the mouse. 

## Zoom Level

The zoom level of the **Graph View** can be adjusted by scrolling the mouse wheel. Alternatively pressing the shortcut <kbd>Shift</kbd> + <kbd>+</kbd> can be used to zoom in and the shortcut <kbd>Shift</kbd> + <kbd>-</kbd> to zoom out.

## Select Elements

A [selection](https://github.com/emsec/hal/wiki/Selection) can be created using the mouse by left-clicking individual elements or dragging a rectangle around the desired components. It may also be expanded by pressing <kbd>CTRL</kbd> while selecting further netlist components.

# Groupings

Gates, nets and modules can be assigned to [groupings](https://github.com/emsec/hal/wiki/Grouping) in the **Graph View** or via the action _Assign to grouping_ in the [Selction Details Widget](https://github.com/emsec/hal/wiki/Selection-Details-Widget) toolbar. To assign a grouping to elements in the **Graph View** select them, open the context menu by right clicking on one element of the selection and choose the action _Assign to grouping_. Additionally the context menu allows for deletion of the current assignment. The groupings names and colors can be changed in the [Groupings Widget](https://github.com/emsec/hal/wiki/Groupings-Widget).

The elements assigned to a grouping are highlighted in the respective grouping color in the **Graph View**.

![Graph View Groupings](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/groupings.png)    

# Moving Elements to Modules

To move elements to a module, select a single or multiple elements in the **Graph View** and right click on one of them. Choose the action _Move to module_ in the context menu that opens. The action offers the options to add the selected elements either to a new or existing module. 

![Move to module context menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_move1.png)

The **Graph View** will be updated and all selected elements will be condensed into a single graphical entity representing the module.

![Move to module completed](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_move2.png)

The action _Move to module_ in the [Selection Details Widget](https://github.com/emsec/hal/wiki/Selection-Details-Widget) toolbar also offers a quick way to add the current selection to a new or existing module.  

# Unfolding Modules

To make all elements of a module visible in the current view, select a module in the **Graph View** and right click on it. Choose the action _Unfold module_ in the context menu that opens.

![Unfold module context menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_unfold1.png)

The **Graph View** will be updated and all elements assigned to the selected module will be shown in the graph. The color of the elements assigned to a module is the same as the color of the parent module.

![Unfold module completed](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_unfold2.png)

# Folding Modules

To condense all elements assigned to a module back to a single graphical entity, right click one element which is assigned to the module. Choose the action _Fold module_ in the context menu that opens.

![Fold module context menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_fold1.png)

The **Graph View** will be updated and all elements assigned to the parent module of the selected element will be condensed back into a single graphical entity.

![Fold module completed](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_fold2.png)

# Navigating the Graph

By using the arrow keys on the keyboard it is possible to navigate through the graph element by element. To allow navigating first select a single gate or module in the graph. The pins/ports of that gate/module are now highlighted in the selection color cyan to indicate that the navigation feature is enabled and navigation towards the pins/ports is available. 

![Highlighted Element](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/nav1.png)
                      
Then use <kbd>←</kbd> or <kbd>→</kbd> to choose the direction of the navigation. <kbd>←</kbd> is used to navigate to the input pins/ports of the element and <kbd>→</kbd> is is used to navigate to the output pins/ports of the element. The first pin/port of the gate/module is now also highlighted. It's always possible to switch from input to output and vice versa by using the arrow keys in the opposite direction.

![Highlighted Pin](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/nav2.png)

From there its possible to cycle through the individual pins/ports with <kbd>↑</kbd> and <kbd>↓</kbd>. When the desired pin/port is selected confirm the direction with <kbd>←</kbd> or <kbd>→</kbd> to follow the net connected to that pin/port.

![Cycle Pins](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/nav3.png)

If the net connected to the starting pin/port of the navigation has only one source/destination the navigation will trigger and the element which has been navigated to is selected in the **Graph View**. The source/destination pin where the followed net has its source/destination is highlighted.

![Newlz Highlighted Element](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/nav4.png)

If the net connected to the starting pin/port of the navigation has multiple sources/destinations a table will be opened where the desired location has to be chosen. After choosing with <kbd>Enter</kbd> or double click the navigation will trigger and the element which has been navigated to is selected in the **Graph View**. The source/destination pin where the followed net has its source/destination is highlighted.

![Selection Table](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/sel_table.png)

# Cone View

The Cone View allows the graph to be explored starting from a point of interest. The idea is that the Cone View only shows a small subset of gates, nets and modules at the start of exploring. By navigating to an element using the arrow keys the element will also be added to the view. Additionally its possible to add all successors and predecessors to the view. Adding elements step by step that are connected to the starting point of the exploration slowly reveals the structure of the netlist and its components.

## Opening a new Cone View

To open a new cone view first select a single or multiple elements of interest in the **Graph View**. Right click an element of the current selection and chose the action _Isolate in new view_ in the context menu that opens.

![Cone View Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view1.png)

A new tab showing only the selected elements will be added to the **Graph View**. The view is also added to the available views in the Views Widget. This newly created view is the starting point for further exploration. It only shows the elements selected before.

![Isolated Gate Cone View](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view2.png)

## Exploring the graph

There are two ways to further explore the graph at this point. Firstly the navigation using the arrow keys can be used. Additionally the context menu actions _Add predecessors to view_ and _Add successors to view_ are available.

### Navigation using arrow keys

Using the arrow keys to navigate yields the same results as described before. After navigating to an element it is added to the current view.

### Add predecessors and successors    

To add all predecessors or successors of a single or multiple elements to the view at once first right click on a singe element of the current selection. Choose the action _Add predecessors to view_ or _Add successors to view_ in the context menu that opens.

![Context menu successors](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view3.png)

Depending on the action now all predecessors or successors are added to the view.

![Added sucessors](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view4.png)      