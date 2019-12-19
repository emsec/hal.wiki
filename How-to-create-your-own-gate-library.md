Providing a gate library is necessary to correctly parse HDL netlists into HAL. Since the HDL format does not specify which ports of gates are inputs or outputs, this information has to be provided by a gate library. Additionally, a gate library can specify the Boolean functions implemented by the gates of the library. Special input pins such as clock, enable, set, and reset can also be handled.

# Creating a Gate Library
For the moment, only a single format for gate libraries is supported by HAL. However, due to the modularity of HAL, adding a parser for a different library format is rather straight forward.

## Liberty Gate Library

A gate library can be defined in a liberty file, the standard file format for gate libraries. In addition to the standard, we inserted a few new blocks and properties to also facilitate for FPGA libraries.

### Additional liberty blocks
* To allow for LUTs within FPGA netlists, a `lut` group statement can been added to the `cell` statement. This statement works quite similar to the `ff` statement. It allows for a function name to be specified within the `()` brackets of the `lut` statement. The name can then be used as the function of an output pin to make the output of the pin to be dependent on the configuration string of the LUT. Within the `lut` group statement, three attributes concerning the configuration string of a LUT can be configured. While `data_category` and `data_identifier` handle the location in which the configuration string is stored, the `bit_order` specifies the order of the configuration string. An example for a LUT2, which stores its configuration string in the generics of the respective instance within the netlist using the identifier `INIT` is given in the following:

    cell(LUT2) {
        lut ("lut_out") {
            data_category     : "generic";
            data_identifier   : "INIT";
            bit_order         : "ascending";
        }
        pin(ADR0) { direction: input; }
        pin(ADR1) { direction: input; }
        pin(O) {
            direction: output;
            function: "lut_out";
        }
    }
