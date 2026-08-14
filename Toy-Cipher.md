The _Toy Cipher_ [example project](Example-Projects) is a small — and deliberately insecure — block cipher implementation. It is the first example project that is too large to understand by staring at the [graph view](Graph-View), which makes it the right place to introduce the two techniques you will reach for most often on real designs: [dataflow analysis](Dataflow-Analysis) to recover register structure, and [simulation](Netlist-Simulator-and-Waveform-Viewer) to observe the circuit in action.

**Requirements**

| Requirement | Type | Needed for | Availability |
| --- | --- | --- | --- |
| `dataflow` | plugin | recovering the register structure | opt-in |
| `netlist_simulator_controller` | plugin | simulating the circuit | opt-in |
| [Verilator](https://www.veripool.org/verilator/) | dependency | compiling the simulation model | must be installed |

Neither plugin is built by default. Rebuild HAL with `-DBUILD_ALL_PLUGINS=ON` and activate both in the [Plugin Manager](Plugin-Management) (main menu > Utilities). See [Building HAL](Building-HAL).

# The circuit

The design (`CIPHER`) was synthesized for a Xilinx FPGA and comprises 135 gates and 169 nets using the Xilinx UNISIM gate library:

- **Inputs** — `CLK`, `START`, `KEY` (16 bit), `PLAINTEXT` (16 bit)
- **Outputs** — `DONE`, `OUTPUT` (16 bit)
- **Sequential logic** — 24× `FDRE`
- **Combinational logic** — 35× `LUT4`, 18× `LUT2`, 3× `LUT3`, 1× `LUT1`
- **I/O and clocking** — 34× `IBUF`, 17× `OBUF`, 1× `BUFG`

The interface tells you the shape of the design — a 16-bit key, a 16-bit plaintext, a start signal, and a done signal indicate a multi-cycle, round-based cipher. What it does internally is what the analysis is for. Note that the netlist is flat: everything sits in the `top_module`, and the 24 flip-flops are individual gates with no indication of which of them belong together.

# Recovering the registers

The `py/dataflow.py` script runs [DANA](Dataflow-Analysis) on the netlist:

```python
from hal_plugins import dataflow

config = dataflow.Configuration(netlist)
config = config.with_flip_flops()

res = dataflow.analyze(config)
res.create_modules()
```

Dataflow analysis groups the individual flip-flops into candidate multi-bit registers based on how they are connected and controlled, and `create_modules()` writes each recovered register back into the netlist as a [module](Module). Afterwards, the [Modules Widget](Module-Widget) shows a structure where there was none before — and the [graph view](Graph-View) becomes readable, because you can now fold whole registers into single boxes instead of looking at 24 loose flip-flops.

This step is worth internalizing: on a real design, recovering the register structure is one of the steps that turns a sea of gates into something with recognizable datapaths — usually an early one, since most later analyses are easier once you can reason about registers rather than individual flip-flops.

Dataflow analysis can also be run from the GUI via main menu > Plugins > dataflow, which exposes the same configuration options in a dialog.

# Simulating the cipher

The `py/simulation.py` script sets up a full simulation of the design using the [netlist simulator](Netlist-Simulator-and-Waveform-Viewer) with the Verilator engine. In outline, it:

1. creates a simulation controller and a `verilator` simulation engine, and adds all gates of the netlist to it,
2. defines `CLK` as a clock with a period of 1000 time units,
3. pins the global GND and VCC nets to constant `0` and `1`,
4. drives the design through five phases of 30 clock periods each — idle, one encryption with an all-zero key, idle, one encryption with an all-ones key, idle — by toggling `START`,
5. runs the simulation and collects the results,
6. registers `KEY`, `PLAINTEXT`, `CIPHERTEXT`, `START`, `CLK`, and `DONE` as waveform groups so they show up as multi-bit signals in the waveform viewer.

The interesting part is what you do with the result. Because you simulated with two different keys on the same plaintext, you can compare the two runs, see how many cycles pass between `START` and `DONE` (this is your round count), and watch the intermediate registers recovered in the previous step change round by round. Combining dataflow analysis and simulation like this — recover a register, then watch what it holds over time — is the standard way to identify the state, key schedule, and round function of an unknown cipher.

*A full step-by-step tutorial for this project is still work in progress.*
