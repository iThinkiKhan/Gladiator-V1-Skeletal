# Parts

## Printed parts

STL files are in `cad/stl/`. File names are kept from the design work. All were designed around the measured parts listed further down, not around datasheets, so expect to re-measure and adjust.

### `chassis/`: body and drivers

| File | What it does |
|---|---|
| `Gladiator_Arch_Rail_Left_v4.stl`, `..._Right_v4.stl` | Arch rails that fasten to the chassis, carry the deck on three pegs each, and hold the heat-set inserts. The right rail has a shelf for the power switch. |
| `Gladiator_UpperDeck_v4.stl` | Upper deck: seats on the rail pegs, one hold-down screw per rail, carries the S3 board, breadboard, mast bearing bore and driver mounts. |
| `Gladiator_MastBase_spigot-3p5_chamfer-0p8_UP.stl` | Spigot that locates the mast in the aluminium chassis's 14 mm opening. |
| `Gladiator_DriverV5_Base_L.stl`, `..._R.stl` | Driver mount bases. Screw to the deck. A tongue and groove carries the wedge. |
| `Gladiator_DriverV5_Wedge_L.stl`, `..._R.stl` | Wedge that holds a BTS7960 board canted up and outboard so the heatsink fins get air. |
| `Gladiator_PowerTray_v5_print-on-rear-face.stl` | Tray for the power distribution board. |
| `Gladiator_PowerTray_v5_BaseLeft_print-tab-down.stl`, `..._BaseRight_...` | Feet that locate the tray. |
| `Gladiator_INA_Mount_v3.stl` | Upright mount for the INA226 monitor. |
| `Gladiator_SwitchHolder_v3.stl` | Holder for the power slide switch (M3 plus two M2). |

### `power-cassette/`: under-deck power

| File | What it does |
|---|---|
| `01_R9_Carrier.stl` | Carrier fixed under the deck. Posts and pads hold everything else. Print deck face down. |
| `02_R9_BMS_Buck_Tray.stl` | Tray that clamps the BMS board flat against the carrier and carries the servo buck and the INA226 on heat-set bosses. Print BMS face down. |
| `05_Charger_Port_Keeper.stl` | Holds the USB-C charger port at the front. |
| `06_R9_Outer_Cover.stl` | Outer cover with round screw collars and clearance for the INA terminals and the wire turn. Print floor down. |

M2 heat-set inserts (bore 2.8 x 4 mm) throughout: 4 in the carrier posts, 2 in the INA bosses, 2 in the tray buck bosses. Tray to carrier uses 4 x M2x6, the buck 2 x M2x5 with nylon washers, the INA 2 x M2x5 with washers. The model of this assembly is in the reference model (`R9 underbelly cassette`).

### `mast/`: mast, pan and tilt

| File | What it does |
|---|---|
| `01_Neck_Main_Stiff.stl` | Neck: collar that keys onto the mast, with the pan stage and a servo carriage. |
| `02_Mast_Tube_v2_Solid.stl` | The mast tube (printed, 20 mm). |
| `03_Pan_Raised_Pedestal.stl` | Pan bearing pedestal. |
| `04_Tilt_Yoke_Strong_WideBody.stl` | Tilt yoke. |
| `05_GH44_Tilt_Receiver_Balanced.stl` | Receiver that carries the head on the tilt servo horn. |
| `06_Pan_Drive_Pulley.stl` | Belt pulley driven by the pan servo. |
| `07_Pan_Servo_Carriage_WideBody.stl` | Sliding servo carriage that tensions the pan belt. |
| `09_Pan_Rotor_M2Nuts.stl` | Pan rotor. |
| `10_Pan_Retainer_Half_print2.stl` | Retainer halves for the pan bearing (print two). |

### `head/`: what rides on the tilt axis

| File | What it does |
|---|---|
| `08_Screen_Frame_v06_Pockets_54.5x36.stl` | Frame for the ST7789 display, with pockets for a small perfboard. |
| `Gladiator_Head_v05_ToF_Sensor_Frame.stl` | Frame for the SEN0628 matrix LiDAR. |
| `Camera_Service_v4_Tray.stl`, `Camera_Service_v4_Lid.stl`, `Camera_Service_v4_Plug_Clip_print2.stl` | ESP32-CAM case with a removable lid and plug clips (print two clips). |

`MANIFEST.csv` has a SHA-256 for every file.

### Notes

- The driver bases went through later variants (a deck-screw head recess and a countersunk pocket). The files here are the base release; which variant is on the finished robot was not re-checked for this release, and the difference is only the screw pocket.
- Not on this list on purpose: the optional shell, the speaker bracket, the antenna pylon, and everything designed after V1 was frozen.
- The INA226 upright mount in `chassis/` is the earlier INA position. The cassette now carries the INA226 too.

## Purchased parts

| Part | Notes |
|---|---|
| Tracked aluminium tank chassis | Generic base with two geared motors. Deck 79 x 140 x 2 mm, 14 mm mast opening centred at X 39.5, Y 113 from the rear-left corner, four slits that the rails use . Any similar chassis works if you adapt the rails. |
| ESP32-S3 N16R8 dev board on a breakout/expander | The brain. 16 MB flash, 8 MB octal PSRAM. |
| Seeed XIAO ESP32-C6 with external antenna | The gateway. |
| ESP32-CAM | Head camera and display controller. |
| 2 x BTS7960 driver boards with heatsink | One per track. |
| INA226 breakout, 0.002 ohm shunt | Battery voltage and current. |
| GY-BNO08X (BNO085) IMU | Orientation. |
| DFRobot SEN0628 8x8 matrix ToF LiDAR | Head sensor. |
| ST7789 display (landscape) | Face and status. |
| 2 x SG90 servos | Pan and tilt. |
| 4 x 18650 cells plus open 4-cell holder | Power. |
| 4S battery management board | In the power cassette. The cassette clamps a board about 3.25 mm thick; measure yours. |
| USB-C charger module and XT30 connectors | In-place charging and power leads. |
| Buck converter (servo rail) | Mounted by its own two 3 mm holes. |
| 60 x 40 mm power distribution board, breadboard strips, perfboard | Wiring. |
| Slide switch, fuse, 5 V converter | Power control. |
| Belt for the pan pulley | Pitch and length are in the pulley CAD (`06_Pan_Drive_Pulley`) and the reference model; not recorded separately here. |
| M2 and M3 screws and nuts, M2 heat-set inserts | Inserts: bore 2.8 mm x 4 mm deep in PLA. |

No part numbers or seller links are given. Boards with the same silkscreen are not always the same board, so measure yours.
