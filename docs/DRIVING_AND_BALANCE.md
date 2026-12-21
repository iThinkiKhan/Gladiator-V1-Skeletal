# Balance and assisted driving

A tall mast with a heavy head makes a small tracked robot top-heavy. Two pieces of work turned that from a problem into a strength: a mast that is balanced mechanically, and drive firmware that keeps the robot from tipping itself over. Since the final mast went on, **the robot has not tipped**.

## Mechanical balance

The head (camera, display, LiDAR, servo and frame) is roughly 100 g sitting on top of a tall printed mast, so where its mass sits decides everything.

- **Pivot over the mast.** The tilt yoke and the whole tilting head are placed 26 mm toward the rear so the tilt axis sits over the mast instead of in front of it. The head's weight loads the tube instead of levering the robot forward.
- **Compact tilt receiver.** The carrier side of the receiver is 2.5 mm shorter, bringing the camera, LiDAR and display 2.5 mm closer to the tilt axis. In the CAD model that lowers the payload's lever arm from about 21.6 mm to 19.2 mm and the level holding moment on the tilt servo by about 11.5 percent. (These are CAD estimates with assumed print fill, not measured weights.)
- **Taller, but not too tall.** The mast was extended by 20 mm. A +40 mm version was drawn and dropped because it tipped in the model.
- **Stiff neck and tube.** The neck was stiffened and the mast tube is printed solid, so the structure does not flex under load.
- **Belt pan drive.** The pan servo is mounted off-axis on a sliding carriage with a tensioner. The belt gives a full 180 degree flip so the display face can be presented.

The balance work is in `cad/` (`mast-v2/` and `head/`).

## Anti-tip drive firmware

A balanced head still has inertia. The firmware limits what the tracks can do so that inertia never wins.

- **Soft-start ramps.** Track commands change by 5 percent per control step, which takes 200 ms to reach 50 percent power.
- **Slower toward reverse.** Fast forward stops and fast reverse starts are the moves that pitch the robot forward over the mast end, so any change toward reverse uses a slower step (2 percent, 500 ms to 50 percent).
- **Ramp on release.** Letting go of the stick while moving forward ramps the tracks down instead of coasting, so a forward stop cannot pitch the robot over. Reversing, spinning and every safety stop still cut power immediately.
- **Zero crossing.** A direction change always passes through zero before energising the other half of the BTS7960, which protects the driver.

## Assisted driving

The operator always holds the dead-man and chooses the direction. The assist only shapes the two track commands. It is bypassed when you release, on watchdog timeout and on disarm.

There are three modes:

| Mode | What it does |
|---|---|
| **Manual** | Direct track control with the ramps above. |
| **Assisted** | Heading hold, turn-rate control, tilt limiting, straight-line trim, smoothed acceleration. Up to full power. |
| **Precision** | The same assist with a 40 percent power ceiling, a start boost to get small commands moving, and gentler acceleration, for slow careful moves. |

What assisted driving does, using the BNO085 IMU:

- **Heading hold.** Drive straight and the robot remembers its heading and corrects drift with a PID loop on yaw error and yaw rate, limited to a small steering correction. If it is blocked or picked up and the error passes 35 degrees, it gives up and takes the new heading instead of fighting you.
- **Turn control.** While you steer, the robot compares the commanded turn rate with the measured one and trims the correction.
- **Tilt limiting.** Past 12 degrees of tilt, the speed limit starts coming down, reaching half the ceiling by 25 degrees but never below 45 percent, so there is enough power left to climb back off a slope.
- **Straight-line trim.** The two tracks are not equally strong, and the difference changes with power, so a trim table interpolated at 25, 50, 75 and 100 percent evens them out. It was measured with the robot's own tools (`firmware/tools/tune_straight.py`, `track_drift.py`, `drive_calibrate.py`).
- **Smooth acceleration and fade.** Speed changes are slew-limited, with a lower rate toward reverse, and steering is faded at high speed to keep turns gentle.

The source is in `firmware/src/drive/` (`Assist.h`, `Ramp.h`, `StraightTrim.h`). It has host tests in `firmware/tests/` that run without a robot.

## What is not claimed

No tipping angle, top speed or stopping distance numbers are published. "Has not tipped" is the builder's experience since the final mast was installed, not a test result. The tuning constants were set on one robot and one set of tracks, so expect to re-tune them on yours.
