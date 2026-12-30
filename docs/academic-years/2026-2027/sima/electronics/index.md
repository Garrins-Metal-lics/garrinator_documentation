---
title: "Electronics"
description: "Electronics planned for the SIMA robots: ESP32, TMC2209 drivers, 3S LiPo, IMU and eight lasers."
---

:::{admonition} In short
:class: tip
Each SIMA will be built around an ESP32 connected by Wi-Fi, with two stepper motors on TMC2209 drivers, a 9-axis MPU IMU and eight laser distance sensors, powered by a 3S LiPo battery.
:::

| Part | Role |
|------|------|
| **ESP32** | Runs the motion control and connects to the team's own 2.4 GHz Wi-Fi router |
| **2 × TMC2209** | Drive the two stepper motors, at 12 V |
| **3S LiPo battery** | Powers the robot |
| **9-axis MPU IMU** | Measures the rotation of the robot, for the [localization](../software/localization.md) |
| **8 laser sensors** | One on each face of the robot, so it does not crash into the walls |

The same motor drivers as on Garrinator's base (TMC2209) are used, so the team works with one driver family across all its robots.
