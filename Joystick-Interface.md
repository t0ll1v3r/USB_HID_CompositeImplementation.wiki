The **Joystick Interface** is one of three USB HID sub-devices in the EVi FrontPanel composite firmware. Its primary responsibility is interpreting discrete slider positions and reporting them as standard USB HID joystick axis inputs to the host PC. This interface works alongside hardware logic for the physical slider switches.

---

## Responsibilities

- Translate 12-position slider inputs into joystick axis values within the HID range (0–255)..
- Generate USB-compliant HID joystick reports.
- Manage USB endpoint communication specifically for joystick data.

---

## Joystick Input

The joystick interface uses two sliders (vertical and horizontal), each consisting of 12 discrete button inputs, similar to piano keys being pressed in sequence. Each slider input is interpreted to represent joystick axes movements.

- **Vertical Slider**: Reads from PORTC (bits 2-7) and PORTD (bits 0-5).
- **Horizontal Slider**: Reads from PORTE (bits 0-7) and PORTB (bits 0-3).
> All slider bit inputs are active-low (pressed = 0).

---

## HID Report Format

The joystick interface generates a 2-byte HID report:

```
Byte 0: Horizontal axis (0 to 255, center at 128)
Byte 1: Vertical axis (0 to 255, center at 128)
```

---

## Joystick Logic

#### Initialization Flow

1. Upon USB enumeration, the host enables the joystick interface.
2. `udi_hid_joystick_enable()` initializes the HID state machine.
3. The firmware continuously polls the sliders and sends updated HID reports as needed.

The main joystick logic is executed in the following functions:

- `jstk_readVertIndex` and `jstk_readHoriIndex`: detect the currently active slider segment, or return -1 if no touch is detected.
- `jstk_idxToAxis`: converts discrete slider positions to continuous HID axis values.
- `jstk_usbTask`: builds and sends HID reports if slider positions change.
> *The discrete slider buttons are converted into continuous values using a lookup table (`jstk_idx2axis`) with 12 discrete positions mapped into a standard joystick HID range (0-255), where 128 represents the centered position.*

### Sending Joystick Events

The following API function is used to transmit joystick position updates:

```c
bool udi_hid_joystick_send_report_in(uint8_t *data);
```

Reports are constructed and sent inside the `jstk_usbTask()` function after detecting a change in slider input. If no change is detected, no new report is sent.

---

## USB Descriptor Configuration

The joystick interface is configured in [`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h) as part of the composite descriptor:

```c
#define UDI_HID_JOYSTICK_ENABLE_EXT()  main_joystick_enable()
#define UDI_HID_JOYSTICK_DISABLE_EXT() main_joystick_disable()

#define UDI_HID_JOYSTICK_EP_IN        (2 | USB_EP_DIR_IN)
#define UDI_HID_JOYSTICK_IFACE_NUMBER  1
```

It is included in the composite descriptor macros:

```c
#define UDI_COMPOSITE_DESC_T \
    udi_hid_joystick_desc_t udi_hid_joystick;

#define UDI_COMPOSITE_DESC_FS \
    .udi_hid_joystick = UDI_HID_JOYSTICK_DESC
```

---

## Dependencies

- [`main.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.c) & [`main.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.h): Enables/disables interface based on USB events.
- [`io.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.c) & [`io.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.h): Initialize GPIO for slider inputs.
- [`ui.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.c) & [`ui.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.h): Coordinates joystick logic, including USB reporting and test mode LED feedback.
- [`joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.c) & [`joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.h): Implements all core logic for reading slider positions, mapping values, building HID reports, and managing test-mode LED output
- [`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h): Declares USB descriptor configuration and links the HID joystick to the composite device.
- [`udi_hid_joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_joystick.c) & [`udi_hid_joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_joystick.h): Provides the low-level implementation of the USB HID joystick functionality.

---

[Home](Home)