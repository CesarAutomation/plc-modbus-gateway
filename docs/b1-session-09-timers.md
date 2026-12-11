# B1 - Session 09: Timers (TON, TOF and TP)

## 1. Objective

The objective of this session was to understand and implement the three basic
IEC 61131-3 timer function blocks in SoMachine v4.3:

- **TON:** On-Delay Timer
- **TOF:** Off-Delay Timer
- **TP:** Pulse Timer

The implementation was performed in a Ladder Diagram (LD) program and tested
using the SoMachine simulator.

## 2. Function Blocks and Instances

A function block (FB) is a programming element that executes a defined
operation and maintains its internal state between PLC program cycles.

A function block type defines its behavior and interface. An instance is a
specific occurrence of that function block, with its own memory and internal
state.

In this implementation, three independent timer instances were declared:

```pascal
PROGRAM TimerDemo
VAR
    TimerTON : TON;
    TimerTOF : TOF;
    TimerTP  : TP;

    TON_Input : BOOL;
    TOF_Input : BOOL;
    TP_Input  : BOOL;

    TON_Elapsed : TIME;
    TOF_Elapsed : TIME;
    TP_Elapsed  : TIME;
END_VAR
```

Although all three timers use the same general function-block concept, each
instance maintains its own timing state independently.

## 3. Timer Parameters

The three timer function blocks use the following main parameters:

| Parameter | Data type | Description |
| --- | --- | --- |
| `IN` | `BOOL` | Enables or triggers the timer. |
| `PT` | `TIME` | Preset time configured for the timer. |
| `Q` | `BOOL` | Timer output. |
| `ET` | `TIME` | Elapsed time. |

All three timers were configured with a preset time of `T#3s`.

The `ET` outputs were connected to individual `TIME` variables to allow
elapsed-time monitoring in the simulator.

## 4. TON - On-Delay Timer

The TON timer delays the activation of its output.

When `IN` changes to `TRUE`, the timer starts accumulating elapsed time. The
output `Q` remains `FALSE` until `ET` reaches the preset time `PT`.

When `IN` becomes `FALSE`, the timer resets immediately: `Q` becomes `FALSE` and
`ET` returns to zero.

Observed behavior:

- Before the preset time: `Q = FALSE`.
- After the preset time: `Q = TRUE`.
- When the input becomes `FALSE`: `Q` resets and `ET` returns to zero.

## 5. TOF - Off-Delay Timer

The TOF timer delays the deactivation of its output.

When `IN` becomes `TRUE`, `Q` becomes `TRUE` immediately. When `IN` changes to
`FALSE`, the timer starts accumulating elapsed time, but `Q` remains `TRUE` until
the preset time is reached.

If `IN` becomes `TRUE` again before the delay expires, the deactivation process
is cancelled.

Observed behavior:

- When the input becomes `TRUE`: `Q` activates immediately.
- When the input becomes `FALSE`: `Q` remains `TRUE` while `ET` counts.
- After the preset time: `Q` becomes `FALSE`.
- If the input returns to `TRUE` during the delay: the timer resets its elapsed
  time and keeps `Q` `TRUE`.

## 6. TP - Pulse Timer

The TP timer generates a pulse with a fixed duration when it detects a rising
edge at its input.

The output `Q` becomes `TRUE` immediately when the rising edge is detected and
remains `TRUE` for the preset time.

The pulse duration is independent of whether the input remains `TRUE` or becomes
`FALSE` after triggering.

A new rising edge received while the pulse is active does not restart or extend
the current pulse.

Observed behavior:

- A rising edge triggers the pulse immediately.
- `Q` remains `TRUE` for the configured preset time.
- When the preset time expires, `Q` becomes `FALSE`.
- A falling edge at the input does not interrupt the active pulse.
- A new rising edge during an active pulse does not restart it.

## 7. Simulator Implementation

A new LD program named `TimerDemo` was created and assigned to the `MAST` task.

Three independent timer networks were implemented:

1. TON network: `TimerTON`.
2. TOF network: `TimerTOF`.
3. TP network: `TimerTP`.

Each network uses its corresponding `BOOL` input, timer instance, output coil and
`TIME` variable for elapsed-time monitoring.

The project compiled successfully, and the three timer behaviors were tested in
the SoMachine simulator. Input values were modified using Write Value.

## 8. Experimental Results

| Test condition | TON | TOF | TP |
| --- | --- | --- | --- |
| Initial state, all inputs `FALSE` | `Q` `FALSE`, `ET` = 0 | `Q` `FALSE`, `ET` = 0 | `Q` `FALSE`, `ET` = 0 |
| All inputs `TRUE`, before 3 seconds | `Q` `FALSE`, `ET` counting | `Q` `TRUE`, `ET` = 0 | `Q` `TRUE`, `ET` counting |
| All inputs `TRUE`, after 3 seconds | `Q` `TRUE`, `ET` = 3 s | `Q` `TRUE`, `ET` = 0 | `Q` `FALSE`, `ET` = 3 s |
| Immediately after all inputs become `FALSE` | `Q` `FALSE`, `ET` = 0 | `Q` `TRUE`, `ET` counting | `Q` `FALSE`, `ET` = 0 |

Additional tests confirmed that:

- TON resets when its input becomes `FALSE`, even if the preset time has not
  been reached.
- TOF cancels its deactivation delay if its input becomes `TRUE` again.
- TP completes its pulse even if its input becomes `FALSE` during the pulse.
- A new rising edge during an active TP pulse does not restart the timing
  process.

## 9. Evidence

Simulator screenshots are stored in `evidence/b1-s09-timers/`:

| File | Content |
| --- | --- |
| `1-initial-state.png` | Initial state of all three timers |
| `2-timing-in-progress.png` | Timer states before the preset time is reached |
| `3-preset-reached.png` | Timer states after the preset time |
| `4-deactivation-behavior.png` | Behavior after all inputs are deactivated, showing the TOF off-delay |

![Initial state](../evidence/b1-s09-timers/1-initial-state.png)
![Timing in progress](../evidence/b1-s09-timers/2-timing-in-progress.png)
![Preset reached](../evidence/b1-s09-timers/3-preset-reached.png)
![Deactivation behavior](../evidence/b1-s09-timers/4-deactivation-behavior.png)

## 10. Conclusions

This session demonstrated the different timing behaviors of TON, TOF and TP
function blocks.

The main distinction is the event that each timer delays or generates:

- TON delays output activation.
- TOF delays output deactivation.
- TP generates a pulse with a fixed duration after a rising edge.

The implementation also reinforced the distinction between a function-block
type and its instances. Each timer instance maintains its own internal state and
operates independently across PLC program cycles.

The simulator tests confirmed the expected behavior of all three timers. These
blocks will be applied to a practical case in Session 10.

**Session status:** Completed.