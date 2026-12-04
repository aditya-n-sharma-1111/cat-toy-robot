# Cat Toy Robot

A small, safe, palm-sized robot that moves like prey so my cat will chase it.
It starts as a remote-controlled rover and grows into an autonomous, cat-aware ROS 2 robot.

> Status: Phase 0 — spec & setup

## Goals (v1.0)
- Cat engages for 5+ minutes per session
- 30 minutes of play per charge
- Survives being batted and flipped; stops itself safely when stuck
- Fully documented: wiring, design decisions, demo video

## Roadmap
| Phase | What | Tag |
|---|---|---|
| 0 | Spec, hazards, parts list | — |
| 1 | RC rover on the bench (ESP32, motors, battery) | v0.1 |
| 2 | Closed-loop motion (encoders, IMU, PID, odometry) | v0.2 |
| 3 | Prey behaviour (state machine, randomness, failsafes) | v0.3 |
| 4 | ROS 2 via micro-ROS + Gazebo twin | v0.4 |
| 5 | Cat-aware vision (stretch) | v0.5 |
| 6 | Shell, docs, demo video | v1.0 |

## Repository layout
```
docs/          requirements, hazards, BOM, decisions (ADRs), engineering log
firmware/      ESP32 firmware (PlatformIO)
ros2_ws/src/   ROS 2 packages (Phase 4+)
hardware/      schematics, wiring photos, CAD
media/         photos and demo videos (keep large files out of git; link them)
```

## Build & run
_To be filled in Phase 1._

## Safety
See [docs/hazards.md](docs/hazards.md). The robot is designed to stop by default whenever anything is unknown.

## License
MIT — see LICENSE.
