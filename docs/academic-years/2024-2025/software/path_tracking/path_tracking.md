# Path Planning & Tracking

## Route Design Tool

- A custom application allows users to draw paths over the official field map.
- Export format: `.yaml`.

## Path Service

- A ROS2 service reads the `.yaml` file and converts it to a `nav_msgs/Path` object.
- Supports dynamic updates before and during a match.

## Path-Tracking Algorithm

- Consumes `nav_msgs/Path` and issues continuous movement commands.
- Actively adjusts to orientation and obstacle feedback.
