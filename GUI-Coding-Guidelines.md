# Scoping

All GUI classes, functions and global variables should be located in the `hal` namespace. Thus, all GUI variables, class definitions and code implementations are to be made within the `hal` namespace scope.

```cpp
namespace hal
{
    ...
    ...
    ...
}
```

# Class / struct names

Classes and Structs are to be named following the guidelines of pascalCase. Class and Struct names have to start with their **first letter in uppercase**.

```cpp
class PythonCodeEditor
{
    ...
    ...
    ...
};

struct HLine
{
    qreal mSmallX;
    qreal mBigX;
    qreal y;
};

```

# Variable names

Variables are to be named following the guidelines of camelCase. Depending on the scope of the variable a prefix has to be used. 

## Global variables

Global variable names have to start with the character **g** and their **second letter capitalized**.

```cpp
extern NetlistRelay* gNetlistRelay;
```

## Static variables

Static variable names have to start with the character **s** and their **second letter capitalized**.

```cpp
static qreal sColorBarHeight;
```

## Member variables

Member variable names have to start with the character **m** and their **second letter capitalized**.

```cpp
QString mCurrentInput;
```

## Local variables

Local variable names have to start with their **first letter in lowercase**. The variable name should be kept **short** and if necessary **further explained in a comment**. 

```cpp
//x position of the gate on the internal layouter grid
int xPos;
```

# Enumerations

Enumeration type and enumeration value names have to be **capitalized**. Good practice for enumeration declarations is to place them into a class definitions if possible. 

```cpp
class Node
{
public:
    enum NodeType {None, Module, Gate};
}
```
# Preprocessor constants

Preprocessor constants should only be used if **absolutely necessary**. Its name hast to be completely capitalized and the parts of the name have to be seperated by an underscore. 

```cpp
#define GUI_DEBUG_GRID
```

# See also

- [Contributing](Contributing) — the general contribution process
- [GUI](GUI) — the interface these guidelines apply to
- [Create your own Plugins](Custom-Plugins) — extending HAL without touching the GUI code
