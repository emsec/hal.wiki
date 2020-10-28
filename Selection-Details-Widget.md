The **selection details widget** presents details on each of the [gates](Gate), [nets](Net), and [modules](Module) within the current [selection](Selection). Its main features are a hierarchical list of elements that are currently selected in the [GUI](GUI) as well a details section delivering additional information on a single element of that selection.

![](https://github.com/emsec/hal/blob/master/wiki_images/selection_details/selection_details.png)

# Widget Components

## Toolbar
**TODO: Screenshot**

## Context Menu
The context menu within the selection details widget strongly depends on the current context and the UI item it is opened on. It commonly allows to change and retrieve values that are associated with the selected gate, net our module. Further, in some cases it provides functionality to copy Python commands to the clipboard that provide access to the targeted resource vie the [Python shell](Python-Console-Widget) or [editor](Python-Editor-Widget).

## Hierarchical List
**TODO: Screenshot**

## Element Details

### Gate Details
**TODO: Screenshot**

### Net Details
**TODO: Screenshot**

### Module Details
The details for a module start with a *module information* section that comprises basic information on the selected module. Its name and type are shown within that section and may be changed using the right-click context menu while hovering over the respective entry. Additionally, its ID, containing grouping, and parent module are shown and can be retrieved as plaintext or Python code using the context menu as well. This information section also comes with the total number of gates, nets, and submodules contained within the module.

Next, the input and output ports of the module are listed each within their own section in combination with the respective nets that cross the module boundaries through those ports. The net and the source gates may be extracted as Python code for each of the ports using the context menu. Further, the user may jump right to the source gate by double-clicking on the net or selecting the respective option in the context menu.

Finally, all [data](Data-Container) that is associated with the module is shown in the *data fields* section, which may also be extracted as Python code using the right-click context menu.

**TODO: Screenshot**