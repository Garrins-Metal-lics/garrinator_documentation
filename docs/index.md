---
title: Garrins Metàl·lics
description: Student robotics team of the Universitat de Vic – UVic-UCC building a coordinated team of autonomous robots for Eurobot 2027.
thumbnail: images/team.png
---

```{figure} images/team.png
:alt: The Garrins Metàl·lics team standing together behind the red team banner
:width: 100%

The Garrins Metàl·lics team, Universitat de Vic – UVic-UCC.
```

Garrins Metàl·lics is the student robotics team of the Universitat de Vic – Universitat Central de Catalunya (UVic-UCC). We design, build and program autonomous robots for **Eurobot**, an international competition where robots play on their own, with no remote control, in 100-second matches on a 3 × 2 m table.

For **Eurobot 2027** we are building a team of robots that work together: a **main robot** that moves in any direction and plans the work of the others, a **modular actuator** that handles the game elements, and **eight small SIMA robots**, now in the design phase.

## What makes our system different

**A camera that corrects itself during the match.** A camera above the table finds every robot through printed markers. It is not calibrated only once: it keeps recalculating its own position while the robots play, so a knock on the camera mount does not spoil the measurements. → [Localization](academic-years/2026-2027/garrinator/software/localization.md)

**One robot that coordinates the others.** The main robot plans its own route, and a swarm controller in the Computing Zone gives each small robot a goal and a route. The small robots estimate their own position with only an IMU and their wheel steps, so they stay simple and cheap. → [How the robots work together](academic-years/2026-2027/system-architecture/index.md)

**A position that does not drift.** Wheels slip, so counting wheel turns slowly loses track of the robot. Two filters fuse the wheels with a motion sensor, the global one adds the camera, and, new this year, laser sensors confirm that the robot is aligned before it acts. → [Localization](academic-years/2026-2027/garrinator/software/localization.md)

**Our own hardware.** The mechanics, the circuit boards and the firmware are designed by the team. The gearboxes are 3D printed and the structure is parametric, so it can be changed without starting from scratch. → [Mechanics](academic-years/2026-2027/garrinator/mechanics/index.md) · [Electronics](academic-years/2026-2027/garrinator/electronics/index.md)

**Tested before it touches the table.** The robot's control software runs first in a simulation on a computer, then through automatic tests on the real board, wheel by wheel. → [Testing](academic-years/2026-2027/garrinator/software/simulation_testing.md)

**Circuit boards designed with an AI assistant.** An AI agent works inside our PCB design software under the engineer's supervision, together with our own automatic checks. → [AI-Assisted PCB Design](academic-years/2026-2027/garrinator/electronics/ai_pcb_design.md)

## Beyond what the competition requires

| Area | What we built | Why it goes further |
|------|---------------|---------------------|
| Autonomy | Self-recalibrating camera localization and a planner that coordinates a team of robots | Coordinating a swarm is our own choice, not a rule |
| Mechanics | 3D-printed gearboxes, encoders on the wheel shaft, a modular internal tower | Designed for precision and quick repairs |
| Electronics and control | Our own boards and a control link that stops the robot safely if it fails | Safety is built in from the start |
| Tools | A simulator of the robot's electronics, automatic tests, a live dashboard and a virtual copy of the actuator | We can develop and check the robot without risking the hardware |

## Contact

[garrinsmetalics@gmail.com](mailto:garrinsmetalics@gmail.com) · Full documentation: [Challenge 2026-2027](academic-years/2026-2027/index.md)
