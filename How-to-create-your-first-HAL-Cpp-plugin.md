To use the full capacity of HAL we need to develop plugins our self. Although we can use scripts to use the HAL API sometimes the speed of C++ is necessary to achieve the desired performance. Here we show you how to develop plugins by implementing the example [hal-netlist-statistics](https://github.com/emsec/hal-netlist-statistics) plugin. Furthermore, we will show how to include python bindings to the code.

## Files
```
.
├── CMakeLists.txt
├── LICENSE
├── README.md
├── include
│   ├── factory_netlist_statistics.h
│   └── plugin_netlist_statistics.h
├── python
│   └── python_definitions.cpp
└── src
    ├── factory_netlist_statistics.cpp
    └── plugin_netlist_statistics.cpp
```