To use the full capacity of HAL we need to develop plugins our self. Although we can use scripts to use the HAL API sometimes the speed of C++ is necessary to achieve the desired performance. Here we show you how to develop plugins by implementing the example [hal-netlist-statistics](https://github.com/emsec/hal-netlist-statistics) plugin. Furthermore, we show how to include python bindings to the code.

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

To implement this, we need a `factory_netlist_statistics` and `plugin_netlist_statistics` class, the file for the `python_definitions` and the `CMakeLists.txt` file containing the build information. Here are the needed files we need to implement the plugin.

```
.
├── CMakeLists.txt
├── include
│   ├── factory_netlist_statistics.h
│   └── plugin_netlist_statistics.h
├── python
│   └── python_definitions.cpp
└── src
    ├── factory_netlist_statistics.cpp
    └── plugin_netlist_statistics.cpp
```

You can create the directory structure as follows:

```bash
mkdir hal-netlist-statistics
cd hal-netlist-statistics
mkdir src
mkdir include
mkdir python
```

So let's start with adding content to these files.

**Attention:** The actual repo contains several more files. These are necessary to implement a plugin that can be build either from within the [hal repo](https://github.com/emsec/hal) plugin directory or on a system with HAL installed. We elaborate a bit more on this in the section on writing the `CMakeLists.txt` file. **In this tutorial we only consider the case of in hal source plugin development.**

## The Plugin Class `plugin_netlist_statistics`

So let's start by implementing the code necessary to produce the output seen above. For this, we need the `plugin_netlist_statistics` class. Let us create both the header and source file.

```cpp  {.line-numbers}
// include/plugin_netlist_statistics.h
#ifndef __HAL_PLUGIN_MY_FANCY_NEW_PLUGIN_H
#define __HAL_PLUGIN_MY_FANCY_NEW_PLUGIN_H

#include "core/interface_cli.h"
#include "def.h"

class plugin_netlist_statistics : virtual public i_cli
{
public:
    plugin_netlist_statistics() = default;
    
    ~plugin_netlist_statistics() override = default;
    
    /*
     *      interface implementations
     */
    
    /** interface implementation: i_base */
    std::string get_name() override;
    
    /** interface implementation: i_base */
    std::string get_version() override;
    
    /** interface implementation: i_base */
    std::set<interface_type> get_type() override;
    
    /** interface implementation: i_cli */
    program_options get_cli_options() override;
    
    /** interface implementation: i_cli */
    bool handle_cli_call(std::shared_ptr<netlist> n, program_arguments& args) override;
    
    static std::string get_statistics(std::shared_ptr<netlist> n);
};

#endif //__HAL_PLUGIN_MY_FANCY_NEW_PLUGIN_H
```

Here all methods except `static std::string get_statistics(std::shared_ptr<netlist> n)` are necessary interface functions used by HAL to load the plugin. Besides the name and version of your plugin you need to provide a list of interfaces the plugin implements via the `std::set<interface_type> get_type()` function. There are two notable interfaces you can use in the current version of HAL: 
* `i_base` for plugins that can be accessed only from other plugins or the framework itself 
* `i_cli` for plugins that should be executed by command line parameters of the HAL executable.