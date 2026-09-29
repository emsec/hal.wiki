Loading all available plugins prior to opening GUI window consumes a lot of time and is not necessary for most use cases. Therefore a more flexible plugin management has been developed allowing the user to customize the HAL system by loading exactly the plugins he needs. Additionally it is now possible to load, reload, or unload plugins at any time during a HAL session; loading and unloading take effect immediately. The management page also provides a quick overview about available plugins and their purpose and CLI extensions (if any).

[[https://github.com/emsec/hal/blob/master/wiki_images/plugin_manager/open_plugin_manager.png]]
The plugin manager gets opened either by selecting `Utilities -> Plugin Manager` from main menu or by clicking the plugin icon in the toolbar (the first of the three icons Plugin Manager, Gate Library Manager, and Settings). The plugin manager gets closed by the `Back to netlist` button next to `Refresh`. While the plugin manager is shown, `File -> Load HAL Plugin` loads a plugin from an arbitrary shared library file. Plugins might contribute GUI extensions which show up in the `Plugins` menu, which is enabled once a project is open. Activating the GUI extension menu for a given plugin will also return to the main view and graphical netlist.

[[https://github.com/emsec/hal/blob/master/wiki_images/plugin_manager/plugin_manager_table.png]]

The core part of the plugin manager is a table providing an overview about all plugins available. The plugins are gathered by scanning the entries of all directories which may host plugins gathering all shared library files. The HAL system memorizes the entries. If an entry is new or if the timestamp indicates possible modification HAL attempts to load the plugin and memorizes information relevant for the plugin manager.

[[https://github.com/emsec/hal/blob/master/wiki_images/plugin_manager/plugin_manager_buttons.png]]

Underneath the table interactive buttons are explained. Once the user actively loads a plugin the choice gets stored (in `~/.config/hal/plugins.ini`) and the plugin will get loaded all subsequent HAL sessions until the user decides to unload it. Other than this a plugin gets loaded for the current session only if it is needed as dependency or if it provides a parser for a file just opened.

Unloading the plugin will remove it from memory immediately. However, a plugin cannot be unloaded if it required as dependency by another plugin. In such a case a warning message will pop up explaining which other plugin needs to be unloaded first. Obviously the GUI plugin manager does not allow to unload the hal_gui plugin.

The plugin manager does not come with a file notifier meaning that ongoing manipulations (e.g. recompile) of a plugin would not get noticed while the HAL session is running. If the user wants to reload a modified plugin in the middle of a session the `Refresh` button comes handy. This button causes all directory entries to be compared with memorized information thus (re-)loading all new or modified plugins.

# See also

- [Provided Plugins](Provided-Plugins) — what can be loaded
- [Building HAL](Building-HAL) — building the plugins that are not compiled by default
- [Create your own Plugins](Custom-Plugins) — writing one of your own
