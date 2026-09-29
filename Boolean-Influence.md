The **boolean_influence** plugin measures how much each input of a [Boolean function](Boolean-Function) affects its output. For every variable it computes a value between 0 and 1: the probability that flipping that variable alone flips the output, averaged over the input space.

> This plugin is **not built by default**. Rebuild HAL with `-DBUILD_ALL_PLUGINS=ON` or `-DPL_BOOLEAN_INFLUENCE=ON`, see [Building HAL](Building-HAL).

# Why this matters

Structural connectivity overstates what a circuit actually depends on. A gate may be physically wired to twenty inputs while its output is, in practice, decided by two of them — the rest are enables that are almost always constant, or bits whose effect is drowned out. Structure cannot tell these apart; Boolean influence can.

This is what makes it useful for finding *asymmetries*. In cryptographic hardware, for example, a well-designed round function has near-uniform influence across its input bits, so a bit that stands out is a strong hint about where key material or control logic enters. Influence values are also a natural feature vector for grouping gates that behave alike, which is how the plugin is used inside larger analyses.

Because the influence of a variable is a property of *behavior* rather than of wiring, it survives resynthesis, technology mapping, and most structural obfuscation.

# Usage

```python
from hal_plugins import boolean_influence

influences = boolean_influence.get_boolean_influence(bf)
for variable, value in sorted(influences.items(), key=lambda kv: -kv[1]):
    print(f"{variable}: {value:.3f}")
```

The plugin offers three levels of entry point.

## On a Boolean function

`get_boolean_influence(bf, num_evaluations=32000)` computes the influence of every variable in a [Boolean function](Boolean-Function). The result is a dict from variable name to influence value, or `None` on failure.

Two variants exist that differ only in the internal representation used for evaluation — `get_boolean_influence_with_hal_boolean_function_class` and `get_boolean_influence_with_z3_expr`. They compute the same quantity; which is faster depends on the function.

## On a gate

`get_boolean_influences_of_gate(gate, num_evaluations=32000)` computes the influence of each input of a single [gate](Gate) on its output.

## On a subcircuit

`get_boolean_influences_of_subcircuit(gates, start_net, num_evaluations=32000)` is usually what you want. It reconstructs the function driving `start_net` from the given gates and returns the influence of each *net* entering that subcircuit — so the result is expressed in terms of the netlist rather than in terms of pin names.

```python
influences = boolean_influence.get_boolean_influences_of_subcircuit(
    module.get_gates(), output_net)
```

# Approximate and deterministic modes

By default the plugin **estimates** influence by sampling: it evaluates the function `num_evaluations` times per variable and counts how often flipping that variable changes the output. This is fast and scales to functions that are far too large to analyze exhaustively, at the cost of the result being an approximation — small differences between two variables may be sampling noise rather than real.

Each entry point has a `_deterministic` counterpart that computes the exact value instead:

- `get_boolean_influence_deterministic(bf)`
- `get_boolean_influences_of_gate_deterministic(...)`
- `get_boolean_influences_of_subcircuit_deterministic(...)`

Use the deterministic variants on small functions where exactness matters, and the sampling variants everywhere else. Raising `num_evaluations` narrows the error at proportional cost.

# Flip-Flop dependency matrix

`get_ff_dependency_matrix(netlist, with_boolean_influence)` computes which flip-flop depends on which other flip-flop across the whole netlist. With `with_boolean_influence=False` this is plain structural reachability; with `True`, each dependency is weighted by its Boolean influence.

The weighted version is the more informative one: it distinguishes a flip-flop that genuinely drives another from one that is merely connected to it through logic that almost never propagates the change. This matrix is the input representation used by register-grouping techniques such as [dataflow analysis](Dataflow-Analysis).

# Practical notes

- **Start on a subcircuit, not the netlist.** Influence is computed per function; running it over an entire design means reconstructing a great many functions.
- **Compare, do not read absolutely.** A single influence value in isolation says little. What is informative is one variable standing out against its peers.
- **Mind the sampling error** before concluding that two nearly equal values differ.

# See also

- [Boolean Function](Boolean-Function) — the representation this operates on
- [Decorators](Decorators) — the `SubgraphNetlistDecorator` used to build subcircuit functions
- [Dataflow Analysis](Dataflow-Analysis) — consumer of the flip-flop dependency matrix
- [HAWKEYE](HAWKEYE) — locating cryptographic primitives, a related behavioral analysis
