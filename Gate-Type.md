A **gate type** describes the functionality of a standard cell and is a component of a [gate library](Gate-Library). Each [gate](Gate) within a [netlist](Netlist) represents an instance of a gate type. HAL differentiates between four different kinds of gate types via their base types. Available are `combinatorial`, `lut`, `ff`, and `latch` types. All of these types come with a standard set of functionalities that is expanded upon by the configurable `lut` and the sequential `ff` and `latch` types.

A new gate type can be constructed using its constructor `GateType` by specifying a name as input. On construction, each gate type is assigned a unique ID that can be read using `get_id`. By default, a new gate type is always of type `combinatorial`. Only if a sequential or a LUT gate type is constructed (see below), the base type changes. The name of a gate type can be accessed using `get_name` and may not be changed. Since the gate type may have one of four different base types, its actual type is returned by `get_base_type`.

    gt = GateType("example_gate_type")   # create new gate type with name "example_gate_type"
    id = gt.get_id()                     # get ID of gate type
    name = gt.get_name()                 # get name of gate type
    base_type = gt.get_base_type()       # get base type (here: combinatorial)

Two gate types may be evaluated for equality using the `==` and `!=` operators. Currently, equality is determined only depending on their ID.

Usually, each gate type comes with a number of input and output pins. These pins can be added using the `add_input_pin` and add_output_pin` functions. To retrieve a list of all input or output pins, `get_input_pins` or `get_output_pins` may be called.
  
    gt.add_input_pin("A")            # add an input pin called "A"
    gt.add_input_pin("B")            # add an input pin called "B"
    gt.add_output_pin("O")           # add an output pin called "O"
    out_pins = gt.get_input_pins()   # get all input pins as a list

So called *pin groups* are used to facilitate multi-bit pins. Before being able to set up such a group, the respective pins of that group need to be created using the previously mentioned functions. Then, input or output pin groups can be created using `assign_input_pin_group` or `assign_output_pin_group` respectively. Both functions await a name for the group and a map from pin name to an index as input. The individual pins keep their name but can be addressed using the group name and their index during netlist parsing. All available input or output pin groups of a gate type can be accessed using `get_input_pin_groups` or `get_output_pin_groups`.

    gt.add_input_pin("A(0)")                                   # add an input pin called "A(0)"
    gt.add_input_pin("A(1)")                                   # add an input pin called "A(1)"
    gt.assign_input_pin_group("A", {0 : "A(0)", 1 : "A(1)"})   # assign both pins to a pin group with name "A"


boolean_function

# LUT Gate Type

INIT string logic

# Sequential Gate Type

Constructor

next_state pins, inverted next_state pins, clock pins

set_reset_behav

INIT value

common Boolean functions (clear, preset)

FF Boolean functions (clock, next_state, clear, preset)
Latch Boolean functions (enable, data, clear, preset)

