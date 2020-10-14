* Getting Started
  * [Installing HAL](Installing-HAL) (TODO) - 
  * [Starting HAL](Starting-HAL) (TODO) - Overview of the startup options provided by HAL.
  * [Python API](Python-API) (TODO) - A Python API providing full access to the HAL internals.
    * [Netlist](Netlist) - Represents the connectivity of an electronic circuit.
    * [Gate Library](Gate-Library) - Holds all available gate types of a specific standard cell library.
    * [Gate Type](Gate-Type) (TODO) - Specifies details of the underlying type of a gate.
    * [Boolean Function](Boolean-Function) - Specifies the Boolean function of a gate (type).
    * [Data Container](Data-Container) - A general structure to hold arbitrary data.
    * [Gate](Gate) (TODO) - Represents the functional or sequential building blocks of a netlist.
    * [Net](Net) - Serves as a connection between gates within the netlist.
    * [Module](Module) - Represents a functional unit of gates fulfilling a dedicated purpose.
    * [Grouping](Grouping) - Provides an easy way to group gates, nets, and modules.
    * [Endpoint](Endpoint) - The point where a net connects to a gate.
  * [GUI](GUI) (TODO) - An in-depth description of the HAL GUI and its functionalities.
    * [Graph View](Graph-View) (TODO) -
    * [Modules Widget](Module-Widget) (TODO) -
    * [View Manager Widget](View-Manager-Widget) (TODO) -
    * [Groupings Widget](Groupings-Widget) (TODO) -
    * [Selection Details Widget](Selection-Details-Widget) (TODO) -
    * [Log Widget](Log-Widget) (TODO) -
    * [Python Editor Widget](Python-Editor-Widget) (TODO) -
    * [Python Console Widget](Python-Console-Widget) (TODO) -
  
* Advanced Functionalities
  * [Provided Plugins](Provided-Plugins) (TODO) - The set of plugins that come with the off-the-shelf variant of HAL.
    * [Netlist Simulator](Netlist-Simulator) (TODO) - A simulator that is capable of simulating selected parts of the netlist.
    * [Graph Algorithms](Graph-Algorithms) (TODO) - An interface to the [igraph](https://igraph.org) library to enable running graph algorithms on the netlist.
    * [Dataflow Analysis](Dataflow-Analysis) (TODO) - A tool used to automatically analyze the flow of data through the netlist.
    * [Netlist Parsers](Netlist-Parsers) (TODO)
    * [Gate Library Parsers](Gate-Library-Parsers) (TODO)
  * [Custom Plugins](Custom-Plugins) (TODO)
    * [Writing a C++ Plugin](How-to-create-your-first-HAL-Cpp-plugin) (outdated)
    * [Writing a Netlist Parser](Writing-Netlist-Parser) (TODO)
    * [Writing a Gate Library Parser](Writing-Gate-Library-Parser) (TODO)
    * [Creating a custom Gate Library](Creating-a-custom-Gate-Library) - How to create a gate library file that can be read by HAL.

* [Contributing](Contributing) (TODO)
  * [Coding Guidelines](Coding-Guidelines) (TODO)