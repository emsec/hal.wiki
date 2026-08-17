The **Python GUI API** enables access to the HAL GUI through the [Python Console](https://github.com/emsec/hal/wiki/Python-Console-Widget) and through python scripts executed in the [Python Editor](https://github.com/emsec/hal/wiki/Python-Editor-Widget). The **Python GUI API** allows interacting with the current [selection](https://github.com/emsec/hal/wiki/Selection) of the [Graph View](https://github.com/emsec/hal/wiki/Graph-View). The python code can [retrieve](https://github.com/emsec/hal/wiki/Python-GUI-API#retrieve-items-and-item-ids) [gates](https://github.com/emsec/hal/wiki/Gate), [nets](https://github.com/emsec/hal/wiki/Net) and [modules](https://github.com/emsec/hal/wiki/Module) of the current selection as well as [select](https://github.com/emsec/hal/wiki/Python-GUI-API#select-items) and [deselect](https://github.com/emsec/hal/wiki/Python-GUI-API#deselect-items) items. To access the **Python GUI API**, the HAL Python Environment provides the variable `gui`.

The functions `getSelectedGates`, `getSelectedNets`, `getSelectedModules`, and `getSelectedItems` are used to **retrieve items** which are **currently selected** in the Graph View of the HAL GUI.

```python
selected_gates = gui.getSelectedGates()         #returns a list of all selected gates
selected_nets = gui.getSelectedNets()           #returns a list of all selected nets
selected_modules = gui.getSelectedModules()     #returns a list of all selected modules


selected_items = gui.getSelectedItems()         #returns a tuple containing the lists of all selected gates, nets and modules

selected_gates = selected_items[0]              #tuple index 0 holds the list of all selected gates
selected_nets = selected_items[1]               #tuple index 1 holds the list of all selected nets
selected_modules = selected_items[2]            #tuple index 2 holds the list of all selected modules
```

The functions `getSelectedGateIds`, `getSelectedNetIds`, `getSelectedModuleIds`, and `getSelectedItemIds` are used to **retrieve item ids** of items which are **currently selected** in the Graph View of the HAL GUI.

```python
selected_gate_ids = gui.getSelectedGateIds()          #returns a list of all selected gate ids
selected_net_ids = gui.getSelectedNetIds()            #returns a list of all selected net ids
selected_module_ids = gui.getSelectedModuleIds()      #returns a list of all selected module ids


selected_item_ids = gui.getSelectedItemIds()          #returns a tuple containing the lists of all selected gate ids, net ids and module ids

selected_gate_ids = selected_item_ids[0]              #tuple index 0 holds the list of all selected gate ids
selected_net_ids = selected_item_ids[1]               #tuple index 1 holds the list of all selected net ids
selected_module_ids = selected_item_ids[2]            #tuple index 2 holds the list of all selected module ids
```

# Select items

The functions `select`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-funtion-select), `selectGate`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-selectGate), `selectNet`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-selectNet) and `selectModule`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-selectModule) are used to **select items**. For convenience, they allow a variety of parameters to be passed. Examples of how to use these functions in python are shown below. Note that the used ids of the gates, nets and modules in the examples are not necessarily valid for every netlist. Please make sure to use valid ids.

## Use of funtion `select` ##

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

## Use of function `selectGate` ##

The function `selectGate` is overloaded and allows various parameters to be passed. It's possible to [pass a single gate](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-object), [a single gate id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-id), [a list of gates](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-gate-objects) or [a list of gate ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-gate-ids).

### Pass single gate object ###

```python
gate = netlist.get_gate_by_id(13)   #fetches gate with id 13 from netlist

gui.selectGate(gate)                #selects gate in HAL GUI Graph View
```

### Pass single gate id ###

```python
gate_id = 13               #save gate id

gui.selectGate(gate_id)    #selects gate in HAL GUI Graph View
```

### Pass list of gate objects ###

