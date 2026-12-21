# Firmware

Three programs, one shared protocol folder. Everything builds with PlatformIO.

| Target | Folder | Board | Framework |
|---|---|---|---|
| `gladiator_s3` | `firmware/` (`src/`) | ESP32-S3 N16R8 | Arduino |
| `gladiator_c6` | `firmware/gateway/` | XIAO ESP32-C6 | ESP-IDF |
| `gladiator_cam` | `firmware/cam/` | AI-Thinker ESP32-CAM | Arduino |

`firmware/shared/` is compiled into both the S3 and the C6 so the two ends of the link share message definitions.

## Build

All three images (S3, C6, CAM) were built from a clean copy of this tree with the placeholder secrets before release. Generated asset headers (`BoothAssets.h`, `HardwareTestAssets.h`) are created by the `pre:` scripts at build time.

```
pio run -e gladiator_s3                      # in firmware/
pio run -d gateway -e gladiator_c6           # C6 gateway
pio run -d cam -e gladiator_cam              # head camera
```

The upload ports in the `.ini` files (`COM25`, `COM30`) are what the author's PC used. Change them. `gladiator_s3_drive_bench` is the S3 image with the mast locked out, for driving tests with the servo supply off. `cyd_bench` is a sensor bench rig on a different board.

## Secrets

Passwords are never in the repository. Before building for a real robot:

1. Copy `shared/secrets.example.h` to `shared/secrets.h` and set the field, maintenance AP and OTA passwords.
2. Copy `platformio_local.ini.example` to `platformio_local.ini` for the OTA upload flag.
3. For the camera, copy `cam/src/LocalConfig.example.h` to `LocalConfig.h`.

Without these files the build uses the `change-me-*` placeholders. Do not leave them on a robot that anyone else can reach.

## Interfaces

- **C6 phone page:** join the gateway's own access point (default name `Gladiator-Gateway`) and open `http://192.168.8.1`. `/dev` is the development site (controller test, sensor views, link status, logs, firmware tools).
- **S3 recovery:** a maintenance AP (default `Gladiator-Setup`) serves `http://192.168.4.1/field` (drive) and `/service` (disarm, faults, logs, OTA). It works with no C6 at all.
- **BLE:** the S3 also accepts BLE drive control.
- **Link:** UART at the pins in `docs/ELECTRONICS.md`, with authenticated Wi-Fi as a fallback and a rate-limited, typed message set. Details in `firmware/docs/GLADIATOR_LINK.md`.

## Tests

Host-side tests (no hardware) are in `firmware/test/host/` and `firmware/tests/`, and browser-side checks in `firmware/tools/*.cjs`. The sensor drivers were bench-tested against the real parts, and drive, link and mast behaviour were exercised on the robot. Physical cable-loss, radio coexistence and motor watchdog timing are the areas to retest on your own build.

## Reading order for a new maker

1. `firmware/README.md`: sensor core, pin map, status light, OTA.
2. `firmware/docs/GLADIATOR_LINK.md`: the S3 to C6 protocol.
3. `firmware/shared/RobotProtocol.h`: the message types.
4. `firmware/src/main.cpp`, then `src/drive/` and `src/mast/`.
