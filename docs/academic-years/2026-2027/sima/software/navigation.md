---
title: "Navigation"
description: "The swarm controller and the DWB local planner planned for the SIMA robots."
---

:::{admonition} In short
:class: tip
A swarm controller will decide where each SIMA goes and which route it takes, and each SIMA will follow its route with its own local planner.
:::

## The idea

- **Swarm controller.** A node written by the team that runs in the [Computing Zone](../../web-programming/computing_zone.md). It shares the goals among the eight SIMA robots and gives each one a route, coordinating them so that their routes do not cross. The routes reach the robots over Wi-Fi.
- **DWB local planner.** Each SIMA follows its route with a DWB planner, a light ROS 2 local planner suited to robots with two wheels.
- **Two sources of position.** The swarm controller plans with the positions measured by the overhead camera; each SIMA follows its route with its own on-board estimate (see [Localization](localization.md)).

## Why two levels

The swarm controller sees the whole team and solves the hard part: who goes where, and without collisions. Each SIMA only has to follow a route and avoid what is in front of it, so it can stay small and simple. The same approach scales to more robots without changing them.
