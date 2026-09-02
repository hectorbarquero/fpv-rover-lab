# FPV Rover Lab

A custom FPV ground rover built from repurposed RC hardware, custom electronics, radio systems, sensors, and embedded control.

The project started as a rebuilt RC platform assembled from mismatched and salvaged parts. It’s evolving into a programmable long-range robotic vehicle for experimenting with FPV, telemetry, sensing, Arduino-based control, and remote operation.

<p align="center">
  <img src="docs/images/rover-side.jpg" width="100%">
</p>

## Overview

Rather than using a complete off-the-shelf RC platform, the rover combines components from different systems into a single working vehicle.

Current capabilities include:

* 2.4 GHz RC steering and 80km/hr throttle control
* 5.8 GHz live FPV video up to 1km long-range viewing
* independent drive and FPV power systems for stability
* custom power distribution and wiring
* modified chassis and component mounting
* onboard analog camera and video transmitter
* FPV goggle operation
* repairable and replaceable modular components

The next stage is adding embedded control and sensors so the vehicle can collect data and eventually perform semi-autonomous behaviours.

## Hardware

| System     | Hardware                      |
| ---------- | ----------------------------- |
| Chassis    | Modified 4WD RC platform      |
| Radio      | Spektrum DX3                  |
| Receiver   | Spektrum SR415                |
| Drive      | Brushed motor + ESC           |
| Steering   | Servo                         |
| Main power | 2S LiPo                       |
| FPV camera | RunCam Spotter                |
| Video      | 5.8 GHz analog FPV            |
| FPV power  | Dedicated 2S battery + 5V BEC |
| Controller | Arduino, planned              |
| Sensors    | Expansion planned             |

## Architecture

```text
                    FPV SYSTEM
              ┌───────────────────┐
              │   FPV Battery     │
              │      2S LiPo      │
              └─────────┬─────────┘
                        │
                       BEC
                        │ 5V
                        ▼
              ┌───────────────────┐
              │ Camera / 5.8 GHz  │
              │       VTX         │
              └─────────┬─────────┘
                        │ RF
                        ▼
                   FPV Goggles


                    DRIVE SYSTEM
              ┌───────────────────┐
              │   Main 2S LiPo    │
              └─────────┬─────────┘
                        │
                        ▼
                   ┌─────────┐
                   │   ESC   │──────► Motor
                   └────┬────┘
                        │
                 Spektrum SR415
                    │       │
                    │       └──────► Steering Servo
                    │
              2.4 GHz Radio
                    ▲
                    │
              Spektrum DX3
```

## Development roadmap

### Phase 1: RC platform

* [x] rebuild donor RC chassis
* [x] repair drivetrain and steering
* [x] integrate radio receiver
* [x] configure forward / brake / reverse
* [x] establish reliable LiPo power system

### Phase 2: FPV

* [x] install onboard camera
* [x] add 5.8 GHz video transmitter
* [x] build isolated FPV power system
* [x] verify live video through goggles
* [x] perform initial FPV driving tests

### Phase 3: Embedded systems

* [ ] integrate Arduino controller
* [ ] add battery voltage monitoring
* [ ] add distance / obstacle sensors
* [ ] collect vehicle telemetry
* [ ] add lighting and status indicators
* [ ] interface RC signals with microcontroller

### Phase 4: Long-range / robotics

* [ ] investigate longer-range control radio
* [ ] GPS position sensing
* [ ] telemetry downlink
* [ ] failsafe behaviour
* [ ] autonomous emergency stop
* [ ] waypoint / assisted navigation experiments

## Design philosophy

This isn’t intended to be a polished commercial RC build.

The rover is deliberately a **Frankenstein platform**: existing RC hardware, fabricated mounts, repurposed components, custom wiring, embedded electronics, and software are combined as needed.

That makes it useful as a test bed where individual systems can be modified without designing an entire vehicle from scratch.

## Build gallery

<p align="center">
  <img src="docs/images/electronics.jpg" width="32%">
  <img src="docs/images/chassis.jpg" width="32%">
  <img src="docs/images/camera.jpg" width="32%">
</p>

<p align="center">
  <img src="docs/images/fpv-goggles.jpg" width="32%">
  <img src="docs/images/rover-complete.jpg" width="32%">
  <img src="docs/images/rover-fpv.jpg" width="32%">
</p>

## Repository

```text
fpv-rover-lab/
├── arduino/          # embedded controller firmware
├── docs/
│   ├── images/       # build photos
│   ├── wiring/       # wiring diagrams
│   └── notes/        # design and test notes
├── hardware/         # component specifications
├── telemetry/        # future telemetry tools
└── README.md
```

## Status

**Active development**

The rover is currently operational under manual RC control with working onboard FPV. Embedded sensing, telemetry, and Arduino integration are the next major development stages.
