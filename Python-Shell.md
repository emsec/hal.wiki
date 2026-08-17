The **python_shell** plugin gives you HAL's [Python API](https://emsec.github.io/hal/pydoc/) on the command line, without the [GUI](GUI). It either drops you into an interactive interpreter or runs a script and exits.

This is how you use HAL when the GUI is not an option or not wanted: on a headless server, on a compute cluster, in a batch job over many netlists, or inside a CI pipeline. The GUI carries significant overhead — rendering, layouting, event handling — that is pure cost when nobody is watching, so performance-critical and long-running analyses belong here.

The plugin is **built by default**, see [Building HAL](Building-HAL).

# Usage

The plugin contributes three command line options to the `hal` executable, see [Starting HAL](Starting-HAL):

| Option | Effect |
| --- | --- |
| `--python` | Start an interactive Python shell |
| `--python-script <file>` | Run the given `.py` script and exit |
| `--python-args`, `--py-args` | Arguments passed on to the Python invocation. For multiple arguments, enclose them in quotes and separate them with spaces |

```bash
./hal --python                          # interactive shell
./hal --python-script analyze.py        # run a script
./hal --python-script analyze.py --py-args "design.v NangateOpenCellLibrary.hgl"
```

The script path must exist and end in `.py`, otherwise HAL reports an error and aborts.

# You have to load the netlist yourself

> **This is the most important difference to the GUI.** In the [Python Console](Python-Console-Widget) and [Python Editor](Python-Editor-Widget) of the GUI, the variables `netlist` and `gui` are predefined. In the standalone shell they are **not**.

When HAL is started with any of the options above, control is handed to the plugin before HAL loads a project of its own. As a consequence, `-p` / `--project-dir` and `-i` / `--import-netlist` have no effect in combination with `--python` — the shell comes up with `hal_py` imported and nothing else.

Loading is done through `hal_py.NetlistFactory`:

```python
# open an existing HAL project directory
netlist = hal_py.NetlistFactory.load_hal_project("path/to/my_project")

# or parse a netlist file directly, specifying the gate library
netlist = hal_py.NetlistFactory.load_netlist("design.v", "NangateOpenCellLibrary.hgl")
```

`load_netlist` also accepts a `GateLibrary` object instead of a path, and omitting the gate library makes HAL attempt auto-detection — convenient, but slow and not always correct, see [Gate Library](Gate-Library).

Note that the shell already runs `from hal_py import *` in addition to `import hal_py`, so both `hal_py.NetlistFactory` and a bare `NetlistFactory` work.

# A complete script

A typical batch script loads a netlist, runs an analysis, and writes results somewhere. Since nothing is preloaded, the script is responsible for the whole lifecycle:

```python
import hal_py

netlist = hal_py.NetlistFactory.load_hal_project("my_project")

ffs = netlist.get_gates(lambda g: g.get_type().has_property(hal_py.GateTypeProperty.ff))
print(f"{len(netlist.get_gates())} gates, {len(ffs)} flip-flops")

trav = hal_py.NetlistTraversalDecorator(netlist)
for ff in ffs:
    succs = trav.get_next_sequential_gates(ff, True, {hal_py.PinType.clock})
    print(ff.get_name(), "->", len(succs) if succs else 0)
```

Run it with:

```bash
./hal --python-script analyze.py
```

Passing your own parameters works through `--python-args`, which the plugin forwards to Python's `sys.argv`:

```python
import sys
project_dir = sys.argv[0]
netlist = hal_py.NetlistFactory.load_hal_project(project_dir)
```

```bash
./hal --python-script analyze.py --py-args "my_project"
```

# Using plugins

Plugins expose their Python bindings under `hal_plugins`, exactly as they do inside the GUI. Only plugins that were actually built are available, see [Building HAL](Building-HAL).

```python
from hal_plugins import dataflow

res = dataflow.analyze(dataflow.Configuration(netlist).with_flip_flops())
res.write_dot("dataflow/graph.dot")
```

This is the usual way to run an expensive analysis such as [dataflow analysis](Dataflow-Analysis) or [module identification](Module-Identification) on a cluster: prepare the project in the GUI, then run the heavy step headless over many netlists.

# Saving results

Modifications you make are only persisted if you write them back. To save a project you opened, use the `ProjectManager`:

```python
hal_py.ProjectManager.instance().serialize_project(netlist)
```

Alternatively, export the netlist through a [netlist writer](Netlist-Parsers-&-Writers), or write your own results to a file from Python. When running analyses that should leave no trace, start HAL with `--volatile-mode` so no `.hal` file is written at all, see [Starting HAL](Starting-HAL).

# Alternatives

- The **[Python Console](Python-Console-Widget)** and **[Python Editor](Python-Editor-Widget)** inside the GUI offer the same API with `netlist` and `gui` predefined, plus immediate visual feedback. Use these while exploring.
- The `hal_py` module can also be imported into a plain Python interpreter, provided the HAL library directory is on your `sys.path`. The plugin exists mainly to take care of that setup for you.

See [Using HAL](Using-HAL) for an introduction to the API itself, and [Core](Core) for the data model it exposes.

# See also

- [Starting HAL](Starting-HAL) — the command line options, including `--python`
- [Python Editor Widget](Python-Editor-Widget) — the same scripts, run inside the GUI
- [Core](Core) — the API a script has access to
