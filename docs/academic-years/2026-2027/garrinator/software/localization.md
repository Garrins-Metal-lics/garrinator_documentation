---
title: "Localization"
description: "Camera-based localization of the Garrins Metàl·lics robots with continuous self-recalibration."
---

:::{admonition} In short
:class: tip
A camera above the table reads printed markers to find every robot, and keeps correcting its own position during the match. On the robot, two EKFs fuse the wheel encoders and the IMU, and the global one adds the camera position.
:::

## How it works

The camera sees the whole 3 × 2 m table. Two kinds of printed ArUco markers are in view:

- **Reference markers** at fixed, known points of the table. From them, the system computes where the camera is.
- **Markers on the robots** (Garrinator, the SIMA robots and the opponent) and on game elements. Once the camera position is known, each of these is placed on a common map of the table.

The result is the position and orientation of every robot, published in ROS 2 for the planners and for the [Computing Zone](../../web-programming/computing_zone.md).

:::{iframe} /diagrams/localization.html
:width: 100%
From the camera image to the position of the robot. Drag a card or the background to move it; double-click to recentre.
:::

## Fusion on the robot: two EKFs

The robot's own sensors are fast but drift; the camera is absolute but slower. Two **Extended Kalman Filters** (`robot_localization`, 2D) combine them:

| Filter | Rate | Inputs | Output |
|--------|------|--------|--------|
| **Local EKF** | 50 Hz | Wheel encoders (vx, vy, ωz) and IMU (yaw, ωz) | Smooth odometry in the `odom` frame, used by the controller |
| **Global EKF** | 30 Hz | The same sensors, plus the absolute pose from the camera | Position on the table, in the `map` frame |

- **Only what each sensor does well.** Encoders give only velocities; the IMU gives only heading and turn rate, without its biased accelerations.
- **Honest uncertainties.** IMU covariances come from its datasheet (WT901B); the wheel odometry declares more uncertainty when turning, when mecanum rollers slip most.
- **Outlier rejection and health.** A Mahalanobis gate discards inconsistent odometry in the global filter, and both filters report their state on the ROS 2 diagnostics.

(alignment-checks)=
## Alignment checks before acting

The position is not the only check before the actuator acts:

- **Lasers.** The laser distance sensors of the base do not go into the EKF. They are an additional confirmation that the robot is correctly aligned with the boxes before acting.
- **Visual servoing (in development).** An Intel **RealSense D415** camera on the actuator, using its image and depth, drives the base with **image-based visual servoing** for the final, precise approach to the element. It runs as its own action: when it succeeds, it triggers the actuator action (see [Navigation](navigation.md#waypoints)).

## Why this camera, and why no depth

The overhead camera is a **generic USB camera** with a standard pinhole lens: enough resolution to read small markers anywhere on the table and enough frame rate to follow moving robots. Depth cameras cost several times more and would add nothing here: the marker sizes are known and the robots move on a flat table at a known height, so geometry gives the third dimension. Depth is used only where it helps, at close range on the actuator's RealSense D415.

## What is new

- **Self-recalibration.** The camera position is recomputed continuously from the reference markers, so knocks and vibrations of the mount are corrected during the match.
- **Bad measurements rejected.** A new camera position is only accepted if it is consistent with the reference markers; otherwise the last good one is kept.
- **Known height for small markers.** Markers lying flat at a known height are located from that height, which is more accurate than estimating distance from their size in the image.
- **Confidence with every position.** Each pose is published with its uncertainty, so the EKF can weigh it correctly.
