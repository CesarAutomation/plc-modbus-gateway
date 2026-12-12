# B1 - Ladder and Structured Text: Overview

## Objective

Learn IEC 61131-3 fundamentals in SoMachine v4.3: scan cycle, variables,
Ladder (LD), Structured Text (ST), timers, counters, on/off control with
hysteresis and a finite state machine (FSM).

## Context

The M241 controller is under repair, so this block is developed with the
SoMachine simulator. Hardware evidence is added later.

## Sessions

| # | Topic | Status | Notes |
| --- | --- | --- | --- |
| 06 | Scan cycle | Done | [notes](b1-session-06-scan-cycle.md) |
| 07 | Variables, IEC data types and POU | Done | [notes](b1-session-07-variables-pou.md) |
| 08 | Ladder: contacts, coils, latching | Done | [notes](b1-session-08-ladder-basics.md) |
| 09 | Timers (TON, TOF, TP) | Done | [notes](b1-session-09-timers.md) |
| 10 | Timers practice | Done | [notes](b1-session-10-timers-practice.md) |
| 11 | Counters (CTU, CTD) | Pending | |
| 12 | ST basics: assignments and IF | Pending | |
| 13 | ST: CASE, rewrite session 08 logic in ST | Pending | |
| 14 | LD vs ST comparison | Pending | |
| 15 | On/off control with hysteresis: design | Pending | |
| 16 | Hysteresis implemented | Pending | |
| 17 | Simulated analog input and scaling | Pending | |
| 18 | Reusable function block | Pending | |
| 19 | FSM in ST: states and transitions | Pending | |
| 20 | FSM implemented and B1 technical report | Pending | |

## Closing criteria

B1 is closed when the logic runs in the simulator, each program is
documented in `plc/` and `docs/`, and the branch is merged into `main`.
