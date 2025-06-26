# Joystick Module

This page details the Joystick Module within the EVi FrontPanel firmware, describing its hardware interactions, internal logic, and integration with other firmware modules, particularly the Joystick Interface.

---

## Overview

The Joystick Module handles hardware interactions with the physical joystick sliders, converting discrete slider button states into structured outputs. It reads, processes, and converts raw inputs into values compatible with USB joystick HID reporting.

---

## Files

- **Implementation**: `joystick.c`
- **Header**: `joystick.h`

---

## Slider Hardware Layout

The joystick consists of two slider arrays (vertical and horizontal), each with 12 discrete inputs arranged similarly to piano keys:

```
Slider Layout (12 discrete positions each)

Vertical Slider: PORTC (bits 2-7), PORTD (bits 0-5)
Horizontal Slider: PORTE (bits 0-7), PORTB (bits 0-3)
```

---

## Functional Description

### Initialization

- The module configures GPIO pins for slider inputs and sets initial states:

```c
// handled via io_init() in io.c
void io_init(void);
```

### Slider Scanning Logic

- Periodically scans slider inputs to determine active button positions:

```c
uint16_t jstk_readVertRaw(void);
uint16_t jstk_readHoriRaw(void);
```

- Each scan processes raw hardware inputs and converts them to an active button index using the following function:

```c
int8_t jstk_scan(uint16_t slider_bits);
```

### Position and Axis Conversion

- Converts discrete button indices into continuous HID-compatible joystick axis values (range 0-255, centered at 128):

```c
int8_t jstk_readVertIndex(void);
int8_t jstk_readHoriIndex(void);
uint8_t jstk_idxToAxis(int8_t idx);
```

- Uses a predefined lookup table (`jstk_idx2axis`) for efficient conversion.

### Joystick Mask Generation

- Generates an LED mask indicating the current joystick position, useful for test-mode diagnostics:

```c
uint8_t jstk_ledMask(int8_t idx);
```

### HID Report Generation

- Creates and manages HID reports sent to the host PC when slider positions change:

```c
void jstk_usbTask(void);
```

- Reports include two bytes (horizontal and vertical axes).

### Slider State Mapping

- Provides a comprehensive map of active slider positions for both axes, packaged into a single 24-bit integer (vertical in bits 0-11, horizontal in bits 12-23):

```c
uint32_t jstk_getMap(void);
```

---

## Integration with Joystick Interface

The Joystick Module provides processed slider position data and active button maps directly to the Joystick Interface (`udi_hid_joystick.c/h`), facilitating USB HID joystick event reporting.

---

## Further Details

- **Test Mode**: Supports direct LED indication of joystick positions for diagnostic and testing purposes.
- **Discrete-to-Continuous Conversion**: Efficiently translates discrete slider inputs into continuous HID joystick values, ensuring accurate user control.

---

Return to [Firmware Hierarchy] for additional firmware details.

