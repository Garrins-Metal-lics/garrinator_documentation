---
title: "Testing"
description: "Automated tests of the SIMA robots, with the microcontroller simulated in code."
---

:::{admonition} In short
:class: tip
Like Garrinator, the SIMA robots have their own automated tests. Since the robots are not built yet, the microcontroller is simulated in code, so the software can be tested before any hardware exists.
:::

:::{note}
**Status: in development.**
:::

## Automated tests

- **Same approach as Garrinator.** The SIMA software follows the same method as [Garrinator's testing](../../garrinator/software/simulation_testing.md): every change is checked by automated tests before it reaches a robot.
- **A simulated microcontroller.** Only the microcontroller is simulated, in code. The control, odometry and communication software run against that simulated board exactly as they would on the real one.
- **Ready before the hardware.** Because the tests do not need a physical robot, the software of eight robots can be developed and checked while the robots are still being designed.

## On the real robot

Once the SIMA robots are built, the same tests will be completed with checks on the real robot: known distances and angles to calibrate the motors and the odometry, and the lasers to confirm that the robot keeps clear of the walls.
