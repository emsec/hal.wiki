The _FSM_ [example project](Example-Projects) is the smallest netlist shipped with HAL and the recommended starting point. It is small enough to display completely in the [graph view](Graph-View) and to understand gate by gate, which makes it a good playground for getting used to the GUI and the Python API before moving on to designs where manual inspection stops working.

# The Circuit

The netlist implements a stand-alone finite state machine with 21 gates and 27 nets, built from HAL's `example_library`:

| | |
| --- | --- |
| Inputs | `CLK`, `INPUT_0` … `INPUT_4` |
| Outputs | `OUTPUT_0`, `OUTPUT_1` |
| State register | 2 flip-flops (`FFR`) |
| Transition logic | 4× `LUT6`, 1× `LUT2`, 1× `LUT1` |
| Output logic | 2× `MUX` |

Unlike a netlist recovered from real hardware, this project already has its hierarchy annotated. The [Modules Widget](Module-Widget) shows the three functional blocks of the FSM as separate [modules](Module):

- `FSM_STATE_REG` (ID 2) — the state register
- `FSM_TRANSITION_LOGIC` (ID 3) — the next-state logic
- `FSM_OUTPUT_LOGIC` (ID 4) — the output logic

This is exactly the structure you would have to recover yourself in a real analysis, and it is what the FSM solver needs as input.

# Included Scripts

The project ships with two scripts in its `py/` folder, available from the [Python Editor](Python-Editor-Widget):

**`gate_info.py`** prints the [Boolean functions](Boolean-Function) of all LUTs in the netlist together with their gate IDs and types. A good first look at what HAL knows about each gate:

```python
for gate in netlist.get_gates():
    if "LUT" in gate.type.name:
        print("{} (id {}, type {})".format(gate.name, gate.id, gate.type.name))
        print("  {}-to-{} LUT".format(len(gate.type.input_pins), len(gate.type.output_pins)))
        boolean_functions = gate.boolean_functions
        for name in boolean_functions:
            print("  {}: {}".format(name, boolean_functions[name]))
        print("")
```

**`fsm.py`** runs the `solve_fsm` plugin on the state register and transition logic modules and writes the resulting state transition graph to `fsm.dot` in the project directory:

```python
from hal_plugins import solve_fsm

fsm_state_register_gates = netlist.get_module_by_id(2).get_gates()
fsm_transition_logic_gates = netlist.get_module_by_id(3).get_gates()

res = solve_fsm.solve_fsm(
    netlist,
    fsm_state_register_gates,
    fsm_transition_logic_gates,
    dict(),
    hal_py.ProjectManager.instance().get_project_directory().get_canonical_path() / "fsm.dot",
)
```

The solver symbolically explores the transition logic and determines, for every reachable state, which input assignments lead to which successor state. The result is the state transition graph of the FSM — the behavioral description that the netlist was synthesized from.

You can view the resulting graph with the [dot viewer](dot-graph-viewer) plugin, or convert it outside of HAL:

```bash
dot -Tpng -ofsm.png fsm.dot
```

![FSM State Graph](https://github.com/emsec/hal/blob/master/wiki_images/examples/fsm.png)

# Things to Try

- Select a `LUT6` in the [graph view](Graph-View) and look at its Boolean function in the [Selection Details Widget](Selection-Details-Widget).
- Follow a net from an input port through the transition logic into the state register using the [cone view](Graph-View#cone-view).
- Delete the module hierarchy and try to recover the state register yourself — this is what analyzing an unknown FSM actually looks like.

*A full step-by-step tutorial for this project is still work in progress.*
