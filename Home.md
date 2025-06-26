# EVi FrontPanel Project Wiki

Welcome to the documentation wiki for the **UniWest EVi FrontPanel Project**, a USB HID Composite device integrating keyboard, joystick, and LED control functionalities.

---

## Project Overview

The EVi FrontPanel is a custom USB Human Interface Device (HID) solution developed for the UniWest EVi system. Built using the Microchip ATxmega256A3U microcontroller, this device serves multiple roles, including user input (via joystick and keypad) and visual feedback through LEDs.

### Key Functionalities:

- **HID Keyboard Interface**: Allows keypad input mapped to HID key codes.
- **HID Joystick Interface**: Implements a joystick using discrete slider inputs.
- **LED Control Interface**: Enables host-driven control of front-panel LEDs.

---

## Hardware Components

### Microcontroller
- **Model**: Microchip ATxmega256A3U
- **USB Configuration**: HID Composite Device

### Input Devices
- **Keypad**: 4x5 matrix providing button inputs.
- **Joystick Sliders**: 12 discrete inputs each for vertical and horizontal sliders, enabling intuitive joystick control.

### Output Devices
- **LED Indicators**: Eight front-panel LEDs and one status LED controlled via USB.

---

## Firmware Structure

### Initialization and Setup

The firmware initializes hardware interfaces and USB configurations at startup, including clock setup, interrupt initialization, and GPIO configurations.

- `main.c` and `main.h` manage the entry point and USB device lifecycle.
- `io.c` and `io.h` handle GPIO initialization and configuration.

### USB HID Interfaces

The composite device is divided into three USB HID sub-devices:

#### 1. [Keyboard Interface](Keyboard%20Interface)
- Defined in `udi_hid_kbd.c` and `udi_hid_kbd.h`.
- Reports keypad input as standard HID keyboard events.

#### 2. [Joystick Interface](Joystick%20Interface)
- Defined in `udi_hid_joystick.c` and `udi_hid_joystick.h`.
- Reports joystick position via discrete button indexing and HID joystick descriptors.

#### 3. [LED Control Interface](LED%20Control%20Interface)
- Defined in `udi_hid_led.c` and `udi_hid_led.h`.
- Allows host-to-device LED control via HID output reports.

### UI and Activity Management
- Managed by `ui.c` and `ui.h`.
- Processes user interactions, LED states, and automated sequences (idle/startup behaviors).

---

## Software Modules

- **[Keypad Module](Keypad%20Module) (`keypad.c/h`)**: Handles keypad scanning, key state tracking, and USB reporting.
- **[Joystick Module](Joystick%20Module) (`joystick.c/h`)**: Manages reading discrete slider inputs, converting positions to joystick axes, and preparing USB HID reports.
- **[LED Module](LED%20Module) (`led.c/h`)**: Controls LED states, sequences, and activity indicators.

---

## USB Configuration

The device uses the following USB descriptor configuration (`conf_usb.h`):

- **Vendor ID**: ATMEL
- **Product ID**: 0x2133 (Custom HID Composite Device)
- **Endpoints**: 4 endpoints (control, keyboard, joystick, LEDs)
- **Interfaces**: 3 interfaces (keyboard, joystick, LEDs)

---

## Usage & Testing

### Connecting the Device
Plugging the device into a host PC will enumerate it as a composite HID device, automatically recognized by operating systems as a keyboard and joystick. LED functionality can be controlled via custom software scripts and GUI applications provided with the project.

### Testing and Diagnostics
Test modes are provided:
- **Hardware Test Mode**: Toggle LEDs directly via hardware switches.
- **Software Test Scripts**: Verify HID functionality through provided Python scripts (`hid_joystick_monitor.py`, `EVI_FrontPanel_GUI.py`).

---

## Development and Contribution

For development, issue tracking, and feature requests, please refer to the project repository. Contributors should follow provided coding standards and document changes thoroughly.

---

## Additional Resources

- [Microchip ASF Documentation](https://www.microchip.com/support/)
- HID Device Class Specifications

---

© 2025 UniWest Inc. All rights reserved.