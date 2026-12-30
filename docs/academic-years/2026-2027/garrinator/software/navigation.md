---
title: "Navigation"
description: "How Garrinator moves through waypoints with Nav2 and an omnidirectional MPPI controller."
---

:::{admonition} In short
:class: tip
Garrinator moves from waypoint to waypoint with the Nav2 waypoint follower. At each waypoint it performs an action and waits for its success before moving on. Its controller, MPPI, is configured for an omnidirectional robot, so it can move sideways or diagonally without turning first.
:::

(waypoints)=
## Waypoints with action and confirmation

A match is a sequence of positions, and at each one the robot has something to do. The mission runs on the Nav2 **waypoint follower**, and each waypoint is only complete when its action has succeeded:

1. **Go.** Nav2 takes the robot to the waypoint.
2. **Align.** A visual servoing action (in development) brings the actuator precisely onto the element, using the camera on the actuator (see [alignment checks](localization.md#alignment-checks)).
3. **Act.** The success of the alignment triggers the [actuator action](actuator.md).
4. **Confirm.** The waypoint follower waits for the success of the actuator action before going to the next waypoint.

This way the robot never moves on assuming that an action worked.

## How it moves

- **Planner and global costmap.** Nav2 plans the route to each waypoint on a global costmap of the table.
- **MPPI controller.** MPPI (Model Predictive Path Integral) does not follow the route with a fixed rule. Many times per second it simulates hundreds of possible short trajectories, scores each one and drives the robot along the best. It is configured with an omnidirectional motion model, so the trajectories include sideways motion and make full use of the mecanum wheels.
- **Essential critics.** Each trajectory is scored by a small set of critics, kept to the essential on purpose: whether the robot can physically follow it, how close it gets to the waypoint, and how well it stays on the planned route.
- **Smooth turns.** The rotation speed is deliberately limited, so the robot turns smoothly while it translates.
- **Arriving and making progress.** A goal checker decides when a waypoint is reached, first in position and then in orientation. A progress checker detects when the robot is stuck, instead of waiting forever.
- **Local costmap.** Around the robot, Nav2 keeps a rolling local map with a safety margin around obstacles, so routes keep their distance.

## Avoiding the opponent

The opponent carries its own ArUco marker. The camera localization **tracks the opponent's identifier**, and when its position gets in the way, Nav2 **replans** the route around it.

## A fallback routine

Before the match, the team chooses between autonomous navigation with Nav2 and a **predefined routine**. The routine is the fallback if autonomous navigation fails, so the robot can still score. It is not blind: every step of the routine is confirmed with the odometry of the EKF.
