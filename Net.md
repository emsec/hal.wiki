A **net** may either be a connection of at least two [gates](Gate) or a global input or output to the entire [netlist](Netlist). A net connects to a gate via the pins provided by the gate. The association of a net to a pin and its gate is stored within a so called [endpoint](Endpoint).

A new net can be created using the `create_net` function on the netlist. Each net has a unique ID and a name and may be part of a [grouping](Grouping). All these information are accessible using the `get_id`, `set_name`, `get_name`, and `get_grouping` functions.

    net = netlist.create_net("example_net")   # create a net with name "example_net"
    net.get_id()                              # get the ID of the net
    net.get_name()                            # get the name of the net
    net.get_grouping()                        # get the grouping of the net

A net can be accessed by ID using the `get_net_by_id` function and may be deleted from the netlist using `delete_net`:

    net = netlist.get_net_by_id(3)
    netlist.delete_net(net)

Each net keeps track of its source (gate output) and destination (gate input) endpoints. Such endpoints may be added using `add_source` and `add_destination`. A list of source and destination endpoints can be retrieved using `get_sources` and `get_destinations`. Endpoints may also be removes from a net using `remove_source` and `remove_destination`. Additional commands to determine whether an endpoint is a source or a destination of a net and to get the total number of sources and destinations of a net are described in the corresponding Python API documentation in detail.

    net = netlist.create_net("example_net")   # create a new net
    gate = netlist.get_gate_by_id(3)          # get gate with ID 3 (assumed to have a pin called "A")
    net.add_destination(gate, "A")            # add pin "A" of gate with ID 3 as destination of net
    dest = net.get_destinations()[0]          # get first (and in this case only) destination
    net.remove_destination(dest)              # remove the destination again