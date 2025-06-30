# Software Department - 2024-2025 Season

> **Department Lead:** [Software Lead Name]  
> **Team Members:** [Member1], [Member2], [Member3]  
> **Status:** Active Development  
> **Last Updated:** 2025-06-30

## Overview

The Software Department is responsible for the development of software for the 2024–2025 competition robot. This includes control, communication, localization, obstacle detection, autonomous routines, actuator control, and an interactive web dashboard — all built upon the ROS2 Humble framework.

## Department Goals for 2024-2025

### Primary Objectives
- [x] Develop a robust control algorithm for a four-mecanum-wheel omnidirectional base.
- [x] Implement ROS2-based communication protocols, including a hardware interface with a Teensy 4.0 microcontroller.
- [x] Design and deploy a localization system combining triangulation and IMU data.
- [x] Build a LIDAR-based obstacle detection system that filters obstacles within a ±45° cone relative to the robot's direction of motion.
- [x] Create a desktop GUI to draw field paths and export them as `.yaml` files.
- [x] Develop a ROS2 service to convert `.yaml` path files into `nav_msgs/Path` objects.
- [x] Implement a path-tracking algorithm to follow drawn routes.
- [x] Integrate and modify Twist-Mux for motion arbitration, including LIDAR-based blocking logic.
- [x] Develop actuator control software for manipulating game materials.
- [x] Build a routine manager that executes predefined task sequences using ROS2 services.
- [x] Create a React-based interactive web dashboard for robot control, diagnostics, and match information display.

### Secondary Objectives
- [x] Enable manual actuator testing from the web interface.
- [x] Display real-time robot pose (x, y, θ) and match points on the dashboard.
- [x] Implement automatic pop-up alerts when obstacles are detected.

## Documentation Structure

- [Motion Control](motion_control/motion_control.md)
- [Localization](localization/localization.md)
- [Obstacle Detection](obstacle_detection/obstacle_detection.md)
- [Path Planning & Tracking](path_tracking/path_tracking.md)
- [Autonomous Routines](routine_manager/routine_manager.md)
- [Actuator Control](actuator_control/actuator_control.md)
- [Dashboard Interface](dashboard_ui/dashboard_ui.md)

