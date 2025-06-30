# Obstacle Detection

## LIDAR-Based Filtering

- A LIDAR sensor scans the environment continuously.
- Only obstacles within ±45° from the current direction of motion are considered relevant.
- This "active cone" strategy improves filtering and prevents unnecessary reactions.

## Integration with Control

- The filtered output feeds into the Twist-Mux stack.
- If an obstacle is detected, movement is blocked or re-evaluated.
