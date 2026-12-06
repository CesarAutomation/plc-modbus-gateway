# B0 - Session 04: M241 I/O Test

## Objective

Verify that a digital input changes state when actuated, and that a digital
output can be forced from SoMachine to drive a physical load.

## Environment

- **Software:** SoMachine v4.3
- **Controller:** Modicon M241, reference `TM241CE24R`
- **PLC power supply:** 120 V AC mains (the controller accepts 100 - 240 V AC)
- **PLC IP:** 192.168.1.26 (private test address)
- **PC IP:** 192.168.1.20

## Materials used

- 120 V AC mains outlet (power for the PLC)
- 24 V DC power supply (for the digital input)
- 5 V DC power supply (for the LED on the relay output)
- Push button (simulating the digital input)
- LED with series resistor (on the relay output)
- Wiring and connectors

## Input test

- **Input used:** I8 (physical channel)
- **Address in SoMachine:** `%IX1.0` (as shown in the I/O Mapping tab)
- **Wiring:** push button between +24 V and I8; COM2 to 0 V.
- **Result:** the input changes from `FALSE` to `TRUE` when the button is
  pressed, visible in the I/O Mapping tab and in the Watch List.

## Output test

- **Output used:** Q4 (relay output)
- **Address in SoMachine:** `%QX0.4` (as shown in the I/O Mapping tab) 
- **Wiring:** +5 V -> resistor -> LED anode -> LED cathode -> Q4; COM -> 0 V.
- **Method:** forced the output from the Watch List (Debug > Force Values).
- **Result:** the LED turns on when the output is forced to `TRUE` and off
  when released.

## Addressing

SoMachine uses the `%IX<byte>.<bit>` notation, with bits 0 to 7 in each byte.
Inputs I0 to I7 are byte 0 (`%IX0.0` to `%IX0.7`), so channel I8 is the first
bit of byte 1 (`%IX1.0`). Always take the address from the I/O Mapping tab.

## Issues encountered and solutions

1. **Wrong address in the Watch List:** `%I0.8` was rejected as
   `<invalid expression>`. That notation does not match SoMachine's, which
   counts bits from 0 to 7 per byte. The correct address for I8 is `%IX1.0`,
   as shown in the I/O Mapping tab.
2. **LED polarity:** identified the anode (smaller internal piece) and the
   cathode (larger internal piece and flat side of the capsule).

## Safety notes

- All wiring was done with power off.
- The PLC was powered from the mains (120 V AC). All I/O wiring used low voltage only (24 V DC and 5 V DC).
- Forcings were removed at the end of the session.
- The PLC was left in a safe state (STOP).

## Status

I/O test complete. Next: Session 06. Session 05 (Git workflow: branches,
merge, push and history) was already covered in Session 01.