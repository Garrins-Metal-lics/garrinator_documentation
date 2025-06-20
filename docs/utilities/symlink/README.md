# Symlink Configuration

## Introduction

Symlink is the system we use at Garrins Metàl·lics to identify and manage Arduino boards in a consistent and reliable manner. This system allows creating symbolic links that associate specific names with connected USB devices.

## Why Use Symlink?

- **Consistent identification**: Each Arduino board maintains the same name regardless of which USB port it's connected to
- **Automatic management**: The system automatically recognizes boards when they are connected
- **Organization**: Facilitates identification of different robot components (wheels, arms, sensors, etc.)

## System Components

- **udev rules file**: `99-allusbs.rules` - Defines the rules for creating symbolic links
- **Unique identifiers**: Each board is identified by its `idVendor`, `idProduct` and `devpath`
- **Symbolic links**: Custom names that point to the actual devices

## Typical Workflow

1. Connect the Arduino board
2. Identify the device's unique parameters
3. Create rule in the configuration file
4. Apply changes to the system
5. Verify functionality

This documentation will guide you step by step to configure and maintain the symlink system in your development environment. 