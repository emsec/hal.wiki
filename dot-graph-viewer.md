# Dot Viewer

Some plugins create graphical output in Graphviz DOT file format. The Dot Viewer widget provided by plugin provides not only a graphical viewer for these files but also an interactive interface which ties elements of the DOT graph to actions in [Graph View](https://github.com/emsec/hal/wiki/graph-view).

![Dot Viewer](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/overview.png)

## Toolbar

The toolbar comprises these actions:
* [Open File (1)](https://github.com/emsec/hal/wiki/dot-graph-viewer#1-open-file)
* [Toggle Grid (2)](https://github.com/emsec/hal/wiki/dot-graph-viewer#2-toggle-grid)
* [Overwrite Color Setting (2)](https://github.com/emsec/hal/wiki/dot-graph-viewer#3-overwrite-color-settings)

![Dot Viewer](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/toolbar.png)

## 1. Open File

This action opens a file browser to select an existing .dot file. To setup interactive actions between DOT Viewer and Graph View the creator and the purpose of the graphics (e.g. visualizing state transitions, visualizing module connections, ...) must be known when loading the file into the viewer. Recent plugins write a comment into the file so the creator can be determined automatically. If the file was not created by HAL or by an older HAL version this information is missing. The DOT Viewer will then raise a popup where the plugin which created the file can be selected. If the default `(none)` gets chosen the file gets loaded into the viewer without enabling interactions.

![Interaction Select](https://github.com/emsec/hal/blob/master/wiki_images/dot_viewer/interaction_select.png)

## 2. Toggle Grid

This action toggled whether grid lines are drawn in the background of the DOT Viewer or not.

## 3. Overwrite Color Settings

The color scheme in HAL gets determined by the selected style. This is "dark" on default but the user can switch to "light" e.g. for print outs. Color settings made within the .dot file very often create a very ugly if not unreadable graphic when combined with HAL color scheme. Therefore these settings get ignored by default and overwritten by the HAL style sheet. There is however the possibility that the color setting from .dot file provides important information like the power state of an edge. By invoking this action the user can decide to enforce color setting from .dot file either for edges or for nodes or for both.