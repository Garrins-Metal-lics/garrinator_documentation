---
title: "Control"
description: "The motion control planned for the SIMA robots."
---

:::{admonition} In short
:class: tip
The team will write its own motion control for SIMA, so that each robot travels exact distances, turns exact angles and keeps clear of the walls.
:::

## The idea

- **Own control.** The motion control runs on the ESP32 of each SIMA and is written by the team, adapted to the robot and to the Eurobot 2027 game.
- **Calibrated motors.** The two stepper motors, driven by TMC2209 drivers, are calibrated so that the robot travels exact distances and turns exact angles, which is also what makes the step-based odometry reliable.
- **Lasers against collisions.** Eight laser distance sensors, one on each face of the robot, measure the distance to what surrounds it, so the robot does not crash into the walls.
