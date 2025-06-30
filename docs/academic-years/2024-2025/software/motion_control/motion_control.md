# Motion Control

## Overview

The robot uses a mecanum-wheel omnidirectional base, allowing it to move laterally, diagonally, and rotate on the spot. This flexibility gives the robot high maneuverability in constrained environments.

## Hardware Interface

- **Controller**: ROS2 control system.
- **Microcontroller**: Teensy 4.0.
- **Communication**: Custom ROS2 hardware interface manages real-time commands and telemetry.
- **Update Rate**: High-frequency data loop to ensure responsive and accurate movement.

## Control Algorithm

A custom algorithm was developed to calculate and distribute velocity vectors to the four wheels. Key features include:

- Vector decomposition into X, Y, and angular components.
- Real-time response to changing commands and path tracking needs.
- Integration with Twist-Mux for priority control.
