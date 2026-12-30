---
title: "Testing"
description: "How the Garrins Metàl·lics base is tested before it touches the table: simulation, automatic board tests and a wheel bench."
---

:::{admonition} In short
:class: tip
Before the robot touches the table, its control software is tested on a computer, then on the real board driver by driver, and finally wheel by wheel. Simple faults are found on the desk, not during a match.
:::

## Testing in layers

Testing a change directly on the robot risks collisions and broken parts. Instead, every change goes through three layers:

| Layer | What is checked | Hardware needed |
|-------|-----------------|-----------------|
| **1. On the computer** | The control logic and the communication, against a simulated base with simulated motors and drivers | None |
| **2. On the board** | That every motor driver answers and is configured correctly | The electronics board |
| **3. On the wheels** | That each wheel turns in the right direction, at the right speed, and that no other wheel moves | The complete base, lifted |

The automated checks are written as **PlatformIO unit tests** (`pio test`). The same test suites run on the computer, against the simulated board, and on the real Teensy, so a change is validated in both before it reaches the table.

Each check reports a clear pass or fail and, when it fails, what to look at: a reversed motor, a crossed cable, a driver that does not answer.

## A simulated base

The robot's own firmware can run on a computer, behind a virtual connection that behaves like the real board. The ROS 2 software connects to it exactly as it would to the robot, so the whole chain can be tested without the electronics. The simulation even reproduces an emergency stop, to check that the system recovers.

## A wheel bench

When something fails, a bench mode lets the team test one wheel at a time by hand and see at once whether its encoder counts, in which direction and how accurately.
