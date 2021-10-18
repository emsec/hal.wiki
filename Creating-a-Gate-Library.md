While HAL supports reading [gate libraries](Gate-Library) in Liberty file format, it also comes with a custom gate library format that allows for additional information to be added to the gate library that aid the reverse engineering process. This includes annotations for [gate type](Gate-Type) properties and pin types, that cannot fully be extracted from a Liberty gate library. This page describes this custom HAL gate library (`.hgl`) format, which is based on `JSON` syntax.

# General Structure
A gate library consists of a name, i.e., a unique identifier of the library, and a list of cells. Each cell again comes with a name, a list of properties (referred to as `types` below), and a list of pins. Optionally, it can also feature a list of pin groups or dedicated fields for flip-flops, latches, LUTs, and RAMs. A simple example is shown below:

```json
{
    "library": "SOME_LIBRARY_NAME",
    "cells": [
        {
            "name": "AND2",
            "types": [
                "combinational"
            ],
            "pins": [
                {
                    "name": "A",
                    "direction": "input"
                },
                {
                    "name": "B",
                    "direction": "input"
                },
                {
                    "name": "O",
                    "direction": "output",
                    "function": "A & B"
                }
            ]
        }
    ]
}
```

# Flip-Flops

```json
        {
            "name": "FFRE",
            "types": [
                "sequential",
                "ff"
            ],
            "ff_config": {
                "data_category": "generic",
                "data_identifier": "INIT",
                "state": "IQ",
                "neg_state": "IQN",
                "next_state": "D",
                "clocked_on": "CE & C",
                "preset_on": "PRE"
            },
            "pins": [
                {
                    "name": "C",
                    "direction": "input",
                    "type": "clock"
                },
                {
                    "name": "CE",
                    "direction": "input",
                    "type": "enable"
                },
                {
                    "name": "D",
                    "direction": "input",
                    "type": "data"
                },
                {
                    "name": "PRE",
                    "direction": "input",
                    "type": "reset"
                },
                {
                    "name": "Q",
                    "direction": "output",
                    "function": "IQ",
                    "type": "state"
                }
            ]
        },
```