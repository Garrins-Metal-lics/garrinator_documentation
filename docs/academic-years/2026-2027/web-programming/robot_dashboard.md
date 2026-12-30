---
title: "Garrinator Dashboard"
description: "The Garrinator's own screen: match start, diagnostics and actuator tests with a live digital twin."
---

:::{admonition} In short
:class: tip
This is the robot's own screen. Its main job is to confirm that everything is ready before the robot goes out on the table.
:::

```{figure} ../../../images/dashboard_robot.jpg
:alt: Garrinator dashboard views, match launch, ready summary, communication status and diagnostics
:width: 100%

Starting a match, the summary before the start, the state of the communication and the diagnostics of every node.
```

## Match start

The match is prepared in three steps: choose the team colour, choose between autonomous navigation (Nav2) or a predefined routine, and confirm. The predefined routine is the fallback if autonomous navigation fails. The fixed order avoids starting a match with an incomplete configuration.

## Diagnostics

The screen shows the connection with the robot and the state of each component. The IMU, for example, has three states: green, yellow and red. The intermediate state makes it possible to spot a problem before it becomes a failure.

(actuators)=
## Actuators and digital twin

```{figure} ../../../images/actuator_digital_twin.jpg
:alt: Actuators view with the 3D digital twin, the lift height control and the vacuum cup selection
:width: 100%

The actuators view: the digital twin on the left, the lift height in the centre and the vacuum cups on the right.
```

Each mechanism can be tested on its own, without running a whole routine: rotate the actuator, set the height of the lift, choose the vacuum cups, and grip or release an element. This makes it possible to tell whether an error is mechanical or a programming error.

The actuator's servo reports its position at all times. With it, the screen shows a 3D **digital twin** that moves exactly like the real actuator, so its state can be checked without looking at the robot.
