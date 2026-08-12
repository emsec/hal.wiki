This page walks you through your first session with HAL: getting a netlist into HAL, finding your way around the [GUI](GUI), and running your first Python commands on the netlist. It assumes you have [built](Building-HAL) HAL and know how to [start](Starting-HAL) it.

If you want to skip ahead and just look at something interesting, import one of the [example projects](Example-Projects) — they are ready-made HAL projects that need no setup beyond a few clicks.

# HAL Projects

HAL never works on a netlist file directly. Instead, it always operates on a **project**: a directory that holds the netlist together with everything you produce while analyzing it — your [views](View), [groupings](Grouping), module colors, comments, Python scripts, and the log.

This matters because reverse engineering is incremental. The knowledge you build up about a design (this register is the key, these gates form a round function, this module is the controller) lives in the project, not in the original netlist file. Projects can be exported and shared, which is exactly how the [example projects](Example-Projects) are distributed.

There are three ways to get started:

| You have | Do this |
| --- | --- |
| A netlist file (`.v`, `.vhd`, ...) | [Import Netlist](#import-netlist) — creates a new project |
| A zipped HAL project (`.zip`) | [Import Project](#import-project) — unpacks and opens it |
| A project directory you created earlier | *File > Open Project* |

# Import Netlist

Choose *File > Import Netlist* and select your netlist file. HAL currently ships parsers for structural **Verilog** and **VHDL**; the file dialog only offers the formats for which a [netlist parser](Netlist-Parsers-&-Writers) is available in your build.

HAL then shows the **Netlist Import** dialog, which asks for three things:

**Project directory.** Where the new project should be created. HAL suggests a directory next to your netlist file, named after it.

**Gate library.** This is the important one. A netlist is nothing but instances of cells (`INV_X1`, `LUT6`, `FDRE`, ...) — without a [gate library](Gate-Library), HAL has no idea what any of them *do*. The gate library defines each [gate type](Gate-Type), its pins, and its Boolean function, and it is what makes analysis possible in the first place. Pick the library matching the technology your netlist was synthesized for; HAL's [built-in libraries](Gate-Library-Files) are offered in the selection. If your netlist uses a library that HAL does not know yet, you will need to provide one — either a `liberty` file from your vendor or a hand-written [HGL file](Creating-a-Gate-Library).

**Two checkboxes.** *Move imported netlist into project directory* and *Copy gate library into project directory*. Enabling both makes the project self-contained, which is what you want if you ever plan to move or share it.

Confirm with *OK* and HAL parses the netlist. Depending on its size this may take a moment; the [Log Widget](Log-Widget) shows the progress and reports any parsing problems.

> If parsing fails with errors about unknown gate types, you almost certainly picked the wrong gate library.

# Import Project

Example projects and projects shared by others come as zipped HAL projects. Choose *File > Import Project* and fill in:

- **Zipped HAL project file** — the `.zip` archive, e.g. `hal/examples/crypto_trojan.zip`
- **Decompress in directory** — where to unpack it
- **Decompressed HAL project name** — the name of the resulting project directory

HAL extracts the archive and opens the project immediately. To share a project of your own the other way round, use *File > Export Project*.

# What Is in a Project Directory

Knowing the layout is useful once you start scripting or want to inspect things outside of HAL:

| File / directory | Content |
| --- | --- |
| `.project.json` | The project manifest — which netlist and gate library belong to this project |
| `<name>.hal` | The netlist itself, in HAL's own JSON-based serialization format |
| `<name>.log` | The HAL log of this project |
| `py/` | Python scripts belonging to the project; scripts here show up in the [Python Editor](Python-Editor-Widget) |
| `views.json` | Your saved [views](View) |
| `groupings.json`, `groupingcolor.json` | Your [groupings](Grouping) and their colors |
| `modulecolor.json` | Colors assigned to [modules](Module) |
| `comments.json` | Comments you attached to netlist elements |
| `simulator.json` | [Simulation](Netlist-Simulator-and-Waveform-Viewer) settings and results |
| `<library>.hgl` *(optional)* | The [gate library](Gate-Library), if you asked HAL to copy it into the project on import |

The gate library is the one optional entry: if you left the *Copy gate library into project directory* checkbox unticked, `.project.json` instead points at the library wherever it lives on your machine. That is fine locally, but it means the project is not self-contained — move it to another machine and it will no longer open.

Exporting a project handles this for you: **an exported `.zip` always contains the gate library**, even if the project directory itself did not. On export HAL copies the library into the archive and rewrites the manifest to point at it, so a project you receive from someone else — including the [example projects](Example-Projects) — always brings its own gate library.

# The Top Module

Before looking at the GUI, one concept is worth knowing, because it shows up everywhere.

HAL groups gates into [modules](Module), which can be nested to form a hierarchy. Every netlist has exactly one module at the root of that hierarchy: the **top module**. It is created together with the netlist, it always has ID 1, and it contains every gate of the design — either directly or inside one of its submodules. It cannot be deleted, and its pins are the external inputs and outputs of the design.

Right after importing a netlist recovered from hardware, the top module is *all* there is: every gate sits directly in it and there are no submodules, because the original hierarchy did not survive synthesis. Building a meaningful hierarchy underneath the top module — this group of flip-flops is a register, these gates are a round function — is a large part of what reverse engineering with HAL consists of.

```python
top_module = netlist.get_top_module()

print(top_module.get_name())          # "top_module" by default
print(len(top_module.get_gates()))    # gates directly inside it
print(len(top_module.get_submodules()))  # 0 in a freshly imported flat netlist
```

# First Look Around the GUI

When a project is open, you are looking at the following (see [GUI](GUI) for the full tour):

- The **[Graph View](Graph-View)** in the center draws the part of the netlist you are currently looking at. Do **not** start by rendering the whole netlist of a large design — laying out tens of thousands of gates takes a long time and tells you very little. Start from the module hierarchy or from a single gate and expand outwards using the [cone view](Graph-View#cone-view).
- The **[Modules Widget](Module-Widget)** shows the module hierarchy described above, starting at the top module.
- The **[Selection Details Widget](Selection-Details-Widget)** shows everything HAL knows about whatever you currently have selected — pins, connected nets, Boolean functions, properties, data entries.
- The **[Views Widget](Views-Widget)** and **[Groupings Widget](Groupings-Widget)** let you save the subsets of the netlist you are working on and mark elements you want to find again later.
- The **[Python Console](Python-Console-Widget)** and **[Python Editor](Python-Editor-Widget)** at the bottom operate on the very same netlist that the graph view displays. Anything you change there is reflected in the GUI immediately, and vice versa.
- The **[Log Widget](Log-Widget)** shows what HAL is doing.

Widgets can be toggled, rearranged, and detached — click and drag the buttons on the window borders.

A typical first pass through an unknown netlist looks like this: get an overview of the size and the gate types used, run [dataflow analysis](Dataflow-Analysis) to recover register structures, look at what those registers connect to, isolate an interesting part into its own [view](View), and start reasoning about its [Boolean functions](Boolean-Function).

# First Steps in Python

The [Python Console](Python-Console-Widget) gives you the full [Python API](https://emsec.github.io/hal/pydoc/) with two variables predefined:

- `netlist` — the currently loaded [netlist](Netlist)
- `gui` — the [GUI API](Python-GUI-API), for interacting with the current selection

`hal_py` is imported for you as well. Try the following:

**How big is this design?** `get_gates()` and `get_nets()` return plain lists, so `len()` tells you how many there are.

```python
gates = netlist.get_gates()
nets = netlist.get_nets()

print("gates:", len(gates))
print("nets:", len(nets))
```

**What is a single gate?** Every gate has an ID, a name, and a [gate type](Gate-Type). The gate type is what tells you what kind of cell it is.

```python
gate = netlist.get_gate_by_id(1)

print("id:  ", gate.get_id())
print("name:", gate.get_name())
print("type:", gate.get_type().get_name())
```

**What does it compute?** `get_boolean_functions()` returns a dictionary that maps each output pin name to the [Boolean function](Boolean-Function) driving it.

```python
functions = gate.get_boolean_functions()

for pin_name in functions:
    print(pin_name, "=", functions[pin_name])
```

**Which gate types are used, and how often?** Counting them is a good first look at an unknown design — a netlist dominated by flip-flops looks very different from one dominated by LUTs.

```python
counts = {}

for gate in netlist.get_gates():
    type_name = gate.get_type().get_name()
    if type_name in counts:
        counts[type_name] = counts[type_name] + 1
    else:
        counts[type_name] = 1

for type_name in counts:
    print(type_name, counts[type_name])
```

## Following Connections

To move through the netlist, you go from a gate to the [nets](Net) attached to it, and from those nets on to the next gates. A net does not just point at a gate, though — it points at a specific *pin* of that gate, and that pair is called an [endpoint](Endpoint).

```python
gate = netlist.get_gate_by_id(1)

for net in gate.get_fan_out_nets():
    print("net", net.get_name(), "leads to:")

    for endpoint in net.get_destinations():
        next_gate = endpoint.get_gate()
        print("   gate", next_gate.get_name(), "at pin", endpoint.get_pin().get_name())
```

`get_fan_out_nets()` gives you the nets leaving the gate, and `get_destinations()` gives you the endpoints those nets arrive at. The counterparts for the other direction are `get_fan_in_nets()` and `get_sources()`.

## Talking to the GUI

The `gui` variable connects your script to what you see on screen. Select a few gates in the [graph view](Graph-View), then run:

```python
selected_gates = gui.getSelectedGates()

for gate in selected_gates:
    print(gate.get_id(), gate.get_name())
```

It works the other way around as well — this selects a gate in the graph view from a script:

```python
gate = netlist.get_gate_by_id(42)
gui.select(gate)
```

Scripts that you want to keep should go into the [Python Editor](Python-Editor-Widget) — it saves them into the `py/` folder of the project, so they travel with it.

# IDs

Every [gate](Gate), [net](Net), [module](Module), and [grouping](Grouping) in a netlist carries a numeric **ID**. IDs are how you address netlist elements from Python and how HAL refers to them internally:

```python
gate   = netlist.get_gate_by_id(13)
net    = netlist.get_net_by_id(37)
module = netlist.get_module_by_id(2)
```

A few properties are worth knowing:

- IDs are unique **per element type**, not globally. A gate with ID 5 and a net with ID 5 can coexist and have nothing to do with each other.
- IDs are **stable**: they are stored in the `.hal` file and stay the same across saving and reloading a project. This is what makes it safe to hardcode an ID in an analysis script.
- The **top module always has ID 1**, as described [above](#the-top-module).
- IDs of deleted elements may be reused for newly created elements.
- Names, in contrast, are neither unique nor guaranteed to be meaningful — in a netlist recovered from hardware, they are usually gone entirely. Prefer IDs when you need to refer to something unambiguously.

The GUI shows the ID of every element in the [Selection Details Widget](Selection-Details-Widget), which is the usual way to get from "this gate looks interesting" to a line of Python that operates on it.

# Saving Your Work

*File > Save HAL Project* writes the netlist and all associated data back into the project directory. HAL will remind you about unsaved changes when you close a project or export it, but it is worth saving regularly — especially before running an expensive analysis.

To hand a project to someone else, use *File > Export Project*, which produces a single `.zip` archive that they can bring in via [Import Project](#import-project).

# Where to Go From Here

- Work through the [example projects](Example-Projects) — the fastest way to see real analyses.
- Read up on the data model you have been poking at: [netlist](Netlist), [gate](Gate), [net](Net), [module](Module), [gate type](Gate-Type), [Boolean function](Boolean-Function).
- Explore the [GUI](GUI) documentation for the details of each widget.
- Browse the [provided plugins](Provided-Plugins) to see which analyses are available out of the box.
