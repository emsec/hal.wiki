The **solve_fsm** plugin extracts the state transition graph of a finite state machine from a gate-level [netlist](Netlist). Given the flip-flops that form the state register and the combinational gates that compute the next state, it determines every state reachable from the initial state and the input condition under which each transition is taken. If you also name the nets that carry the FSM's outputs, it works out what the machine outputs in each state.

The plugin is **built by default**, see [Building HAL](Building-HAL). Its default mode calls the `z3` binary, which has to be installed; the brute force mode described below needs no external solver.

# Why this matters

Controllers are where a design's behavior is decided. A datapath tells you what operations exist; the FSM driving it tells you *when* they happen — the protocol, the handshake, the sequence of rounds, the condition that unlocks something. Recovering it usually tells you more about a design's purpose than anything else you can extract.

Synthesis leaves nothing of that structure behind. The states become bit patterns in a handful of flip-flops, encoded in whatever scheme the tool chose (binary, one-hot, gray), and the transitions become an undifferentiated cloud of combinational logic. This plugin reconstructs the state graph from that, which is the behavioral description the netlist was synthesized from in the first place.

FSM structure is also a target for obfuscation, so being able to recover it is what lets you evaluate such schemes, see [HAL in Academia](HAL-in-Academia).

# What you have to provide

The plugin does **not** find the FSM for you. You must supply two sets of gates:

- **state register** — the flip-flops holding the current state
- **transition logic** — the combinational gates computing the next state from the current state and the inputs

Identifying these is the reverse engineering work. Useful starting points: [dataflow analysis](Dataflow-Analysis) groups flip-flops into registers, and a state register is recognizable as a small register that feeds back into itself through combinational logic. The [FSM](FSM) example project walks you through isolating both sets into [modules](Module).

Every flip-flop of the state register has to be of a flip-flop gate type with exactly one data input. The solver uses the next-state function that the [gate library](Gate-Library) defines for that type, so synchronous control inputs such as a clock enable or a synchronous reset become part of the transition conditions. Asynchronous set and reset are not modeled; give the reset state as the initial state instead. At most 64 flip-flops are supported.

Optionally, you can also supply:

- **outputs** — the nets that carry the FSM's outputs, so that the solver evaluates them in every state
- **initial state** — the state the exploration starts from

# Usage

Everything the solver needs goes into a `solve_fsm.Configuration`, and `solve_fsm.solve_fsm` turns it into a `solve_fsm.StateTransitionGraph`:

```python
from hal_plugins import solve_fsm

state_reg = netlist.get_module_by_id(2).get_gates()
transition_logic = netlist.get_module_by_id(3).get_gates()

config = (
    solve_fsm.Configuration(netlist)
    .with_state_register(state_reg)
    .with_transition_logic(transition_logic)
)

graph = solve_fsm.solve_fsm(config)
```

