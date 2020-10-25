The **Python GUI API** enables access to the HAL GUI through the [Python Console](https://github.com/emsec/hal/wiki/Python-Console-Widget) and through python scripts executed in the [Python Editor](https://github.com/emsec/hal/wiki/Python-Editor-Widget). The **Python GUI API** allows interacting with the current [selection](https://github.com/emsec/hal/wiki/Selection) of the [Graph View](https://github.com/emsec/hal/wiki/Graph-View). The python code can [retrieve](https://github.com/emsec/hal/wiki/Python-GUI-API#retrieve-items-and-item-ids) [gates](https://github.com/emsec/hal/wiki/Gate), [nets](https://github.com/emsec/hal/wiki/Net) and [modules](https://github.com/emsec/hal/wiki/Module) of the current selection as well as [select](https://github.com/emsec/hal/wiki/Python-GUI-API#select-items) and [deselect](https://github.com/emsec/hal/wiki/Python-GUI-API#deselect-items) them from it. The HAL Python Environment provides the variable `gui` to interact with the **Python GUI API**. It can be used in python scripts in the Python Editor and in the Python Console.

# Retrieve Items and Item IDs

The functions `get_selected_gates`, `get_selected_nets`, `get_selected_modules`, and `get_selected_items` are used to **retrieve items** which are **currently selected** in the Graph View of the HAL GUI.

```python
selected_gates = gui.get_selected_gates()       #returns a list of all selected gates
selected_nets = gui.get_selected_nets()         #returns a list of all selected nets
selected_modules = gui.get_selected_modules()   #returns a list of all selected modules


selected_items = gui.get_selected_items()       #returns a tuple containing the lists of all selected gates, nets and modules

selected_gates = selected_items[0]              #tuple index 0 holds the list of all selected gates
selected_nets = selected_items[1]               #tuple index 1 holds the list of all selected nets
selected_modules = selected_items[2]            #tuple index 2 holds the list of all selected modules
```

The functions `get_selected_gate_ids`, `get_selected_net_ids`, `get_selected_module_ids`, and `get_selected_item_ids` are used to **retrieve item ids** of items which are **currently selected** in the Graph View of the HAL GUI.

```python
selected_gate_ids = gui.get_selected_gate_ids()       #returns a list of all selected gate ids
selected_net_ids = gui.get_selected_net_ids()         #returns a list of all selected net ids
selected_module_ids = gui.get_selected_module_ids()   #returns a list of all selected module ids


selected_item_ids = gui.get_selected_item_ids()       #returns a tuple containing the lists of all selected gate ids, net ids and module ids

selected_gate_ids = selected_item_ids[0]              #tuple index 0 holds the list of all selected gate ids
selected_net_ids = selected_item_ids[1]               #tuple index 1 holds the list of all selected net ids
selected_module_ids = selected_item_ids[2]            #tuple index 2 holds the list of all selected module ids
```

# Select Items

The functions `select`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-funtion-select), `select_gate`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-select_gate), `select_net`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-select_net) and `select_module`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-select_module) are used to **select items**. For convenience, they allow a variety of parameters to be passed. Examples of how to use these functions in python are shown below. Note that the used ids of the gates, nets and modules in the examples are not necessarily valid for every netlist. Please make sure to use valid ids.

## Use of Funtion `select` ##

The function `select` is overloaded and allows various parameters to be passed. It's possible to [pass a single gate, net or module](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-net-or-module), [a singe list of gates, nets or modules](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-a-single-list-of-gates-nets-or-module-objects), [lists of gates, nets and modules](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-lists-of-gates-nets-and-module-objects) or [lists of gate ids, net ids and module ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-lists-of-gate-ids-net-ids-and-module-ids).

### Pass single gate, net or module ###

```python
gate = netlist.get_gate_by_id(13)       #fetches gate with id 13 from netlist
net = netlist.get_net_by_id(37)         #fetches net with id 37 from netlist
module = netlist.get_module_by_id(11)   #fetches module with id 0 from netlist

gui.select(gate)                        #selects gate in HAL GUI Graph View
gui.select(net)                         #selects net in HAL GUI Graph View
gui.select(module)                      #selects module in HAL GUI Graph View
```

### Pass a single list of gates, nets or module objects ###

