# Keypad Module

This page details the Keypad Module within the EVi FrontPanel firmware, describing its hardware interactions, internal logic, and integration with other firmware modules, especially the Keyboard Interface.

---

## Overview

The Keypad Module directly manages hardware interactions for the front-panel keypad, processing button presses and providing structured output to higher-level interfaces. It detects, scans, and translates raw keypad inputs into defined key states and USB-compatible key codes.

---

## Files

- **Implementation**: `keypad.c`
- **Header**: `keypad.h`

---

## Keypad Hardware Layout

The keypad is organized as a 4x5 matrix:

```
Keypad Matrix (Columns x Rows)

    COL0   COL1   COL2   COL3   COL4
ROW0 NULL   ENTER  DISP     -      -
ROW1 CLEAR CANCEL    -      -      -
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

- The module initializes hardware I/O ports, configures keypad matrix columns and rows, and sets default key states:

```c
void keypad_init(void);
```

### Scanning Logic

- Periodically scans the keypad matrix to detect active key presses:

```c
void keypad_poll(void);
```

- Implements key debounce logic and multipress detection to ensure accurate key reporting.

### State Management

- Maintains current and previous key states, including press detection, multi-key presses, and HID code assignments.
- Provides direct access to the key state and codes:

```c
uint8_t keypad_getState(void); // returns press/release state
uint8_t keypad_getCode(void);  // returns last detected HID key code
```

### HID Key Mapping

- Translates keypad matrix positions to HID key codes, which are then utilized by the Keyboard Interface to generate appropriate USB HID reports.
- Maintains a map of active key presses:

```c
uint16_t kbd_getMap(void); // returns bit mask of active keys
```

---

## Integration with Keyboard Interface

The Keypad Module outputs processed key states and HID codes directly to the Keyboard Interface (`udi_hid_kbd.c/h`). It provides essential hardware-level abstraction, allowing the Keyboard Interface to generate accurate USB HID keyboard events.

---

## Further Details

- **Test Mode**: Includes a dedicated hardware test mode allowing direct LED toggling for diagnostic purposes.
- **Multi-Key Detection**: Accurately manages simultaneous key presses, ensuring reliability in diverse usage scenarios.

---

Return to [Firmware Hierarchy] for additional firmware details.

