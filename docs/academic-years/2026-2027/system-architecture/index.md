---
title: "How the Robots Work Together"
description: "How the Garrins Metàl·lics robots share one camera, one planner and one ROS 2 system."
---

:::{admonition} In short
:class: tip
A camera above the table locates every robot: Garrinator, the SIMA robots and the opponent. The main robot plans its own route, and a swarm controller in the Computing Zone gives the small SIMA robots their routes; each SIMA estimates its own position on board. Everything runs on ROS 2.
:::

:::{iframe} /diagrams/system_architecture.html
:width: 100%
How the robots work together. Drag a card or the background to move it; double-click to recentre.
:::

## How it works

1. **See.** The overhead camera finds the printed markers on the table and computes the position of every robot. Each SIMA also estimates its own position on board with an IMU and its wheel steps.
2. **Plan.** The main robot plans its own route with Nav2 and an omnidirectional MPPI controller. A swarm controller in the Computing Zone gives each SIMA robot a goal and a route, and each SIMA follows it with its own DWB planner.
3. **Move.** The base turns each route into wheel speeds and can move in any direction without turning.
4. **Check.** On the next image the camera measures where each robot really is, which closes the loop.

## Why this design

- **Planning where it fits best.** Garrinator plans its own motion on board, while the swarm is coordinated from the Computing Zone, which sees the whole table.
- **Cheap secondary robots.** Each SIMA only needs an IMU and its stepper motors to know where it is, so the swarm is cheap and easy to scale.
- **No drift on the main robot.** The camera measures its position absolutely, so errors do not build up over the match.
- **Standard building blocks.** Using ROS 2 tools (`ros2_control`, Nav2) keeps the system modular: a robot, a planner or a sensor can be swapped and tested in simulation first.

The same approach applies outside Eurobot, for example to fleets of robots in warehouses or flexible factories.
