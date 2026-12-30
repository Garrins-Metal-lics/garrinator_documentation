---
title: "SIMA Robots"
description: "SIMA: the small secondary robots of Garrins Metàl·lics. Concept, software, electronics and mechanics."
---

:::{admonition} In short
:class: tip
SIMA robots are small and simple robots that will work alongside Garrinator. Each one estimates its own position with an IMU and its wheel steps, the overhead camera sees all of them, and a swarm controller in the Computing Zone gives each one its route.
:::

:::{note}
**Status: concept.** The SIMA robots are in the design phase. These pages describe the idea; they will be completed as the robots are built.
:::

```{figure} ../../../images/sima_team_render.jpg
:alt: CAD render of the eight SIMA robots, numbered 01 to 08, each topped with a chess piece
:width: 100%

CAD render of the eight SIMA robots.
```

The idea is a robot that is as simple and cheap as possible, so the team can build **eight** of them: two stepper motors, an ESP32 connected by Wi-Fi, an IMU and eight laser distance sensors.

| Area | Pages |
|------|-------|
| [Software](software/index.md) | [Localization](software/localization.md) · [Navigation](software/navigation.md) · [Control](software/control.md) · [Testing](software/testing.md) |
| [Electronics](electronics/index.md) | Microcontroller, motors and sensors |
| [Mechanics](mechanics/index.md) | Chassis and wheels |
