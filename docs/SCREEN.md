# The masthead screen

The head carries a small 320 x 170 ST7789 colour display, driven by the ESP32-CAM. It shows the robot's face and, when something needs attention, a status page. It is for the person standing next to the robot: you can see at a glance whether it is ready, driving, scanning or in trouble.

**These images are not photographs.** They are frames from the PC preview tool (`firmware/tools/screen_preview/`), which runs the real firmware renderer against a fake panel. What you see is what the display draws, at about the same frame rate it reaches over its 4 MHz SPI link. The text on the screens is sample data, including the gateway address.

## Faces

Each mode has its own colour and expression. The mode pill in the top right names it.

| | |
|---|---|
| ![boot](images/screen/boot.gif) **Boot.** The wordmark is revealed by a scan line, then real camera, Wi-Fi and gateway states. | ![ready](images/screen/ready.gif) **Ready.** Cyan. The eyes blink and glance around. |
| ![scanning](images/screen/scanning.gif) **Scanning.** Blue. A sweep beam crosses the screen and the pupils follow it. | ![engaged](images/screen/engaged.gif) **Engaged.** Orange. The robot is being driven. Eyes narrow and pupils widen as the front LiDAR range closes. |
| ![alert](images/screen/alert.gif) **Alert.** Red. Wide eyes, shaking pupils and flashing hazard triangles when something is very close. | ![hello](images/screen/hello.gif) **Hello.** Green arcs with sparkles, for greeting people. |

The footer of every face shows a battery bar and voltage, the nearest front LiDAR range with proximity segments, Wi-Fi strength, and a message line.

## Status pages

When something is wrong, the face gives way to a status page: an icon, a plain-language title, the action to take, six health tiles (S3, power, IMU, LiDAR, camera, radar) and the mast and link state.

| | |
|---|---|
| ![status](images/screen/status.gif) **Healthy.** Ready for manual control. | ![check](images/screen/check.gif) **Check.** For example, IMU orientation missing. |
| ![fault](images/screen/fault.gif) **Fault.** For example, the gateway is not responding. | ![pages](images/screen/status-pages.png) The earlier plain status pages for other faults (camera missing, power monitor offline, Wi-Fi lost). |

## Where it lives

- `firmware/cam/src/FaceRender.h` draws all of the artwork. `FrameCanvas.h` holds a full-screen frame in PSRAM and pushes only the changed tiles, which roughly doubles the frame rate and removes flicker.
- `firmware/cam/src/OperatorStatus.h` chooses between the face and the status pages from the data the robot already has.
- Every number on screen comes from real data (battery voltage from the S3, front range from the LiDAR, Wi-Fi strength from the camera board). Nothing is synthesised, and the screen sends no commands.
- Display wiring is in [`ELECTRONICS.md`](ELECTRONICS.md). The full overview of the full-size contact sheet is [here](images/screen/contact-sheet.png).