```python
some_gate = netlist.get_gate_by_id(13)      #fetches gate with id 13 from netlist
another_gate = netlist.get_gate_by_id(37)   #fetches gate with id 37 from netlist

gate_list = [some_gate , another_gate]      #build a list of gates

gui.selectGate(gate_list)                   #selects gates in HAL GUI Graph View
```

### Pass list of gate ids ###

```python
gate_id_list = [13, 37]          #build a list of gate ids

gui.selectGate(gate_id_list)     #selects gates in HAL GUI Graph View
```

## Use of function `selectNet` ##

The function `selectNet` is overloaded and allows various parameters to be passed. It's possible to [pass a single net](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-net-object), [a single net id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-net-id), [a list of nets](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-net-objects) or [a list of net ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-net-ids).

### Pass single net object ###

```python
net = netlist.get_net_by_id(528)   #fetches net with id 528 from netlist

gui.selectNet(net)                 #selects net in HAL GUI Graph View
```

### Pass single net id ###

```python
net_id = 528             #save net id

gui.selectNet(net_id)    #selects net in HAL GUI Graph View
```

### Pass list of net objects ###

```python
some_net = netlist.get_net_by_id(528)      #fetches net with id 528 from netlist
another_net = netlist.get_net_by_id(491)   #fetches net with id 491 from netlist

net_list = [some_net , another_net]        #build a list of nets

gui.selectNet(net_list)                    #selects nets in HAL GUI Graph View
```

### Pass list of net ids ###

```python
net_id_list = [528, 491]       #build a list of net ids

gui.selectNet(net_id_list)     #selects nets in HAL GUI Graph View
```

## Use of function `selectModule` ##

The function `selectModule` is overloaded and allows various parameters to be passed. It's possible to [pass a single module](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-module-object), [a single module id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-module-id), [a list of modules](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-module-objects) or [a list of module ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-module-ids).

### Pass single module object ###

```python
module = netlist.get_module_by_id(11)   #fetches module with id 11 from netlist

gui.selectModule(module)                #selects module in HAL GUI Graph View
```

### Pass single module id ###

```python
module_id = 11                 #save module id

gui.selectModule(module_id)    #selects module in HAL GUI Graph View
```

### Pass list of module objects ###

```python
some_module = netlist.get_module_by_id(11)      #fetches module with id 11 from netlist
another_module = netlist.get_module_by_id(38)   #fetches module with id 38 from netlist

module_list = [some_module , another_module]    #build a list of modules

gui.selectModule(module_list)                   #selects modules in HAL GUI Graph View
```

### Pass list of module ids ###

```python
module_id_list = [11, 38]            #build a list of module ids

gui.selectModule(module_id_list)     #selects modules in HAL GUI Graph View
```
## Optional parameters ##
Note that each type of select-funtion has two optional parameters to change its behavior.

By default, before selecting items, the current selection gets cleared. If items should be added to the already existing selection pass the parameter `clear_current_selection = False` to the function.

```python
some_gate_id_list = [42, 69]                                      #build a list of some gate ids
another_gate_id_list = [19, 48]                                   #build a list of more gate ids

gui.select(some_gate_id_list)                                     #selects gates in HAL GUI Graph View, previous selection is overwritten
gui.select(another_gate_id_list, clear_current_selection=False)   #adds the gates to HAL GUI Graph View selection
```

By default, when selecting items, the Graph View zooms and moves to show the newly selected items. To disable this behavior pass `navigate_to_selection=False` to the function.

# Deselect items

