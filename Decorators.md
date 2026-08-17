**Decorators** wrap a [netlist](Netlist), a [net](Net), or a [Boolean function](Boolean-Function) and add higher-level operations to it. They exist to keep the core netlist classes small: [`Gate`](Gate) and [`Net`](Net) only know about their immediate neighbors, while anything that involves walking further, reasoning symbolically, or restructuring the netlist lives in a decorator.

In practice this is where much of HAL's actual analytical power sits, so it is worth knowing what is available before writing your own traversal loop.

Decorators are instantiated around the object they operate on and then used like ordinary objects:

```python
trav = hal_py.NetlistTraversalDecorator(netlist)
sub = hal_py.SubgraphNetlistDecorator(netlist)
```

Most decorator functions return `None` on failure and log the reason to the [log](Log-Widget), so check the return value before using it.

# Netlist traversal decorator

`NetlistTraversalDecorator(netlist)` answers the question "what do I reach from here?" — the operation you perform constantly when following a signal through a design. Its central idea is that traversal should stop at *meaningful* gates rather than at every gate, so that the combinational logic between two registers does not obscure the structure you are looking for.

## get_next_sequential_gates
Starting from a gate or net, return the next layer of sequential gates reachable through combinational logic. This is the standard way to build a register-level view of a design: applying it to every flip-flop yields the graph on which register grouping and datapath recovery operate.

The `forbidden_pins` argument is what makes it precise. Passing `{hal_py.PinType.clock}` prevents the traversal from escaping through clock pins, so you follow *data* dependencies and do not end up with every flip-flop in the design connected to every other one through the clock tree.

```python
trav = hal_py.NetlistTraversalDecorator(netlist)
next_ffs = trav.get_next_sequential_gates(ff, True, {hal_py.PinType.clock})
```

`get_next_sequential_gates_map(successors, forbidden_pins)` computes this for *all* sequential gates in the netlist at once and returns a dict from gate to its set of successors (or predecessors). Use it when you need the full register graph — it is much faster than calling the single-gate variant in a loop.

```python
reg_graph = trav.get_next_sequential_gates_map(True, {hal_py.PinType.clock})
```

