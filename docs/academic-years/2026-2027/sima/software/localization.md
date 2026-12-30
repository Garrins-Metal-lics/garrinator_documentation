---
title: "Localization"
description: "How each SIMA robot estimates its own position by fusing an IMU with step-based odometry."
---

:::{admonition} In short
:class: tip
Each SIMA estimates its own position on board by fusing two cheap sources: an IMU and the odometry computed from the steps sent to its motors. The overhead camera also sees every SIMA, and the swarm controller uses those positions to plan.
:::

## How it works

- **Step-based odometry.** A SIMA has no wheel encoders. Its motors are steppers, so the rotation of each wheel is computed from the theoretical number of steps sent to it. From the two wheel angles, the robot estimates its speed and how far it has moved. This is an open-loop estimate: it assumes that the motors do not lose steps and that the wheels do not slip.
- **IMU.** A 9-axis MPU IMU measures the rotation of the robot directly. It corrects the heading, which is where step-based odometry is weakest, for example when a wheel slips while turning.
- **Fusion.** The two sources are fused into one estimate of the position and orientation of the robot, using only these data. The filter will most likely run on the robot's own ESP32; the exact approach is being evaluated.

## Seen from above

Each SIMA carries an ArUco marker on top. The overhead camera of the Computing Zone locates it like any other robot, and the [swarm controller](navigation.md) uses those positions to plan the routes of the whole team.

## Why this approach

Encoders, LiDAR or cameras on every SIMA would make each robot more expensive and more complex. Stepper motors already know how far they should have turned, and an IMU is cheap. Fusing the two gives a usable position with the minimum hardware.
