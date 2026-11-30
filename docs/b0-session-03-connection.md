# B0 - Session 03: M241 Connection

## Objective

Establish communication between the PC and the Modicon M241, and document
the connection details.

## Environment

- **Software:** SoMachine v4.3 (not EcoStruxure Machine Expert)
- **Controller:** Modicon M241, reference `TM241CE24R`
- **Connections tested:** Ethernet and USB (both working)
- **Firewall:** Windows Firewall + SimpleWall. Both were configured to allow
  SoMachine applications without disabling the firewall.

## Network configuration

| Device | IP address | Subnet mask |
| --- | --- | --- |
| PC (Ethernet adapter) | 192.168.1.20 | 255.255.255.0 |
| Modicon M241 (Ethernet) | 192.168.1.26 | 255.255.255.0 |

> **Note:** These are private test addresses, not a production network.

## Connection results

### Ethernet

- **Ping:** successful.
- **SoMachine discovery:** the controller appeared in "Controller Selection".
- **Login:** successful.
- **Download:** performed with the owner's permission (the PLC is a loan
  for learning; no production program is at risk).

### USB

- **Initial attempt:** failed. SoMachine only showed the local CODESYS
  Control Win runtime (node `<PC name>`, firmware 3.5.3.83), not the physical PLC.
- **Root cause:** the USB cable was faulty (data lines not working reliably).
- **Solution:** replaced the cable with another Mini-B USB cable. The PLC
  appeared immediately after pressing Refresh, without changing any settings.
- **Result:** both Ethernet and USB connections are now visible and working
  simultaneously. The USB connection shows the PLC's IP and uptime.

## Controller state

- **Initial state:** STOP.
- **Action taken:** switched to RUN for testing, then back to STOP to
  close the session and disconnect safely.

## Issues encountered and solutions

1. **USB cable faulty:** replaced with a working Mini-B cable. The PLC
   was detected immediately.
2. **Firewall blocking discovery:** instead of disabling the firewall,
   application rules were created in Windows Firewall and SimpleWall
   to allow SoMachine executables.
3. **Wrong subnet:** the PC and PLC were on different subnets. The PC IP
   was changed to match the PLC subnet.
4. **IP change not applied after download:** the PLC had a Post Configuration
   file (`Machine.cfg`) in `/usr/Cfg/` that was overriding the Ethernet
   configuration from the project. The file was deleted via the controller's
   `Files` menu, and `Multiple Download` was executed again. The IP change
   then took effect.

## Notes

- The PLC is a loan from a colleague, with explicit permission to experiment.
- The SoMachine project remains outside the repository.
- No hotel or Schneider production data was used.

## Status

Connection established via Ethernet and USB, both documented.
Next: Session 04 (I/O wiring and testing).