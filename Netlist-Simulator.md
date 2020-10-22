The **netlist simulator** enables the reverse engineer to simulate selected parts of the netlist in a cycle-accurate fashion. It operates on a user-defined set of [gates](Gate) and allows for all kinds of customization. The netlist simulator is not build automatically and needs to be enabled before starting the build process using the `-DPL_NETLIST_SIMULATOR=1` flag when calling `cmake`.

# Initializing the Plugin

Similar to all other plugins, the netlist simulator can be loaded using the following Python snippet:

    from hal_plugins import netlist_simulator
    pl_sim = hal_py.plugin_manager.get_plugin_instance("netlist_simulator")

Next, a simulation instance needs to be created by calling 'create_simulator' on the plugin instance as follows:

    sim = pl_sim.create_simulator()

