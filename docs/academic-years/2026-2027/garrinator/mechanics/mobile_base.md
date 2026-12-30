---
title: "Mobile Base"
description: "The Garrins Metàl·lics mecanum base: 3D-printed gearboxes, wheel-shaft encoders, parametric design and a speed test."
---

:::{admonition} In short
:class: tip
The base is the part of the robot that moves. Its gearboxes are 3D printed, its encoders measure the real rotation of each wheel, and its whole design can be changed by editing a few parameters.
:::

```{figure} ../../../../images/mobile_base.jpg
:alt: The red octagonal mobile base of Garrinator, with mounting holes on its top plate
:width: 100%

The mobile base of Garrinator.
```

## Design

- **3D-printed gearbox.** Each wheel is driven through a 2:1 gearbox printed in a self-lubricating material. Its torque-to-speed ratio was chosen for the NEMA 17 stepper motors.
- **Encoders on the wheel shaft.** The encoders sit directly on the wheel shaft, after the gearbox, so they measure the real rotation of the wheel.
- **Independent base.** The base carries its own electronics and power, so it works on its own, decoupled from the rest of the robot.
- **Parametric design.** The whole structure is defined by parameters, so it can be modified and improved without redrawing it from scratch.

(speed-test)=
## Speed test

Stepper motors are precise, but if they are pushed too fast or accelerated too hard they **lose steps**: the motor slips behind the command and the robot no longer knows where it is. This test finds the highest speed and acceleration the base can reach without losing steps. It brings together the gearbox (mechanics), the motor drivers (electronics) and the speed ramps of the controller (software).

```{figure} ../../../../images/robot_moving.mp4
:alt: The mecanum base driving on a practice table with ArUco markers
:width: 480px

The mecanum base during the speed test on a practice table, with accelerations included.
```

The speed and acceleration limits found in this test are the ones set in the robot's controller. In addition, the firmware caps the speed of each wheel, so that no command can push a wheel beyond what the motors can follow.
