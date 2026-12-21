# Electronics

Values below come from the firmware source (`firmware/src/BoardConfig.h`) and bench notes. Check them against your own boards before powering anything.

## Power

The full power design (isolated branches, star ground, charging, switch) is in [`POWER.md`](POWER.md). The notes below are the wiring details.

- Open 4 x 18650 holder (series), with a battery-management board, a USB-C charger module (charges in place through a port at the front) and XT30 power connectors, all in the under-deck power cassette. The main fuse sits straight after the BMS P+ output, ahead of the changeover switch and the INA226, so it protects everything (currently a 5 A fuse; size it for your own motors and drivers).
- Motor power goes to the BTS7960 boards directly from battery voltage. Never power the motors from USB.
- The servos have their own dedicated adjustable buck converter, with its own pair of wires to a servo bank on the power board and a separate return. The logic 5 V is made by the original power board's buck, which was kept. The masthead gets battery voltage and GND from a new JST on the primary power board, and its own buck makes the local 5 V on an independent masthead ground, with a capacitor across it. Every branch ultimately returns to the star ground at BMS P-. Model numbers and ratings are not recorded. See [`POWER.md`](POWER.md) and [`../electronics/power-rebuild/`](../electronics/power-rebuild).
- An INA226 with a 0.002 ohm shunt, also in the cassette, monitors battery voltage and current. Its I2C address is auto-detected over 0x40-0x4F.

## Motor drivers (S3 GPIO)

| Track | Signal | GPIO |
| --- | --- | ---: |
| Right | R_EN | 16 |
| Right | RPWM | 17 |
| Right | L_EN | 11 |
| Right | LPWM | 12 |
| Left | R_EN + L_EN (tied) | 2 |
| Left | RPWM | 42 |
| Left | LPWM | 41 |

R_IS and L_IS are unused. Both drivers use the same logical polarity, so forward/reverse command both tracks together and left/right command opposite directions.

## I2C and the S3's USB pins

SDA is GPIO8 and SCL GPIO9 at 400 kHz. **Do not use GPIO19/GPIO20 for I2C**: they are the native USB D-/D+ pins on this board. Devices on the bus: INA226, BNO085 IMU (0x4A/0x4B reserved), and the head sensors.

## S3 <-> C6 link

S3 TX = GPIO4, RX = GPIO5. C6 RX = GPIO17, TX = GPIO16. Crossed, with a shared ground.

## Status light

The on-board WS2812 on GPIO48 reports reset reason, armed/driving state, bus faults and link state with colour codes. They are listed in `firmware/README.md`. Some S3 board revisions wire it to GPIO38: change `STATUS_LED_PIN`.

## Head (ESP32-CAM + ST7789)

SPI display wired to the camera board: DC on GPIO2, MOSI on GPIO13, CS on GPIO15, SCLK on GPIO14. **DC on GPIO12 gave a blank display**; GPIO2 fixed it. Notes in `firmware/docs/`.

Two SG90 servos (pan and tilt) run from the servo buck, with a bulk capacitor on the head board. The matrix LiDAR (SEN0628) sits on the head and uses I2C. Battery voltage for the masthead buck and the I2C pair are run up the mast, and the masthead distribution board shares out the 5 V, GND, SCL and SDA.

## Things that bit us

- A faulty ground wire to the IMU caused repeated resets that looked like firmware bugs.
- Powering from USB while the battery is connected can back-feed and cause dropouts. Treat a USB cable plugged in while the battery is on as a likely cause of odd resets.
- The head's I2C and servo currents share the mast cable. Keep servo power wiring thick and I2C short.