```python
some_gate = netlist.get_gate_by_id(13)          #fetches gate with id 13 from netlist
another_gate = netlist.get_gate_by_id(37)       #fetches gate with id 37 from netlist

some_net = netlist.get_net_by_id(528)           #fetches net with id 528 from netlist
another_net = netlist.get_net_by_id(491)        #fetches net with id 491 from netlist

some_module = netlist.get_module_by_id(11)      #fetches module with id 11 from netlist
another_module = netlist.get_module_by_id(38)   #fetches module with id 38 from netlist
    
gate_list = [some_gate, another_gate]           #build a list of gates
net_list = [some_net, another_net]              #build a list of nets
module_list = [some_module, another_module]     #build a list of modules

gui.select(gate_list)                           #selects gates in HAL GUI Graph View
gui.select(net_list)                            #selects nets in HAL GUI Graph View
gui.select(module_list)                         #selects modules in HAL GUI Graph View
```

### Pass lists of gates, nets and module objects ###

```python
some_gate = netlist.get_gate_by_id(13)          #fetches gate with id 13 from netlist
another_gate = netlist.get_gate_by_id(37)       #fetches gate with id 37 from netlist

some_net = netlist.get_net_by_id(528)           #fetches net with id 528 from netlist
another_net = netlist.get_net_by_id(491)        #fetches net with id 491 from netlist

some_module = netlist.get_module_by_id(11)      #fetches module with id 11 from netlist
another_module = netlist.get_module_by_id(38)   #fetches module with id 38 from netlist
    
gate_list = [some_gate, another_gate]           #build a list of gates
net_list = [some_net, another_net]              #build a list of nets
module_list = [some_module, another_module]     #build a list of modules

gui.select(gate_list, net_list, module_list)    #selects gates in HAL GUI Graph View
```

### Pass lists of gate ids, net ids and module ids ###

```python    
gate_id = [13, 37]                          #build a list of gate ids
net_ids = [528, 491]                        #build a list of net ids
module_ids = [11, 38]                       #build a list of module ids

gui.select(gate_ids, net_ids, module_ids)   #selects gates in HAL GUI Graph View
```

## Use of Function `select_gate` ##

The function `select_gate` is overloaded and allows various parameters to be passed. It's possible to [pass a single gate](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-object), [a single gate id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-id), [a list of gates](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-gate-objects) or [a list of gate ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-gate-ids).

### Pass single gate object ###

```python
gate = netlist.get_gate_by_id(13)   #fetches gate with id 13 from netlist

gui.select_gate(gate)               #selects gate in HAL GUI Graph View
```

### Pass single gate id ###

```python
gate_id = 13               #save gate id

gui.select_gate(gate_id)   #selects gate in HAL GUI Graph View
```

### Pass list of gate objects ###

```python
some_gate = netlist.get_gate_by_id(13)      #fetches gate with id 13 from netlist
another_gate = netlist.get_gate_by_id(37)   #fetches gate with id 37 from netlist

gate_list = [some_gate , another_gate]      #build a list of gates

gui.select_gate(gate_list)                  #selects gates in HAL GUI Graph View
```

### Pass list of gate ids ###

```python
gate_id_list = [13, 37]          #build a list of gate ids

gui.select_gate(gate_id_list)    #selects gates in HAL GUI Graph View
```

## Use of Function `select_net` ##

The function `select_net` is overloaded and allows various parameters to be passed. It's possible to [pass a single net](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-net-object), [a single net id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-net-id), [a list of nets](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-net-objects) or [a list of net ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-net-ids).

### Pass single net object ###

```python
net = netlist.get_net_by_id(528)   #fetches net with id 528 from netlist

gui.select_net(net)                #selects net in HAL GUI Graph View
```

### Pass single net id ###

```python
net_id = 528             #save net id

gui.select_net(net_id)   #selects net in HAL GUI Graph View
```

### Pass list of net objects ###

```python
some_net = netlist.get_net_by_id(528)      #fetches net with id 528 from netlist
another_net = netlist.get_net_by_id(491)   #fetches net with id 491 from netlist

net_list = [some_net , another_net]        #build a list of nets

gui.select_net(net_list)                   #selects nets in HAL GUI Graph View
```

### Pass list of net ids ###

```python
net_id_list = [528, 491]       #build a list of net ids

gui.select_net(net_id_list)    #selects nets in HAL GUI Graph View
```

## Use of Function `select_module` ##

The function `select_module` is overloaded and allows various parameters to be passed. It's possible to [pass a single module](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-module-object), [a single module id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-module-id), [a list of modules](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-module-objects) or [a list of module ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-module-ids).

### Pass single module object ###

