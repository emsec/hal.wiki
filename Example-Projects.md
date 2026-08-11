HAL comes with a set of example projects that are the fastest way to get a feel for the tool — they are real netlists with the analysis already set up, so you can start looking at something interesting within a minute of opening HAL.

All of these projects can be found in `hal/examples`.
Each project is provided as a zipped HAL project file, which can be [imported](Using-HAL#import-project) into the HAL [GUI](GUI) via *File > Import Project*.
Every project ships with one or more Python scripts in its `py/` folder that are available from the [Python Editor](Python-Editor-Widget) as soon as the project is open.

# Overview

| Project | Size | Gate library | What you learn | Required plugins |
| --- | --- | --- | --- | --- |
| [FSM](FSM) | 21 gates, 27 nets | `example_library` | GUI basics, Python scripting, FSM reverse engineering | `solve_fsm` (default) |
| [Simple ALU](Simple-ALU) | 45 gates, 77 nets | Xilinx UNISIM | [Boolean functions](Boolean-Function), subgraph function extraction, SMT solving | `z3_utils` (default) |
| [Toy Cipher](Toy-Cipher) | 135 gates, 169 nets | Xilinx UNISIM | [Dataflow analysis](Dataflow-Analysis), [netlist simulation](Netlist-Simulator-and-Waveform-Viewer) | `dataflow`, `simulator` (opt-in) |
| [UART](UART) | 407 gates, 409 nets | `example_library` | Navigating a realistic protocol core | — |
| [Crypto Trojan](Crypto-Trojan) | 10,526 gates, 11,441 nets | LSI 10K | Locating a hardware Trojan in an AES core | `dataflow` (opt-in) |

If a plugin marked *opt-in* is missing, HAL was built without it — rebuild with `-DBUILD_ALL_PLUGINS=ON`, see [Building HAL](Building-HAL). Plugins additionally need to be activated in the [Plugin Manager](Plugin-Management) (main menu > Utilities), which requires a restart of HAL.

# Suggested Order

If you are new to HAL, we recommend working through them in this order:

1. **[FSM](FSM)** — small enough to display in full and to understand gate by gate. Good for getting used to the [graph view](Graph-View), the [module hierarchy](Module-Widget), and the [Python console](Python-Console-Widget).
2. **[Simple ALU](Simple-ALU)** — introduces the part of HAL that makes it more than a graph viewer: reconstructing the [Boolean function](Boolean-Function) of a subcircuit and proving what it computes using an SMT solver.
3. **[Toy Cipher](Toy-Cipher)** — a design large enough that manual inspection stops working. Introduces [dataflow analysis](Dataflow-Analysis) to recover registers, and [simulation](Netlist-Simulator-and-Waveform-Viewer) to observe the circuit in action.
4. **[UART](UART)** — a realistic circuit with a known specification, useful for practicing on your own.
5. **[Crypto Trojan](Crypto-Trojan)** — a full case study on a design of realistic size, combining several of the techniques above.

# Project Descriptions

* [FSM](FSM) - (WIP) A stand-alone FSM implementation that introduces you to the HAL GUI, Python scripting, and FSM reverse engineering.
* [Simple ALU](Simple-ALU) - An extremely simple 8-bit ALU implementation with 2-bit opcode that gets you started with Boolean function analysis and SMT solving.
* [Toy Cipher](Toy-Cipher) - (WIP) A small (insecure) cipher implementation that gets you started with dataflow analysis and netlist simulation.
* [UART](UART) - (WIP) A UART core that receives and echoes back 64 bit of data.
* [Crypto Trojan](Crypto-Trojan) - A case study on how to isolate a hardware Trojan within an AES encryption netlist.
