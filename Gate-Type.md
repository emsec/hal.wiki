A **gate type** describes the functionality of a standard cell and is a component of a [gate library](Gate-Library). Each [gate](Gate) within a [netlist](Netlist) represents an instance of a gate type. HAL differentiates between four different kinds of gate types via their base types. Available are `combinatorial`, `lut`, `ff`, and `latch` types. All of these types come with a standard set of functionalities that is expanded upon by the configurable `lut` and the sequential `ff` and `latch` types.

Constructor, get_id, get_name, get_base_type, to_string

pins

pin_group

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