Solving writes no files and prints nothing; rendering the result is a separate step, see [below](#rendering-the-result). On failure, `solve_fsm` returns `None` and logs the reason.

Each `with_...` method sets one field and returns the configuration, so calls can be chained. The fields can also be assigned directly, e.g., `config.timeout = 60000`.

| Field | Builder | Meaning | Default |
| --- | --- | --- | --- |
| `state_register` | `with_state_register` | Flip-flops forming the state register, least significant bit first | required |
| `transition_logic` | `with_transition_logic` | Combinational gates computing the next state | required |
| `outputs` | `with_outputs` | List of `(name, nets)` pairs, one per output, the first net providing the least significant bit | `[]`, no outputs computed |
| `initial_state` | `with_initial_state` | Dict from each state register flip-flop to its initial Boolean value | `{}`, the FSM starts in state 0 |
| `timeout` | `with_timeout` | Timeout of each SMT solver query in milliseconds | `600000` (10 minutes) |
| `brute_force` | `with_brute_force` | Enumerate all states instead of using the SMT solver | `False` |

## States and their encoding

A state is an integer. The first flip-flop of `state_register` provides its least significant bit, the second the next bit, and so on. The order of the list therefore decides how the states are numbered: the same FSM yields different numbers if you pass the flip-flops in a different order. If you take them from a module, they come in the order the module holds them, so sort the list yourself if you want a specific bit order.

## Initial state

The solver only explores states that are reachable from the initial state. If you do not provide one, it starts in state 0. If you do, it has to assign a value to every flip-flop of the state register, otherwise the run fails:

```python
config = config.with_initial_state({ff: False for ff in state_reg})
```

## Outputs

An output is given as a name and the list of nets that make it up, least significant bit first, so a single-bit output is a list holding one net. Outputs are described by nets rather than gates because an output need not have a gate of its own, as when a port is driven straight off a flip-flop.

```python
o0 = netlist.get_net_by_id(9)
o1 = netlist.get_net_by_id(10)

config = config.with_outputs([("OUTPUT_0", [o0]), ("OUTPUT_1", [o1])])
```

The solver evaluates every output in every reachable state. An output of a Moore machine depends only on the state, so its value in a state is a constant. An output of a Mealy machine also depends on the inputs, so its value still contains the input variables, which describes both kinds without splitting any transitions.

## SMT solver or brute force

By default, the solver asks an SMT solver for one successor of a state at a time, excluding those already found, until there are none left, and does so for every state it reaches. Its effort grows with the number of reachable states and transitions rather than with the size of the state space. It calls the `z3` binary, and a query that does not finish within `timeout` aborts the run.

`with_brute_force()` switches to enumerating every possible state and, for each, every combination of the inputs the next state depends on, then drops the states that are unreachable from the initial state. It needs no external solver and is faster for small FSMs, but its runtime doubles with every additional flip-flop and every additional input. Both modes return the same graph for the same configuration.

# Working with the result

A `StateTransitionGraph` holds the following:

| Attribute | Content |
| --- | --- |
| `transitions` | Dict from each reachable state to a dict from each successor state to the [Boolean function](Boolean-Function) under which that transition is taken |
| `outputs` | Dict from each reachable state to a list of `(name, function)` pairs, one per configured output in the configured order. Empty unless outputs were configured |
| `state_register` | The flip-flops of the state register, in the order that determines the encoding |
| `output_nets` | The configured outputs, as `(name, nets)` pairs |
| `netlist` | The netlist that implements the FSM |

`get_state_size()` returns the number of state bits.

```python
for state, successors in graph.transitions.items():
    for successor, condition in successors.items():
        print(f"{state} -> {successor} when {condition}")

for state, values in graph.outputs.items():
    for name, value in values:
        print(f"{state}: {name} = {value}")
```

The variables in these functions stand for the nets entering the transition or output logic, named `net_<ID>` after the net **ID** rather than the net's name. The text representation below resolves them for you.

## Rendering the result

`to_string()` returns the full graph as text, and `write_txt(file_path)` writes the same text to a file. Nothing is truncated. The text starts with a legend that maps each state bit to its flip-flop, each output to its nets, and every net variable appearing in a function to the net it stands for, followed by one block per state with its outputs and its outgoing transitions:

```
FSM with 2 state bits and 4 reachable states

state register (least significant bit first):
  bit 0: 'U7' with ID 7
  bit 1: 'U9' with ID 9

outputs (least significant bit first):
  OUTPUT_0: 'OUTPUT_0' with ID 9
  OUTPUT_1: 'OUTPUT_1' with ID 10

nets referenced in the Boolean functions below:
  net_25: 'net_25' with ID 25
  net_26: 'net_26' with ID 26
  ...

state 0
  outputs:
    OUTPUT_0 = 0
    OUTPUT_1 = 0
  transitions:
    to 1 if ((net_25 | net_27) | ((! net_28) | net_29))
    to 2 if (((! net_25) & net_26) & ((! net_29) & ((! net_27) & net_28)))
    to 3 if (((! net_25) & (! net_26)) & ((! net_29) & ((! net_27) & net_28)))
```

`generate_dot_graph(graph_path="", max_condition_length=128, base=10)` renders the graph in the DOT format and returns it as a string. Each state becomes a node, labeled with its outputs if any were configured, and each transition becomes an edge labeled with its condition. If `graph_path` is set, the graph is also written to that file. `max_condition_length` caps the number of characters printed per function, to keep long conditions from making the graph unreadable.

All three take a `base` in which states and output values are printed: `10` by default or `2`, which shows the individual state bits. Any other base fails.

You can view the DOT file with the [dot viewer](dot-graph-viewer) plugin, which also lets you inspect the transitions interactively:

```python
from hal_plugins import dot_viewer

graph.generate_dot_graph("fsm.dot")
dot_viewer.load_dot_file("fsm.dot", "solve_fsm")
```

Or convert it outside of HAL:

```bash
dot -Tpng -ofsm.png fsm.dot
```

# Practical notes

- **Get the transition logic right.** The solver expands each flip-flop's next-state function backwards through the transition logic and stops at the first net that is driven from outside it. Every such net becomes an input of the FSM. Leaving out a gate that belongs to the FSM turns its output into a free input, so the solver can report transitions the hardware never takes. Gates that do not feed the next state have no effect, while gates further upstream move the boundary back, so the conditions are expressed over the signals those gates read.
- **Watch the state count.** A wide register may have far more reachable states than you can read in a graph. If you get hundreds of states, consider whether you found a state register or a counter.
- **Unreachable states are informative.** Only states reachable from the initial state appear in the result. Compare `len(graph.transitions)` to `2 ** graph.get_state_size()` to see how much of the encoding space goes unused. Those encodings are dead code — or, in an obfuscated design, deliberately planted decoys. To see what the transition logic does from such a state, run again with it as the initial state.
- **Keep conditions intact for the dot viewer.** The viewer parses an edge's label to solve its condition. A label cut short by `max_condition_length` cannot be solved, so raise the limit if you want to use the viewer's transition inspection, and use `to_string()` for reading long conditions.

# See also

- [FSM](FSM) — the example project demonstrating this plugin end to end
- [Dataflow Analysis](Dataflow-Analysis) — recovering the register candidates to feed in
- [Boolean Function](Boolean-Function) — the representation used for transition conditions and outputs
- [Dot Viewer](dot-graph-viewer) — viewing and inspecting the resulting graph inside HAL
