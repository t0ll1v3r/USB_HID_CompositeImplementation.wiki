# EVi FrontPanel Project Wiki

Welcome to the documentation wiki for the **UniWest EVi FrontPanel Project**, a USB HID Composite device integrating keyboard, joystick, and LED control functionalities.

---

## Project Overview

The EVi FrontPanel project is a custom USB Human Interface Device (HID) solution developed for the UniWest EVi system. Built using the Microchip ATxmega256A3U microcontroller, this device serves multiple roles, including user input (via joystick and keypad) and visual feedback through LEDs.  

For a walkthrough on getting started with the front panel and using the GUI, visit the [**Usage Guide**](Usage).

---

## Hardware Components

#### Microcontroller
- **Model**: Microchip ATxmega256A3U
- **USB Configuration**: HID Composite Device

#### Input Devices
- **Keypad Keys:** 1 power button, 4 function keys, 5 control keys
- **Joystick Sliders**: 1 vertical & 1 horizontal slider

#### Output Devices
- **LED Indicators**: 8 front-panel LEDs, 1 dedicated status LED

---

## Firmware Structure

### Initialization and Setup

The firmware initializes hardware interfaces and USB configurations at startup.

- [`main.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.c) and [`main.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/main.h) manage the entry point and USB device lifecycle.
- [`io.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.c) and [`io.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/io.h) handle GPIO initialization and configuration.
- [`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h) defines the HID composite (and sub-device) USB descriptors.

### USB HID Interfaces

The composite device is divided into three USB HID sub-devices:

#### - [Keyboard Interface](Keyboard%20Interface)
- Defined in [`udi_hid_kbd.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/kbd/udi_hid_kbd.c) and [`udi_hid_kbd.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/kbd/udi_hid_kbd.h).
- Reports keypad input as standard HID keyboard events.

#### - [Joystick Interface](Joystick%20Interface)
- Defined in [`udi_hid_joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_joystick.c) and [`udi_hid_joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/joystick/udi_hid_joystick.h).
- Reports joystick position via discrete button indexing and HID joystick descriptors.

#### - [LED Control Interface](LED%20Control%20Interface)
- Defined in [`udi_hid_led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/led/udi_hid_led.c) and [`udi_hid_led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/ASF/common/services/usb/class/hid/device/led/udi_hid_led.h).
- Allows host-to-device LED control via HID output reports.

---

## Software Modules

- **[Keypad Module](Keypad%20Module)** ([`keypad.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.c) and [`keypad.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/keypad.h))**:** Handles keypad scanning, key state tracking, and USB reporting.
- **[Joystick Module](Joystick%20Module)** ([`joystick.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.c) and [`joystick.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/joystick.h))**:** Reads discrete slider inputs, converts positions to joystick axes, and sends USB reports.
- **[LED Module](LED%20Module)** ([`led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.c) and [`led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.h))**:** Controls LED states, sequences, and activity indicators.
- **[UI Module](wiki/UI%20Module)** ([`ui.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.c) and [`ui.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.h))**:** Acts as the central controller coordinating all modules.

---

## USB Configuration

The device uses the following USB descriptor configuration ([`conf_usb.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/config/conf_usb.h)):

- **Vendor ID**: ATMEL
- **Product ID**: 0x2133 (Custom HID Composite Device)
- **Endpoints**: 4 endpoints (control, keyboard, joystick, LEDs)
- **Interfaces**: 3 interfaces (keyboard, joystick, LEDs)

| Device | Interface Number | IN EP Number | IN EP Address | IN EP Report Size (Bytes) | OUT EP Number | OUT EP Address | OUT EP Report Size (Bytes) |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Keyboard | 0 | 1 | 0x81 | 8 | N/A | N/A | N/A |
| Joystick | 1 | 2 | 0x82 | 2 | N/A | N/A | N/A |
| LED | 2 | 4 | 0x84 | 7 | 3 | 0x03 | 2 |

> IN endpoints have bit 7 set (EP Number | 0x80 = EP Address)  
OUT endpoints have bit 7 clear (EP Number | 0x00 = EP Address)

---

## Usage & Testing

#### Connecting the Device
Plugging the device into a host PC will enumerate it as a composite HID device, automatically recognized by operating systems as a keyboard and joystick. LED functionality is accessible through the provided GUI application, as well as with custom scripts or terminal commands. Visit the [Usage Guide](Usage) for more information on usage and testing.

#### Testing and Diagnostics
- **Hardware Test Mode**: Toggled via a hardware switch. When active, the HID devices will directly interface with the LEDs.
- **Software Testing Scripts**: Verify HID functionality through provided Python scripts. The GUI script ([`EVi_FrontPanel_GUI`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/EVi_FrontPanel_GUI.py)) is the most widely applicable, but other testing scripts are located within the [*Scripts*](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts) folder.
  - [`hid_composite_monitor`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/hid_composite_monitor.py): CLI monitor that parses the full 7-byte composite HID report (LEDs, keys, joystick) for low-level debugging   
  - [`inumFinder`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/inumFinder.py): Enumerates the connect EVi’s VID/PID HID devices, showing each interface’s path and index   
  - [`led_mask`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/led_mask.py): Allows control over the front panel LEDs directly from the terminal.   
  - [`led_gui_simple`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/led_gui_simple.py): Small GUI panel which features 8 toggle buttons to control the 8 front-panel LEDs. Redundant compared to `EVi_FrontPanel_GUI`, but it's here if you want a simpler UI.

---

## Additional Resources

- [Microchip Studio Forums](https://forum.microchip.com/s/?&page=1&offset=0&filters=false&selectedlist=section1&followingtopics=false&myforums=false&myactivity=false)
- [HID Specifications and Tools](https://www.usb.org/hid)
- [HID Usage Tables for USB](https://usb.org/sites/default/files/hut1_6.pdf)
- [Device Class Definitions for HIDs](https://www.usb.org/sites/default/files/hid1_11.pdf)
- [USB Composite Device Overview](https://ww1.microchip.com/downloads/en/Appnotes/doc8445.pdf)
- [USB HID Generic Device Overview](https://ww1.microchip.com/downloads/en/appnotes/doc8499.pdf)

---

© 2025 UniWest Inc. All rights reserved.