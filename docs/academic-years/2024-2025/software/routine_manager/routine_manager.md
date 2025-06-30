# Autonomous Routines

## YAML-Based Routine Execution

- Users create `.yaml` files defining ordered tasks (e.g., `go_to_A`, `grab`, `go_to_B`, `release`).
- The Routine Manager interprets each step and calls the relevant ROS2 services.

## Features

- Fully autonomous execution of complex multi-step routines.
- Robust error-handling and service restart options.
