To use the full capacity of HAL we need to develop plugins our self. Although we can use scripts to use the HAL API sometimes the speed of C++ is necessary to achieve the desired performance. Here we show you how to develop plugins by implementing the example [hal-netlist-statistics](https://github.com/emsec/hal-netlist-statistics) plugin. Furthermore, we will show how to include python bindings to the code.

## Basic Plugin Structure

The following shows the essential file structure necessary to implement a plugin. 

```
.
├── CMakeLists.txt
├── include
│   ├── factory_netlist_statistics.h
│   └── plugin_netlist_statistics.h
├── python
│   └── python_definitions.cpp
└── src
    ├── factory_netlist_statistics.cpp
    └── plugin_netlist_statistics.cpp
```

We basically need a `factory_netlist_statistics` and `plugin_netlist_statistics` class, the file for the `python_definitions` and the `CMakeLists.txt` file containing the build information. So let's start with adding content to these files.

**Attention:** The actual repo contains several more files. These are necessary to implement a plugin that can be build either from within the [hal repo](https://github.com/emsec/hal) plugin directory or on a system with HAL installed. We will elaborate a bit more on this in the part on writing the `CMakeLists.txt` file.

## The Plugin Class `plugin_netlist_statistics`



