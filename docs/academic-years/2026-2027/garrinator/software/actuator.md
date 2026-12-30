---
title: "Actuator"
description: "How Garrinator's actuator is commanded from ROS 2 and how its success confirms each waypoint."
---

:::{admonition} In short
:class: tip
The actuator is driven through its own ROS 2 action. Each action grips or releases game elements and reports when it has succeeded; that success is what confirms each waypoint of the mission.
:::

(actuator-action)=
## How it works

- **One action per task.** The navigation does not move the actuator piece by piece: it sends one request (for example, grip the elements in front of the robot) and the actuator carries it out on its own.
- **Several mechanisms, one sequence.** A request coordinates the parts of the actuator: the rotation, the height of the lift and the vacuum grippers.
- **Success is measured, not assumed.** The vacuum sensor of each gripper confirms whether the element is really held before the action reports success.
- **Triggered by the alignment.** The action starts when the visual servoing has aligned the robot with the element (see [Navigation](navigation.md#waypoints)).

:::{note}
More details on the actuator action will be added soon.
:::

## Related

- [Navigation](navigation.md#waypoints): how the waypoint follower waits for the success of this action.
- [Actuator mechanism](../mechanics/actuator.md) and [actuator board](../electronics/actuator_board.md).
- [Garrinator dashboard](../../web-programming/robot_dashboard.md#actuators): testing the actuator by hand and its digital twin.
