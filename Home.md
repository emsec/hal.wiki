> ## ⚠️ Work in progress
>
> **This wiki is currently undergoing a major overhaul (as of August 2026).** Pages are being rewritten, restructured, and moved, so expect inconsistencies: some pages are already up to date while others are outdated, incomplete, or missing entirely. Content may change or relocate without notice.
>
> Where the wiki and the [C++](https://emsec.github.io/hal/doc/) or [Python](https://emsec.github.io/hal/pydoc/) API documentation disagree, trust the API documentation — it is generated from the source.
>
> If something is wrong, unclear, or missing, please [open an issue](https://github.com/emsec/hal/issues). Pointers to the parts that gave you trouble are genuinely useful while we work through this.

* [Introduction to HAL](Introduction-to-HAL) - The idea of HAL and an overview of its core components.
  * [Building HAL](Building-HAL) - How to build HAL on your own machine.
  * [Starting HAL](Starting-HAL) - How to start HAL with or without its GUI.
  * [Using HAL](Using-HAL) - First steps in HAL.
  * [Example Projects](Example-Projects) - A description of the example projects shipped with HAL.
    * [FSM](FSM) - A stand-alone finite state machine, and the smallest example netlist.
    * [Simple ALU](Simple-ALU) - An 8-bit ALU that introduces Boolean function analysis and SMT solving.
    * [Toy Cipher](Toy-Cipher) - A small block cipher that introduces dataflow analysis and simulation.
    * [UART](UART) - A realistic protocol core to practice on without a guided script.
    * [Crypto Trojan](Crypto-Trojan) - A case study on locating a hardware Trojan in an AES netlist.
  * [HAL in Academia](HAL-in-Academia) - Applications of HAL in academia.
* [Core](Core) - The part of HAL that provides its underlying functionality.
  * [Netlist](Netlist) - Represents the connectivity of an electronic circuit.
    * [Data Container](Data-Container) - A general structure to hold arbitrary data.
    * [Gate](Gate) - Represents the functional or sequential building blocks of a netlist.
    * [Net](Net) - Serves as a connection between gates within the netlist.
    * [Module](Module) - Represents a functional unit of gates fulfilling a dedicated purpose.
    * [Grouping](Grouping) - Provides an easy way to group gates, nets, and modules.
    * [Endpoint](Endpoint) - The point where a net connects to a gate.
  * [Gate Library](Gate-Library) - Holds all available gate types of a specific standard cell library.
    * [Gate Type](Gate-Type) - Specifies details of the underlying type of a gate.
  * [Boolean Function](Boolean-Function) - Specifies the Boolean function of a gate (type).
    * [SMT Solving](SMT-Solving) - Prove properties of Boolean functions, or find a counterexample, using an external solver.
    * [Symbolic Execution](Symbolic-Execution) - Evaluate and simplify Boolean functions against a state of variable bindings.
  * [Decorators](Decorators) - Higher-level operations wrapping a netlist, net, or Boolean function.
  * [Netlist Utilities](Netlist-Utilities) - A set of utility functions operating on the netlist providing diverse functionality.
* [GUI](GUI) - An in-depth description of the HAL GUI and its functionalities.
  * General Concepts - Some of the concepts that are important to understand when dealing with the GUI.
    * [Selection](Selection) - A selection of gates, nets, and modules highlighted within the graph view.
    * [View](View) - Contains a subset of the netlist's components.
  * Widgets - Details regarding each of the GUI's widgets.
    * [Graph View](Graph-View) - Displays the netlist and substructures as a visual graph.
    * [Modules Widget](Module-Widget) - An overview about the netlist's module hierarchy.
    * [Views Widget](Views-Widget) - Shows and manages all existing views.
    * [Groupings Widget](Groupings-Widget) - Shows and manages all existing groupings.  
    * [Selection Details Widget](Selection-Details-Widget) - Presents detailed information on all items of the current selection.
    * [Log Widget](Log-Widget) - Provides a live view of the HAL log.
    * [Python Editor Widget](Python-Editor-Widget) - A lightweight tool for developing HAL python scripts.
    * [Python Console Widget](Python-Console-Widget) - Fast and easy access to the HAL Python API.
  * [Python GUI API](Python-GUI-API) - Interact with GUI selections via python.
  * [Python Thread](Python-Thread) - Running Python interpreter in background thread.
  * [Settings](Settings) - Settings for the HAL GUI.
  * [Plugin Management](Plugin-Management) - Manage plugins from GUI.
* [Provided Plugins](Provided-Plugins) - The set of plugins that come with the off-the-shelf variant of HAL.
  * [Gate Library Files](Gate-Library-Files) - The gate libraries supported by HAL by default.
  * [Python Shell](Python-Shell) - Use the HAL Python API from the command line, without the GUI.
  * [Netlist Preprocessing](Netlist-Preprocessing) (WIP)
  * [Graph Algorithms](Graph-Algorithms) - An interface to [igraph](https://igraph.org) that enables running graph algorithms on a netlist.
  * [Dataflow Analysis](Dataflow-Analysis) - DANA tool to automatically analyze the flow of data through the netlist.
  * [Module Identification](Module-Identification) - Automatically identify word-level operations such as additions, counters, and comparisons.
  * [HAWKEYE](Hawkeye) - A tool to automatically locate symmetric cryptographic primitives within a gate-level netlist.
  * [Bitorder Propagation](Bitorder-Propagation) - Recover the bit order of module pin groups by propagating known orderings.
  * [Logic Evaluator](Logic-Evaluator) - A tool to evaluate the behavior of (sub-)networks comprising only combinatorical logic.
  * [Netlist Simulator and Waveform Viewer](Netlist-Simulator-and-Waveform-Viewer) - A simulation framework with integrated viewer for waveform analysis.
  * [Solve FSM](Solve-FSM) - Extract the state transition graph of a finite state machine.
  * [Boolean Influence](Boolean-Influence) - Measure how much each input actually affects the output of a function.
  * [Resynthesis](Resynthesis) - Rewrite parts of the netlist onto a reduced, uniform gate set.
  * [Z3 Utilities](Z3-Utilities) - SMT solving and formal equivalence checking via Z3.
  * [Sequential Symbolic Execution](Sequential-Symbolic-Execution) - Symbolic execution spanning multiple clock cycles.
  * [Xilinx Toolbox](Xilinx-Toolbox) - Functions specific to Xilinx FPGA netlists.
  * [Dot Viewer](dot-graph-viewer) - Interactive display of Graphviz .dot files produced by other plugins.
  * [Netlist Parsers & Writers](Netlist-Parsers-&-Writers) - Reading and writing netlist files such as Verilog and VHDL.
  * [Gate Library Parsers & Writers](Gate-Library-Parsers-&-Writers) - Reading and writing gate library files in liberty and HGL format.
* [Create your own Plugins](Custom-Plugins) 
  * [Creating an Empty Plugin](Creating-an-Empty-Plugin)
  * [Adding Functionality to a Plugin](Adding-Functionality-to-a-Plugin) (WIP)
  * [Creating Python Bindings for a Plugin](Creating-Python-Bindings-for-a-Plugin) (WIP)
  * outdated:
    * [Standard Plugin](Creating-a-Standard-Plugin) (outdated)
    * [Netlist Parser](Creating-a-Netlist-Parser) (TODO)
    * [Netlist Writer](Creating-a-Netlist-Writer) (TODO)
    * [Gate Library Parser](Creating-a-Gate-Library-Parser) (TODO)
    * [Gate Library Writer](Creating-a-Gate-Library-Writer) (TODO)
    * [Gate Library](Creating-a-Gate-Library) - Create a gate library file that can be read by HAL.

* [Contributing](Contributing) (WIP)
  * [Reporting Bugs](Reporting-Bugs)
  * [GUI Coding Guidelines](GUI-Coding-Guidelines) (WIP)