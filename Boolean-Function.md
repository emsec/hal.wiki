**Boolean functions** are used to represent the functionality of a [gate](Gate) within the [netlist](Netlist). HAL enables the reverse engineer to operate upon these functions by providing a set of functions to extend, optimize, and evaluate them.

If available, the user can retrieve the Boolean functions of a gate by using `get_boolean_function` and `get_boolean_functions` respectively. While the first command requires the name of the desired Boolean function as input, the latter simply returns a list of all available Boolean functions.

    gate = netlist.get_gate_by_id(1)                # get gate with ID 1
    func = gate.get_boolean_function("func_name")   # return only the Boolean function specified by "func_name"
    func_list = gate.get_boolean_functions()        # return a list of all Boolean functions of that gate

While for most gates the Boolean functions are actually associated with their [gate type](Gate-Type), some special gates like LUTs may feature individual functions independent of their gate type. Hence, we recommend always retrieving the Boolean function of a gate from the gate itself and not its gate type, despite the gate type offering similar functionality.

The reverse engineer may also create new Boolean functions by constructing them from a string as follows:

    func = hal_py.BooleanFunction.from_string("(A & B) + C").  # constructs a Boolean function object from string

In general, Boolean functions support NOT ("!", "'"), AND ("&", "*", " "), OR ("|", "+"), and XOR ("^") operations as well as brackets ("(", ")") when being parsed from a string. If any of the variables used within the function comprises brackets, it is required to addidionally specify the variable names of the function as follows:

    func = hal_py.BooleanFunction.from_string("A(1) & A(2)", ["A(1)", "A(2)"])

