This page outlines the **UI Module** of the EVi FrontPanel firmware. It serves as the centralized controller for processing and coordinating inputs, outputs, LED activity, and USB communication among the various subsystems.

---

## Overview

The UI Module ties together keypad, joystick, LED behavior, and system activity management. It processes user input, routes commands to the appropriate submodules, and coordinates startup and idle sequences. It also manages the composite USB report sent to the host via the LED HID interface.

---

## Files

- **Implementation**: [`ui.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.c)
- **Header**: [`ui.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.h)

---

## Functional Description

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

Controls the status LED seperately from the standard LED array.

### Startup and Idle Sequences

```c
void startup_ui_process(void);
void idle_ui_process(void);
```

`startup_ui_process()` triggers the boot-time LED animation, `idle_ui_process()` advances the idle sequence if active.

### Activity Monitoring

```c
void activityEnable(void);
void activityReset(void);
bool activityCheck(void);
```

Used to track whether user interaction has occurred, controlling when to start or stop idle animations.

---

## Integration

The UI Module coordinates between all major modules:

- Calls `keypad_poll()` and `keypad_report()` for keyboard input
- Calls `jstk_usbTask()` or performs LED mirroring logic if in test mode
- Controls LED output via `led_setState()` and friends
- Communicates with USB host directly via `udi_hid_led_send_report_in()`

---

## Dependencies

- [`main.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.c) & [`main.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.h): Enables/disables interfaces based on USB events
- [`io.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.c) & [`io.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.h): Initializes GPIO and port directions
- [`keypad.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.c) & [`keypad.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.h): Provides key press data
- [`joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.c) & [`joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.h): Provides slider state and HID axis data
- [`led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.c) & [`led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.h): Controls LED state and sequences
- [`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h): Provides USB configuration definitions to define HID endpoints and report structures.
- [`udi_hid_led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/led/udi_hid_led.c) & [`udi_hid_led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/led/udi_hid_led.h): Used to send 7-byte HID IN reports containing the various UI state bitmaps from device to host for GUI visualization.
> *conf_usb.h and udi_hid_led.c/h are included because the UI module calls `udi_hid_led_send_report_in(uint8_t *data)` to send UI state reports. This function is defined in `udi_hid_led.c`, which depends on values from `conf_usb.h`*

---

[Home](Home)