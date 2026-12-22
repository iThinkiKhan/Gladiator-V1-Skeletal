# Status of V1

Gladiator V1 is **complete as a design and as a working robot**. Photos in the README show the finished state.

**Frozen on 21 December 2026 as v1.0.0.** The files stay as they are from here on.

Firmware source versions in this release: S3 Mast operator v27 (manual, assisted and precision drive modes), C6 gateway 2.4.39, camera head masthead 1.4.9.

## Works

- Driving from a phone (Wi-Fi via the C6, or BLE or the recovery page via the S3), with dead-man, arming and power-level limits.
- Battery voltage and current monitoring; IMU and ToF sensing; status light.
- Pan and tilt head with a camera stream and a display face.
- Charging in place and power monitoring through the under-deck power cassette.
- Over-the-air updates for the S3 and the C6, and a recovery path that does not depend on the C6.

## Not proven or not done

- No mass, runtime, top speed or thermal numbers are published. The BTS7960 boards run with heatsinks up and away from the tracks, but sustained high-power heat has not been logged.
- The matrix LiDAR is read and displayed, but autonomy (obstacle avoidance, mapping) is not built on it.
- The C4001 radar driver exists but no radar is installed.
- There are no wheel encoders. Track speed is not measured (encoders are planned for the next version).
- Structural strength of the mast under impact has not been tested.
- Several fastener lengths and the exact driver-mount variant are not recorded in the files.

## Known compromises

- Wiring is hand-soldered breadboard and perfboard with Dupont leads. It works, it is not tidy, and it is the first thing a second revision should replace.
- Everything is exposed. There is no shell, so no protection from dust or water.

## What changes next

V1 is built from the deck up, so its usable volume stops at the deck. The follow-up (V2) is designed around the full footprint from the start, with a new body (full-width sponsons, enclosed tracks), wheel encoders, more floor and range sensors and a better-organised harness. It is developed in a separate repository. V1 stays here as the simple, cheap, buildable reference.

## How to read the history

If you want to know why a part looks the way it does, the development repository has the dated design notes. This repository is deliberately a clean snapshot.
