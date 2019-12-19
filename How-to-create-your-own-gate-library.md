Providing a gate library is necessary to correctly parse HDL netlists into HAL. Since the HDL format does not specify which ports of gates are inputs or outputs, this information has to be provided by a gate library. Additionally, a gate library can specify the Boolean functions implemented by the gates of the library. Special input pins such as clock, enable, set, and reset can also be handled.

# Creating a Gate Library
For the moment, only a single format for gate libraries is supported by HAL. However, due to the modularity of HAL, adding a parser for a different library format is rather straight forward.

## Liberty Gate Library

A gate library can be defined in a liberty file, the standard file format for gate libraries. In addition to the standard, we inserted a few new blocks and properties to also facilitate for FPGA libraries.

### Additional liberty blocks