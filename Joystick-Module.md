This page details the **Joystick Module** within the EVi FrontPanel firmware, describing its hardware interactions, internal logic, and integration with the USB Joystick Interface.

---

## Overview

The Joystick Module handles hardware interactions with the physical joystick sliders, converting discrete slider button states into HID-compatible joystick axis values used in USB reports. It reads, processes, and converts raw inputs into values compatible with USB joystick HID reporting.

---

## Files

- **Implementation**: [`joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.c)
- **Header**: [`joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.h)

---

## Functional Description

### Initialization

GPIO pins for slider inputs are configured and initial states are set:

```c
void io_init(void);
```

> *Handled via io_init() in [io.c](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.c)*


### Slider Scanning Logic

Scans each slider's 12 discrete inputs periodically to determine active button positions:

```c
uint16_t jstk_readVertRaw(void);
uint16_t jstk_readHoriRaw(void);
```

Each scan reads raw GPIO states and identifies the first active (touched) position:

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

### HID Reporting

Builds and transmits a 2-byte HID joystick report (horizontal and vertical axes) if either axis changes:

```c
void jstk_usbTask(void);
```

Reports include two bytes (horizontal and vertical axes).

### Slider State Mapping

Maintains and provides a bitmap of active slider positions for both axes, packaged into a single 32-bit boolean array (vertical in bits 0-11, horizontal in bits 12-23, bits 24-31 are unused):

```c
uint32_t jstk_getMap(void);
```

---

## Integration with Joystick Interface

The Joystick Module provides processed axis values to the Joystick Interface ([`udi_hid_joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_joystick.c) & [`udi_hid_joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_joystick.h)) by calling `udi_hid_joystick_send_report_in()`.

---

[Home](wiki/Home)