The functions `deselectAllItems`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-funtion-deselectAllItems), `deselect`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-funtion-deselect), `deselectGate`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-deselectGate), `deselectNet`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-deselectNet) and `deselectModule`[↓](https://github.com/emsec/hal/wiki/Python-GUI-API#use-of-function-deselectModule) are used to **deselect items**. For convenience, they allow a variety of parameters to be passed. Examples of how to use these functions in python are shown below. Note that the used ids of the gates, nets and modules in the examples are not necessarily valid for every netlist. Please make sure to use valid ids.

## Use of funtion `deselectAllItems` ##

```python
gui.deselectAllItems() #deselects all items in HAL GUI Graph View
```

## Use of funtion `deselect` ##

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

## Use of function `deselectGate` ##

The function `deselectGate` is overloaded and allows various parameters to be passed. It's possible to [pass a single gate](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-object-1), [a single gate id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-gate-id-1), [a list of gates](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-gate-objects-1) or [a list of gate ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-gate-ids-1).

### Pass single gate object ###

```python
gate = netlist.get_gate_by_id(13)   #fetches gate with id 13 from netlist

gui.deselectGate(gate)              #deselects gate in HAL GUI Graph View
```

### Pass single gate id ###

```python
gate_id = 13                 #save gate id

gui.deselectGate(gate_id)    #deselects gate in HAL GUI Graph View
```

### Pass list of gate objects ###

```python
some_gate = netlist.get_gate_by_id(13)      #fetches gate with id 13 from netlist
another_gate = netlist.get_gate_by_id(37)   #fetches gate with id 37 from netlist

gate_list = [some_gate , another_gate]      #build a list of gates

gui.deselectGate(gate_list)                 #deselects gates in HAL GUI Graph View
```

### Pass list of gate ids ###

```python
gate_id_list = [13, 37]          #build a list of gate ids

gui.deselectGate(gate_id_list)   #deselects gates in HAL GUI Graph View
```

## Use of function `deselectNet` ##

The function `deselectNet` is overloaded and allows various parameters to be passed. It's possible to [pass a single net](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-net-object-1), [a single net id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-net-id-1), [a list of nets](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-net-objects-1) or [a list of net ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-net-ids-1).

### Pass single net object ###

```python
net = netlist.get_net_by_id(528)   #fetches net with id 528 from netlist

gui.deselectNet(net)               #deselects net in HAL GUI Graph View
```

### Pass single net id ###

```python
net_id = 528               #save net id

gui.deselectNet(net_id)    #deselects net in HAL GUI Graph View
```

### Pass list of net objects ###

```python
some_net = netlist.get_net_by_id(528)      #fetches net with id 528 from netlist
another_net = netlist.get_net_by_id(491)   #fetches net with id 491 from netlist

net_list = [some_net , another_net]        #build a list of nets

gui.deselectNet(net_list)                  #deselects nets in HAL GUI Graph View
```

### Pass list of net ids ###

```python
net_id_list = [528, 491]        #build a list of net ids

gui.deselectNet(net_id_list)    #deselects nets in HAL GUI Graph View
```

## Use of function `deselectModule` ##

The function `deselectModule` is overloaded and allows various parameters to be passed. It's possible to [pass a single module](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-module-object-1), [a single module id](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-single-module-id-1), [a list of modules](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-module-objects-1) or [a list of module ids](https://github.com/emsec/hal/wiki/Python-GUI-API#pass-list-of-module-ids-1).

### Pass single module object ###

```python
module = netlist.get_module_by_id(11)   #fetches module with id 11 from netlist

gui.deselectModule(module)              #deselects module in HAL GUI Graph View
```

### Pass single module id ###

```python
module_id = 11                   #save module id

gui.deselectModule(module_id)    #deselects module in HAL GUI Graph View
```

### Pass list of module objects ###

```python
some_module = netlist.get_module_by_id(11)      #fetches module with id 11 from netlist
another_module = netlist.get_module_by_id(38)   #fetches module with id 38 from netlist

module_list = [some_module , another_module]    #build a list of modules

gui.deselectModule(module_list)                 #deselects modules in HAL GUI Graph View
```

### Pass list of module ids ###

```python
module_id_list = [11, 38]             #build a list of module ids

gui.deselectModule(module_id_list)    #deselects modules in HAL GUI Graph View
```

# See also

- [Selection](Selection) — the selection this API reads and manipulates
- [View](View) — what the view-related functions operate on
- [Python Console Widget](Python-Console-Widget) and [Python Editor Widget](Python-Editor-Widget) — where these functions are called from
- [Python Thread](Python-Thread) — the experimental background interpreter and its GUI input dialogs
