# Symlink Configuration Guide

## Setting up the 99-allusbs.rules file

This guide will take you step by step to configure the symlink system that allows you to identify Arduino, Teensy and other devices consistently.

### Step 1: View connected USB devices

First, view all USB connected devices:

```bash
lsusb
```

This command will show a list of all USB devices connected to the system.

### Step 2: Get specific device information

Use the following command to view all specific information of a USB connector. 

```{important}
**IMPORTANT**: Replace `xxx` with the Bus number and `yyy` with the Device number obtained from the previous command.
```

```bash
udevadm info -a -n /dev/bus/usb/xxx/yyy
```

**Example:**
If `lsusb` shows: `Bus 003 Device 002: ID 1a86:7523 QinHeng Electronics HL-340 USB-Serial adapter`

Then you would execute:
```bash
udevadm info -a -n /dev/bus/usb/003/002
```

### Step 3: Modify the 99-allusbs.rules file

Create or modify the `99-allusbs.rules` file with the information obtained from the previous command. You need to modify:

- **ATTRS{idVendor}**: Manufacturer identifier
- **ATTRS{idProduct}**: Product identifier  
- **ATTRS{devpath}**: Device path
- **SYMLINK**: Custom name for the USB port

**Example of one line:**
```bash
KERNEL=="ttyUSB*", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", ATTRS{devpath}=="3.2", SYMLINK+="arduino_arm"
```

### Step 4: Copy the file to the system

Copy the file to the system path:

```bash
sudo cp /home/garrins/garrins_ws/src/garrinatorX_symlink/99-allusbs.rules /etc/udev/rules.d/
```

```{note}
Adjust the source path according to your specific configuration.
```

### Step 5: Set correct permissions

Set the appropriate permissions and change the file owner:

```bash
sudo chmod 644 /etc/udev/rules.d/99-allusbs.rules
sudo chown root:root /etc/udev/rules.d/99-allusbs.rules
```

### Step 6: Reload udev rules

Reload the udev rules to apply the changes:

```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

## Verify functionality

To test the functionality of a USB port:

```bash
ls -l /dev/arduino_wheels
```

**Expected result:**
```bash
lrwxrwxrwx 1 root root 7 Apr 8 12:34 /dev/arduino_wheels -> ttyUSB0
```

This result confirms that the symbolic link has been created correctly and points to the actual device.

## Configuration examples

### Complete example of 99-allusbs.rules file

```bash
# Arduino for wheel control
KERNEL=="ttyUSB*", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", ATTRS{devpath}=="3.2", SYMLINK+="arduino_wheels"

# Arduino for arm control
KERNEL=="ttyUSB*", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", ATTRS{devpath}=="3.3", SYMLINK+="arduino_arm"

# Arduino for sensors
KERNEL=="ttyUSB*", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", ATTRS{devpath}=="3.4", SYMLINK+="arduino_sensors"
```

## Important tips

```{tip}
- Always verify that each combination of `idVendor`, `idProduct` and `devpath` is unique
- Use descriptive names for symlinks (arduino_wheels, arduino_arm, etc.)
- Keep a record of configurations for future reference
```

```{warning}
- Changes to udev rules require administrator privileges
- Disconnecting and reconnecting the device may be necessary after applying changes
- Always check the syntax of the rules file before applying changes
``` 