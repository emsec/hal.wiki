A **net** may either be a connection of at least two [gates](Gate) or a global input or output to the entire [netlist](Netlist). A net connects to a gate via the pins provided by the gate. The association of a net to a pin and its gate is stored within a so called [endpoint](Endpoint).

Nets are the edges of the netlist graph, and they are what you follow when tracing a signal. Note that a net in HAL is not a point-to-point wire: it has a set of *sources* (gate outputs driving it) and a set of *destinations* (gate inputs it drives). Ordinarily a net has exactly one source, but multi-driver nets are representable, and a single net commonly fans out to many destinations.

# Net information and management

A new net can be created using the `create_net` function on the netlist. Each net has a unique ID and a name and may be part of a [grouping](Grouping). All this information is accessible using the `get_id`, `set_name`, `get_name`, and `get_grouping` functions. The owning [netlist](Netlist) is returned by `get_netlist`.

```python
net = netlist.create_net("example_net")   # create a net with name "example_net"
net.get_id()                              # get the ID of the net
net.get_name()                            # get the name of the net
net.get_grouping()                        # get the grouping of the net
```

As with gates, net names are neither unique nor reliable in a recovered netlist — refer to nets by ID when it matters. This is also why HAL uses net IDs (`net_[ID]`) as variable names when it builds [Boolean functions](Boolean-Function) spanning multiple gates.

A net can be accessed by ID using the `get_net_by_id` function and may be deleted from the netlist using `delete_net`:

```python
net = netlist.get_net_by_id(3)
netlist.delete_net(net)
```

# Net sources and destinations

Each net keeps track of its source (gate output) and destination (gate input) endpoints. Such endpoints may be added using `add_source` and `add_destination`, each of which accepts either a gate and a pin name or a gate and a `GatePin` object. A list of source and destination endpoints can be retrieved using `get_sources` and `get_destinations`. Endpoints may also be removed from a net using `remove_source` and `remove_destination`.

```python
net = netlist.create_net("example_net")   # create a new net
gate = netlist.get_gate_by_id(3)          # get gate with ID 3 (assumed to have a pin called "A")
net.add_destination(gate, "A")            # add pin "A" of gate with ID 3 as destination of net
dest = net.get_destinations()[0]          # get first (and in this case only) destination
net.remove_destination(dest)              # remove the destination again
```

Both `get_sources` and `get_destinations` accept an optional filter, which is often the quickest way to answer a connectivity question:

```python
# which flip-flops does this net clock?
clocked = net.get_destinations(lambda ep: ep.get_pin().get_type() == hal_py.PinType.clock)
```

Additional commands allow to determine whether an endpoint is a source or a destination of a net and to get the total number of sources and destinations. These are given by `is_a_source`, `is_a_destination`, `get_num_of_sources`, and `get_num_of_destinations`.

Counting destinations is a surprisingly effective first analysis step: nets with very high fan-out are almost always clocks, resets, or enables rather than data signals.

```python
suspicious = netlist.get_nets(lambda n: n.get_num_of_destinations() > 50)
```

# Special nets

All nets that have no source and no destination should be marked as global input or output nets. This can be done using `mark_global_input_net` and `mark_global_output_net` and can be reversed using `unmark_global_input_net` and `unmark_global_output_net`. The current status of a net in that regard can be checked using `is_global_input_net` and `is_global_output_net`.

```python
net = netlist.get_net_by_id(3)   # get net with ID 3
net.mark_global_input_net()      # mark net as global input net
net.is_global_input_net()        # return True
net.unmark_global_input_net()    # unmark net
```

By providing the net as input, all these functions can also be executed on the netlist itself. In addition, calling `get_global_input_nets` or `get_global_output_nets` on the netlist returns a list of all global input or output nets respectively.

```python
net = netlist.get_net_by_id(3)         # get net with ID 3
netlist.mark_global_input_net(net)     # mark net as global input net
netlist.is_global_input_net(net)       # return True
netlist.unmark_global_input_net(net)   # unmark net
netlist.get_global_output_nets()       # return all global output nets
```

## Constant nets
Nets driven by a VCC or GND [gate](Gate) carry a constant value. They can be identified with `is_vcc_net` and `is_gnd_net`, and all of them retrieved at once via `netlist.get_vcc_nets()` and `netlist.get_gnd_nets()`.

```python
if net.is_gnd_net():
    print("this input is tied to constant 0")
```

Constant nets deserve attention during analysis: a LUT input tied to a constant reduces the function that LUT actually computes, and a set, reset, or enable pin tied to a constant means that feature is disabled in this instance of the design.

## Unrouted nets
`is_unrouted` returns `True` for any net that has no source **or** no destination. Such nets either indicate an incomplete parse, logic that is genuinely unused in this design, or the result of a netlist modification that left something disconnected. Scanning for them after transforming a netlist is a cheap sanity check.

Note that global input and output nets satisfy this condition by definition — a global input has no source, a global output has no destination — so filter them out when looking for genuinely dangling nets:

```python
dangling = netlist.get_nets(lambda n: n.is_unrouted()
                            and not n.is_global_input_net()
                            and not n.is_global_output_net())
print(len(dangling), "dangling nets")
```

# See also

- [Endpoint](Endpoint) — the sources and destinations a net attaches to
- [Gate](Gate) — what sits at the other end of every endpoint
- [Decorators](Decorators#netlist-traversal-decorator) — traversal that follows nets through combinational logic
- [Netlist](Netlist) — global input and output nets, and the netlist they belong to
