The **netlist utilities** are a collection of free functions that operate on a [netlist](Netlist). They live in the `hal_py.NetlistUtils` submodule and, unlike the [decorators](Decorators), are called directly without instantiating anything.

```python
from hal_py import NetlistUtils
```

> **This module is being phased out.** Netlist utilities predate HAL's [decorators](Decorators), and their functionality is progressively moving there: netlist traversal to the `NetlistTraversalDecorator`, Boolean function extraction and subgraph copying to the `SubgraphNetlistDecorator`, and netlist modification to the `NetlistModificationDecorator`. Cleanup passes have moved to the [netlist preprocessing](Netlist-Preprocessing) plugin. Prefer those for new code — only the functions documented below remain the recommended way to do their respective job.

The functions that remain here are worth knowing, because they implement structure detection that is tedious and error-prone to write by hand.

# Path and connectivity

## get_path *(deprecated)*
> **Deprecated.** Despite the name it never returned a path: it returns every gate of the cone, over every branch of a fan-out, stopping at gates whose [gate type](Gate-Type) carries one of the given properties. Use `NetlistTraversalDecorator.get_gates` with the negated condition, which says exactly that, see [Decorators](Decorators#get_gates--the-traversal-underneath):

```python
trav = hal_py.NetlistTraversalDecorator(netlist)
stop = {hal_py.GateTypeProperty.ff, hal_py.GateTypeProperty.ram}
reached = trav.get_gates(gate, hal_py.TraversalDirection.forward,
                         lambda g: not any(g.get_type().has_property(p) for p in stop),
                         hal_py.TraversalStop.at_mismatch)
```

For repeated calls over many gates, create a [traversal cache](Decorators#caching-repeated-traversals) instead of passing a dict around.

## get_shortest_path *(deprecated)*
> **Deprecated.** All three shapes — gate to gate, gate to [module](Module), module to module — now live on `NetlistTraversalDecorator.get_shortest_path`, which additionally accepts endpoint filters, so a path can be forbidden from running through clock or reset logic. See [Decorators](Decorators#get_shortest_path-and-get_shortest_path_distance).

It remains the fastest way to answer "is there any connection between these two parts of the design at all?" — the question you ask, for example, when checking whether a key register can influence an output it should never reach, as in the [Crypto Trojan](Crypto-Trojan) example.

## get_nets_at_pins
Get the nets connected to a specific subset of a gate's pins. Convenient when you want, say, only the data inputs of a wide gate and not its control pins.

```python
nets = NetlistUtils.get_nets_at_pins(gate, data_pins)
```

# Structure detection

## get_gate_chain and get_complex_gate_chain *(moved)*
> **Moved** to the `NetlistTraversalDecorator`, where the rest of the traversal lives — see [Decorators](Decorators#get_gate_chain-and-get_complex_gate_chain). The functionality is unchanged.

## get_common_inputs
Given a set of gates, return the nets that feed at least `threshold` of them. Shared inputs across a group of gates typically indicate a shared control signal — a clock enable, a select line, a round constant — and hence that the gates belong together. This makes it a cheap way to test whether a candidate group of gates really forms one functional unit.

```python
shared = NetlistUtils.get_common_inputs(gates, threshold=len(gates) // 2)
```

## get_ff_dependency_matrix *(deprecated)*
> **Deprecated.** Use `boolean_influence.get_ff_dependency_matrix` from the [Boolean influence](Boolean-Influence) plugin, which computes the same matrix and can additionally weight each dependency by how strongly one flip-flop influences the other:

```python
from hal_plugins import boolean_influence
mapping, matrix = boolean_influence.get_ff_dependency_matrix(netlist, False)   # True to weight by influence
```

This is the representation that register-grouping techniques such as [dataflow analysis](Dataflow-Analysis) build on, and it is also the most convenient way to hand a netlist's register structure to external graph or clustering tools.

# See also

- [Decorators](Decorators) — netlist traversal, subgraph Boolean functions, and netlist modification
- [Netlist Preprocessing](Netlist-Preprocessing) — cleanup passes such as buffer removal and unused LUT input removal, which are worth running on a freshly imported netlist before any structural analysis
