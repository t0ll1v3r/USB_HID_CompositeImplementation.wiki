This page details the **Joystick Module** (`joystick.c/h`) within the EVi FrontPanel firmware, describing its hardware interactions, internal logic, and integration with the USB Joystick Interface.

---

## Overview

The Joystick Module handles hardware interactions with the physical joystick sliders, converting discrete slider button states into HID-compatible joystick axis values used in USB reports. It reads, processes, and converts raw inputs into values compatible with USB joystick HID reporting.

---

## Files

- **Implementation**: [`joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.c)
- **Header**: [`joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.h)

---

## Slider Hardware Layout

The joystick consists of two slider arrays (vertical and horizontal), each with 12 discrete inputs:

```
Each slider provides 12 discrete touch positions, scanned via dedicated GPIO lines:

Vertical Slider: PORTC (bits 2-7), PORTD (bits 0-5)
Horizontal Slider: PORTE (bits 0-7), PORTB (bits 0-3)
```

---

## Functional Description

### Initialization

The module configures GPIO pins for slider inputs and sets initial states:

```c
void io_init(void);
```
> *Handled via io_init() in [`io.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.c)*

### Slider Scanning Logic

Periodically scans slider inputs to determine active button positions:

```c
uint16_t jstk_readVertRaw(void);
uint16_t jstk_readHoriRaw(void);
```

Each scan reads raw GPIO states and identifies the first active (touched) position using jstk_scan():

```c
int8_t jstk_scan(uint16_t slider_bits);
```

### Position and Axis Conversion

Reads & converts the button indices into HID-compatible joystick axis values (range 0-255, centered at 128):

```c
int8_t jstk_readVertIndex(void);
int8_t jstk_readHoriIndex(void);
uint8_t jstk_idxToAxis(int8_t idx);
```

### HID Report Generation

Builds and transmits a 2-byte HID joystick report (horizontal and vertical axes) if either axis changes:

```c
void jstk_usbTask(void);
```

Reports include two bytes (horizontal and vertical axes).

### Slider State Mapping

Provides a bitmap of active slider positions for both axes, packaged into a single 24-bit boolean array (vertical in bits 0-11, horizontal in bits 12-23):

```c
uint32_t jstk_getMap(void);
```

---

## Integration with Joystick Interface

The Joystick Module provides processed axis values to the Joystick Interface by calling `udi_hid_joystick_send_report_in()` (located in [`udi_hid_joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_joystick.c) & [`udi_hid_joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_joystick.h)).

---

[Home](Home)