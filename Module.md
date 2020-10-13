A **module** is a functional unit comprising [gates](Gate) and their connected [nets](Net). Modules allow for hierarchization of the [netlist](Netlist) and can be nested into each other, thus creating different levels of abstraction from the original netlist. Per design, modules only really contain gates and not nets. However, a module provides a set of functions to obtain all nets that are connected to gates within that module. By default, all gates of a netlist are contained in a single module called the "top_module" if no hierarchy is defined within the netlist file. Each module comes with a unique ID and a name. Additionally, a type may be assigned to a module if desired.

# GUI
Within the [GUI](GUI), modules can be managed using the [Modules Widget](Modules-Widget). The user can create, manipulate, and remove modules from within the GUI using either GUI functionalities or the provided Python bindings.

TODO: widget and context menus, coloring

# Code
A module can be created by calling `create_module` on the current netlist. When creating a new module, the user always needs to specify its parent module. In the example below, we simply use the "top_module" as a parent module. The ID cannot be changed by the user and may only be read by calling the `get_id` function from C++ or Python. Read and write access to the name is provided by the `get_name` and `set_name` functions respectively. Similarly, the module's type can be accessed using `get_type` and `set_type`. Some example Python code is given below:

    m = netlist.create_module("example_grouping", netlist.get_top_module())   # create a new module within the top module
    print(m.get_name())                                                       # print the name of the module
    print(m.get_type())                                                       # print the type of the module
    print(m.get_id())                                                         # print the ID of the module

**TODO** To retrieve a grouping from the netlist that corresponds to a known ID, the `get_grouping_by_id` command can be executed on the netlist. Furthermore, a grouping may be deleted using `delete_grouping` as shown below:

    g = netlist.get_grouping_by_id(3)                 # get the grouping with ID 3 from the netlist
    netlist.delete_grouping(g)                        # delete the grouping

Elements can be added to a grouping by calling `assign_gate`, `assign_net`, or `assign_module` and removed by using `remove_gate`, `remove_net`, or `remove_module`. Furthermore, the user can check whether an element is part of a grouping by resorting to `contains_gate`, `contains_net`, and `contains_module`. Finally, a list of contained elements is returned by the functions `get_gates`, `get_nets`, and `get_modules`. All these functions also exist in a variant that takes or returns the ID of the respective element(s) instead of the object itself. A short example is given below:

    g = netlist.create_grouping("example_grouping")   # create a new grouping
    g.assign_gate(netlist.get_gate_by_id(1))          # assign gate with ID 1 to grouping
    g.assign_module(netlist.get_module_by_id(2))      # assign module with ID 2 to grouping
    g.contains_gate(nitlist.get_gate_by_id(4))        # return 'false'
    gates = g.get_gates()                             # return a list containing only the gate with ID 1
    g.remove_gate(gates[0])                           # remove gate with ID 1 from grouping

TODO: add reference to Python Doc