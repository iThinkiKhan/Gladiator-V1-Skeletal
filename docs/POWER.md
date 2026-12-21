# Power system

The power system is the most carefully engineered part of V1. It is built around three separate power domains, a single star ground, charging that works with the robot switched off, and a switch that reliably turns the robot on.

![Power architecture](images/power-architecture.svg)

## The three domains

| # | Domain | What it is | What it feeds |
|---|---|---|---|
| 1 | **Pack and charging** | 4S 18650 pack in an open holder, a 4S 40A BMS and a USB-C 4S charger. Always connected, never switched. | The switch (through the BMS output). |
| 2 | **Switched drive power (VBATT)** | Power switch, INA226 monitor, inline fuse. | Both BTS7960 motor drivers and the power distribution board. |
| 3 | **Regulated 5 V** | A buck converter in the under-deck cassette. | ESP32-S3, XIAO C6, driver logic, INA226, pan and tilt servos, and the whole masthead (ESP32-CAM, display, LiDAR) through its distribution board. |

Keeping the domains apart is the point. Motor current, servo current and logic current each live on their own conductors, and only meet at the star ground below. The wiring model checks this layout: the charger sits ahead of the switch, the switch and INA226 are in series, the fuse comes before the drivers and distribution board, and no battery voltage goes up the mast.

## Star ground

Every ground in the robot returns to one point: the **P- output of the BMS** (through the XT30 power plug). The cell negative goes only to the BMS, so nothing else can create a second path to the pack. The drivers, the 5 V rail, the INA226 sense return, the masthead GND bank and the logic boards all run back to that one point.

Why it matters: when grounds are daisy-chained, motor current flowing through a shared ground wire lifts the ground of everything downstream, and the symptoms look like firmware bugs. (On this robot a single faulty ground wire to the IMU caused repeated resets before it was found and fixed.) One return point removes the shared path.

## Charging with the switch off

The USB-C charger is wired to the pack side of the main switch. Plug in a USB-C supply under the chassis and the pack charges through the BMS (which handles cell balancing and protection) with the robot completely off. With the switch off, nothing but the charger touches the pack, and the switch never has to carry charge current.

The cassette holds the BMS, the charger, the INA226 and the 5 V buck in one printed assembly. See [`PARTS.md`](PARTS.md) for the files and fasteners.

## Reliable switch-on

The main switch sits in a dedicated holder that screws to a shelf on the right arch rail, open at the rear for wiring. Earlier versions mounted the switch behind a cutout in the body, and it was too loose to operate reliably. A solid holder bolted to the frame fixed that: the switch no longer moves when it is pressed, and switch-on has been reliable since.

## Masthead power

The masthead gets its own small distribution board with four buses: 5 V, GND, SCL and SDA. A single four-pin plug carries all four up the mast. Servo power and signal run on their own harnesses. Keeping battery voltage off the mast limits what can go wrong in a moving, flexing cable.

## Monitoring

An INA226 with a 0.002 ohm shunt sits after the switch and measures battery voltage and current. The S3 reads it, reports it on the phone page and the status light, and uses it to shed radios and stop driving when the battery is low.

## What is not recorded here

- The fuse rating and the 5 V buck's model and current rating were not written down in the project files. Size them for your own build.
- Wire gauges and lengths are in the CAD harness model, but they were not all measured on the finished robot.
- The checks above are from the wiring model (net-list and ERC checks), plus the author's testing on the robot. No formal load test, temperature log or runtime figure is published.
