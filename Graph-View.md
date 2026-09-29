The **Graph View** displays the [netlist's](https://github.com/emsec/hal/wiki/Netlist) components as a graph and offers several ways to interact with them. It allows to [create modules](https://github.com/emsec/hal/wiki/Graph-View#moving-elements-to-modules) as well as to [fold](https://github.com/emsec/hal/wiki/Graph-View#folding-modules) and [unfold](https://github.com/emsec/hal/wiki/Graph-View#unfolding-modules) them. [Groupings](https://github.com/emsec/hal/wiki/Grouping) can be [viewed and edited](https://github.com/emsec/hal/wiki/Graph-View#groupings). [The navigation feature](https://github.com/emsec/hal/wiki/Graph-View#navigating-the-graph) offers an easy way to follow a path through the graph on an element by element basis. Additionally the [Cone View](https://github.com/emsec/hal/wiki/Graph-View#cone-view) can reveal elements step by step that are connected to a starting point of interest to explore the graph and slowly reveal the structure of the netlist and its components.

![Graph View](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view.png)

# Overview

The **Graph View** shows the visual representation of the [netlist](https://github.com/emsec/hal/wiki/Netlist) as a graph. It illustrates all [gates](https://github.com/emsec/hal/wiki/Gate), [modules](https://github.com/emsec/hal/wiki/Module) and [nets](https://github.com/emsec/hal/wiki/Net) connecting them as individual graphical entities. Modules and gates (also referred to as *_nodes_*) are visualized as rectangular boxes.

![Graph View Overview](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view_overview.png)

## Gate information

[Gates](https://github.com/emsec/hal/wiki/Gate) display their name, their type, their input pins and their output pins.

![Gate Information](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view_gate_information.png)

The name can be changed by using the action _Change gate name_ in the context menu that opens when right clicking a gate in the **Graph View**.

### Gate context menu
Apart from graph view specific actions like [highlighting successors](https://github.com/emsec/hal/wiki/Graph-View#Assign-groupings-to-predecessors-or-successors) the context menu for gates is very similar to the context menu for gates in [Modules Widget](https://github.com/emsec/hal/wiki/Module-Widget). If plugins offer actions especially for gates these actions will be listed as well.

![Gate Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/gate_ctx.png)

## Module information

[Modules](https://github.com/emsec/hal/wiki/Module) display their name, their type, their input ports and their output ports. For better distinction, a module color is automatically assigned to the graphical entity representing the module.

![Module Information](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view_module_information.png)

The name, type and color can be changed by using the actions _Module name_, _Module type_ and _Module color_ in the submenu _Change …_ of the context menu that opens when right clicking a module in the **Graph View** or in the [Modules Widget](https://github.com/emsec/hal/wiki/Module-Widget).

### Module context menu
Apart from graph view specific actions like [highlighting successors](https://github.com/emsec/hal/wiki/Graph-View#Assign-groupings-to-predecessors-or-successors) the context menu for modules is very similar to the context menu for modules in [Modules Widget](https://github.com/emsec/hal/wiki/Module-Widget). If plugins offer actions especially for modules these actions will be listed as well.

![Module Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_ctx.png)

## Add nodes

A right click on the background of the **Graph View** opens a context menu to add gates or modules to the current graph view. The context menu might also comprise plugin contributions for the entire netlist.

![Graph View Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/graph_view_ctx.png)

## Move nodes

Selected modules and gates can be moved to non occupied grid points with the view by drag'n drop. As soon as the drag starts the color of a transparent rectangular shadow will indicate whether the selection can be moved to the aimed position (green) or not (red). It is also possible to move a single node to an occupied grid point thus swapping the position of the two nodes when pressing the move/swap modifier key during drag'n drop. This key is <kbd>Alt</kbd> on default but can be changed to <kbd>Ctrl</kbd> or <kbd>Shift</kbd> in the 'Graph View' [settings](https://github.com/emsec/hal/wiki/Settings).

![Move Nodes](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/move.png)

## Comment speech bubbles

Comment annotations made to the node ([see also](https://github.com/emsec/hal/wiki/Selection-Details-Widget#12-comments)) will be indicated by semi transparent speech bubbles showing the date of the last comment. Double click on the speech bubble opens an overlay where the comments can be added, modified or deleted. Clicking on graph view closes the overlay.

## Render policy

Many actions like adding or removing nodes from a view or moving nodes to a different grid point require new rendering calling the layout routine. Although rendering is done by multi-threaded process using all available cores it may take significant time for a huge netlist. Having that in mind the layout routine will not be called by default for minor changes like changing a modules name or type. That behavior can be changed in [settings](https://github.com/emsec/hal/wiki/Settings) → 'Graph View' by setting the checkmark to 'Invoke Layout on Every Change'.

# Graph view controls

This section describes some basic controls which are used to interact with the tabbed **Graph View** such as modifying the camera or open and close tabs containing views.  

## Tabs
Different graph views showing different aspects of the netlist are organized as tabbed view. The view name displayed in the tab follows the following naming convention
* When a view shows explicitly a single module (e.g. it got created by double click on that module in [module widget](https://github.com/emsec/hal/wiki/Module-Widget)) the name of the view corresponds to module name and module ID in parenthesis. These views will reflect module modification, e.g. if a gate gets added to the module it will show up in the view as well.
* When a view formerly showing a single module explicitly gets modified by adding or removing a gate which is not part of the module the view name will change to module name followed by the word 'modified' (plus a number in parenthesis like ' (2)' if that name is already taken).
* When a view gets created by isolating a selection of gates or multiple items the view name will be 'Isolated View' followed by a number to make the view name unique.
The name of the view displayed in the tab can be assigned by the user in the [Views Widget](https://github.com/emsec/hal/wiki/Views-Widget), however, please make sure that view names should be unique. It is also possible to rearrange the order of tabs by drag'n drop. Upon right click on a tab the context menu offers a variety of options to [close](https://github.com/emsec/hal/wiki/Graph-View#closing-views) unneeded views.

## Open, switch and close views

### Opening new views

New views can be created in several ways. To open a completely new view that shows the top module click the action [_New View_](https://github.com/emsec/hal/wiki/Views-Widget#create-new-view) in the toolbar of the [Views Widget](https://github.com/emsec/hal/wiki/Views-Widget).

Double clicking a module unfolds it in place if the current view shows nothing but that folded module. Otherwise, if a view for that module already exists, the **Graph View** switches to that view; if not, a new view named after the module and its ID (e.g. `top (ID: 1)`) showing the unfolded module is created.

Right clicking an element and selecting the action _Isolate gate in new view_, _Isolate module in new view_, or _Isolate net endpoints in new view_ (or _Isolate all in new view_ if multiple elements are selected) opens a new [Cone View](https://github.com/emsec/hal/wiki/Graph-View#cone-view). For a single module, an existing view of that module is reused; otherwise a new view showing the folded module is created.

Each new view is added to the Views Widget and a new tab is created in the **Graph View**.  

### Switching views

Choose the desired tab in the tab bar on the top of the **Graph View** to switch to another view. Alternatively click the action [_Open View_](https://github.com/emsec/hal/wiki/Views-Widget#open-view) in the Views Widget toolbar or context menu.

### Closing views

Close a view by closing the tab on the top of the **Graph View**. The view is not lost but kept in the Views Widget. From there it can be reopened by right clicking it in the table and choosing the action _Open View_ in the context menu or the in the toolbar.

### Removing items from a view

To remove elements from the current view, select them and choose the action _Remove selected items from view_ in the context menu or press <kbd>Ctrl</kbd> + <kbd>Del</kbd>. If the last remaining items are removed, the view is deleted automatically. A view is also deleted when the module it is linked to gets deleted or when deleting a module leaves the view empty.

## Camera pan

According to the default settings the camera in the **Graph View** can be moved by moving the mouse while simultaneously holding the <kbd>Shift</kbd> key and left click in the view. In the graph view page of the [settings](https://github.com/emsec/hal/wiki/Settings) the 'Pan Scene Modifier' can be altered to <kbd>Alt</kbd> or <kbd>Ctrl</kbd>. On the same settings page there is also the option to enable pan by middle mouse button. By default the middle mouse butten is used for rubber band selection.

## Zoom level

The zoom level of the **Graph View** can be adjusted by scrolling the mouse wheel. Alternatively pressing the shortcut <kbd>Ctrl</kbd> + <kbd>+</kbd> can be used to zoom in and the shortcut <kbd>Ctrl</kbd> + <kbd>-</kbd> to zoom out. The shortcuts for activating the zoom can be modified on the [settings](https://github.com/emsec/hal/wiki/Settings) page 'Keybindings' → 'Graph'.

## Select elements

A [selection](https://github.com/emsec/hal/wiki/Selection) can be created using the mouse by left-clicking individual elements or dragging a rectangle around the desired components. It may also be expanded by pressing <kbd>CTRL</kbd> while selecting further netlist components.

# Groupings

Gates, nets and modules can be assigned to [groupings](https://github.com/emsec/hal/wiki/Grouping) in the **Graph View** or via the action _Assign to grouping_ in the [Selection Details Widget](https://github.com/emsec/hal/wiki/Selection-Details-Widget) toolbar. To assign a grouping to a single element in the **Graph View**, open the context menu by right clicking the element and choose the action _Assign gate to grouping_ (or _Assign module to grouping_ / _Assign net to grouping_; _Reassign …_ if the element is already assigned to a grouping) in the submenu _To grouping …_. If multiple elements are selected, the context menu also offers the action _Assign all to grouping_. A dialog will appear which allows to choose a grouping and create a new grouping. Creating a new grouping immediately assigns the selection to the new grouping. Additionally, the context menu allows for deletion of the current assignment via _Remove gate from grouping_ (or _… module …_ / _… net …_) in the _To grouping …_ submenu or _Remove all from grouping_ for multiple elements. The color and name of a grouping can be changed in the [Groupings Widget](https://github.com/emsec/hal/wiki/Groupings-Widget).

The elements assigned to a grouping are highlighted in the respective grouping color in the **Graph View**.

![Graph View Groupings](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/groupings1.png)

## Assign groupings to predecessors or successors

To assign groupings to predecessors/successors in the **Graph View** (similiar to adding predecessors/successors to the [Cone View](https://github.com/emsec/hal/wiki/Graph-View#cone-view)), open the context menu by right-clicking a gate or module. Selecting _Successor/Predecessor …_ opens a new context menu with the highlighting actions described below.

![Successor/Predecessor context menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/groupings2.png)

The highlighting actions are explained with the following example.

![Successor/Predecessor context menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/groupings3.png)

### Highlight predecessors or successors

In the context menu, either select _Highlight successors …_ or _Highlight predecessors …_ and choose a depth between 1 and 5 (_Depth 1 (direct successors)_ / _Depth 1 (direct predecessors)_ being the direct successors/predecessors) or _All successors_ / _All predecessors_ to not limit the depth. A new grouping is created and the predecessors/successors of the selected depth are assigned to the grouping.

In this example, `CLK_BUF_inst_inst` is the source and depth 2 was chosen.

![Example](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/groupings4.png)


### Highlight predecessors or successors by distance

In the context menu, either select _Highlight successors by distance …_ or _Highlight predecessors by distance …_ and choose a depth between 1 and 5, where depth 1 means direct successors/predecessors. A new grouping for each distance is created and the predecessors/successors of the selected depth are assigned to the corresponding grouping. Each grouping represents the distance between the selected element and its predecessors/successors.

In this example, `CLK_BUF_inst_inst` is the source and depth 2 was chosen.

![Highlight predecessors or successors by distance](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/groupings5.png)

### Highlight path to predecessors or succesors

These actions are only available when right clicking a gate. In the context menu, select _Highlight path to successor gate …_, _Highlight path to successor module …_, _Highlight path to predecessor gate …_, or _Highlight path to predecessor module …_. A dialog listing all predecessor/successor gates or modules of the selected gate will appear. Selecting an entry creates a new grouping and all gates and nets required to reach this predecessor/successor are assigned to this grouping.

In this example, `CLK_BUF_inst_inst` is the source and `FSM_sequential_STATE_REG_reg_0_inst` was selected in the dialog.

![Highlight predecessors or successors by distance](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/groupings6.png)

# Moving elements to modules

To move elements to a module, select a single or multiple elements in the **Graph View** and right click on one of them. Choose the action _Move to module …_ in the context menu that opens.

A dialog will appear where you can choose a module, create a new module or pick a module from the **Graph View**.

![Move to module dialog](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_move_dialog.png)

The **Graph View** will be updated and all selected elements will be condensed into a single graphical entity representing the module.

![Move to module completed](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_move2.png)

The action _Move to module_ in the [Selection Details Widget](https://github.com/emsec/hal/wiki/Selection-Details-Widget) toolbar also offers a quick way to add the current selection to a new or existing module.  

# Unfolding modules

To make all elements of a module visible in the current view, select a module in the **Graph View** and right click on it. Then choose the action _Unfold module_ in the context menu or press <kbd>Ctrl</kbd> + <kbd>8</kbd>. If multiple elements are selected, the action _Unfold all selected modules_ unfolds all selected modules at once.

![Unfold module context menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_unfold1.png)

The **Graph View** will be updated and all elements assigned to the selected module will be shown in the graph. The color of the elements assigned to a module is the same as the color of the parent module.

![Unfold module completed](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_unfold2.png)

# Folding modules

To condense all elements assigned to a module back to a single graphical entity, right click one element which is assigned to the module. Choose the action _Fold parent module_ in the context menu that opens or press <kbd>Ctrl</kbd> + <kbd>9</kbd>. If multiple elements are selected, the action _Fold all parent modules_ folds the parent modules of all selected elements.

![Fold module context menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_fold1.png)

The **Graph View** will be updated and all elements assigned to the parent module of the selected element will be condensed back into a single graphical entity.

![Fold module completed](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/module_fold2.png)

# Navigating the graph

By using the arrow keys on the keyboard it is possible to navigate through the graph element by element. To allow navigating first select a single gate, module, or net in the graph. The selected element is drawn in the orange selection color. 

![Highlighted Element](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/nav1.png)
                      
Then use <kbd>←</kbd> or <kbd>→</kbd> to choose the direction of the navigation. <kbd>←</kbd> is used to navigate to the input pins/ports of the element and <kbd>→</kbd> is used to navigate to the output pins/ports of the element. The first pin/port of the gate/module is now highlighted in the selection color; only the pin/port currently navigated from is highlighted. For a selected net, <kbd>←</kbd> and <kbd>→</kbd> directly follow the net to its source(s) or destination(s). It's always possible to switch from input to output and vice versa by using the arrow keys in the opposite direction.

![Highlighted Pin](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/nav2.png)

From there it is possible to cycle through the individual pins/ports with <kbd>↑</kbd> and <kbd>↓</kbd>. When the desired pin/port is selected confirm the direction with <kbd>←</kbd> or <kbd>→</kbd> to follow the net connected to that pin/port.

![Cycle Pins](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/nav3.png)

If the net connected to the starting pin/port of the navigation has only one source/destination the navigation will trigger and the element which has been navigated to is selected in the **Graph View**. The source/destination pin where the followed net has its source/destination is highlighted.

![Newlz Highlighted Element](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/nav4.png)

If the net connected to the starting pin/port of the navigation has multiple sources/destinations a popup will be opened where the desired location has to be chosen. The popup consists out of two tabs. The 'Navigate to ...' tab lists all target gates which are already shown in the current graph view, the 'Add to view ...' tab lists external target gates which will be added to the view if chosen. After choosing the destination with either <kbd>Enter</kbd> or double click, the navigation will trigger and the element which has been navigated to is selected in the **Graph View**. The source/destination pin where the followed net has its source/destination is highlighted.

![Selection Table](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/nav5.png)

# Cone view

The Cone View allows the graph to be explored starting from a point of interest. The idea is that the Cone View only shows a small subset of gates, nets and modules at the start of exploring. By navigating to an element using the arrow keys the element will also be added to the view. Additionally its possible to add successors and predecessors to the view. Adding elements step by step that are connected to the starting point of the exploration slowly reveals the structure of the netlist and its components.

## Opening a new cone view

To open a new cone view first select a single or multiple elements of interest in the **Graph View**. Right click an element of the current selection and choose the action _Isolate gate in new view_ (or _Isolate module in new view_ / _Isolate net endpoints in new view_ for a single element, _Isolate all in new view_ for multiple selected elements) in the context menu that opens.

![Cone View Context Menu](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view1.png)

A new tab showing only the selected elements will be added to the **Graph View**. The view is also added to the available views in the Views Widget. This newly created view is the starting point for further exploration. It only shows the elements selected before.

![Isolated Gate Cone View](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view2.png)

## Exploring the graph

There are two ways to further explore the graph at this point. Firstly the navigation using the arrow keys can be used. Secondly the context menu can be used to add predecessors and successors (or paths to them) to the view.

### Navigation using arrow keys

Navigation in the graph has been described [above](https://github.com/emsec/hal/wiki/Graph-View#navigating-the-graph). For cone-views the 'Add to view ...' function is of special interest to add successor or predecessor gates to the view.

![Add to view table](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view8.png)

### Add predecessors and successors

To add predecessors or successors of a single or multiple elements to the view first right click on a single element of the current selection and then select _Successor/Predecessor …_. In the new context menu, either select _Add successors to view …_ or _Add predecessors to view …_ and choose a depth between 1 and 5, where depth 1 means direct successors/predecessors. If multiple gates are selected, _Add common successors to view …_ and _Add common predecessors to view …_ are offered as well.

![Context menu successors](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view3.png)

Depending on the action predecessors or successors of the selected depth are added to the view.

![Added sucessors](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view4.png)

#### Add path to predecessors and successors

Additionally, a path to a particular predecessor/successor can be added to the view. When right clicking a gate, selecting _Add path to successor gate to view …_, _Add path to successor module to view …_, _Add path to predecessor gate to view …_, or _Add path to predecessor module to view …_ opens a dialog where all predecessor/successor gates or modules are listed.

![Add path to successor/predecessor dialog](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view5.png)

Selecting a predecessor/successor will add the path to the selected predecessor/successor to the view, including all gates and nets which are required to reach the selected predecessor/successor.

![Added path to successor/predecessor](https://github.com/emsec/hal/blob/master/wiki_images/graph_view/cone_view6.png)

# Debugging

Since the **Graph View** is the most complex widget in HAL GUI there are special debugging options available in [settings](https://github.com/emsec/hal/wiki/Settings) → eXpert Settings → Debug. It is useful to know about this options when reporting a problem.

* *UserAction Debug* opens a new text widget which lists these type of user actions which can be revoked using the UNDO command.
* *GUI Debug Grid* adds grid lines to the graph view with tiny values indicating x and y position for nodes.
* *Dump Junction Data* dumps for each net junction incoming and outgoing net lanes so that bugs in junction routing can be traced with external tools.
* *Netlist event log* dumps all core events. Core events can be triggered by GUI actions but also by Pythons scripts or function- or plugin execution.

# See also

- [View](View) — what a graph view actually displays, and how views are managed
- [Selection](Selection) — selecting elements, and the navigation that comes with a single selection
- [Module Widget](Module-Widget) — the hierarchy that decides what folds into a single box here
- [Grouping](Grouping) — colouring elements to keep track of them across views
- [Selection Details Widget](Selection-Details-Widget) — the details of whatever is selected here
