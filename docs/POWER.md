# Power system

The power system is the most carefully engineered part of V1. It is built around isolated supplies for drive, logic, servos and the mast, a single star ground, charging that works with the robot switched off, and a switch that reliably turns the robot on.

![Power architecture](images/power-architecture.svg)

## How the power flows

The schematic is [`electronics/power-rebuild/`](../electronics/power-rebuild) (KiCad 10, with a point-to-point schedule). In order:

1. **Pack and BMS.** The 4S 18650 holder connects to the 4S BMS with five cell-tap leads.
2. **Fuse.** The only lead on BMS P+ goes to an inline fuse, so the fuse protects everything downstream, including the charge branch.
3. **Master switch.** A changeover switch. Its common terminal takes the fused pack voltage and connects to one of two places:
   - **OFF / CHARGE:** the USB-C 4S charger's BAT terminal. The charger's return goes straight to BMS P-. In this position the loads are disconnected, so the pack charges with the robot completely off, and the charger is never connected to the loads.
   - **ON / RUN:** the INA226 current monitor. All robot power passes through it. Its output is the monitored battery voltage, which also feeds the INA's load-side voltage tap.
4. **Four branches** leave the monitored battery node:

| Branch | Source | Feeds | Return |
|---|---|---|---|
| **Drive** | Battery voltage on the primary power board (a reworked "PDB V2") | Both BTS7960 motor drivers, with a 330 uF / 25 V bulk capacitor | The power board's main return, its own wire to BMS P- |
| **Logic 5 V** | The existing logic buck on the power board, retained | ESP32-S3, XIAO C6 and driver logic | Through the power board's shared ground bank |
| **Servo 5 V** | A dedicated adjustable buck, with its own pair of wires to a servo bank on the power board | Pan and tilt servos, with a 680 uF / 16 V capacitor | The buck's input return goes straight to BMS P-. The servo return runs separately to the buck output, not into the shared ground bank |
| **Mast** | A new battery-voltage and GND connector (JST) on the power board, carried up the mast to the masthead buck | The masthead board, which makes its own local 5 V (with a 470 uF / 16 V capacitor) for the camera, display and LiDAR | Independent masthead ground |

Why split it this way: a servo stall, a motor start or a radio burst on one branch cannot sag or inject noise into another, and the servo supply can be tuned to the servos without touching the logic.

## Star ground

The BMS P- output is the single ground point. **Four direct returns** land on it:

1. the charger GND,
2. the power board's main GND (which also carries the drive and logic returns),
3. the servo buck's input return,
4. the INA226's V- sense return.

The cell negative goes only to the BMS. The servo bank's own return is kept separate from the shared ground bank at the power board. Nothing else forms a second path to the pack.

Why it matters: when grounds are daisy-chained, motor current flowing through a shared ground wire lifts the ground of everything downstream, and the symptoms look like firmware bugs. (On this robot a single faulty ground wire to the IMU caused repeated resets before it was found and fixed.) One return point removes the shared path.

## Charging with the switch off

Switch to OFF / CHARGE, plug a USB-C supply into the charger port at the front, and the pack charges through the BMS (which handles cell balancing and protection). The charger sits on its own throw of the switch, so charging and running are never connected at the same time, and the fuse protects the charge branch.

The under-deck cassette carries the BMS, the charger and the power parts in one printed assembly. See [`PARTS.md`](PARTS.md) for the files and fasteners.

## Reliable switch-on

The switch sits in a rigid holder with a two-screw keeper, mounted on the foot of the right rear arch rail, with the leads keyed to the switch. Earlier versions mounted the switch behind a cutout in the body, and it was too loose to operate reliably. A solid holder bolted to the frame fixed that: the switch no longer moves when it is pressed, and switch-on has been reliable since.

## Masthead power

The mast is fed from a new battery-voltage and GND JST on the primary power board. The masthead buck converts it to local 5 V, with a 470 uF capacitor across the local rails, and the masthead ground is independent of the other branches. It feeds the camera, display and LiDAR. The I2C pair shares the mast cable. Servo power comes from the separate servo buck, not from the mast. The former 5 V mast connector on the power board is now a spare.

## Monitoring

An INA226 current monitor sits after the switch and measures battery voltage and current for everything the robot draws. The S3 reads it, reports it on the phone page and the status light, and uses it to shed radios and stop driving when the battery is low.

## What is not recorded here

- The main inline fuse is currently 5 A (builder's report). Buck models and ratings (logic, servo, mast) are not recorded in the schematic or the project files. Size the fuse and the converters for your own build. The servo buck is adjustable: set it to what your servos allow (the design notes propose 5.00 V, conditional on the servo rating).
- The schematic is a model built from the builder's reports and photos, dated 13-14 December 2026. Connector cavity order, the INA226 module's logic header and shunt rating, and the masthead regulator are marked as unverified on the sheet.
- No formal load test, temperature log or runtime figure is published.