```python
module = netlist.get_module_by_id(11)   #fetches module with id 11 from netlist

gui.select_module(module)               #selects module in HAL GUI Graph View
```

### Pass single module id ###

```python
module_id = 11                 #save module id

gui.select_module(module_id)   #selects module in HAL GUI Graph View
```

### Pass list of module objects ###

```python
some_module = netlist.get_module_by_id(11)      #fetches module with id 11 from netlist
another_module = netlist.get_module_by_id(38)   #fetches module with id 38 from netlist

module_list = [some_module , another_module]    #build a list of modules

gui.select_module(module_list)                  #selects modules in HAL GUI Graph View
```

### Pass list of module ids ###

```python
module_id_list = [11, 38]            #build a list of module ids

gui.select_module(module_id_list)    #selects modules in HAL GUI Graph View
```
## Optional Parameters ##
Note that each type of select-funtion has two optional parameters to change its behavior.

By default, before selecting items, the current selection gets cleared. If items should be added to the already existing selection pass the parameter `clear_current_selection = False` to the function.

```python
some_gate_id_list = [42, 69]                                      #build a list of some gate ids
another_gate_id_list = [19, 48]                                   #build a list of more gate ids

gui.select(some_gate_id_list)                                     #selects gates in HAL GUI Graph View, previous selection is overwritten
gui.select(another_gate_id_list, clear_current_selection=False)   #adds the gates to HAL GUI Graph View selection
```

By default, when selecting items, the Graph View zooms and moves to show the newly selected items. To disable this behavior pass `navigate_to_selection= False` to the function.

# Deselect Items

The functions `deselect_all_items`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-funtion-deselect_all_items), `deselect`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-funtion-deselect), `deselect_gate`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-deselect_gate), `deselect_net`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-deselect_net) and `deselect_module`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-deselect_module) are used to **deselect items**. For convenience, they allow a variety of parameters to be passed. Examples of how to use these functions in python are shown below. Note that the used ids of the gates, nets and modules in the examples are not necessarily valid for every netlist. Please make sure to use valid ids.

## Use of Funtion `deselect_all_items` ##

```python
gui.deselect_all_items() #deselects all items in HAL GUI Graph View
```

## Use of Funtion `deselect` ##

The function `deselect` is overloaded and allows various parameters to be passed. It's possible to [pass a single gate, net or module](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-net-or-module-1), [a singe list of gates, nets or modules](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-a-single-list-of-gates-nets-or-module-objects-1), [lists of gates, nets and modules](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-lists-of-gates-nets-and-module-objects-1) or [lists of gate ids, net ids and module ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-lists-of-gate-ids-net-ids-and-module-ids-1).

### Pass single gate, net or module ###

```python
gate = netlist.get_gate_by_id(13)       #fetches gate with id 13 from netlist
net = netlist.get_net_by_id(37)         #fetches net with id 37 from netlist
module = netlist.get_module_by_id(11)   #fetches module with id 0 from netlist

gui.deselect(gate)                      #deselects gate in HAL GUI Graph View
gui.deselect(net)                       #deselects net in HAL GUI Graph View
gui.deselect(module)                    #deselects module in HAL GUI Graph View
```

### Pass a single list of gates, nets or module objects ###

```python
some_gate = netlist.get_gate_by_id(13)          #fetches gate with id 13 from netlist
another_gate = netlist.get_gate_by_id(37)       #fetches gate with id 37 from netlist

some_net = netlist.get_net_by_id(528)           #fetches net with id 528 from netlist
another_net = netlist.get_net_by_id(491)        #fetches net with id 491 from netlist

some_module = netlist.get_module_by_id(11)      #fetches module with id 11 from netlist
another_module = netlist.get_module_by_id(38)   #fetches module with id 38 from netlist
    
gate_list = [some_gate, another_gate]           #build a list of gates
net_list = [some_net, another_net]              #build a list of nets
module_list = [some_module, another_module]     #build a list of modules

gui.deselect(gate_list)                         #deselects gates in HAL GUI Graph View
gui.deselect(net_list)                          #deselects nets in HAL GUI Graph View
gui.deselect(module_list)                       #deselects modules in HAL GUI Graph View
```

### Pass lists of gates, nets and module objects ###

