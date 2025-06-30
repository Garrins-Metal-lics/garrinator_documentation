# Localization

## Overview

Two methods were developed to determine the robot’s position and orientation:

1. **Triangulation Algorithm**  
   - Uses known field features or beacons for position estimation.
   - Calculates distance from multiple reference points.

2. **IMU-Based Estimation**  
   - Tracks angular velocity and acceleration.
   - Filters and integrates data for orientation estimation.

## Integration

- ROS2 nodes publish the pose (`x`, `y`, `θ`).
- System fuses data sources to improve reliability and minimize drift.
