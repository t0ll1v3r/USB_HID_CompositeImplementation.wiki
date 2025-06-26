# Firmware Hierarchy

This page provides an in-depth hierarchical breakdown of the EVi FrontPanel firmware structure, offering clear guidance on each module's role and interdependencies. Detailed module descriptions are linked on dedicated pages for clarity and ease of navigation.

---

## High-Level Firmware Structure

The firmware for the EVi FrontPanel project is organized into clearly defined modules, each handling specific aspects of device functionality.

```
EVi FrontPanel Firmware
├── Main Application
│   ├── Initialization (main.c/h, io.c/h) [For io.c/h, see: GPIO Overview]
│   ├── USB Management (conf_usb.h) [See: USB Stack Overview]
│   └── UI & Activity Management (ui.c/h) [See: UI Processes]
│       ├── GUI Processing [See: GUI Interface]
│       ├── Status & Activity Indicators
│       └── Startup & Idle Sequences
│
├── USB HID Interfaces
│   ├── Keyboard Interface (udi_hid_kbd.c/h) [See: [Keyboard Interface](Keyboard%20Interface)]
│   ├── Joystick Interface (udi_hid_joystick.c/h) [See: Joystick Interface]
│   └── LED Interface (udi_hid_led.c/h) [See: LED Interface]
│
└── Peripheral Modules
    ├── Keypad Module (keypad.c/h) [See: Keypad Module]
    ├── Joystick Module (joystick.c/h) [See: Joystick Module]
    └── LED Module (led.c/h) [See: LED Module]
```

---

## Module Overview

### Initialization

- Manages startup sequence, interrupt setup, and I/O port configuration.
- Files involved: `main.c`, `main.h`, `io.c`, `io.h`.

### USB Management

- Configures USB descriptors, endpoints, and HID device interfaces.
- Files involved: `conf_usb.h`.

### UI & Activity Management

- Central control logic for user interactions, LED indications, and automatic sequences.
- Files involved: `ui.c`, `ui.h`.

### USB HID Interfaces

- **[Keyboard Interface]**: Manages USB keyboard HID reports.
- **[Joystick Interface]**: Processes joystick HID reports and manages joystick data transmission.
- **[LED Interface]**: Handles host-driven control of device LEDs.

### Peripheral Modules

- **[Keypad Module]**: Manages keypad scanning, input detection, and HID reporting.
- **[Joystick Module]**: Processes discrete slider inputs to generate joystick outputs.
- **[LED Module]**: Controls LED operations, status indicators, and sequences.

---

Follow the links to module-specific pages for detailed technical descriptions and code-level insights.