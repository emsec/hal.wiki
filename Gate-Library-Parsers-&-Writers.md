**Gate library parsers** read a [gate library](Gate-Library) definition into HAL, and **gate library writers** serialize one back to disk. Like [netlist parsers and writers](Netlist-Parsers-&-Writers), they are plugins selected by **file extension**, so the formats available to you depend on your build.

This matters because a netlist is only analyzable if HAL knows the cells it is built from. If your design uses a technology HAL has no library for, getting a gate library in is the first thing you have to solve — see [Creating a Gate Library](Creating-a-Gate-Library).

# Shipped Parsers

| Plugin | Extension | Format |
| --- | --- | --- |
| `liberty_parser` | `.lib` | Liberty — the industry-standard format shipped by ASIC vendors |
| `hgl_parser` | `.hgl` | HGL — HAL's own JSON-based gate library format |

Both are **built by default**.

**Liberty** is what you will usually receive from a foundry or vendor. It describes cells including timing and power characterization; HAL reads the parts relevant to functional analysis — pins, directions, and Boolean functions — and ignores the rest.

**HGL** is HAL's native format. It exists because Liberty cannot express everything HAL needs, particularly for FPGA primitives: LUT configuration string handling, the mapping of initialization data, and other information captured by [gate type components](Gate-Type#gate-type-components). All [gate libraries shipped with HAL](Gate-Library-Files) are `.hgl` files.

A gate library is loaded automatically when you import a netlist. To load one explicitly:

```python
gl = hal_py.GateLibraryManager.load("NangateOpenCellLibrary.hgl")
```

Passing a bare file name rather than a full path makes HAL search its default gate library directories, see [Gate Library Files](Gate-Library-Files).

# Shipped Writers

| Plugin | Extension | Purpose | Built by default |
| --- | --- | --- | --- |
| `hgl_writer` | `.hgl` | Write a gate library in HAL's own format | yes |
| `genlib_writer` | `.genlib` | Write a gate library in the `genlib` format used by Berkeley ABC | no (`PL_GENLIB_WRITER`) |

```python
hal_py.GateLibraryManager.save("my_library.hgl", gl, True)   # last argument overwrites
```

The **HGL writer** is what you use after converting a Liberty library or after editing one in the GUI's Gate Library Manager: save it as `.hgl` once, and subsequent loads are faster and carry any HAL-specific information you added.

The **genlib writer** exists to hand a gate library to [Berkeley ABC](https://github.com/berkeley-abc/abc), which HAL uses for logic synthesis tasks. It is what makes technology mapping in the [resynthesis](Resynthesis) plugin possible.

# Converting Between Formats

A common first step with a new technology is to convert the vendor's Liberty file into HGL, so you only pay the parsing cost once:

```python
gl = hal_py.GateLibraryManager.load("vendor_library.lib")
hal_py.GateLibraryManager.save("vendor_library.hgl", gl, True)
```

The GUI offers the same through the Gate Library Manager (main menu > Utilities), which additionally lets you inspect and edit gate types interactively.

# See Also

- [Gate Library](Gate-Library) — the object these plugins produce
- [Gate Type](Gate-Type) — what a gate library definition contains per cell
- [Gate Library Files](Gate-Library-Files) — the libraries shipped with HAL
- [Creating a Gate Library](Creating-a-Gate-Library) — writing an HGL file by hand
- [Creating a Gate Library Parser](Creating-a-Gate-Library-Parser) / [Writer](Creating-a-Gate-Library-Writer) — adding your own format