## get_next_combinational_gates
Return all combinational gates reachable from a gate or net, again with a set of forbidden pin types. This gives you the combinational cone feeding or fed by a signal — the set of gates you would hand to the [subgraph decorator](#subgraph-netlist-decorator) to obtain a Boolean function.

```python
cone = trav.get_next_combinational_gates(net, False, {hal_py.PinType.clock})
```

## get_next_matching_gates
The general form: traverse until you hit gates matching an arbitrary `target_gate_filter`. Additional filters control the traversal itself — `exit_endpoint_filter` decides whether the search may leave a gate through a given endpoint, and `entry_endpoint_filter` whether it may enter one. `continue_on_match` decides whether the search stops at a match or keeps going past it.

```python
# find the next MUX gates reachable from this net, without passing through clock pins
muxes = trav.get_next_matching_gates(
    net, True,
    lambda g: g.get_type().has_property(hal_py.GateTypeProperty.c_mux),
    entry_endpoint_filter=lambda ep, depth: ep.get_pin().get_type() != hal_py.PinType.clock)
```

Two variants refine this further: `get_next_matching_gates_until` traverses *while* gates match and stops when one does not, and `get_next_matching_gates_until_depth` bounds the search by depth.

## get_shortest_path and get_shortest_path_distance
Find the shortest path between two gates, or just its length. Both accept endpoint filters, so you can ask for the shortest path that does not pass through, say, reset logic.

```python
path = trav.get_shortest_path(start_gate, end_gate, True)
dist = trav.get_shortest_path_distance(start_gate, end_gate, True)
```

# Subgraph netlist decorator

It is often desirable to generate a Boolean function that is made up of multiple interconnected combinational gates. For this purpose, instantiate a `SubgraphNetlistDecorator` on the netlist and use its `get_subgraph_function` method. It takes a [module](Module) or a list of gates plus the output net whose function you want, and recursively composes the Boolean functions of all combinational gates in between. See the respective [Python documentation](https://emsec.github.io/hal/pydoc/subgraph_netlist_decorator.html#hal_py.SubgraphNetlistDecorator.get_subgraph_function).

The recursion terminates when it reaches either a gate outside of the provided subgraph or a non-combinational gate. The variables of the resulting function are named `net_[ID]` after the [nets](Net) entering the subgraph, since gate pin names are not unique across gates.

```python
sub = hal_py.SubgraphNetlistDecorator(netlist)
bf = sub.get_subgraph_function(top_module.get_gates(), output_net)
```

An overload accepts a `cache` dict. Pass the same cache across repeated calls — for instance when extracting one function per output bit of a multi-bit port — to avoid recomputing shared logic:

```python
cache = {}
funcs = [sub.get_subgraph_function(gates, pin.get_net(), cache) for pin in grp.get_pins()]
```

`get_subgraph_function_inputs` returns just the set of nets the function would depend on, without building the function itself. That is much cheaper, and enough when you only want to know what a subcircuit reads.

`copy_subgraph_netlist` extracts a set of gates (or a module) into a new, standalone [netlist](Netlist) with its own global inputs and outputs. This is how you isolate a recovered component so it can be simulated, exported, or analyzed independently of the surrounding design.

```python
sub_nl = sub.copy_subgraph_netlist(module)
```

The [Simple ALU](Simple-ALU) example project walks through using this decorator end to end.

# Boolean function decorator

`BooleanFunctionDecorator(bf)` and its static helpers bridge between the netlist and the symbolic world of [Boolean functions](Boolean-Function).

`get_boolean_function_from` is the important one: it concatenates several single-bit items into one multi-bit function. It accepts a list of Boolean functions, a list of nets, or a [module pin group](Module#managing-pin-groups) — the last being the most convenient, since it takes a whole `A` or `KEY` port and turns it into a single word-level variable. Optional arguments control zero- or sign-extension (`extend_to_size`, `sign_extend`) and bit order (`ascending`).

```python
grp_a = top_module.get_pin_group_by_name("A")
var_a = hal_py.BooleanFunctionDecorator.get_boolean_function_from(grp_a)
```

This is what makes word-level reasoning possible: once inputs and outputs are 8- or 128-bit variables, you can state properties like "this circuit computes `A + B`" and hand them to an SMT solver.

`substitute_power_ground_nets(nl)` and `substitute_power_ground_pins(g)` replace variables corresponding to constant nets or power/ground pins with the constants `0` and `1`. Applying this before simplification often collapses a function dramatically, because tie-offs are extremely common in synthesized netlists.

# Boolean function net decorator

`BooleanFunctionNetDecorator(net)` translates between nets and the variables that represent them. `get_boolean_variable` returns the variable for a net and `get_boolean_variable_name` its name, while the static `get_net_from(netlist, var)` goes back the other way.

```python
var = hal_py.BooleanFunctionNetDecorator(net).get_boolean_variable()
net = hal_py.BooleanFunctionNetDecorator.get_net_from(netlist, var)
```

Use this instead of parsing `net_[ID]` strings yourself. It is the supported way to map a solver result or a simplified function back onto concrete nets in the design.

# Netlist modification decorator

`NetlistModificationDecorator(netlist)` collects operations that restructure a netlist while keeping it consistent.

- `connect_gates(src_gate, src_pin, dst_gate, dst_pin)` connects an output pin of one gate to an input pin of another, creating or reusing a net as needed.
- `connect_nets(master_net, slave_net)` merges two nets into one, moving all sources and destinations of the slave onto the master.
- `replace_gate(gate, target_type, pin_map)` replaces a gate with one of a different [gate type](Gate-Type), reconnecting pins according to the map.
- `delete_modules(filter)` deletes all [modules](Module) matching a filter, handing their gates to the respective parent. Useful for flattening a hierarchy that turned out to be misleading.

```python
mod = hal_py.NetlistModificationDecorator(netlist)
mod.connect_gates(driver, "O", receiver, "A")
mod.delete_modules(lambda m: m.get_name().startswith("dana_"))
```

Prefer these functions over manual `create_net` / `add_source` / `add_destination` sequences: they perform the consistency checks that hand-rolled rewiring tends to skip.

# See also

- [Netlist Utilities](Netlist-Utilities) — free functions covering ground the decorators do not
- [Boolean Function](Boolean-Function) — what the subgraph and Boolean function decorators produce
- [SMT Solving](SMT-Solving) — the usual next step once a subgraph function has been extracted
- [Netlist](Netlist) — the netlist that gets decorated
