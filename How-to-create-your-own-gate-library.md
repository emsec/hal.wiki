Providing a gate library is necessary to correctly parse HDL netlists into HAL.
Since the HDL format does not specify which ports of gates are inputs or outputs, this information has to be provided by a gate library.

# Creating a Gate Library

## Syntax

A gate library is defined in a liberty file, the standard file format for gate libraries.
In addition to the standard, we inserted new blocks and properties to also facilitate FPGA libraries.

## Additional liberty blocks