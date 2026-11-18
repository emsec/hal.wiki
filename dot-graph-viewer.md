# Dot viewer

Some plugins create graphical output in Graphviz DOT file format. The Dot Viewer widget provided by plugin `dot_viewer` provides not only a graphical viewer for these files but also an [interactive interface](https://github.com/emsec/hal/wiki/dot-graph-viewer#interactions-with-graph-view) which ties elements of the DOT graph to actions in [Graph View](https://github.com/emsec/hal/wiki/graph-view).

![Dot Viewer](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/overview.png)

## Toolbar

The toolbar comprises these actions:
* [Open File (1)](https://github.com/emsec/hal/wiki/dot-graph-viewer#1-open-file)
* [Toggle Grid (2)](https://github.com/emsec/hal/wiki/dot-graph-viewer#2-toggle-grid)
* [Overwrite Color Setting (3)](https://github.com/emsec/hal/wiki/dot-graph-viewer#3-overwrite-color-settings)

![Dot Viewer](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/toolbar.png)

### 1. open file

This action opens a file browser to select an existing .dot file. To setup interactive actions between DOT Viewer and Graph View the creator and the category of the graphics (e.g. visualizing state transitions, visualizing module connections, ...) must be known when loading the file into the viewer. Recent plugins write a comment into the file so the creator can be determined automatically. If the file was not created by HAL or by an older HAL version this information is missing. The DOT Viewer will then raise a popup where the plugin which created the file can be selected. If the default `(none)` gets chosen the file gets loaded into the viewer without enabling [interactions](https://github.com/emsec/hal/wiki/dot-graph-viewer#interactions-with-graph-view).

![Interaction Select](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/interaction_select.png)

### 2. toggle grid

This action toggled whether grid lines are drawn in the background of the DOT Viewer or not.

### 3. overwrite color settings

The color scheme in HAL gets determined by the selected style. This is "dark" on default but the user can switch to "light" e.g. for print outs. Color settings made within the .dot file very often create a very ugly if not unreadable graphic when combined with HAL color scheme. Therefore these settings get ignored by default and overwritten by the HAL style sheet. There is however the possibility that the color setting from .dot file provides important information like the power state of an edge. By invoking this action the user can decide to enforce color setting from .dot file either for edges or for nodes or for both.

## Interactions with graph view

Available interactions between DOT Viewer and [Graph View](https://github.com/emsec/hal/wiki/graph-view) depend of the category of the DOT graph. The category gets determined by the name of the plugin which created the graph file.

### Dataflow analysis DOT graph

The [Dataflow Analysis plugin](https://github.com/emsec/hal/wiki/Dataflow-Analysis) creates a DOT graph which shows the identified modules as nodes and the connection between them as directed edges. A right click on an edge opens a context menu with the suggested action to isolate the shortest path between the modules connected by this edge into a new view.

![Dataflow Isolate Path](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/dataflow_isolate.png)

When a module gets selected in Graph View the appropriate node in DOT Viewer gets selected as well and vice versa.

![Dataflow Select Module](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/dataflow_select.png)

### Solve FSM DOT graph

The Solve FSM plugin creates a DOT graph which shows the reachable states of a finite state machine as nodes. Directed edges between the nodes reflect transitions between the states, each labeled with the Boolean condition under which it is taken. Selecting an edge solves its condition and colors the nets in the Graph View according to the value they take in the solution found, using the groupings `0 state` and `1 state`, and `x state` for the nets the condition does not depend on. A right click on an edge lists the nets of that solution together with their values, and clicking one selects it.

Both work on the edge label, so they need the full condition. A label shortened via the `max_condition_length` argument of `generate_dot_graph` cannot be solved.

![Solve FSM Transition](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/solve_fsm_transition.png)

When selecting a net in the Graph View every occurrence of the net in the boolean expression is highlighted, thus showing the impact of this net within the expression.

![Solve FSM Net Impact](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/solve_fsm_net.png)
 

# See also

- [Dataflow Analysis](Dataflow-Analysis) — writes `.dot` graphs of the recovered register structure
- [Solve FSM](Solve-FSM) — writes the state transition graph this viewer can display
- [Graph Algorithms](Graph-Algorithms) — the other way to work with the netlist as a graph
