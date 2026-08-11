Imagine the following scenario: a security critical system (e.g. a key card) was designed with an AES encryption circuit. The personalized 128 bit key should under no circumstances be accessible by the user. However, somewhere in the production process workflow a hardware Trojan was inserted into the chip.

The _Crypto Trojan_ [example project](Example-Projects) provides an AES128 encryption netlist that has been tampered with. The purpose is to demonstrate how HAL's analysis tools find the Trojan and reveal how it gets activated.

> This project requires the `dataflow` plugin, which is **not built by default**. Rebuild HAL with `-DBUILD_ALL_PLUGINS=ON` if it is missing, see [Building HAL](Building-HAL).

# The Circuit

The netlist comprises 10,526 gates and 11,441 nets using the LSI 10K gate library. It is completely flat — everything sits in the `top_module`, with `PLAINTEXT`, `KEY`, and `CIPHERTEXT` as 128 bit ports.

When opening the project be warned that rendering the entire netlist (e.g. by double clicking on the top module) will take a long time. It might be interesting though to have a look at the overwhelming number of gates, but it doesn't reveal the functionality of the circuit nor whether something is wrong with it. This is the point of the exercise: at this size, looking at the graph is not an analysis technique.

# Recovering the Register Structure

The first tool that is needed is the `dataflow` plugin. Please go to the [Plugin Manager](Plugin-Management) (main menu > Utilities) and verify that the `dataflow` plugin has been activated. If not, enable it and restart HAL.

<img width="941" height="399" alt="dataflow_gui" src="https://github.com/user-attachments/assets/18bb0a8c-ef56-4c99-8ddb-cadc9352ab0f" />

There are two ways to invoke the [dataflow analysis](Dataflow-Analysis):

**GUI**: Open the dataflow settings form in main menu > Plugins > dataflow. Set the expected register width to 128, select an existing output directory for the results, and tick the checkbox to create a dot graph.

**Script**: The project comprises a Python script named `find_aes128_register.py` in its `py/` folder, available from the [Python Editor](Python-Editor-Widget). Running this script produces the same results, writing them into a `dataflow` subfolder of HAL's working directory. Any modification of parameters (e.g. a different output directory) requires editing the script:

```python
config = dataflow.Configuration(netlist)
config = config.with_flip_flops()
config.expected_sizes = [128]
res = dataflow.analyze(config)

res.write_dot(dataflow_outdir + "/graph.dot")
res.create_modules()
```

Telling the analysis that we expect 128 bit registers (`expected_sizes`) biases the grouping towards register candidates of that width — a reasonable assumption given that we are looking at AES128. The call to `create_modules()` writes the recovered registers back into the netlist as [modules](Module), so they show up in the [Modules Widget](Module-Widget) and can be folded in the [graph view](Graph-View).

# Analysis of the dot file

The `graph.dot` file is a textual representation of the generated graph and must be converted to your favorite graphic format for viewing. You can open it directly with the [dot viewer](dot-graph-viewer) plugin, or convert it on the command line. The following example line generates a `graph.png` file, but the dot tool is also capable of generating `.pdf`, `.ps`, or `.svg` files.

 `dot -Tpng -ograph.png graph.dot`

Studying how the 128 bit registers are connected reveals immediately their function in the AES encryption circuit. Remember that there exists a round key in the AES encryption scheme which is only dependent on the key input register. The actual encoding is done round by round (register pointing to itself) based on data from the plaintext register and the round key register. Then there is finally the ciphertext output register which does not have any successors.

Since the key is the secret which must not be leaked, we are alerted spotting a direct connection from the key input register to the ciphertext output register within the graph. Further analysis steps are necessary to isolate that connection and to understand how the leaking of the key gets triggered.

# Further Scripts in This Project

The `py/` folder contains two more scripts:

- **`pin_grouping.py`** splits the 128 bit `PLAINTEXT`, `KEY`, and `CIPHERTEXT` ports of the top module into byte-wise [pin groups](Module#managing-pins). Byte granularity is the natural view for AES, since its S-box, ShiftRows, and MixColumns all operate on bytes.
- **`hawkeye.py`** is a starting point for running [HAWKEYE](Hawkeye) on the netlist, which locates symmetric cryptographic primitives automatically — an alternative route to the same design, and a useful cross-check on what dataflow analysis told you.
