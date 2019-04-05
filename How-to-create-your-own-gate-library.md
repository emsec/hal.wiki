Providing a gate library is necessary to correctly parse HDL netlists into HAL.
Since the HDL format does not specify which ports of gates are inputs or outputs, this information has to be provided by a gate library.

# Creating a Gate Library

## Components

A gate library is defined within a json file.
Additionally you can provide a lookup-table or BDD generator to provide additional information for your gates.
If this additional functionality is not required, the definition file simply has to be copied to `share/hal/gate_libraries/`.
Otherwise the functionality can be added via a plugin.

## Gate Library Definition

Take a look at [EXAMPLE_LIB.json](https://github.com/emsec/hal/blob/master/plugins/example_gate_library/gate_libraries/EXAMPLE_LIB.json) for an example.

A main `"library"` node contains all information on the gate library.  
The mandatory `"library_name"` node contains the name of the library.
If specific includes are necessary to generate synthesizable VHDL code, add them in `"vhdl_includes"`.
Add the names of your VCC and GND gates/cells in `"global_gnd_nodes"` and `"global_vcc_nodes"` so that the parser can instantiate these gates for constants.

But how to add gates?

Gates can be added in two ways that are not exclusive, i.e., you can use both ways in the same file.

The first method is to define all gates in the `"elements"` dictionary node using the format  
`name:[ [input ports], [inout ports], [output ports] ]`

An example:
```
elements": {
    "AND2" : [ ["A", "B"], [], ["O"] ],
    "AND3" : [ ["A", "B", "C"], [], ["O"] ]
}
```

The second method is useful for gates with a lot of ports. Here, definition is split over an array containing just the names and one dictionary for each port type.  
An example:
```
element_types": ["AND2", "AND3"],
"elements_input_types": {
      "AND2": [ "A", "B" ],
      "AND3": [ "A", "B", "C" ]
},
"elements_inout_types": {
      "AND2": [ ],
      "AND3": [ ]
},
"elements_output_types": {
      "AND2": [ "O" ],
      "AND3": [ "O" ]
}
```

With this definition file HAL is able to parse HDL representation into its internal graph structure.

## Additional Functionality

With the gate library definition, HAL can parse netlists.
However, to HAL, all gates are just plain objects.

In order to add more functionality you can help HAL understand the Boolean a combinational gate calculates.
This can be done by assigning a *BDD generator* to specific gate types of your gate library.
If the combinational gate is a lookup table (LUT) as commonly used in FPGAs, a *LUT generator* should instrument HAL how to extract the configuration data.

You can add these generators via a plugin.
Consider ["How to create your first HAL C++ plugin"](https://github.com/emsec/hal/wiki/How-to-create-your-first-HAL-Cpp-plugin) to see how to create a new plugin.

In this plugin we make use of the `on_load` and `on_unload` functions.
Take a look at the [example gate library plugin](https://github.com/emsec/hal/blob/master/plugins/example_gate_library/src/plugin_decorator_example_lib.cpp):

In the `namespace bdd_helper` we implemented all the Boolean functions of the combinational gates of our example library.  
The function `bdd_availability_tester` checks whether we have a BDD for a specific gate and `bdd_generator` actually generates such a BDD.  
These two functions are registered to the `gate_decorator_system` in `on_load`.

Since we also have LUTs in our example gate library we provide a `lut_availability_tester` and a `lut_generator` in the same fashion.
For our example library we assume that the LUT configuration is stored in an `"INIT"` attribute, which is automatically stored by the parser.


# Your Own Gate Library

You should start by simply copying the example gate library, adjusting all file/directory names and the cmake file.

Then build it and load your HDL file via `hal -i <your file> --gate-library <your library>`.  
The parser should report an error as soon as it encounters an unknown gate.
Add this gate to your definition file and repeat the process.  
In the end, add the BDD functionalities for all gates you need.

For many gate libraries, especially for FPGAs, public documentation exists.
However, due to copyright restrictions we are not allowed to publish our plugins for these gate libraries.
We do provide a [Python script]() that helped us a lot to automatically retrieve gate library definitions.
