# Joystick Interface

The **Joystick Interface** is one of three USB HID sub-devices in the EVi FrontPanel composite firmware. Its primary responsibility is interpreting discrete slider inputs and reporting them as standard joystick HID inputs to the host PC. This interface works alongside hardware logic for the physical slider switches.

---

## Responsibilities

- Convert slider input (12 discrete buttons per axis) to continuous joystick HID values.
- Generate USB-compliant HID joystick reports.
- Manage USB endpoint communication specifically for joystick data.

---

## Related Files

- `udi_hid_joystick.c`
- `udi_hid_joystick.h`
- `conf_usb.h`
- `joystick.c/h`

---

## Joystick Input

The joystick interface uses two sliders (vertical and horizontal), each consisting of 12 discrete button inputs, similar to piano keys being pressed in sequence. Each slider input is interpreted to represent joystick axes movements.

### Slider Inputs:

- **Vertical Slider**: Inputs from PORTC (bits 2-7) and PORTD (bits 0-5).
- **Horizontal Slider**: Inputs from PORTE (bits 0-7) and PORTB (bits 0-3).

### Joystick Axes Mapping:

The discrete slider buttons are converted into continuous values using a lookup table (`jstk_idx2axis`) with 12 discrete positions mapped into a standard joystick HID range (0-255), where 128 represents the centered position.

---

## HID Report Format

The joystick interface generates a 2-byte HID report:

```
Byte 0: Horizontal axis (0 to 255, center at 128)
Byte 1: Vertical axis (0 to 255, center at 128)
```

These values are updated and sent whenever a change in slider position is detected.

---

## Joystick Logic

The main joystick logic is executed in the following functions:

- ``: Builds and sends HID reports if slider positions change.
- ``** and **``: Identify active slider positions.
- ``: Converts discrete slider positions to continuous HID axis values.

### Function Prototypes

```c
int8_t jstk_readVertIndex(void);
int8_t jstk_readHoriIndex(void);
uint8_t jstk_readMask(void);
uint8_t jstk_ledMask(int8_t idx);
uint8_t jstk_idxToAxis(int8_t idx);
void jstk_usbTask(void);
uint32_t jstk_getMap(void);
```

### Initialization Flow

1. During enumeration, the host PC enables the joystick interface.
2. `udi_hid_joystick_enable()` initializes internal states.
3. The interface continuously polls sliders and sends reports via `jstk_usbTask()`.

---

## USB Descriptor Configuration

The joystick interface is configured in `conf_usb.h` as part of the composite descriptor:

```c
#define UDI_HID_JOYSTICK_ENABLE_EXT() main_joystick_enable()
#define UDI_HID_JOYSTICK_DISABLE_EXT() main_joystick_disable()
#define UDI_HID_JOYSTICK_EP_IN (2 | USB_EP_DIR_IN)
#define UDI_HID_JOYSTICK_IFACE_NUMBER 1
```

It is included in composite descriptor macros:

```c
#define UDI_COMPOSITE_DESC_T \
    udi_hid_joystick_desc_t udi_hid_joystick;

#define UDI_COMPOSITE_DESC_FS \
    .udi_hid_joystick = UDI_HID_JOYSTICK_DESC
```

---

## Dependencies

- `io.c/h`: Initialize GPIO for slider inputs.
- `ui.c`: Manages joystick input reporting to the GUI.
- `led.c/h`: Optionally reflects joystick state via LED indicators in test mode.

---

## See Also

- [Keyboard Interface](Keyboard%20Interface)
- [Joystick Module](Joystick%20Module)
- [LED Control Interface](LED%20Control%20Interface)

