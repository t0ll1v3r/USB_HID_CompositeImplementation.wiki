# LED Control Interface

The **LED Control Interface** is one of three USB HID sub-devices within the EVi FrontPanel composite firmware. Its primary function is to allow host-controlled operation of front-panel LEDs through custom HID output reports. Facilitates the relay of custom internal data from device to host (LED state bitmap, keypad state bitmap, etc).

---

## Responsibilities

- Enable host-driven control of front-panel LEDs via USB.
- Interpret custom HID output reports to set LED states.
- Manage USB HID communication dedicated to LED status updates.

---

## Related Files

- `udi_hid_led.c`
- `udi_hid_led.h`
- `conf_usb.h`
- `led.c/h`

---

## LED Hardware Configuration

The EVi FrontPanel utilizes eight front-panel LEDs, one status LED, and one power LED. The LEDs are driven through dedicated GPIO pins configured as active-low outputs.

### GPIO Configuration

- **Front-panel LEDs (LED1–LED8)**: PORTA (bits 0–7).
- **Status LED**: PORTB (bit 6).

---

## HID Output Report Format

The LED Control Interface uses a two-byte HID output report format:

```
Byte 0: LED Control Mask (Each bit controls LED1–LED8 states)
Byte 1: Special Command Code
```

### Special Command Codes

- `0x42`: STOP Activity (halts the idle LED sequence)
- `0x45`: START Activity (begins the idle LED sequence)
- `0x48`: STATUS ON (activates the status LED)
- `0x51`: STATUS OFF (deactivates the status LED)

---

## Functional Description

### Initialization

The LED module (`led.c`) initializes GPIO pins to output mode and sets initial LED states to off:

```c
void led_init(void);
```

### LED Control Functions

Basic LED operations:

```c
void led_allOn(void);
void led_allOff(void);
void led_on(uint8_t mask);
void led_off(uint8_t mask);
void led_toggle(uint8_t mask);
void led_setState(uint8_t mask);

// Status LED control
void led_statusOn(void);
void led_statusOff(void);
void led_statusToggle(void);
```

### Idle LED Sequence

Automated idle LED sequence can be activated and deactivated:

```c
void idle_start(void);
void idle_stop(void);
void idle_poll(void);
bool idleStatus(void);
```

### LED State Map

Maintains an internal map of the current state of each LED:

```c
uint16_t led_getMap(void);
```

---

## USB Descriptor Configuration

Defined in `conf_usb.h` as part of the composite HID descriptor:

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

- `main.c`: Enables/disables interface based on USB events.
- `io.c/h`: Configures GPIO pins for LEDs.
- `ui.c/h`: Provides higher-level control and processing of LED state changes.

---

[Home](Home)