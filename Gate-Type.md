A **gate type** describes the functionality of a standard cell and is a component of a [gate library](Gate-Library). Each [gate](Gate) within a [netlist](Netlist) represents an instance of a gate type. HAL differentiates between four different kinds of gate types via their base types. Available are `combinatorial`, `lut`, `ff`, and `latch` types. All of these types come with a standard set of functionalities that is expanded upon by the configurable `lut` and the sequential `ff` and `latch` types.

# Gate Type Information

A new gate type can be constructed using its constructor `GateType` by specifying a name as input. On construction, each gate type is assigned a unique ID that can be read using `get_id`. By default, a new gate type is always of type `combinatorial`. Only if a sequential or a LUT gate type is constructed (see below), the base type changes. The name of a gate type can be accessed using `get_name` and may not be changed. Since the gate type may have one of four different base types, its actual type is returned by `get_base_type`.

    gt = GateType("example_gate_type")   # create new gate type with name "example_gate_type"
    id = gt.get_id()                     # get ID of gate type
    name = gt.get_name()                 # get name of gate type
    base_type = gt.get_base_type()       # get base type (here: combinatorial)

Two gate types may be evaluated for equality using the `==` and `!=` operators. Currently, equality is determined only depending on their ID.

# Managing Pins

Usually, each gate type comes with a number of input and output pins. These pins can be added using the `add_input_pin` and add_output_pin` functions. To retrieve a list of all input or output pins, `get_input_pins` or `get_output_pins` may be called.
  
    gt.add_input_pin("A")            # add an input pin called "A"
    gt.add_input_pin("B")            # add an input pin called "B"
    gt.add_output_pin("O")           # add an output pin called "O"
    out_pins = gt.get_input_pins()   # get all input pins as a list

# Managing Pin Groups

So called *pin groups* are used to facilitate multi-bit pins. Before being able to set up such a group, the respective pins of that group need to be created using the previously mentioned functions. Then, input or output pin groups can be created using `assign_input_pin_group` or `assign_output_pin_group` respectively. Both functions await a name for the group and a map from pin name to an index as input. The individual pins keep their name but can be addressed using the group name and their index during netlist parsing. All available input or output pin groups of a gate type can be accessed using `get_input_pin_groups` or `get_output_pin_groups`.

    gt.add_input_pin("A(0)")                                   # add an input pin called "A(0)"
    gt.add_input_pin("A(1)")                                   # add an input pin called "A(1)"
    gt.assign_input_pin_group("A", {0 : "A(0)", 1 : "A(1)"})   # assign both pins to a pin group with name "A"

# Boolean Functions

A gate type should feature one [Boolean function](Boolean-Function) for each of its output pins to describe the output's value as a function of its inputs. A Boolean function may be added using `add_boolean_function` by providing a name for the function and the Boolean function itself. The variables of the Boolean function should correspond to the names of the input pins of the gate. To get all Boolean function of a gate type, `get_boolean_functions` should be used.

    gt = hal_py.GateType("AND_2_1")                    # create new gate type for a 2-bit AND
    gt.add_input_pin("A")                              # create input pin "A"
    gt.add_input_pin("B")                              # create input pin "B"
    gt.add_output_pin("O")                             # create output pin "O"
    bf = hal_py.BooleanFunction.from_string("A & B")   # create a new Boolean function representing an AND
    gt.add_boolean_function("O", bf)                   # add the Boolean function named after the output pin

# LUT Gate Type

It lies within the nature of LUTs that their implemented function varies depending on an initialization string provided to each LUT at device configuration. Thus, gates of a LUT gate type do not necessarily need to implement the same function. Within HAL, a LUT gate type can be created using the constructor `GateTypeLut` by providing a name for the gate type. The base type of the gate type is automatically set to `lut` in that case. 

In addition to the functions described above, these special gate types need to implement some logic to deal with initialization strings that are read from the netlist file during parsing. At least for Xilinx devices, the initialization of a LUT usually ends up in the generics of the respective gate instance. Thus, we expect such data to be stored within the [data container](Data-Container) functionality inherited by each gate. The functions `set_config_data_category` and `set_config_data_identifier` may then be used to set up the search path within the data container. HAL will then look for the data entry specified by the tuple `(config_data_category, config_data_identifier)` to load the bitstream from the respective value. Using 'set_config_data_ascending_order' HAL can be told to interpret the initialization string in ascending or descending order. Corresponding `get`functions are provided as well and are used internally by HAL. For the Xilinx UNISIM gate library, the respective configuration looks as follows:

    gt_lut = GateTypeLut("example_lut_type")       # create an empty LUT gate type
    gt_lut.set_config_data_category("generic")     # set data category to "generic"
    gt_lut.set_config_data_identifier("INIT")      # set data identifier to "INIT"
    gt_lut.set_config_data_ascending_order(True)   # set ascending order

To tell an output pin to generate its Boolean function from the initialization string during netlist parsing, simply add it to the set of respective outputs pins by calling 'add_output_from_init_string_pin'.

    gt_lut.add_output_pin("O")
    gt_lut.add_output_from_init_string_pin("O")

# Sequential Gate Type

A sequential gate type may either be a flip-flop (`ff`) or a latch (`latch`) with the difference being that a flip-flop adheres to a clock signal while a latch can merely be enabled and disabled. Since the sequential gate type comprises two potential base types (`ff` and `latch`), it requires the base type to be specified at creation using its constructor `GateTypeSequential`. Some FPGA netlists also contain an initialization value for the respective flip-flop or latch. Similar to LUTs, the location of this value needs to be specified for each gate type such that HAL can extract it from the data stored alongside the gate. Since this initial value comprises only a single bit, just the functions `set_init_data_category` and `set_init_data_identifier` are provided and no order needs to be specified.

    gt_ff = hal_py.GateTypeSequential("example_ff", hal_py.GateType.BaseType.ff)   # create an empty FF gate type
    gt_ff.set_config_data_category("generic")                                      # set data category to "generic"
    gt_ff.set_config_data_identifier("INIT")                                       # set data identifier to "INIT"

For sequential gates, the output signal depends on the internal state of the gate itself and is controlled by, e.g., a clock or an enable signal. Since this cannot appropriately be described using a single Boolean function for each output pin, a dedicated mechanism to determine the output is implemented within HAL. For this reason, output pins that depend on the internal state are collected within dedicated sets and may be assigned to them using `add_state_output_pin` and `add_inverted_state_output_pin`. The latter command assigns the pin to a group that inverts the state before applying it to the output. Note that HAL itself only stores these information and it is up to the user to make sense of them. For example, the [Netlist Simulator Plugin](Netlist-Simulator) shipped alongside HAL uses these information to simulate sequential circuits. In the example below, the output of pins `"Q"` and `"QN"` are fully determined by the internal state of the flip-flop with `"QN"` additionally inverting the output. 

    gt_ff.add_output_pin("Q")
    gt_ff.add_output_pin("QN")
    gt_ff.add_state_output_pin("Q")
    gt_ff.add_inverted_state_output_pin("QN")

Both flip-flops and latches require additional Boolean functions to fully specify their internal workings. They both share functions for asynchronous set and reset called `preset` and `clear`. Those functions operate on the input signals of the gate and set the internal state to `1` (`preset`) or `0` (`clear`) whenever evaluating to `1` independent of the clock. The example below shows the definition of a high-active preset and a low-active clear signal. A special case arises if both clear and preset evaluate to true at the same time. For this purpose, `set_set_reset_behavior` can be used to define the action that is taken in that case. More information on this can be found in the official Python API documentation.

    gt_ff.add_input_pin("S")
    gt_ff_add_input_pin("R")
    gt_ff.add_boolean_function("preset", hal_py.BooleanFunction.from_string("S"))   # high-active asynchronous set
    gt_ff.add_boolean_function("clear", hal_py.BooleanFunction.from_string("!R"))   # low-active asynchronous reset

Some Boolean functions are specific to a flip-flop or a latch and thus require distinguishing between them. A flip-flop requires the specification of the Boolean functions `clock` and a `next_state` function while a latch requires `enable` and `data` functions. 

## Flip-Flop
Whenever `clock` evaluates to true, the result of the Boolean function called `next_state` is forwarded to the previously specified output pins. This also allows for a clock enable signal to be taken into consideration within the `clock` function as shown below. Furthermore, input pins carrying a clock signal such as `"C"` need to be declared clock pins using add_clock_pin` to facilitate netlist simulation.

    gt_ff.add_input_pin("I1")
    gt_ff.add_input_pin("I2")
    gt_ff.add_input_pin("C")                                                                 # clock pin
    gt_ff.add_input_pin("CE")                                                                # clock enable pin
    gt_ff.add_clock_pin("C")                                                                 # mark "C" as clock pin
    gt_ff.add_boolean_function("clock", hal_py.BooleanFunction.from_string("C & CE")         # clock function
    gt_ff.add_boolean_function("next_state", hal_py.BooleanFunction.from_string("I1 + I2")   # compute next state
    

## Latch
Latches are not controlled by a clock and simply emit their state whenever they are enabled. Hence, as soon as `enable` evaluates to true, the result of the `data` function is passed to the previously specified output pins.

    gt_latch.add_input_pin("I1")
    gt_latch.add_input_pin("I2")
    gt_latch.add_input_pin("EN")                                                          # enable pin
    gt_latch.add_boolean_function("enable", hal_py.BooleanFunction.from_string("EN")      # enable function
    gt_latch.add_boolean_function("data", hal_py.BooleanFunction.from_string("I1 + I2")   # compute next state

