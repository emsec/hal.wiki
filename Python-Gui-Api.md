The **Python GUI API** enables access to the HAL GUI through the [Python Console](https://github.com/emsec/hal/wiki/Python-Console-Widget) and through python scripts executed in the [Python Editor](https://github.com/emsec/hal/wiki/Python-Editor-Widget). The core functionality of the **Python GUI API** evolves around interacting with the current [selection](https://github.com/emsec/hal/wiki/Selection) of the [Graph View](https://github.com/emsec/hal/wiki/Graph-View). The python code can retrieve gates, nets and modules of the current selection aswell as add and remove them from it. The HAL Python Environment provides the variable `gui` to interact with the **Python GUI API**. It can be used in python scripts in the Python Editor and in the Python Console.

# Retrieve Items and Item IDs
The functions `get_selected_gates`, `get_selected_nets`, `get_selected_modules`, and `get_selected_items` are used to **retrieve items** which are **currently selected** in the Graph View of the HAL GUI.

    selected_gates = gui.get_selected_gates()                #returns a list of all selected gates
    selected_nets = gui.get_selected_nets()                  #returns a list of all selected nets
    selected_modules = selected_gui.get_selected_modules()   #returns a list of all selected modules

    selected_items = gui.get_selected_items()                #returns a tuple containing the lists of all selected gate, nets and modules
    selected_gates = selected_items[0]                       #tuple index 0 holds the list of all selected gates
    selected_nets = selected_items[1]                        #tuple index 1 holds the list of all selected nets
    selected_modules = selected_modules[2]                   #tuple index 2 holds the list of all selected modules

The functions `get_selected_gate_ids`, `get_selected_net_ids`, `get_selected_module_ids`, and `get_selected_item_ids` are used to **retrieve item ids** of items which are **currently selected** in the Graph View of the HAL GUI.

    selected_gate_ids = gui.get_selected_gate_ids()                #returns a list of all selected gate ids
    selected_net_ids = gui.get_selected_net_ids()                  #returns a list of all selected net ids
    selected_module_ids = selected_gui.get_selected_module_ids()   #returns a list of all selected module ids

    selected_item_ids = gui.get_selected_item_ids()                #returns a tuple containing the lists of all selected gate ids, net ids and module ids
    selected_gate_ids = selected_items[0]                          #tuple index 0 holds the list of all selected gate ids
    selected_net_ids = selected_items[1]                           #tuple index 1 holds the list of all selected net ids
    selected_module_ids = selected_modules[2]                      #tuple index 2 holds the list of all selected module ids

