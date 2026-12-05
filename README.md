LDO Voron 2.4 kit
- Chube Air 
- Monolith 2WD in ezpccf
- Takeoff and LGX lite Pro
- Octo 1.1 723 with Watterott and 2240 drivers
- Boxxy/Provok3d bed
- Kalico

## Config layout

- `printer.cfg`: includes, plus this printer's values for the shared macros (klipper-common, cloned to `common/`:
  PRINT_START/END, purge, park, LEDs, filament macros). The comments there say what each value does.
- `config/*.cfg`: this printer's hardware (MCUs, steppers, Beacon, heaters with MPC values, fans, sensors, LEDs).
- First-layer Z: `z_offset` in `printer.cfg` is the base; per-filament changes are in the OrcaSlicer filament
  presets (Filament start G-code: `SET_GCODE_OFFSET Z_ADJUST=<mm> MOVE=1`).
- Pressure advance, retraction and flow are set per filament in OrcaSlicer, not in Klipper.
