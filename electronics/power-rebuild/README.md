# Power schematic (KiCad 10)

`Gladiator_Power_Rebuild_20261213.kicad_sch` is the schematic of the V1 power system as rebuilt on 13-14 December 2026. Open it in KiCad 10 with the files in this folder (`Gladiator_Power.kicad_sym` is its symbol library). `Gladiator_Power_Rebuild_20261213.svg` is a picture of the sheet.

- `power-harness.csv` is the point-to-point schedule: every branch, the net it carries and how it was established (reported by the builder, or carried over from the earlier wiring).
- `power-net-model.json` is the terminal-to-net model the schematic was generated from. `ecad-validation.json` and `*-erc.json` are the netlist match and ERC results (0 ERC violations).

Read the notes on the sheet: it is a model of what the builder reported, not a measured as-built drawing. Connector cavity order, the INA226 logic header and the masthead regulator are marked as pending. Pin names are functions, not part pin numbers.

## Differences from the as-built robot

This sheet is dated 13-14 December 2026. Two things have changed or were corrected since:

- **Masthead ground.** The sheet shows the mast return (J11 shared GND) crossing to the power board's ground bank. On the as-built robot the masthead ground is independent: the masthead buck is fed from a battery-voltage and GND JST on the primary power board, and its local 5 V ground is separate from the other branches. The masthead regulator itself is not drawn.
- **Fuse.** The inline fuse (F1) has no value on the sheet. The robot currently runs a 5 A fuse.
