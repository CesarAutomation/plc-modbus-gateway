# B0 - Session 02: SoMachine Survey

## Objective

Recognize the SoMachine environment and document the installation details
for future sessions.

## Environment

- **Software:** SoMachine v4.3 (Schneider Electric)
- **Controller:** Modicon M241, reference `TM241CE24R`
- **Project:** Empty project, created outside the repository
- **Simulation:** Functional (red "simulation" indicator visible).
  The `EME_SIMULATION` license is not confirmed; limitations to be verified.

## Interface overview

- **Device Tree (physical view):** shows the controller and its hardware:
  DI, DQ, Counters, Pulse Generators, Cartridge, IO Bus (TM3), COM Bus,
  Ethernet_1, Serial_Line_1 and Serial_Line_2 (with Modbus Manager).
- **Application Tree (logical view):** shows the Application, GVLs, POUs
  and Tasks. This is where the program logic lives.

## Export options

- **Device Tree export:** exports the full device tree to a `.export` file.
- **POUs export:** in the export dialog, the "POUs" tab exports only the
  program units. The output format is `.export`.
- **`.export` content:** opened in a text editor, the file is readable and
  appears to be XML-structured (tags such as `Single`, `Type` and `Name`).
  It could be versioned as text. Whether it is practical in the Git history
  is still to be evaluated.
- **Plain-text ST:** not available natively. It would require PLCopenXML
  (not enabled) or a manual copy.

## Project files observed

- `.project` - main project file (binary, not suitable for version control).
- `.opt` - options/state file, probably temporary (not confirmed).
- `.export` - exported device tree or POUs (readable text).

## Git implications

- The SoMachine project stays **outside the repository**.
- `.project` and `.opt` will be added to `.gitignore` as a safeguard
  against accidental commits.
- What goes into `plc/`: ST code copied as text, screenshots of Ladder
  logic and, if useful, `.export` files.

## Status

Survey complete. Next: Session 03 (connection to the M241).