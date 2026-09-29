The **Selection Details Widget** presents details on each of the [gates](Gate), [nets](Net) and [modules](Module) within the current [selection](Selection). Its main features are a [hierarchical tree](https://github.com/emsec/hal/wiki/Selection-Details-Widget#hierarchical-tree) of elements that are currently selected in the [GUI](GUI) and a [details section](https://github.com/emsec/hal/wiki/Selection-Details-Widget#element-details) delivering additional information on a single element of that selection.

![Selection Details Widget](https://github.com/emsec/hal/blob/master/wiki_images/selection_details/selection_details.png)

# Widget components
The **Selection Details Widget** mainly consists of two large sections: a hierarchical tree of all selected netlist components as well as detailed information on a single element of the selection that can be chosen by the user by navigating to an element in the tree. The detailed information is organized as tabbed view with and has common tabs as well as special tabs for module, gate, and net items. Additionally, the widget comes with a [toolbar](https://github.com/emsec/hal/wiki/Selection-Details-Widget#toolbar) and offers a right-click context menu.

## Hierarchical tree

The hierarchical tree on the left hand side of the widget shows all elements of the current [selection](https://github.com/emsec/hal/wiki/Selection). Gates, nets and modules are identifiable by the icons to the left of the name of the element. Besides the name, the tree displays the elements ID and type if existing. As usual in tree widgets there are triangular arrows next to the module icon to toggle between an expanded or collapsed representation. When expanded the content of a module which might comprise submodules, gates, and nets is shown as well.

Selecting or navigating to an element in the tree updates the right hand side of the **Selection Details Widget** to show [element details](https://github.com/emsec/hal/wiki/Selection-Details-Widget#element-details) for the current element. It also gets highlighted in cyan in the [Graph View](https://github.com/emsec/hal/wiki/Graph-View).

The context menu from the hierarchical tree in selection details is the same as the context menu in [module widget](https://github.com/emsec/hal/wiki/Module-Widget), please refer to that page for details.

## Toolbar
The toolbar comprises the actions
* [Assign to grouping (1)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#1-assign-to-grouping)
* [Move to module (2)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#2-move-to-module)
* [Search in tree (3)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#3-search-in-tree)

![Selection Details Widget Toolbar](https://github.com/emsec/hal/blob/master/wiki_images/selection_details/details_widget_toolbar.png)

### 1. assign to grouping
Opens a dialog to select an existing grouping or create a new one. The entire selection gets assigned to that grouping. In case an element of the selection is already part of a grouping, this existing grouping assignment is overwritten by the new one.

### 2. move to module
Opens a dialog to select an existing module or create a new one. The entire selection gets moved to that module if the operation is logically permitted, e.g. a parent module must not be moved to its child.

### 3. search in tree

The icon showing a magnifying glass in the toolbar enables interactively filtering the displayed tree by name, ID, or type. Note that this does not affect the selection and may solely be used to find a desired element within the selection. The magnifying glass in the toolbar changes to a green color to indicate that the filter is active.

## Element details
The details shown for the current tree elements are organized as tabbed view. Some tabs are always present:
* [General (4)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#4-general) showing general information like name and ID.
* [Groupings (5)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#5-groupings) showing the grouping an item is assigned to.
* [Data (11)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#11-data) showing data container associated to item.
Other tabs are specific for modules, gates, and nets.

### Module details
Specific tabs for modules are:
* [Pins (6)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#6-pins) showing the module pins and pin groups.
* [Elements (7)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#7-elements) showing the content of a module.
* [Comments (12)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#12-comments) showing comments annotated for a module.

![Module Details](https://github.com/emsec/hal/blob/master/wiki_images/selection_details/module_details.png)

### Gate details
Specific tabs for gates are:
* [Pins (6)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#6-pins) showing the gate pins and pin groups.
* [Flip-Flop / Latch / LUT (8)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#8-flip-flop) showing flip-flop, latch, or LUT parameters only if the gate is of the respective kind.
* [Boolean Functions (9)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#9-boolean-functions) showing the boolean functions for the gate.
* [Comments (12)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#12-comments) showing comments annotated for a gate.

![Gate Details](https://github.com/emsec/hal/blob/master/wiki_images/selection_details/gate_details.png)

### Net details
Specific tab for net is:
* [Src / Dst (10)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#10-src-dst) lists net source(s) and destination(s).

As for every other item, all data that is associated with the net is shown in the [Data (11)](https://github.com/emsec/hal/wiki/Selection-Details-Widget#11-data) tab, which may also be extracted as Python code using the right-click context menu.

![Net Details](https://github.com/emsec/hal/blob/master/wiki_images/selection_details/net_details.png)

## 4. general
The general information tab comprises always name, ID and type. For modules and gates the parent module is shown as well. Additionally item specific statistical information is displayed in this tab like number of sources and destinations for nets and number of gates and pins for modules. For nets, the general tab also contains a *Modules* table listing the module pins the net is connected to; its context menu offers _Pin name to clipboard_ and _Extract endpoint as python code (copy to clipboard)_. For modules it is also stated whether it is the top module or not. The value from any field can be copied to clipboard by context menu, either as plaintext value or as python code which would retrieve that information at runtime.

## 5. groupings
This tab shows the grouping an item is assigned to or an empty list if the item is not assigned to any grouping. A context menu in this tab allows the user to change group properties like name or color or to remove the item from the grouping.

## 6. pins
This tab lists the input and output pins of a module or gate as a tree where each pin must be member of a pin group. While gate pins are defined in the gate library and cannot be modified for a gate instance the user can interactively rearrange module pins by drag'n drop. A module pin group can also be deleted by context menu in which case each pin gets reassigned to a group of its own.

## 7. elements
This tab lists the content of a module as hierarchical tree in the same way as in [module widget](https://github.com/emsec/hal/wiki/Module-Widget). Please refer to that page for details like context menu.

## 8. Flip-Flop
This tab is only shown for flip-flop, latch, and LUT gates and is titled _Flip-Flop_, _Latch_, or _LUT_ accordingly. For flip-flops, it shows the clock function, the next-state function, the asynchronous set and reset functions, the set/reset behavior, as well as the identifiers of the internal state and negated internal state (latches show the corresponding latch parameters). For LUTs, it shows the Boolean function, the configuration string, and the truth table. Values from the fields can be copied to clipboard by context menu, either as plaintext or python code. The Boolean function of a LUT can also be modified using _Change Boolean function_. The context menu of the configuration string offers _Configuration string to clipboard_, _Change configuration string_, and _Get configuration string_ (python code).

## 9. Boolean functions
This tab shows the boolean functions for a gate. As usual the function can be copied to clipboard by context menu, either as plaintext (_Boolean function to clipboard_) or python code (_Get boolean function_).

## 10. Src Dst
This tab lists the source gate (or all sources if multi driven) and destination gates for a net item. For each connected gate a lot of actions are offered by context menu, like copying the pin name (_Gate pin name to clipboard_), extracting the endpoint as python code (_Extract endpoint as python code (copy to clipboard)_), adding to selection, isolating in new view or to zoom in on that gate in graphics view.

## 11. data
This tab lists all additional data which is associated with the item. Each data entry has the fields 'Category', 'Key', 'Type', and 'Value' which may contain any string. An example for such data could be the physical location of the gate on a chip if that information got parsed from Verilog. The context menu of an entry allows to copy each field to clipboard (e.g., _Value to clipboard_), to modify each field (e.g., _Change value_), and to copy python code retrieving the entry (_Get data entry_).

## 12. comments
This tab lists comments the user added to a module or gate item. A speech bubble in graphics view indicates that comments for the node exist. Within the tab comments can be added, edited, or deleted.

# See also

- [Selection](Selection) — what this widget shows the details of
- [Gate](Gate), [Net](Net) and [Module](Module) — the properties presented here
- [Data Container](Data-Container) — the data entries shown for each element
- [Grouping](Grouping) — assigning selected elements to a grouping from this widget
