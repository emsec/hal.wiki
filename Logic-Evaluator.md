The logic evaluator is aimed to help the understanding of netlists or part of the netlists where only combinatorical logic is involved. The focus of the tool is to provide a user friendly handle to test the logic with various input combinations and to visualize the results. It will also try to detect module- or gate pingroups at input or output.

# Prerequisites and Installation
The plugin is not part of the current master yet. It is available through branch `feature/logic_evaluator`. For on-demand compilation a `gcc` compiler is required in search path.

# Launch Logic Evaluator
The gates to be analyzed must be selected before launching the logic evaluator. All gates and modules that are part of the selection will be evaluated unless they carry ff or latch property flags. It is the responsibility of the user to make sure that the behavior of each gate is properly defined e.g. by having a boolean function assigned to each output in associated gate library.
* A netlist must be open in GUI
* Select combinatorical gates and/or modules comprising only combinatorical gates to evaluate
* Go to GUI plugin manager page and select the GUI-extension icon for `logic_evaluator`
* Press launch button
* The Logic Evaluator widget will appear and stay until closed

Since the Logic Evaluator acts as a modeless dialog the user can continue to work with HAL while the Logic Evaluator widget is open. Obviously it is not advised to delete nets or gates which are part of the evaluation. However, while running the Logic Evaluator does not care about modules as they get only accessed at launch time.

It is safe to run multiple Logic Evaluators at the same time.

# Logic Evaluator Controls
* By default all input signals are set to zero indicated by blue checkbox. Click a box to toggle the input.
* Input groups have an additional spinbox. Enter a hex value into the spinbox or use small buttons to increase or decrease the value.
* A checkbox controls whether evaluation is done by compiled bitcode or by running `BooleanLogic::eval()` for each output pin (see below).
* A checkbox controls whether the results of the evaluation are indicated by grouping colors in the graphical netlist view.

# Compiled vs Evaluated
At this point of time we have no experience concerning the performance when evaluating large netlists. When run in compiled mode the tool will try to create a sequential Ansi-C code, compile this code and load the bitcode as a temporary shared library. The tool will be set into pure evaluation mode where all output pins gets evaluated using the HAL function `BooleanLogic::eval()` if
* Compilation was omitted when launching the tool
* The ckeckbox "Run compiled logic" gets unchecked
* Compilation or loading of shared library failed

# Graphical visualization of results
By checking "Show in graphic view" the states of all evaluated nets are shown by grouping colors. That works best if all selections have been cleared.