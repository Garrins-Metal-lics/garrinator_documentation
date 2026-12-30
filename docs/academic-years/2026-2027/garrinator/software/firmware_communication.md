---
title: "Base Control"
description: "The custom binary protocol between ROS 2 and the Garrins Metàl·lics mecanum base: COBS frames, integrity checks, watchdog and automated tests."
---

:::{admonition} In short
:class: tip
A Teensy 4.0 microcontroller on the base turns the speed commands from ROS 2 into motor steps and reports how far each wheel has turned. The two sides talk through a protocol designed by the team, with checked frames, a safety watchdog and automated tests.
:::

## How it works

The main computer runs ROS 2 and computes the speed of each of the four wheels. The Teensy 4.0 receives those speeds, drives the four stepper motors and reports the wheel positions measured by the encoders.

- **Commands at 100 Hz, measurements at 200 Hz.** The computer sends speed commands at 100 Hz. The wheel encoders are read and reported at 200 Hz, twice the command rate, so the motion of each wheel is sampled fast enough to be reconstructed faithfully (Nyquist criterion).
- **Sensor fusion.** On the computer, the wheel odometry is fused with the IMU in two EKFs, and the global one adds the camera position (see [Localization](localization.md)).

## A custom communication protocol

The first version of the link exchanged **text strings**: easy to read, but slow to parse, ambiguous when a byte is lost and impossible to validate. The team replaced it with its own **binary protocol**:

- **Encapsulated frames.** Every message travels in a frame with a type and its data. Each type has one function: speed commands, encoder readings, status and control orders.
- **COBS encoding.** Frames are encoded with COBS (Consistent Overhead Byte Stuffing), which guarantees that the delimiter byte never appears inside a message. If a byte is lost, the receiver finds the start of the next frame at once and the link resynchronises by itself.
- **Integrity check.** Every frame carries a CRC checksum. A corrupted frame is detected, discarded and counted, never executed.
- **Automated unit tests.** PlatformIO unit tests run on the computer and on the board itself, covering the protocol, the firmware logic (watchdog, speed saturation) and the motor drivers (configuration and recovery after an emergency stop).

## Designed to fail safely

- **Stops on its own.** If the base receives no command for 100 ms, it stops the wheels.
- **Starts stopped.** The motors never move until the computer explicitly enables them.
- **Recovers the drivers.** If the emergency stop cuts power to the motor drivers, the firmware detects it and reconfigures them automatically.
- **One missing sensor does not stop the robot.** If a hardware component fails to start, for example with the IMU unplugged, the controller manager keeps the rest running and the missing part can be activated later.
- **A verified stop on timeout.** The mecanum controller requires version 4.43 or later: in 4.42, if a command timed out in the middle of a speed ramp, only one wheel stopped while the other three kept turning. In 4.43 the timeout stops all four wheels in the same cycle.
- **Speed limits in two layers.** The ROS 2 controller limits the speed and acceleration of the base, and the firmware also caps each wheel's speed, so an erroneous command cannot over-speed a wheel.

The maximum speed and acceleration of the base were checked in a test on the table: see the video on the [Mobile Base](../mechanics/mobile_base.md#speed-test) page.
