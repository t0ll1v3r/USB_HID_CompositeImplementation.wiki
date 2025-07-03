The **LED Control Interface** is one of three USB HID sub-devices within the EVi FrontPanel composite firmware. Its primary function is to allow host-controlled operation of front-panel LEDs through custom HID output reports. Facilitates the relay of custom internal data from device to host (LED state bitmap, keypad state bitmap, etc).

---

## Responsibilities

- Enable host-driven control of front-panel LEDs via USB.
- Interpret custom HID output reports to set LED states.
- Manage USB HID communication dedicated to LED status updates.

---

## Hardware Ports

The EVi FrontPanel utilizes eight front-panel LEDs, one status LED, and one power LED. The LEDs are driven through dedicated GPIO pins configured as active-low outputs.

- Port A, Pins 0-7 *(LED1-LED8)*
- Port B, Pin 6 *(Status LED)*

---

## HID Report Format

### IN Report

The LED Control Interface generates a custom 7-byte HID *IN* report:

```
Byte 0: LED bitmap
Byte 1: LED bitmap
Byte 2: Keypad bitmap
Byte 3: Keypad bitmap
Byte 4: Joystick bitmap
Byte 5: Joystick bitmap
Byte 6: Joystick bitmap
```

### OUT Report

The LED Control Interface reads a two-byte HID *OUT* report format:

```
Byte 0: LED Control Mask (Each bit controls LED1–LED8 states)
Byte 1: Special Command Code
```

---

## Functional Description & Logic

The LED Control Interface logic is primarily executed in the following functions:

- `led_setState`: immediately updates all LEDs to match the desired LED mask.
- `led_getMap`: returns the current LED bitmask for packaging into the HID IN report.
- `led_usbTask`: constructs and sends the 7-byte IN report containing the LED, keypad, and joystick states
- `led_command`: reads the HID OUT report from the host and handles both LED bitmask control and special command codes.
> *The LED interface listens for 2-byte HID OUT reports. Byte 0 contains the LED bitmask, while Byte 1 contains an optional control code. If a valid command code is received (START, STOP, STATUS ON/OFF), it overrides the direct LED control (Byte 0).*

#### Initialization Flow

1. Upon USB enumeration, the host enables the LED interface.
2. `udi_hid_led_enable()` initializes the HID state machine.
3. The firmware continuously outputs bitmaps of of the current LED, keypad, and joystick states via HID IN reports.
4. The firmware routinely polls for direct commands from the host device via HID OUT reports and responds accordingly.

### Sending & Receiving Reports

The following functions are used to transmit and interpret HID reports:

```c
bool udi_hid_led_send_report_in(uint8_t *data);
void udi_hid_led_send_report_out(uint8_t *data);
```

- IN Report (Device -> Host): Sent by `led_usbTask()` to communicate LED, keypad, and joystick states.
- OUT Report (Host -> Device): Received by `udi_hid_led_set_report_out()` and handled by `led_command()` to modify LEDs.

---

## USB Descriptor Configuration

Defined in [`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h) as part of the composite HID descriptor:

```c
#define UDI_HID_LED_ENABLE_EXT() main_led_enable()
#define UDI_HID_LED_DISABLE_EXT() main_led_disable()
#define UDI_HID_LED_EP_IN (3 | USB_EP_DIR_IN)
#define UDI_HID_LED_EP_OUT (4 | USB_EP_DIR_OUT)
#define UDI_HID_LED_IFACE_NUMBER 2
```

Included in the composite descriptor macros:

```c
#define UDI_COMPOSITE_DESC_T \
    udi_hid_led_desc_t udi_hid_led;

#define UDI_COMPOSITE_DESC_FS \
    .udi_hid_led = UDI_HID_LED_DESC
```

---

## Dependencies

- [`main.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.c) & [`main.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.h): Enables/disables interface based on USB events.
- [`io.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.c) & [`io.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.h): Configures GPIO pins for LEDs.
- [`ui.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.c) & [`ui.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.h): Provides higher-level control and processing of LED state changes.
- [`led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.c) & [`led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.h): LED state management, including setting, toggling, and retrieving LED bitmaps.
- [`joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.c) & [`joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.h): Contributes joystick bitmap state for inclusion in the composite IN report.
- [`keypad.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.c) & [`keypad.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.h): Contributes keypad bitmap state for inclusion in the composite IN report.
- [`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h): Declares USB descriptor configuration and links the HID LED interface to the composite device.
- [`udi_hid_led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/led/udi_hid_led.c) & [`udi_hid_led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/led/udi_hid_led.h): Provides the low-level implementation of the USB HID LED functionality and handles HID report transfers.

---

[Home](Home)