Imagine the following scenario: a security critical system (e.g. key card) was designed with an AES encryption circuit. The personalized 128 bit key should under no circumstances be accessible by the user. However, somewhere in the production process a hardware trojan was inserted into the chip.
 
The _Crypto Trojan_ [example project](Example-Projects) provides an AES128 encryption netlist with more than 10000 gates that has been tampered with. The purpose is to demonstrate the HAL analysis tools finding the trojan and learning how it gets activated.

When opening the project be warned that rendering the entire netlist (e.g. by double click on the top module) will take a long time. It might be interesting though to have a look at the overwhelming number of gates but it doesn't reveal the functionality of the circuit nor whether something is wrong with it.

The first tool that is needed is the `dataflow`. Please go to the plugin manager page an make sure dataflow was activated. If not enable it and restart HAL.

There are two ways to invoke the dataflow analysis:

**GUI**: Open the dataflow setting form in main menu > Plugins > dataflow. Set the expected register with to 128, select an existing output directory an set the ckeck at create graph.

**Script**: Run the python script find_128bit_aes_register.py

  
 and demonstrates the tools HAL provides to identify the trojan and to learn how it gets activated.

a simplified example gentle introduction to working on [Boolean functions](Boolean-Function) and using SMT solving in HAL Python scripts. 
The netlist comprises 45 combinational FPGA gates such as buffers, LUTs, and carry gates.
It comes with one module, the `top_module`, which contains the entire ALU circuit.
The inputs and outputs of the module have already been annotated, ordered, and grouped into [module pin groups](Module#managing-pins).

When opening the project, you should find the `smt.py` script already open in the Python editor.
The goal of this script is to check whether the given ALU behaves like an adder under certain conditions.
A strict precondition for this kind of check is that the input and output pins of the module under analysis are correctly ordered from LSB to MSB.
While this is already the case in this example project, in reality, such bit-order information would need to be deduced from surrounding circuitry, e.g., from carry chains or shift registers.
