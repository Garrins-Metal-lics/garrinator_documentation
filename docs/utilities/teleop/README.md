# Teleop Instructions

## Introduction

The teleoperation method "Teleop" is an usefull tool to control a robot by sending velocity commands (Twisits). This is usually implemented to translate input data form keyboards or joysticks to a lenguage that your robot can understand.

## ROS2 application

In ROS2, you can implement our custom teleop (can send data periodically or single-data to topic `/cmd_vel`) by dowloading our package:

```bash
git clone git@github.com:Garrins-Metal-lics/garrinator_teleop.git
```

Then, to run the node, you must compile your workspace:

```bash
colcon build
```

Finally, before runing the node, do:

```bash
source install/setup.bash
```

Now you can run our teleop:

```bash
ros2 run garrinator_teleop garrinator_teleop 
```

## Instructions 

This node takes keypresses from the keyboard and publishes them
as Twist messages. It works best with a UE keyboard layout.

Moving around:
```text
q   w   e
a   ·   d
z   s   x
```

For Holonomic mode (strafing), hold down the shift key:
```text
Q    W    E
A    ·    D
Z    S    X
```
Moving around only one step:
```text
     i    
j    ·    l
     k
```
Speed configuration: 
```text
+/- : increase/decrease max speeds by 10%
>/< : increase/decrease only angular speed by 10%
```