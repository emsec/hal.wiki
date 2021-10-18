While HAL supports reading [gate libraries](Gate-Library) in Liberty file format, it also comes with a custom gate library format that allows for additional information to be added to the gate library that aid the reverse engineering process. This includes annotations for [gate type](Gate-Type) properties and pin types, that cannot fully be extracted from a Liberty gate library. This page describes this custom HAL gate library (`.hgl`) format, which is based on `JSON` syntax.

# General Structure

```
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
        },
        ...
    ]
}
```