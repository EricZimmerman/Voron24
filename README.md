# Voron 2.4 350 ("24")

Klipper config (Kalico) for my LDO Voron 2.4 kit.

## Hardware

- Chube Air hotend, 0.5 mm nozzle
- LGX Lite Pro extruder on a Takeoff toolhead board
- Monolith 2WD gantry, printed in ezPC-CF
- BTT Octopus 1.1 (H723); Watterott and TMC2240 drivers
- Beacon probe (contact), quad gantry level
- Filament motion and switch sensors
- Boxxy/Provok3d bed

## Config layout

- `printer.cfg`: includes, plus this printer's values for the shared macros. The comments there say what each value
  does.
- `common/`: [klipper-common](https://github.com/EricZimmerman/klipper-common), the macros shared by all my printers
  (PRINT_START/END, purge, park, LEDs, filament, Spoolman). Cloned here, not part of this repo; its README has a
  "Where to adjust what" table.
- `config/*.cfg`: this printer's hardware (MCUs, steppers, Beacon, heaters with MPC values, fans, sensors, LEDs).

## Slicer side

OrcaSlicer presets for this printer are in klipper-common's
[`orca/`](https://github.com/EricZimmerman/klipper-common/tree/main/orca) folder.

- First-layer Z: `z_offset` in `printer.cfg` is the base; per-filament changes are in the Orca filament presets
  (Filament start G-code: `SET_GCODE_OFFSET Z_ADJUST=<mm> MOVE=1`).
- Pressure advance, retraction and flow are set per filament in Orca, not in Klipper.
- Meshes are adaptive and never saved.
