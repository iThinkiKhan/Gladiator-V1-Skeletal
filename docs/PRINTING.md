# Printing notes

The parts were printed in PLA on a 220 x 220 mm bed (an Ender-3 class printer, direct drive, 0.4 mm nozzle). No STL is larger than that.

## Settings that worked

- PLA, 0.20 mm layers, 4 walls, 30 % infill. A 5 mm brim on the driver mounts.
- Do not let the slicer auto-orient. Several parts depend on a chosen print face (listed below).
- Supports from the build plate only on the driver wedges. The neck needs painted (manual) supports under the servo-pad frame, ribs, flange and arm; the other mast parts print with little or none.

## Orientation, from the part notes

| Part | Print it |
|---|---|
| Driver bases | deck face down |
| Driver wedges | on a full end face, so the standoff pockets stay open and the horizontal bosses get support |
| Neck | collar on the bed, supports on under the servo-pad frame |
| Mast tube | upright, pin end down, no supports |
| Pan pedestal | base plate down, supports under the top plate, none near the hub |
| Tilt yoke | floor on the bed, no supports |
| Power tray | on its rear face |
| INA226 mount | upright |

## Inserts and fasteners

M2 heat-set inserts go into pockets bored 2.8 mm x 4 mm deep. M3 hardware is used for the main joints, with a wing nut on the mast lock bolt. Every part that has to come off for service uses an insert or a captured nut, never a screw threaded straight into plastic.

## Fit lessons

- **Print a fit coupon first.** The tongue-and-groove driver mount was tested with a 4.00 mm tongue in a 4.40 x 4.20 mm groove (0.20 mm clearance) before the real parts.
- **Coupons from early in the project were wrong.** Dimensions here come from caliper measurements of the real parts, not from the first test prints.
- **Raised text and logos** need strokes of at least 1.5 mm and 1.0 mm height to print cleanly. This build has none, but the lesson applies to the optional shell.
- **Make your own measurements.** Boards from different batches vary by a millimetre or two, which matters for 0.2 mm clearances.

There are no print profiles or G-code in this repository. Slice with your own.
