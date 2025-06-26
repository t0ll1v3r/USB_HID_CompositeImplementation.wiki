# Keyboard Interface

The **Keyboard Interface** is one of the three USB HID sub-devices in the EVi FrontPanel composite firmware. It is responsible for exposing key press events to the host PC using the standard HID Keyboard protocol, while the **Keypad Module** handles physical matrix scanning. The Keyboard Interface’s responsibility is to take keypress information (basically just from the keypad) and package it into USB HID-compliant reports.

---

## Responsibilities

- Encode key presses/releases into 8-byte HID reports.
- Manage USB endpoint transfers for keyboard input.
- Comply with USB HID class specifications for keyboards.

---

## Related Files

- `udi_hid_kbd.c`
- `udi_hid_kbd.h`
- `conf_usb.h`
- `keypad.c/h`

---

## HID Report Format

The interface uses the standard 8-byte HID keyboard report:

```
Byte 0: Modifier keys (Ctrl, Shift, Alt, etc.)
Byte 1: Reserved
Bytes 2-7: Keycodes
```

The report descriptor is defined in `udi_hid_kbd_report_desc_t` and includes support for LED output reports (e.g., Num Lock, Caps Lock).

---

## Initialization Flow

1. During enumeration, the host enables the keyboard interface.
2. `udi_hid_kbd_enable()` is called, which initializes internal buffers and flags.
3. The interface is now ready to send reports from key events detected by the Keypad Module.

---

## Sending Key Events

The following API functions are used to transmit key states:

```c
bool udi_hid_kbd_modifier_down(uint8_t modifier);
bool udi_hid_kbd_modifier_up(uint8_t modifier);
bool udi_hid_kbd_down(uint8_t key_id);
bool udi_hid_kbd_up(uint8_t key_id);
```

These functions are typically called by the `keypad_report()` function in the Keypad Module.

---

## USB Descriptors

The keyboard interface is declared in `conf_usb.h` as part of the composite configuration:

```c
#define UDI_HID_KBD_ENABLE_EXT() main_kbd_enable()
#define UDI_HID_KBD_DISABLE_EXT() main_kbd_disable()
#define UDI_HID_KBD_EP_IN (1 | USB_EP_DIR_IN)
#define UDI_HID_KBD_IFACE_NUMBER 0
```

It is included in the composite descriptor macros as:

```c
#define UDI_COMPOSITE_DESC_T \
    udi_hid_kbd_desc_t udi_hid_kbd;

#define UDI_COMPOSITE_DESC_FS \
    .udi_hid_kbd = UDI_HID_KBD_DESC
```

---

## Dependencies

- `main.c`: Enables/disables interface based on USB events.
- `ui.c`: Manages the higher-level processing that includes keypad polling and USB reporting.

---

## See Also

- [Keypad Module]
- [Joystick Interface]
- [LED Interface]

