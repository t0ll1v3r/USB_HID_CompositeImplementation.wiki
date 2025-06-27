# UI Module

This page outlines the **UI Module** (`ui.c/h`) of the EVi FrontPanel firmware. It serves as the centralized controller for processing and coordinating inputs, outputs, LED activity, and USB communication among the various subsystems.

---

## Overview

The UI Module ties together keypad, joystick, LED behavior, and system activity management. It processes user input, routes commands to the appropriate submodules, and coordinates startup and idle sequences. It also manages the composite USB report sent to the host via the LED HID interface.

---

## Files

- **Implementation**: `ui.c`
- **Header**: `ui.h`

---

## Functional Description

### Initialization

```c
void io_ui_process(void);
```

Initializes all I/O subsystems via `io_init()`.

### GUI Report Generation

```c
void gui_ui_process(void);
```

Constructs a 7-byte IN report for the host GUI, encoding LED, keypad, and joystick states:

```
Byte 0: LED bits (low byte)
Byte 1: LED bits (high byte), plus bit 1 set if idle sequence active
Byte 2: Keypad bits (low byte)
Byte 3: Keypad bits (high byte)
Bytes 4–6: Joystick slider bits (24-bit map of pressed positions)
```

### Keyboard Processing

```c
void kbd_ui_process(void);
```

Polls the keypad matrix and reports HID key codes via the Keyboard Interface. If hardware test mode is active, each key press toggles a corresponding LED instead.

### Joystick Processing

```c
void jstk_ui_process(void);
```

Sends HID joystick reports. If hardware test mode is active, mirrors joystick slider position to the LEDs instead.

### LED Report Handling

```c
void led_ui_report(uint8_t const *report);
```

Processes host-issued LED commands.

### Status LED Logic

```c
void status_ui_process(void);
```

Controls the Status LED seperately from the standard LED array.

### Startup and Idle Sequences

```c
void startup_ui_process(void);
void idle_ui_process(void);
```

- `startup_ui_process()` triggers the boot-time LED animation.
- `idle_ui_process()` advances the idle sequence if active.

### Activity Monitoring

```c
void activityEnable(void);
void activityReset(void);
bool activityCheck(void);
```

Used internally and by other modules to track whether user interaction has occurred, controlling when to start or stop idle animations.

---

## Integration

The UI Module coordinates between all major modules:

- Calls `keypad_poll()` and `keypad_report()` for keyboard input
- Calls `jstk_usbTask()` or LED mirroring logic for joystick handling
- Controls LED output via `led_setState()` and friends
- Communicates with USB host via `udi_hid_led_send_report_in()`

---

## Dependencies

- `io.c/h`: Initializes GPIO and port directions
- `keypad.c/h`: Provides key press data
- `joystick.c/h`: Provides slider state and HID axis data
- `led.c/h`: Controls LED state and sequences
- `conf_usb.h`: For USB interface constants and hooks

---

[Home](Home)