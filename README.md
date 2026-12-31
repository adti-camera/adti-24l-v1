# ADTi 24L V1 Mapping Camera

The ADTi 24L V1 is the first generation of ADTi's 24MP APS-C drone/UAV mapping cameras, with a plug-and-play control panel and an active cooling fan system. It works with most flight controllers and is compatible with PPK/RTK GNSS modules such as Emlid Reach for accurate mapping.

Official product page: [https://www.adti.camera/products/adti-24mp-24l-v1-surveyor-lite-drone-mapping-cameras](https://www.adti.camera/products/adti-24mp-24l-v1-surveyor-lite-drone-mapping-cameras)

## Highlights

- 24MP APS-C Sony CMOS sensor
- Active cooling fan to prevent overheating
- Works with most flight controllers
- Compatible with PPK/RTK GNSS modules such as Emlid Reach
- Lightweight 120 g body, 73 × 62 × 33.5 mm per feature list
- JPEG / RAW / RAW+JPEG stills; HDMI HD video output

## Power

10–25 V DC (LiPo or Li-ion). Avoid noisy, unregulated wall AC-DC adapters; use a clean
supply or the aircraft power system. Recommended shutter interval:
1.0 s per capture.

## Geotagging

The official page states compatibility with PPK/RTK GNSS modules such as Emlid Reach. It does not state direct real-time EXIF geotagging; plan on a PPK/RTK workflow unless ADTi confirms otherwise.

## Trigger and parameter settings

- PWM triggering via an ADTi PWM module
- GPIO triggering directly from the flight controller
- No MAVLink serial triggering

Set parameters with the buttons on the ADTi control screen.

Video: Cameras whose specifications do not mention RTSP do not support RTSP video preview in any software.

## Documentation

- [Specifications](specifications/adti-24l-v1-specifications.md)
- [Flight controller connection and parameters (ArduPilot / PX4)](guides/flight-controller-connection.md)
- [QGroundControl guide](guides/qgroundcontrol.md)
- [Mission Planner guide](guides/mission-planner.md)
- [Camera Assistant software](software/README.md)
- [Documentation history](CHANGELOG.md)

