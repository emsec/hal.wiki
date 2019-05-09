To use the full capacity of HAL we need to develop plugins our self. Although we can use scripts to use the HAL API sometimes the speed of C++ is necessary to achieve the desired performance. Here we show you how to develop plugins by implementing the example [hal-netlist-statistics](https://github.com/emsec/hal-netlist-statistics) plugin. Furthermore, we will show how to include python bindings to the code.

## The Netlist Statistics Plugin

The plugin we will now implement counts all gate types that are available within a netlist. Our goal is to get the following output for the [fsm.v](https://github.com/emsec/hal/examples/fsm.v) file:
```
[BUF] = 9
[FFR] = 2
[GND] = 1
[LUT1] = 1
[LUT2] = 1
[LUT6] = 4
[MUX] = 2
[VCC] = 1
```

Here you can see that the netlist contains 9 `BUF` gates, 4 `LUT6` gates and 1 `LUT2` gate beside other elements.

To implement this we need a `factory_netlist_statistics` and `plugin_netlist_statistics` class, the file for the `python_definitions` and the `CMakeLists.txt` file containing the build information. Here are the needed files we will need to implement the plugin.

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

So let's start with adding content to these files.

**Attention:** The actual repo contains several more files. These are necessary to implement a plugin that can be build either from within the [hal repo](https://github.com/emsec/hal) plugin directory or on a system with HAL installed. We will elaborate a bit more on this in the part on writing the `CMakeLists.txt` file. **In this tutorial we just consider the case of in hal source plugin development.**

## The Plugin Class `plugin_netlist_statistics`

The actual code that calculates the netlist statistics
