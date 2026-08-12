The **bitorder_propagation** plugin recovers the bit order of [module pin groups](Module#managing-pin-groups) by propagating known orderings through the [netlist](Netlist). Given one pin group whose bit order you know, it determines the order of connected pin groups whose order you do not.

> This plugin is **not built by default**. Rebuild HAL with `-DBUILD_ALL_PLUGINS=ON` or `-DPL_BITORDER_PROPAGATION=ON`, see [Building HAL](Building-HAL).

# Why this matters

Recovering a register tells you that 32 flip-flops belong together. It does not tell you *which one is bit 0*.

That missing piece blocks everything word-level. A 32-bit value read in the wrong bit order is a different number; a comparison against a constant becomes meaningless; an SMT check against a model of an adder fails even though the circuit is an adder. Any analysis that treats a group of nets as an integer — [module identification](Module-Identification), equivalence checks against a reference implementation, interpreting simulation output — silently produces wrong results if the bit order is wrong.

Synthesis does not preserve this information. Bit indices live in signal names, and those are exactly what gets destroyed. So the order has to be reconstructed from circuit structure: carry chains run from least to most significant bit, shift registers step one position per stage, and a comparison against a constant only works out for one assignment.

The insight this plugin builds on is that bit order **propagates**. Once you know the order at one point, the connectivity of the design carries it to everything that point connects to. Establishing one anchor by hand can therefore resolve the order of many pin groups automatically.

# Prerequisites

The plugin operates on [module pin groups](Module#managing-pin-groups), not on loose nets. Before using it you need:

1. **Modules with pin groups.** [Dataflow analysis](Dataflow-Analysis) creates modules for recovered registers; the pins of those modules are what gets ordered.
2. **At least one known bit order** to start from — the anchor. This is the part you have to establish yourself, typically from a carry chain (see `get_gate_chain` in [Netlist Utilities](Netlist-Utilities)), from global inputs and outputs whose meaning is known, or from a design constant you recognize.

# Usage

Source and destination are identified by a `(module, pin group)` pair, or by a `(module ID, pin group name)` pair.

```python
from hal_plugins import bitorder_propagation

src = (known_module.get_id(), "A")
dst = (unknown_module.get_id(), "B")

known_orders = bitorder_propagation.propagate_bitorder(netlist, src, dst)
```

`propagate_bitorder` returns a dict mapping each `(module, pin group)` to a dict from [net](Net) to bit index — containing both the newly derived orders and the ones already known — or `None` on failure. Overloads accept lists of sources and destinations to resolve several groups in one run.

## Applying the result

Propagation computes the bit order but does not by itself rearrange anything. `reorder_module_pin_groups(ordered_module_pin_groups)` takes the returned mapping and reorders the actual pin groups in the netlist to match, returning `True` on success.

```python
bitorder_propagation.reorder_module_pin_groups(known_orders)
```

After this, the pin groups are in the correct order, and word-level tooling built on them — for example `BooleanFunctionDecorator.get_boolean_function_from(pin_group)`, see [Decorators](Decorators) — yields correct multi-bit variables.

## Further functions

`propagate_module_pingroup_bitorder(src, dst, enforce_continuous_bitorders=True)` is the lower-level entry point, taking the known indices directly as a mapping from nets to indices. Setting `enforce_continuous_bitorders=False` also permits orders with gaps, which is occasionally necessary when part of a bus is unused but generally worth leaving enabled, since a continuous order is a strong sanity check on the result.

`export_bitorder_propagation_information(...)` writes out the information collected during a run, which is useful for inspecting why a particular order was or was not derived.

# Practical notes

- **The anchor decides everything.** Propagation faithfully spreads whatever you give it, including a wrong order. Verify your starting point before trusting the output.
- **Check for continuity.** A derived order that is not continuous usually indicates that the anchor or the pin grouping is off, rather than a genuinely sparse bus.
- **Run it before word-level analysis**, not after. [Module identification](Module-Identification) benefits directly from correctly ordered operands.

# See also

- [Module](Module#managing-pin-groups) — pin groups and how they are managed
- [Dataflow Analysis](Dataflow-Analysis) — recovers the registers whose pins get ordered
- [Module Identification](Module-Identification) — the main consumer of correct bit orders
- [Netlist Utilities](Netlist-Utilities) — `get_gate_chain` for finding carry chains to anchor on
