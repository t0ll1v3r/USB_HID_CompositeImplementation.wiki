# EVi Classic Front Panel Firmware

Welcome to the documentation wiki for the **EVi Front Panel Firmware**, built for the ATxmega256A3U microcontroller. This project provides firmware and tooling to interface with the EVi Classic front panel (P/N 76319), enabling full USB HID functionality including keyboard, joystick, and LED control.

## Features

- **Composite USB HID Device**
  - Keypad as standard HID keyboard input
  - 12-button touch sliders mapped as joystick axes
  - Real-time LED control with feedback via HID output reports

- **Hardware Interfaces**
  - 4×5 matrix keypad
  - Vertical and horizontal sliders
  - 8 user LEDs + 1 status LED
  - Startup LED sequence and idle animation

- **Host GUI Application**
  - Python-based GUI for live testing, display, and control
  - Built using `tkinter`, compatible with HID interface

---

## 📖 Wiki Sections

- [[Installation Guide]] — Build and flash the firmware, set up dependencies
- [[Firmware Architecture]] — Module breakdown and execution flow
- [[Host GUI Interface]] — Python GUI usage, expected I/O behavior
- [[HID Report Format]] — IN/OUT report structure and bit definitions
- [[Test Modes and Startup Sequences]] — Built-in diagnostic behavior

---

## 📎 External Dependencies

- [Microchip ASF](https://www.microchip.com/mplab/avr-software-framework) (for USB stack and HAL)
- Python 3.6+  
  - `hid`
  - `tkinter`

---