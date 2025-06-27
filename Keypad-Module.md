This page details the **Keypad Module** within the EVi FrontPanel firmware, describing its hardware interactions, internal logic, and integration with other firmware modules, especially the Keyboard Interface.

---

## Overview

The Keypad Module directly manages hardware interactions for the front-panel keypad, processing processing front-panel button presses and outputting key data to the USB HID Keyboard Interface. It detects, scans, and translates raw keypad inputs into defined key states and USB-compatible key codes.

---

## Files

- **Implementation**: [`keypad.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.c)
- **Header**: [`keypad.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.h)

---

## Keypad Hardware Layout

The keypad is organized as a 4x5 matrix:

```
Keypad Matrix (Columns x Rows)

     COL0   COL1   COL2   COL3   COL4
ROW0  NULL  ENTER  DISP     -      -
ROW1 CLEAR  CANCEL   -      -      -
ROW2   -      -      -     F1     F2
ROW3   -      -      -     F3     F4
```

- **HID Key Code Assignments:**
  - NULL Button: HID\_KEYPAD\_9
  - CLEAR Button: HID\_KEYPAD\_8
  - ENTER Button: HID\_KEYPAD\_7
  - CANCEL Button: HID\_KEYPAD\_6
  - DISPLAY Button: HID\_KEYPAD\_5
  - F1 Button: HID\_KEYPAD\_1
  - F2 Button: HID\_KEYPAD\_2
  - F3 Button: HID\_KEYPAD\_3
  - F4 Button: HID\_KEYPAD\_4

---

## Functional Description

### Initialization

Initializes hardware I/O ports, configures keypad matrix columns and rows, and sets default key states:

```c
void keypad_init(void);
```

### Keypad Scanning Logic

Periodically scans keypad matrix to detect active key presses:

```c
void keypad_poll(void);
```

### Key Reporting

Generates USB HID key events based on current button state. Handles both normal and test modes:

```C
void keypad_report(void);
```
> *In test mode (enabled via a hardware switch), key presses toggle associated front-panel LEDs instead of sending USB reports.*

### Keypad State Mapping

Provides a bitmap of each key's state (press/release), packaged into a single 9-bit boolean array (function keys are 0-3, control keys are 4-8):

```c
uint16_t kbd_getMap(void); 
```

---

## Integration with Keyboard Interface

The Keypad Module outputs processed key states and HID codes directly to the Keyboard Interface ([`udi_hid_kbd.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_kbd.c) & [`udi_hid_kbd.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_kbd.h)) via calls to `udi_hid_kbd_down()` and `udi_hid_kbd_up()`.
> *Multiple simultaneous keypress are not allowed (only one keycode is sent at a time).*

---

[Home](Home)