```python
some_gate = netlist.get_gate_by_id(13)           #fetches gate with id 13 from netlist
another_gate = netlist.get_gate_by_id(37)        #fetches gate with id 37 from netlist

some_net = netlist.get_net_by_id(528)            #fetches net with id 528 from netlist
another_net = netlist.get_net_by_id(491)         #fetches net with id 491 from netlist

some_module = netlist.get_module_by_id(11)       #fetches module with id 11 from netlist
another_module = netlist.get_module_by_id(38)    #fetches module with id 38 from netlist
    
gate_list = [some_gate, another_gate]            #build a list of gates
net_list = [some_net, another_net]               #build a list of nets
module_list = [some_module, another_module]      #build a list of modules

gui.deselect(gate_list, net_list, module_list)   #deselects gates in HAL GUI Graph View
```

### Pass lists of gate ids, net ids and module ids ###

```python    
gate_id = [13, 37]                            #build a list of gate ids
net_ids = [528, 491]                          #build a list of net ids
module_ids = [11, 38]                         #build a list of module ids

gui.deselect(gate_ids, net_ids, module_ids)   #deselects gates in HAL GUI Graph View
```

## Use of Function `deselect_gate` ##

The function `deselect_gate` is overloaded and allows various parameters to be passed. It's possible to [pass a single gate](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-object-1), [a single gate id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-id-1), [a list of gates](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-gate-objects-1) or [a list of gate ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-gate-ids-1).

### Pass single gate object ###

```python
gate = netlist.get_gate_by_id(13)   #fetches gate with id 13 from netlist

gui.deselect_gate(gate)             #deselects gate in HAL GUI Graph View
```

### Pass single gate id ###

```python
gate_id = 13                 #save gate id

gui.deselect_gate(gate_id)   #deselects gate in HAL GUI Graph View
```

### Pass list of gate objects ###

```python
some_gate = netlist.get_gate_by_id(13)      #fetches gate with id 13 from netlist
another_gate = netlist.get_gate_by_id(37)   #fetches gate with id 37 from netlist

gate_list = [some_gate , another_gate]      #build a list of gates

gui.deselect_gate(gate_list)                #deselects gates in HAL GUI Graph View
```

### Pass list of gate ids ###

```python
gate_id_list = [13, 37]          #build a list of gate ids

gui.deselect_gate(gate_id_list)  #deselects gates in HAL GUI Graph View
```

## Use of Function `deselect_net` ##

The function `deselect_net` is overloaded and allows various parameters to be passed. It's possible to [pass a single net](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-net-object-1), [a single net id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-net-id-1), [a list of nets](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-net-objects-1) or [a list of net ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-net-ids-1).

### Pass single net object ###

```python
net = netlist.get_net_by_id(528)   #fetches net with id 528 from netlist

gui.deselect_net(net)              #deselects net in HAL GUI Graph View
```

### Pass single net id ###

```python
net_id = 528               #save net id

gui.deselect_net(net_id)   #deselects net in HAL GUI Graph View
```

### Pass list of net objects ###

```python
some_net = netlist.get_net_by_id(528)      #fetches net with id 528 from netlist
another_net = netlist.get_net_by_id(491)   #fetches net with id 491 from netlist

net_list = [some_net , another_net]        #build a list of nets

gui.deselect_net(net_list)                 #deselects nets in HAL GUI Graph View
```

### Pass list of net ids ###

```python
net_id_list = [528, 491]        #build a list of net ids

gui.deselect_net(net_id_list)   #deselects nets in HAL GUI Graph View
```

## Use of Function `deselect_module` ##

The function `deselect_module` is overloaded and allows various parameters to be passed. It's possible to [pass a single module](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-module-object-1), [a single module id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-module-id-1), [a list of modules](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-module-objects-1) or [a list of module ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-module-ids-1).

### Pass single module object ###

```python
module = netlist.get_module_by_id(11)   #fetches module with id 11 from netlist

gui.deselect_module(module)             #deselects module in HAL GUI Graph View
```

### Pass single module id ###

```python
module_id = 11                   #save module id

gui.deselect_module(module_id)   #deselects module in HAL GUI Graph View
```

### Pass list of module objects ###

```python
some_module = netlist.get_module_by_id(11)      #fetches module with id 11 from netlist
another_module = netlist.get_module_by_id(38)   #fetches module with id 38 from netlist

module_list = [some_module , another_module]    #build a list of modules

gui.deselect_module(module_list)                #deselects modules in HAL GUI Graph View
```

### Pass list of module ids ###

```python
module_id_list = [11, 38]             #build a list of module ids

gui.deselect_module(module_id_list)   #deselects modules in HAL GUI Graph View
```