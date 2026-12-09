# B1 - Session 08: Ladder Basics and Start-Stop Latching

## 1. Objective

The objective of this session was to understand the basic elements of Ladder
Diagram (LD) programming and implement a classic start-stop circuit with a
latching function.

The circuit was developed and tested using the SoMachine v4.3 simulator,
without physical inputs or outputs.

## 2. Ladder Diagram Fundamentals

Ladder Diagram is a graphical PLC programming language based on the
representation of electrical relay circuits.

The main elements studied were:

- **Power rails:** vertical lines that define the boundaries of the Ladder logic.
- **Normally Open (NO) contact:** allows logical continuity when its associated
  Boolean variable is `TRUE`.
- **Normally Closed (NC) contact:** allows logical continuity when its associated
  Boolean variable is `FALSE`.
- **Coil:** represents the logical result assigned to an associated variable.
  When the rung evaluates to `TRUE`, the coil is energized and its variable
  becomes `TRUE`.

A Ladder rung is evaluated from left to right. Contacts determine whether
logical continuity exists, and the final result determines the state of the
output coil.

## 3. Program Configuration

A new POU named `MotorControl` was created with the following configuration:

- **POU type:** `PROGRAM`
- **Implementation language:** LD (Ladder Diagram)
- **Execution task:** `MAST`

Three local Boolean variables were declared:

| Variable | Type | Purpose |
| --- | --- | --- |
| `Start` | `BOOL` | Start command |
| `Stop` | `BOOL` | Stop command |
| `Motor` | `BOOL` | Motor logical state |

The `MotorControl` program was explicitly assigned to the `MAST` task using the
Add Call operation.

## 4. Start-Stop Latching Circuit

The circuit implements a conventional start-stop control with a self-holding
function.

Its logical structure consists of:

- A normally closed `Stop` contact placed before the parallel paths.
- A normally open `Start` contact in the upper path.
- A normally open `Motor` auxiliary contact in parallel with `Start`.
- A `Motor` output coil.

The auxiliary contact is associated with the same variable controlled by the
output coil.

### Operating principle

When `Start` becomes `TRUE`, the logical path is completed and the `Motor` coil
is energized.

Once `Motor` becomes `TRUE`, its auxiliary contact also closes, creating an
alternative logical path.

When `Start` returns to `FALSE`, the auxiliary contact maintains logical
continuity. Therefore, the motor state remains `TRUE` without requiring the
start command to stay active.

When `Stop` becomes `TRUE`, its normally closed contact opens and interrupts the
entire logical path. The `Motor` variable becomes `FALSE`, and its auxiliary
contact opens again.

The Boolean expression representing this circuit is:

```text
Motor = NOT Stop AND (Start OR Motor)
```

## 5. Simulation and Functional Tests

The application was compiled and executed using the SoMachine v4.3 simulator.

The three variables were added to a Watch list to monitor their values during
execution.

Variable values were modified using **Write Value** rather than **Force Value**.
Write Value sets a value once and lets the program logic keep control of the
variable afterwards, while Force Value keeps a value fixed regardless of what
the logic computes.

The following functional tests were performed:

| Test | Start | Stop | Expected Motor | Observed Motor |
| --- | --- | --- | --- | --- |
| Initial state | `FALSE` | `FALSE` | `FALSE` | `FALSE` |
| Start command | `TRUE` | `FALSE` | `TRUE` | `TRUE` |
| Release Start | `FALSE` | `FALSE` | `TRUE` | `TRUE` |
| Stop command | `FALSE` | `TRUE` | `FALSE` | `FALSE` |
| Start and Stop simultaneously | `TRUE` | `TRUE` | `FALSE` | `FALSE` |

All tests produced the expected results.

## 6. Evidence

Five screenshots of the simulation were saved in
`evidence/b1-s08-start-stop-latching/`, one for each test:

| Screenshot | State shown |
| --- | --- |
| `1-idle` | All variables `FALSE` |
| `2-start-true` | `TRUE` written to `Start` |
| `3-start-false` | `FALSE` written to `Start`, `Motor` stays `TRUE` (latching) |
| `4-stop-true` | `TRUE` written to `Stop` |
| `5-start-stop-true` | `Start` and `Stop` both `TRUE` |

![Idle state](../evidence/b1-s08-start-stop-latching/1-idle.png)
![Start TRUE](../evidence/b1-s08-start-stop-latching/2-start-true.png)
![Start FALSE, Motor latched](../evidence/b1-s08-start-stop-latching/3-start-false.png)
![Stop TRUE](../evidence/b1-s08-start-stop-latching/4-stop-true.png)
![Start and Stop TRUE](../evidence/b1-s08-start-stop-latching/5-start-stop-true.png)

## 7. Technical Conclusions

This session demonstrated how a basic start-stop latching circuit can be
implemented using Ladder Diagram programming.

The key concept is the feedback provided by the auxiliary contact associated
with the output variable. It maintains the logical path after the initial start
command is released, while the normally closed stop contact has priority
because it interrupts the circuit before either parallel path.

The simulation confirmed the correct operation of the circuit under all tested
conditions. The same logic will be rewritten in Structured Text in Session 13
for comparison.

**Session status:** Completed.