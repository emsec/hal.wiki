The **netlist utilities** are a collection of free functions that operate on a [netlist](Netlist). They live in the `hal_py.NetlistUtils` submodule and, unlike the [decorators](Decorators), are called directly without instantiating anything.

```python
from hal_py import NetlistUtils
```

> **This module is being phased out.** Netlist utilities predate HAL's [decorators](Decorators), and their functionality is progressively moving there: netlist traversal to the `NetlistTraversalDecorator`, Boolean function extraction and subgraph copying to the `SubgraphNetlistDecorator`, and netlist modification to the `NetlistModificationDecorator`. Cleanup passes have moved to the [netlist preprocessing](Netlist-Preprocessing) plugin. Prefer those for new code — only the functions documented below remain the recommended way to do their respective job.

The functions that remain here are worth knowing, because they implement structure detection that is tedious and error-prone to write by hand.

# Path and connectivity

## get_path
Starting from a gate or net, traverse the netlist and return the gates reached, stopping at gates whose [gate type](Gate-Type) carries one of the given `GateTypeProperty` values. Unlike a traversal that always stops at sequential gates, you decide what counts as a boundary — flip-flops, RAMs, DSP blocks, or IO cells.

```python
stop = {hal_py.GateTypeProperty.ff, hal_py.GateTypeProperty.ram}
reached = NetlistUtils.get_path(gate, True, stop)
```

An overload takes a `cache` dict as an additional argument. Pass the same cache across repeated calls to avoid re-exploring the same logic cones, which makes a large difference when calling this for many gates on a real design.

```python
cache = {}
for g in gates:
    reached = NetlistUtils.get_path(g, True, stop, cache)
```

## get_shortest_path
Compute the shortest path between two gates, between a gate and a [module](Module), or between two modules, and return the gates along it. For gate-to-gate, `search_both_directions` additionally searches against the signal direction.

```python
path = NetlistUtils.get_shortest_path(start_gate, end_gate)
```

This is often the fastest way to answer "is there any connection between these two parts of the design at all?" — the question you ask, for example, when checking whether a key register can influence an output it should never reach, as in the [Crypto Trojan](Crypto-Trojan) example.

If you need to constrain *how* the path may run — for instance excluding paths through clock or reset logic — use `NetlistTraversalDecorator.get_shortest_path` instead, which accepts endpoint filters, see [Decorators](Decorators).

## get_nets_at_pins
Get the nets connected to a specific subset of a gate's pins. Convenient when you want, say, only the data inputs of a wide gate and not its control pins.

```python
nets = NetlistUtils.get_nets_at_pins(gate, data_pins)
```

# Structure detection

## get_gate_chain
Starting from a gate, follow a chain of identically-typed gates connected through the specified input and output pins, and return all gates in that chain. Carry chains and shift registers are the classic targets: finding them is a strong signal about word-level structure, since a carry chain implies an adder and its ordering reveals the bit order of the operands.

```python
chain = NetlistUtils.get_gate_chain(start_gate)                       # any pins
chain = NetlistUtils.get_gate_chain(start_gate, [ci_pin], [co_pin])   # via specific pins
```

An optional `filter` further restricts which gates may be part of the chain.

## get_complex_gate_chain
The same idea for chains built from a repeating *sequence* of gate types rather than a single type — for example a chain alternating between a LUT and a carry gate, as produced by FPGA synthesis for arithmetic. You provide the expected list of gate types in `chain_types` along with the input and output pins connecting consecutive elements.

```python
chain = NetlistUtils.get_complex_gate_chain(start_gate, chain_types, input_pins, output_pins)
```

## get_common_inputs
Given a set of gates, return the nets that feed at least `threshold` of them. Shared inputs across a group of gates typically indicate a shared control signal — a clock enable, a select line, a round constant — and hence that the gates belong together. This makes it a cheap way to test whether a candidate group of gates really forms one functional unit.

```python
shared = NetlistUtils.get_common_inputs(gates, threshold=len(gates) // 2)
```

## get_ff_dependency_matrix
Compute the dependency matrix of all flip-flops in the netlist: which flip-flop feeds which other flip-flop through combinational logic. Returns a pair of the mapping from matrix index to gate and the matrix itself.

This is the representation that register-grouping techniques such as [dataflow analysis](Dataflow-Analysis) build on, and it is also the most convenient way to hand a netlist's register structure to external graph or clustering tools.

```python
mapping, matrix = NetlistUtils.get_ff_dependency_matrix(netlist)
```

# See also

- [Decorators](Decorators) — netlist traversal, subgraph Boolean functions, and netlist modification
- [Netlist Preprocessing](Netlist-Preprocessing) — cleanup passes such as buffer removal and unused LUT input removal, which are worth running on a freshly imported netlist before any structural analysis
