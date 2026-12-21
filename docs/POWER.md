# Power system

The power system is the most carefully engineered part of V1. It is built around isolated supplies for drive, logic, servos and the mast, a single star ground, charging that works with the robot switched off, and a switch that reliably turns the robot on.

![Power architecture](images/power-architecture.svg)

## Supply chain and independent subsystems

Everything runs from the one pack, through one fuse and one switch, and all robot power passes the INA226. After that it splits into **four independent branches**, each with its own regulation (where needed) and its own return wire:

| Branch | Source | Feeds | Return |
|---|---|---|---|
| **Drive** | Battery voltage straight from the distribution board | Both BTS7960 motor drivers | Each driver to the star junction |
| **Logic 5 V** | Made by the original power board | ESP32-S3, XIAO C6 and the driver logic | Independent return |
| **Servo 5 V** | Its own larger buck converter on an adjustable 5 V line | The pan and tilt servos | Independent return |
| **Mast 5 V** | Its own battery-voltage line up the mast to an independent buck on the masthead | ESP32-CAM, display, LiDAR | Independent return |

The point of this layout is isolation: a servo stall, a motor start or a radio burst on one branch cannot sag or inject noise into another. Each buck has its own input and output return, so no branch shares a ground wire with another until the star point.

The pack and charger sit ahead of all of this and are always connected:

- 4S 18650 pack in an open holder on the deck.
- 4S 40A BMS.
- USB-C 4S charger.

The wiring model (`cad/reference-model/`) holds separate fused inputs for the charger, the servo buck and the logic path, and checks the series order of fuse, switch and INA226.

## Star ground

Every return meets at one insulated junction, fed from the **P- output of the BMS** through the XT30 power plug. The cell negative goes only to the BMS. The motor drivers, the charger, the logic supply, the servo buck and the mast supply each run their own return wire to that junction, and nowhere else.

Why it matters: when grounds are daisy-chained, motor current flowing through a shared ground wire lifts the ground of everything downstream, and the symptoms look like firmware bugs. (On this robot a single faulty ground wire to the IMU caused repeated resets before it was found and fixed.) One return point removes the shared path.

## Charging with the switch off

The USB-C charger is wired to the pack side of the main switch. Plug in a USB-C supply under the chassis and the pack charges through the BMS (which handles cell balancing and protection) with the robot completely off. With the switch off, nothing but the charger touches the pack, and the switch never has to carry charge current.

The under-deck cassette carries the BMS, the charger and the power parts in one printed assembly. See [`PARTS.md`](PARTS.md) for the files and fasteners.

## Reliable switch-on

The main switch sits in a dedicated holder that screws to a shelf on the right arch rail, open at the rear for wiring. Earlier versions mounted the switch behind a cutout in the body, and it was too loose to operate reliably. A solid holder bolted to the frame fixed that: the switch no longer moves when it is pressed, and switch-on has been reliable since.

## Masthead power

The mast has its own battery-voltage line and its own independent 5 V buck on the masthead, with an independent return. The masthead distribution board then splits that 5 V into 5 V, GND, SCL and SDA buses, and the I2C pair shares the mast cable. Servo power comes from the separate servo buck, not from the mast buck.

## Monitoring

An INA226 with a 0.002 ohm shunt sits after the switch and measures battery voltage and current for everything the robot draws. The S3 reads it, reports it on the phone page and the status light, and uses it to shed radios and stop driving when the battery is low.

## What is not recorded here

- Fuse ratings and the buck models and current ratings (logic, servo, mast) were not written down in the project files. Size them for your own build.
- The mast's buck and its battery-voltage line are described from the builder's as-built robot. They are not yet in the CAD wiring model, which only has the logic and servo branches.
- The checks come from the wiring model plus the author's testing on the robot. No formal load test, temperature log or runtime figure is published.
