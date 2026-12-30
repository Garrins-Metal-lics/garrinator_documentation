---
title: "Computing Zone"
description: "The Computing Zone screen: the station from which the team follows the robots and the vision system."
---

:::{admonition} In short
:class: tip
The Computing Zone is the station from which the match is followed. It processes the overhead camera, locates every robot and shows the state of the whole team on a touch screen.
:::

```{figure} ../../../images/aruco_tracking.jpg
:alt: Overhead camera view of the practice table with the detected ArUco markers outlined in green and their IDs
:width: 100%

What the Computing Zone sees: the practice table from the overhead camera, with every detected marker outlined and identified.
```

## What runs here

- **Camera localization.** The Jetson Orin Nano of the Computing Zone runs the [camera localization](../garrinator/software/localization.md).
- **Swarm controller.** A node written by the team coordinates the eight [SIMA robots](../sima/software/navigation.md) from here, because it sees the whole table.

## The screen

The interface is designed for a 10.1-inch touch screen (1024 × 600) connected to a **Jetson Orin Nano**, with large buttons and no need for a keyboard.

```{figure} ../../../images/dashboard_computing_zone.jpg
:alt: Computing Zone screen, home view with sensor states, battery and robot list, and map view with the robots on the table
:width: 100%

Home view and map view of the Computing Zone.
```

- **Home.** Summarises the state of the sensors, the battery and the robots detected by the camera. It is the quick-look view.
- **Camera.** Shows the live video and lets the team adjust exposure, gain or contrast. This matters because the lighting changes on every table and affects the detection of the ArUco markers; the effect of each adjustment is seen at once.
- **Map.** Shows the table with the position and orientation of the Garrinator, the SIMA robots and the opponent. The coordinates, in millimetres, are scaled to the size of the screen.
- **Wi-Fi.** Shows the network and the IP addresses. The data is read-only, to avoid accidental changes during a match.

## How it helps to find errors

The Computing Zone tells apart a robot that is **connected** to the network from a robot that is **detected** by the camera:

| Connected | Detected | What to check |
|-----------|----------|---------------|
| Yes | No | The vision system or the robot's marker |
| No | Yes | The communication |

States are shown with text as well as colour, so they can be read without doubt.
