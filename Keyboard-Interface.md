The **Keyboard Interface** is one of the three USB HID sub-devices in the EVi FrontPanel composite firmware. It is responsible for exposing key press events to the host PC using the standard HID Keyboard protocol by capturing keypresses from the keypad hardware and packaging them into USB HID-compliant input reports.

---

## Responsibilities

- Encode keypad button presses/releases into standard 8-byte HID keyboard input reports.
- Manage USB endpoint transfers for keyboard input.
- Comply with USB HID class specifications for keyboards.

---

## Hardware Ports

The keyboard interface has 9 keys: 4 function keys and 5 control keys. Keypress detection is driven through dedicated GPIO pins configured as active-low inputs.

- Port F, Pins 0-7
- Port B, Pin 7

The keypad matrix is configured as follows:

|         |  PF0  |  PF1   |   PF2   | PF3  | PB7  |
| :-----: | :---: | :----: | :-----: | :--: | :--: |
| **PF4** | Null  | Enter  | Display |      |      |
| **PF5** | Clear | Cancel |         |      |      |
| **PF6** |       |        |         |  F1  |  F3  |
| **PF7** |       |        |         |  F2  |  F4  |


## HID Report Format

The keyboard interface generates a standard USB HID 8-byte *IN* report format defined for keyboards:

```
Byte 0:   Modifier keys (e.g., ctrl, shift), always 0 in this design
Byte 1:   Reserved
Byte 2–7: Keycodes
```

> *The standard HID Keyboard 8-byte IN report allows for up to 6 keycodes reported simultenously, but in this device, only a single keypress is encoded at a time. Pressing multiple keys simultaneously results in a null report.*

---

## Keyboard Logic

The main keyboard logic is executed in the following functions:

- `keypad_poll`: polls the keypad matrix and passes detected pressed to `keypad_report`
- `keypad_report`: converts and transmits the detected key press into an HID keyboard report

> Key presses are triggered on the release edge. If a key is pressed erroneously, any second simultaneous keypress will nullify all keys currently pressed. In other words, if a key is pressed on accident, just press any other key before you release the first key and both presses will be cancelled entirely.

### Initialization Flow

1. Upon USB enumeration, the host enable the keyboard interface.
2. `udi_hid_keyboard_enable()` initializes the HID state machine.
3. The firmware continuously polls the keypad matrix and sends HID reports as needed.

### Sending Key Events

The following API functions are used to transmit key states:

```c
bool udi_hid_kbd_down(uint8_t key_id);
bool udi_hid_kbd_up(uint8_t key_id);
```

These functions are called by the `keypad_report()` function in the Keypad Module. The keys are fire-on-release and only one keypress is allowed at a time. Multi-presses nullify all keypad outputs and are used to easily cancel a mistaken pressed key.

---

### USB Descriptor Configuration

The keyboard interface is declared in [`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h) as part of the composite configuration:

```c
#define UDI_HID_KBD_ENABLE_EXT() main_kbd_enable()
#define UDI_HID_KBD_DISABLE_EXT() main_kbd_disable()
#define UDI_HID_KBD_EP_IN (1 | USB_EP_DIR_IN)
#define UDI_HID_KBD_IFACE_NUMBER 0
```

It is included in the composite descriptor macros:

```c
#define UDI_COMPOSITE_DESC_T \
    udi_hid_kbd_desc_t udi_hid_kbd;

#define UDI_COMPOSITE_DESC_FS \
    .udi_hid_kbd = UDI_HID_KBD_DESC
```

---

## Dependencies

- [`main.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.c) & [`main.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.h): Enables/disables interface based on USB events.
- [`io.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.c) & [`io.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.h): Initialize GPIO for keypad inputs.
- [`ui.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.c) & [`ui.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.h): Coordinates keyboard interface logic, including keypad polling and USB reporting.
- [`led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.c) & [`led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.h): In test mode, keypad buttons toggle their corresponding LEDs.
- [`keypad.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.c) & [`keypad.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.h): Responsible for scanning the physical keypad and generating HID keycodes
- [`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h): Declares USB descriptor configuration and links the HID keyboard to the composite device.
- [`udi_hid_kbd.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/kbd/udi_hid_kbd.c) & [`udi_hid_kbd.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/kbd/udi_hid_kbd.h): Provides the low-level implementation of the USB HID keyboard functionality.

---

[Home](Home)