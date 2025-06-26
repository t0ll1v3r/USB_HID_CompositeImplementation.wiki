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

- Initializes hardware I/O ports, configures keypad matrix columns and rows, and sets default key states.

```c
void keypad_init(void);
```

### Scanning Logic

- Periodically scans keypad matrix to detect active key presses.

```c
void keypad_poll(void);
```

### State Management

- Maintains current and previous key states.
- Provides direct access to the key state and codes.

```c
uint8_t keypad_getState(void); // returns press/release state
uint8_t keypad_getCode(void);  // returns last detected HID key code
```

### Key Reporting

- Passes key presses/releases & generates USB HID keyboard events.
- In test mode (enabled via hardware switches), key presses directly toggle corresponding front-panel LEDs.

```C
void keypad_report(void);
```

---

## Integration with Keyboard Interface

The Keypad Module outputs processed key states and HID codes directly to the Keyboard Interface (`udi_hid_kbd.c/h`).

---

[Home](Home)