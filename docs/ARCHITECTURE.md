# Architecture

## Layers

```
phone / handheld
      | Wi-Fi (or BLE for the S3)
      v
XIAO ESP32-C6  "gateway"   external-antenna Wi-Fi, phone page, dev site, OTA
      |  Gladiator Link v2: typed, rate-limited messages
      |  UART preferred (S3 TX4/RX5 <-> C6 RX17/TX16), authenticated Wi-Fi as fallback
      v
ESP32-S3 N16R8  "brain"    motors, safety, sensors, mast control, retained logs
      |                |
      | PWM/enable     | I2C (GPIO8 SDA, GPIO9 SCL, 400 kHz)
      v                v
2 x BTS7960         INA226 (battery V/I), BNO085 IMU, head sensors
      |
   2 x track motors

ESP32-CAM (in the head)  camera stream, ST7789 face and status display, own Wi-Fi client
```

## Design rules that shaped the code

1. **The S3 is the authority.** The C6 and the phone only ask. The S3 decides whether to move, enforces the dead-man timer, owns arming and ownership (one controller at a time), and sheds radios when the battery is low. If the C6 dies the robot stops.
2. **Everything on the wire is typed.** `shared/` holds the headers used by both the S3 and the C6 (`GladiatorLink.h`, `RobotProtocol.h`, `DriveDatagram.h`, `ControlDatagram.h`, `OperatorProtocol.h` and friends), so both ends compile against the same message definitions.
3. **Two radios, two jobs.** The S3 keeps a recovery access point and BLE so you can always get in. The C6 carries the normal operator experience.
4. **Recovery is a first-class feature.** The S3 has a `/service` page for disarm, fault evidence, logs and OTA, independent of the C6.
5. **Sensors are modules.** Each sensor driver samples at its own rate and reports native measurements, derived values, timestamps and health. A dead sensor degrades, it does not block.

## Mechanical layout

- **Chassis:** a generic aluminium tank base with a 79 x 140 mm deck, 14 mm mast opening and a 4 x 18650 open battery holder.
- **Printed frame:** two arch rails clip into the chassis slots and carry the upper deck. The deck holds the S3 board and breadboard. Two BTS7960 boards sit on printed wedge mounts angled up and outward so their heatsinks get air. A power-board tray, an INA226 mount and a switch holder complete the body.
- **Power cassette:** a printed four-part assembly (carrier, BMS and buck tray, charger-port keeper, outer cover) fixed under the deck between the tracks. It holds the battery management board, a USB-C charger module with its port at the front, the INA226 monitor and the larger adjustable servo buck converter, all on heat-set inserts and screws, so every board can come out without desoldering the pack.
- **Mast and head:** a printed tube, a belt-driven pan stage (SG90 on a tensioning carriage), a tilt yoke (second SG90) and a head frame holding the ST7789 display, the matrix LiDAR and the camera case. The head is tilted and panned from the same interface as driving.

Orientation: the mast is the **front** of the robot. +Y forward, +X right, +Z up, origin at the rear-left of the deck. CAD names written before this convention was fixed keep their old direction words, see `docs/ORIENTATION.md` in the development repository.

## What to copy if you build something else

- The S3/C6 split with a typed link and a recovery path is the most reusable idea.
- The BTS7960 wedge mount, the arch-rail/deck pair and the under-deck power cassette are the most reusable parts.
- The head's belt-pan and balanced tilt are specific to the SG90 and the chosen sensors.
