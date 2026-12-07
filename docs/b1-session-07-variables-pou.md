
# B1 - Session 07: Variables, IEC Data Types and POUs

## 1. Basic IEC Data Types

A variable is a named storage element used to hold data in a PLC application. Its data type determines how the value is represented, its valid range and the operations that can be performed on it.

| Data type | Description | Industrial example |
|---|---|---|
| `BOOL` | Boolean value: `TRUE` or `FALSE` | Pump running status or pressure switch |
| `INT` | Signed 16-bit integer | Motor speed setpoint |
| `DINT` | Signed 32-bit integer | Large production or pulse counter |
| `REAL` | 32-bit floating-point number | Temperature or pressure measurement |
| `TIME` | Time duration | A 5-second delay (written as T#5s) |

The choice of data type must account for the expected values and required precision. For example, an `INT` cannot represent a positive count of 50,000; a wider type such as `DINT` or an appropriate unsigned type is needed.

## 2. Local Variables, Global Variables and Physical Addresses

### Local variables (`VAR`)

Local variables are declared inside a POU and can only be used there. Other
POUs cannot access them unless the values are passed explicitly.

Example:

```pascal
VAR
    TestBool : BOOL;
    TestInt  : INT;
END_VAR
```

### Global Variable List (`GVL`)

A GVL contains global variable declarations. These variables can be accessed by different POUs in the application, subject to the application's access rules.

A GVL uses the declaration structure:

```pascal
VAR_GLOBAL
    // Global declarations
END_VAR
```

### Physical addresses (`%IX1.0`)

`%IX1.0` represents an absolute input address. It is different from a symbolic variable name.

A symbolic name makes the application easier to read and separates the control logic from the physical I/O assignment. If the physical input assignment changes, the mapping can be updated without necessarily changing the logic that uses the symbolic variable.

## 3. Program Organization Units (POUs)

A POU (Program Organization Unit) is a basic unit for organizing an IEC 61131-3 application. It can contain variable declarations and executable code, depending on its type.

| POU type | Purpose | Main characteristic |
|---|---|---|
| `PROGRAM` | Application program executed by a task | Contains program logic and its variables |
| `FUNCTION_BLOCK` | Encapsulates data and behavior | Each instance can maintain its own state |
| `FUNCTION` | Performs a calculation and returns a result | Does not maintain persistent internal state between calls like a function block |

Examples:
- `PROGRAM`: a main application program assigned to a task such as MAST.
- `FUNCTION_BLOCK`: a timer or motor-control block with its own instance data.
- `FUNCTION`: a calculation such as determining electrical power from voltage and current.

## 4. Simulator Observation — SoMachine v4.3

An empty project named `plc_survey` was opened in the SoMachine v4.3 simulator environment.

The following structure was observed:

- `Application` contained a GVL and `Task Configuration`.
- The GVL was initially empty and displayed `VAR_GLOBAL` and `END_VAR`.
- `Task Configuration` contained the `MAST` task.
- No POU was initially present in `Application`.
- A new POU was created using **Add Object → POU**.
- The POU was named `PLC_PRG`, configured as a `PROGRAM`, and implemented in `ST` (Structured Text).

The resulting declaration was:

```pascal
PROGRAM PLC_PRG
VAR
    TestBool : BOOL;
    TestInt  : INT;
END_VAR
```

SoMachine accepted the declarations without errors.

No executable logic or variable assignments were added. The purpose was only to observe the POU structure and declare two local test variables.

## 5. Understanding the Concepts

A variable is a named storage element in the PLC, and its data type defines what kind of value it can store.

A GVL contains global variables that can be accessed by different POUs. In contrast, `TestBool` and `TestInt` are local to `PLC_PRG`.

A POU is an organizational unit of the application. `PLC_PRG` is a POU of type `PROGRAM`, containing its local variable declarations and, when developed further, its executable logic.
