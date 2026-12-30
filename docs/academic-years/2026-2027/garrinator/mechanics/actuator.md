---
title: "Actuator"
description: "The Garrins Metàl·lics modular actuator: independent vacuum grippers that confirm every grip."
---

:::{admonition} In short
:class: tip
The actuator picks up the game elements with independent vacuum grippers. It confirms every grip with a sensor and keeps holding even if a valve loses power.
:::

The whole actuator was designed by the team, from the concept to the mechanism. It handles **three stacked boxes** with **three independent vacuum channels**, and is controlled by its own [actuator board](../electronics/actuator_board.md).

## Vacuum grippers

Each channel has its own elements:

| Element | Function |
|---------|----------|
| Pump | Generates the vacuum |
| Normally closed release valve | Releases the box when actuated |
| Vacuum sensor | Confirms the grip |

This gives two properties:

- **Every grip is confirmed.** The sensor tells the robot whether the element is really held, instead of assuming it.
- **It does not drop on power loss.** The release valve is normally closed: if it loses power, the gripper keeps holding.

## Lift without a limit switch

The vertical lift is driven by a stepper motor. To find its starting position, it detects the moment the motor stalls against the end, so it needs no extra limit switch.

## Digital twin

The actuator's position is shown live as a 3D virtual copy: see [Garrinator dashboard](../../web-programming/robot_dashboard.md#actuators).
