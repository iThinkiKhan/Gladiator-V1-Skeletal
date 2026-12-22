# Gladiator-V1-Skeletal

*Gladiator V1. Completed and frozen on 21 December 2026 as [v1.0.0](https://github.com/iThinkiKhan/Gladiator-V1-Skeletal/releases/tag/v1.0.0). This repository is read-only; new work happens elsewhere.*

A small, low-cost, tracked robot with a pan/tilt sensor head, a camera and a face display, driven from a phone. Mostly 3D printed, built on a cheap aluminium tank chassis, and run by three ESP32 boards.

This is **Gladiator V1**: the first complete build, and the reason for the name. It is designed and built from the deck up, with the power system slung underneath. It works, it is documented here, and it is released as a **proof of concept for other makers**. It is not a step-by-step build guide. It gives you the design, the printable parts, the firmware and the reasoning, and expects you to be comfortable with CAD, soldering and embedded code.

| | |
|---|---|
| ![front](photos/front.jpg) | ![three-quarter](photos/three-quarter.jpg) |
| ![top](photos/top-down.jpg) | ![rear left](photos/rear-left-high.jpg) |

## Highlights

**1. A power system built properly** ([details](docs/POWER.md))

- **Isolated supplies.** One fuse, one switch and one power monitor feed everything, then four separate branches: drive, logic 5 V, a dedicated adjustable servo buck, and a separate battery line up the mast to its own local 5 V.
- **A single star ground** at the BMS P- output, with four direct returns (charger, power board, servo buck, INA226) and the servo return kept separate.
- **Charging with the robot off.** The master switch is a changeover: OFF / CHARGE connects only the USB-C 4S charger, ON / RUN connects only the loads, so the pack charges in place and the charger never touches the running robot. The [KiCad schematic](electronics/power-rebuild) is included.
- **Reliable switch-on.** The switch is in a rigid holder bolted to the frame.
- **Serviceable.** Every board in the cassette sits on heat-set inserts and screws and can come out on its own.

![Power architecture](docs/images/power-architecture.svg)

**2. Balance and assisted driving** ([details](docs/DRIVING_AND_BALANCE.md))

- **A balanced mast.** The head's tilt axis sits over the mast, with a compact tilt receiver and a stiff neck. The robot has not tipped since the final mast was installed.
- **Anti-tip drive control.** Soft-start ramps, slower reversals and ramp-down on release keep a top-heavy robot upright.
- **Three drive modes.** Manual, Assisted (IMU heading hold, turn control, tilt-limited speed, straight-line trim) and Precision for slow careful moves.

**3. A face on the mast** ([see it](docs/SCREEN.md))

The head's colour screen shows the robot's mood and health: ready, scanning, engaged, alert and hello faces, and plain-language status pages for faults. The images are renders from the real firmware renderer.

| | | |
|---|---|---|
| ![ready](docs/images/screen/ready.gif) | ![engaged](docs/images/screen/engaged.gif) | ![alert](docs/images/screen/alert.gif) |

## What it is

- **Drive:** two geared motors on a tracked aluminium chassis, each driven by a BTS7960 H-bridge board, powered from an open 4 x 18650 holder with a printed under-deck power cassette (BMS, USB-C charger, power monitor and servo buck).
- **Brain:** an ESP32-S3 (N16R8) owns motors, safety, sensors and the control state. It has a dead-man watchdog and power monitoring.
- **Radio:** a XIAO ESP32-C6 with an external antenna runs Wi-Fi, a phone control page and a development site. It talks to the S3 over a typed UART link, with Wi-Fi as a fallback.
- **Sensing:** INA226 battery voltage and current, BNO085 IMU, SEN0628 8x8 matrix ToF LiDAR in the head. A C4001 radar driver exists but is not installed.
- **Head:** a printed mast, a belt-driven pan stage and a servo tilt yoke (two SG90 servos). It carries a LiDAR, an ESP32-CAM and a small ST7789 display that shows a face and status.
- **Control:** phone over Wi-Fi or BLE. A handheld controller built for it lives in a companion project: [Universal-Robotics-Remote](https://github.com/iThinkiKhan/Universal-Robotics-Remote).

How it got here (the early frame, rails, deck and mast iterations) is told in the historical V0.5 repository [Gladiator-V0.5](https://github.com/iThinkiKhan/Gladiator-V0.5).

## What is in this repository

| Path | What |
|---|---|
| [`cad/stl/`](cad/stl) | Every printed part on the finished robot, as STL, grouped into `chassis/`, `power-cassette/`, `mast/` and `head/`. |
| [`cad/reference-model/`](cad/reference-model) | The full FreeCAD assembly of the robot (parts, electronics, wiring envelopes). |
| [`firmware/`](firmware) | PlatformIO source for the S3 (`src/`), the C6 gateway (`gateway/`) and the ESP32-CAM head (`cam/`), the shared protocol headers (`shared/`), host tests and bench tools. |
| [`docs/POWER.md`](docs/POWER.md) | The power system: isolated supplies, star ground, charging, switch, masthead power. |
| [`docs/DRIVING_AND_BALANCE.md`](docs/DRIVING_AND_BALANCE.md) | Mast balance and the assisted-driving firmware. |
| [`docs/SCREEN.md`](docs/SCREEN.md) | The masthead screen: faces and status pages. |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | How the system fits together and why. |
| [`docs/PARTS.md`](docs/PARTS.md) | Printed-part list with what each does, and the parts you have to buy. |
| [`docs/ELECTRONICS.md`](docs/ELECTRONICS.md) | Pin map, power and I2C notes, head wiring. |
| [`docs/PRINTING.md`](docs/PRINTING.md) | What worked for printing, inserts and fit. |
| [`docs/FIRMWARE.md`](docs/FIRMWARE.md) | Building, provisioning secrets, the link protocol, the phone interface. |
| [`docs/STATUS.md`](docs/STATUS.md) | What is proven, what is not, and known limits. |

## What it is not

- It is **not a kit**. The chassis is a generic tracked aluminium tank base. Its measurements are in `docs/PARTS.md`, so you can adapt the mounts to yours.
- There is **no G-code**. Slice the STLs with your own printer profile.
- There is **no shell** on this build. An optional body shell was designed but is not on the finished robot and is not included.

## Where it goes next

V1 is finished. Its limit is the method: it grows upward from the deck, so it can only use a small part of the robot's footprint. The next robot (V2) designs the body around the whole footprint from the start (sponsons over the tracks, enclosed tracks, encoders, more sensors). That work lives in a separate repository, and V1 stays here as the slim, cheap first build. See [`docs/STATUS.md`](docs/STATUS.md).

## Safety

A tracked robot with 18650 cells, geared motors and high-current drivers can start fires and pinch fingers. Test on blocks with the tracks off the ground, fit a fuse and a power switch, never charge cells unattended, and treat every number here as unverified until you have measured it on your own build.

## License

- Firmware and tools: [MIT](LICENSE).
- CAD, STL files, photos and documentation: [CC BY-SA 4.0](LICENSE-HARDWARE.md). Use them, change them, share them under the same terms, and credit this project.

Made by Jim. This version is finished, so forks are welcome but changes are no longer taken here.
