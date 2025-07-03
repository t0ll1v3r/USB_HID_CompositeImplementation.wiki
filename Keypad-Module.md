This page details the **Keypad Module** within the EVi FrontPanel firmware, describing its hardware interactions, internal logic, and integration with other firmware modules, especially the Keyboard Interface.

---

## Overview

The Keypad Module directly manages hardware interactions for the front-panel keypad, processing processing front-panel button presses and outputting key data to the USB HID Keyboard Interface. It detects, scans, and translates raw keypad inputs into defined key states and USB-compatible key codes.

---

## Files

- **Implementation**: [`keypad.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.c)
- **Header**: [`keypad.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.h)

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

The 4x5 keypad matrix being scanned is organized as follows:

|          |  Col0  |  Col1   |   Col2   | Col3  | Col4  |
| :------: | :----: | :-----: | :------: | :---: | :---: |
| **Row0** |  Null  |  Enter  | Display  |       |       |
| **Row1** | Clear  |  Cancel |          |       |       |
| **Row2** |        |         |          |  F1   |   F3  |
| **Row3** |        |         |          |  F2   |   F4  |

### Key Reporting

Sends USB HID key events based on current button state. Handles both normal and test modes:

```C
void keypad_report(void);
```
> *In test mode (enabled via a hardware switch), key presses toggle associated front-panel LEDs instead of sending USB reports.*

Assuming normal mode of operation, each of the front-panel keypad buttons is assigned an HID keycode for the USB IN report:
- NULL Button: HID\_N
- CLEAR Button: HID\_BACKSPACE
- ENTER Button: HID\_ENTER
- CANCEL Button: HID\_ESCAPE
- DISPLAY Button: HID\_D
- F1 Button: HID\_F1
- F2 Button: HID\_F2
- F3 Button: HID\_F3
- F4 Button: HID\_F4

### Keypad State Mapping

Maintains and provides a bitmap of each key's current state (pressed/released), which is packaged into a single 16-bit boolean array (function keys are bits 0-3, control keys are bits 4-8, bits 9-15 are unused):

```c
uint16_t kbd_getMap(void); 
```

---

## Integration with Keyboard Interface

The Keypad Module outputs processed key states and HID codes directly to the Keyboard Interface ([`udi_hid_kbd.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/kbd/udi_hid_kbd.c) & [`udi_hid_kbd.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/kbd/udi_hid_kbd.h)) via calls to `udi_hid_kbd_down()` and `udi_hid_kbd_up()`.
> *Multiple simultaneous keypress are not allowed (only one keycode is sent at a time).*

---

[Home](Home)