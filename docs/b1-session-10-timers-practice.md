# B1 - Session 10: Timers Practice, Sequential Start with Post-Run Delay

## 1. Objective

The objective of this session was to combine Ladder logic, latching circuits
and IEC timers to implement a sequential starting and stopping system for two
generic pieces of equipment: a fan (`Fan`) and a pump (`Pump`).

The system requirements were:

- When `Start` is activated, `Fan` starts immediately.
- `Pump` starts after a 5-second delay.
- When `Stop` is activated, `Pump` stops immediately.
- `Fan` remains running for another 5 seconds before stopping.
- `Stop` always has priority over `Start`.

The implementation was developed in SoMachine v4.3 using its PLC simulator and
Ladder Diagram (LD).

## 2. Timing Diagram

One complete operating cycle. Each column represents 1 second. `#` is `TRUE`
and `_` is `FALSE`.

```text
Time (s)    01234567890123456789
Start       __#_________________
Stop        ____________#_______
FanRequest  __##########________
Fan         __###############___
Pump        _______#####________
```

- `Start` is pressed at t = 2 s: `FanRequest` and `Fan` become `TRUE` immediately.
- `Pump` starts at t = 7 s, after the 5 s TON delay.
- `Stop` is pressed at t = 12 s: `FanRequest` and `Pump` become `FALSE`.
- `Fan` stops at t = 17 s, after the 5 s TOF post-run delay.

## 3. Circuit Description

The program was implemented using three Ladder rungs.

### Rung 1: FanRequest latching

A standard latching circuit using:

- A normally closed `Stop` contact.
- A normally open `Start` contact.
- A normally open auxiliary contact associated with `FanRequest`.
- A `FanRequest` coil.

The auxiliary contact provides the holding path after `Start` is released. The
`Stop` contact is placed before the parallel branches, which gives stopping
priority over starting.

### Rung 2: Pump sequential start

A TON timer instance named `StartDelay`:

- `IN`: `FanRequest`
- `PT`: `T#5s`
- `Q`: controls the `Pump` coil
- `ET`: connected to `ET_ON_Delay`

When `FanRequest` becomes `TRUE`, the timer starts counting. After 5 seconds,
its output becomes `TRUE` and activates `Pump`. When `FanRequest` becomes
`FALSE`, the TON resets immediately and `Pump` stops.

### Rung 3: Fan post-run delay

A TOF timer instance named `StopDelay`:

- `IN`: `FanRequest`
- `PT`: `T#5s`
- `Q`: controls the `Fan` coil
- `ET`: connected to `ET_OFF_Delay`

While `FanRequest` is `TRUE`, the fan stays active. When `FanRequest` becomes
`FALSE`, the TOF starts its off-delay interval and its output stays `TRUE` for
another 5 seconds before the fan stops.

## 4. Simulation Results

Observed values from the five simulation captures:

| Evidence | Start | Stop | FanRequest | Fan | Pump | TON ET | TOF ET |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Initial state | `FALSE` | `FALSE` | `FALSE` | `FALSE` | `FALSE` | 0 s | 0 s |
| Fan running | `TRUE` | `FALSE` | `TRUE` | `TRUE` | `FALSE` | 2.599 s | 0 s |
| Both running | `FALSE` | `FALSE` | `TRUE` | `TRUE` | `TRUE` | 5 s | 0 s |
| Post-run delay | `FALSE` | `TRUE` | `FALSE` | `TRUE` | `FALSE` | 0 s | 0.939 s |
| Final stopped | `FALSE` | `FALSE` | `FALSE` | `FALSE` | `FALSE` | 0 s | 5 s |

The measured elapsed times were not always exact because the observations were
made during simulator execution.

### Functional test cases

| Test | Expected behavior | Observed behavior | Result | Screenshot |
| --- | --- | --- | --- | --- |
| Normal startup | Fan starts immediately, Pump starts after 5 s | Both outputs followed the sequence | PASS | Yes |
| Stop during startup delay | Pump never starts, Fan stays on for 5 s more | TON reset, Pump stayed OFF, Fan completed its post-run | PASS | No |
| Stop with both outputs active | Pump stops immediately, Fan stops after 5 s | Both outputs followed the stopping sequence | PASS | Yes |
| Start and Stop simultaneously | Stop has priority, system does not start | `FanRequest` stayed `FALSE`, system stayed stopped | PASS | No |

The two tests without a screenshot were performed in the simulator but not
recorded.

### Additional observation

When Start and Stop were repeated before the post-run interval finished, the
fan stayed active, because each new activation of `FanRequest` restored the
TOF output. The pump did not start when the TON input was repeatedly
interrupted before reaching its preset time.

## 5. Evidence

Simulation screenshots are stored in `evidence/b1-s10-sequential-start/`:

| File | Content |
| --- | --- |
| `01-initial-state.png` | Initial stopped condition |
| `02-fan-running-ton-timing.png` | Fan running while the TON is counting |
| `03-both-equipment-running.png` | Both outputs active after the startup delay |
| `04-fan-post-run-delay.png` | Pump stopped while the fan completes its post-run interval |
| `05-final-stopped-state.png` | Final stopped condition after the TOF completes |

![Initial state](../evidence/b1-s10-sequential-start/01-initial-state.png)
![Fan running, TON timing](../evidence/b1-s10-sequential-start/02-fan-running-ton-timing.png)
![Both running](../evidence/b1-s10-sequential-start/03-both-equipment-running.png)
![Fan post-run delay](../evidence/b1-s10-sequential-start/04-fan-post-run-delay.png)
![Final stopped state](../evidence/b1-s10-sequential-start/05-final-stopped-state.png)

## 6. What I Learned

This exercise helped me understand how IEC timers can be combined with latching
logic to implement a practical sequential control system.

- A TON delays the activation of an output, while a TOF delays its deactivation.
- A latching circuit lets a system keep its operating request after a momentary
  Start command is released.
- Using `FanRequest` as a common control signal lets both timers follow the same
  operating cycle.
- The position of the Stop contact in the latching circuit establishes stopping
  priority.
- When a TON input becomes `FALSE`, its elapsed time resets and its output
  becomes `FALSE`.
- A TOF output can stay `TRUE` if its input becomes `TRUE` again before the
  off-delay finishes.
- Designing the timing diagram before programming made the circuit easier to
  build and to test.

The final implementation reproduced all four required operating scenarios in
the SoMachine simulator.

**Session status:** Completed.