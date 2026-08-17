A selection contains a subset of [gates](Gate), [nets](Net), and [modules](Module) that are visible within the [Graph View](Graph-View). A selection can be created using the mouse by left-clicking individual elements or dragging a rectangle around the desired components. It may also be expanded by pressing <kbd>CTRL</kbd> while selecting further netlist components. Detailed information on the selected elements can be found within the [Selection Details Widget](Selection-Details-Widget). The netlist component that has focus within that widget is highlighted in cyan within the Graph View while the remainder of the selection uses orange. A selection can easily be assigned to a [grouping](Grouping) or module using the Selection Details Widget or the context menu that opens when right-clicking an element of the selection. HAL distinguishes between single- and multi-selections internally to facilitate advanced features to explore the netlist. Elements of the current selection can be retrieved from within Python using the dedicated [GUI API](Python-GUI-API).

# Single-Selection
If only a single gate, net, or module is selected, the user can navigate the netlist starting at the selected element using the arrow keys on the keyboard. With only a single gate or module being selected, the pins/ports of that gate/module are not highlighted using the selection color to indicate that the navigation feature is enabled and navigation towards the pins/ports is available. The navigation feature is further described [here](Graph-View).

![](https://github.com/emsec/hal/blob/master/wiki_images/selection/single_selection.png)

# Multi-Selection
When selecting multiple netlist components, the pins/ports of gates/modules are highlighted using the respective selection color as well to indicate that the navigation feature described before is not currently available.

![](https://github.com/emsec/hal/blob/master/wiki_images/selection/multi_selection.png)

# See also

- [Selection Details Widget](Selection-Details-Widget) — detailed information on the current selection
- [Graph View](Graph-View) — where selections are made and navigated
- [Grouping](Grouping) — turning a selection into something that outlives it
- [Python GUI API](Python-GUI-API) — reading and setting the selection from Python
