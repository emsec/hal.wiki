# Overview
The HAL core revolves around the handling of the [netlist](Netlist) and its components such as [gates](Gate), [nets](Net), and [modules](Module). It comes with a dedicated plugin system allowing to extend HAL and its functionality using [custom C++ plugins](Writing-a-Cpp-Plugin). 

# HAL Plugins
Additionally, it provides a C++ and a Python API that is available to such plugins and facilitates operations on the netlist itself. 

# Graphical User Interface
The [GUI](GUI) (which technically is a plugin by itself) additionally gives the user access to the Python API to control parts of the netlist from within the GUI. 

# Python API
Hence, the Python API provides a powerful interface to the internals of HAL and allows the user to control almost every aspect of the reversed design. For simplification, the descriptions contained in this Wiki give examples only for the use of the Python API, although the C++ functions operate quite similarly. A detailed description of the C++ API can be found [here](https://emsec.github.io/hal/doc/) and more information on the Python API is available [here](https://emsec.github.io/hal/pydoc/).