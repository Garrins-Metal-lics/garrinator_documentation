---
title: "Actuator Board"
description: "The Garrins Metàl·lics actuator control board."
---

:::{admonition} In short
:class: tip
This board controls the pumps, valves and motors of the actuator. It keeps the power and the logic on separate ground zones and stops safely if communication is lost.
:::

The modular actuator has its own control board, designed by the team around an **ESP32-S3** microcontroller.

- **Separate power and logic.** The pumps, valves and motors draw strong currents. Keeping their ground separate from the logic stops that noise from disturbing the microcontroller.
- **Safe communication.** Like the base, the board checks every message and detects when the link or the power is lost, and reacts in a predictable way.

See also the [actuator mechanism](../mechanics/actuator.md) and its [digital twin](../../web-programming/robot_dashboard.md#actuators).
