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

<table>
  <thead>
    <tr align="center">
      <th scope="col">     </th>
      <th scope="col">bit 0</th>
      <th scope="col">bit 1</th>
      <th scope="col">bit 2</th>
      <th scope="col">bit 3</th>
      <th scope="col">bit 4</th>
      <th scope="col">bit 5</th>
      <th scope="col">bit 6</th>
      <th scope="col">bit 7</th>
    </tr>
  </thead> 
  <tbody>
    <tr align="center">
      <th scope="row">Byte 0</th>
      <td>LED1</td><td>LED2</td><td>LED3</td><td>LED4</td><td>LED5</td><td>LED6</td><td>LED7</td><td>LED8</td>
    </tr>
    <tr align="center">
      <th scope="row" >Byte 1</th>
      <td>Status LED</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
    </tr>
    <tr align="center">
      <th scope="row">Byte 2</th>
      <td>F1</td><td>F2</td><td>F3</td><td>F4</td><td>Display</td><td>Cancel</td><td>Enter</td><td>Clear</td>
    </tr>
    <tr align="center">
      <th scope="row">Byte 3</th>
      <td>Null</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
    </tr>
    <tr align="center">
      <th scope="row">Byte 4</th>
      <td>Vbtn1</td><td>Vbtn2</td><td>Vbtn3</td><td>Vbtn4</td><td>Vbtn5</td><td>Vbtn6</td><td>Vbtn7</td><td>Vbtn8</td>
    </tr>
    <tr align="center">
      <th scope="row">Byte 5</th>
      <td>Vbtn9</td><td>Vbtn10</td><td>Vbtn11</td><td>Vbtn12</td><td>Hbtn1</td><td>Hbtn2</td><td>Hbtn3</td><td>Hbtn4</td>
    </tr>
    <tr align="center">
      <th scope="row">Byte 6</th>
      <td>Hbtn5</td><td>Hbtn6</td><td>Hbtn7</td><td>Hbtn8</td><td>Hbtn9</td><td>Hbtn10</td><td>Hbtn11</td><td>Hbtn12</td>
    </tr>
  </tbody>
</table>

> *"VbtnX" and "HbtnX" refer to the 12 discrete buttons on each joystick slider.*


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

### OUT Report Handling

```c
void led_ui_report(uint8_t const *report);
```

Processes host-issued LED commands. `report` is a 2-byte value which is received via the LED Control Interface's OUT report.

```
Byte 0: Regular LED control mask
Byte 1: Special command code
```

#### Special Command Codes:

- `0x42`: STOP Activity (halts the idle LED sequence)
- `0x45`: START Activity (begins the idle LED sequence)
- `0x48`: STATUS ON (activates the status LED)
- `0x51`: STATUS OFF (deactivates the status LED)

### Status LED Logic

```c
void status_ui_process(void);
```

Handles status LED behavior and logic (seperate from the standard LED array)

### Startup and Idle Sequences

```c
void startup_ui_process(void);
void idle_ui_process(void);
```

`startup_ui_process()` triggers the LED animation (fires once on boot)   
`idle_ui_process()` advances the idle sequence (if active)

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
- Grabs the LED bitmap `led_getMap()`, keypad bitmap `kbd_getMap()`, and joystick bitmap `jstk_getMap()` to build the IN report.
- Uses the LED Control Interface's IN report to communicate with USB host directly: `udi_hid_led_send_report_in()`

---

## Dependencies

- [`io.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.c) & [`io.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.h): Initializes GPIO and port directions
- [`keypad.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.c) & [`keypad.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.h): Provides key press data
- [`joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.c) & [`joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.h): Provides slider state and HID axis data
- [`led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.c) & [`led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.h): Controls LED state and sequences
- [`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h): Provides USB configuration definitions to define HID endpoints and report structures.
- [`udi_hid_led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/led/udi_hid_led.c) & [`udi_hid_led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/led/udi_hid_led.h): Used to send 7-byte HID IN reports containing the various UI state bitmaps from device to host for GUI visualization.
> *`conf_usb.h` and `udi_hid_led.c/h` are included because the UI module calls `udi_hid_led_send_report_in(uint8_t *data)` to send UI state reports. This function is defined in `udi_hid_led.c`, which depends on values from `conf_usb.h`*

---

[Home](Home)