# How to Use the EVi Front Panel Device

This guide covers how to install and run the GUI testing software for the EVi front panel, and how to verify that the LEDs, keypad switches, and joystick sliders are working properly.

## Necessary Components

- **Hardware**
	- EVi front panel PCB (w/ ATxmega256A3U) connected to host PC via USB
	- "Test-Mode" switch on PortB, Pin4 to toggle between normal operation and testing mode

- **Software**
	- Python (w/ hidapi and Tkinter)
	- clone or download [`EVi_FrontPanel_GUI.py`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/EVi_FrontPanel_GUI.py) from my project repo ([*Scripts*](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts) folder)

## Installation & Setup

### 1. Install Python (if not already installed)
1. Go to: https://www.python.org/downloads/
2. Download the latest release (probably 3.x)
3. Run the installer
	- Check the box 'Add Python 3.x to PATH'
	- Click install now

### 2. Open Windows PowerShell
1. Navigate to the folder which contains [`EVi_FrontPanel_GUI.py`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/EVi_FrontPanel_GUI.py) (Again, within my repo it's the [*Scripts*](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts) folder)
2. Shift + Right Click on the folder, click 'Open Powershell window here'

> Any terminal application will work, Powershell is not uniquely necessary.


### 3. Install hidapi (if not already installed)
In your Powershell terminal, run:
```powershell
py -m pip install --upgrade pip
py -m pip install hidapi
```

> If you are getting errors here, try running: `py -m pip uninstall hid` first, then repeat step 3. If there are still issues, try also runng `py -m pip uninstall hidapi` and `py -m pip uninstall pyhidapi` before repeating step 3 to remove potentially incomplete installs.


### 4. Run GUI script
1. Plug the EVi front-panel device into the host PC using USB
2. In your Powershell terminal, run:
```powershell
py EVi_FrontPanel_GUI.py
```
- A window titled **Front-Panel LEDs** should appear


> If you see an error like `ModuleNotFoundError: No module named 'hid'`, try repeating step 3.

## Using the GUI

The [`EVi_FrontPanel_GUI`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/EVi_FrontPanel_GUI.py) python script is the primary testing script for this device. It allows for testing and verification of all hardware peripherals present on the EVi front-panel. To run, repeat step 4 from the **Installation & Setup** section

> Both Python and the *hidapi* extension are required, so repeat steps 1 and 3 if necessary.  
Make sure to confirm your terminal’s current directory includes [`EVi_FrontPanel_GUI.py`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/EVi_FrontPanel_GUI.py).


- The script auto-detects the LED, keypad, and joystick interfaces
- Click on the various on-screen buttons to toggle LEDs and interact with the device
- Monitor the LEDs, buttons, and joysticks in real-time as you interact with the hardware.

#### GUI Panel Breakdown:
- At the top, the LED indicators turn red when their corresponding LED is *ON*, and grey and their LED is *OFF*. The buttons immediately below the LED indiactor can be used to manually toggle each LED.
- The leftmost LED is the status LED, which has some unique behavior. The status LED's indicator turns yellow when *ON*.
- The large square box with the dot inside is the joystick indicator. The small dots below and to the right of the box are the joystick button indicators, which correspond to the 12 vertical and 12 horizontal discrete buttons which can be pressed on each slider.
- In the botton and far right side are the keypad button indicators, colored in blue.
- On the left, there are four special control buttons:
	- **All On:** sets all regular LEDs *ON*.
	- **ALL Off:** sets all regular LEDs *OFF*.
	- **Start/Stop:** starts or stops the idle LED sequence.
	- **Reset:** resets the keypad and joystick indicator memory tracking.

> The status LED is not affected by the **All On** and **All Off** commands.  
Note the blue keypad buttons on the GUI are just indicators for the front panel keypad buttons, so pressing them on the GUI will not trigger any action.


## Test Mode
- To enter test mode, you will need to attach a switch onto WP2 & GRND on the PCB (Port B, Pin 4 of the ATxmega256A3U microprocessor)
- When the switch is *SET*, the device will enter hardware test mode. While in test mode, the status LED will blink *ON* and *OFF* repeatly.
- In test mode, USB reports from the HID joystick and HID keyboard device will be rerouted from sending over USB to instead directly control the LEDs.
- While in test mode, the keypad buttons toggle their corresponding LEDs:

<table>
  <tbody>
    <tr>
      <th scope="row" align="center">Key</th>
      <td>F1</td><td>F2</td><td>F3</td><td>F4</td>
      <td>DISPLAY</td><td>CANCEL</td><td>ENTER</td><td>CLEAR</td><td>NULL</td>
    </tr>
    <tr>
      <th scope="row" align="center">LED</th>
      <td>LED1</td><td>LED2</td><td>LED3</td><td>LED4</td>
      <td>LED5</td><td>LED6</td><td>LED7</td><td>LED8</td><td>LED1</td>
    </tr>
  </tbody>
</table>


- While in test mode, interactions with the joystick sliders will also be reflected on the LEDs. As you move your finger further from the center of the slider, LEDs further from the center will also light up.
- Test mode can be used with or without the USB port being connected. If using test mode without the USB connection, the status LED will blink quickly to signify while-loop driven operation. If USB is later plugged in, SoF driven operation will take over (represented by a slow status LED blink).

> Note that if you disconnect the USB port while the device is powered externally, the device will not automatically switch back to while-loop driven operation and test mode will not function (again, even if the device is powered). To fix this, simply power cycle (unplug & replug the power cord), and test mode can again be used without a USB connection.


## Other Testing Scripts

> All of the python testing scripts are located within the [*Scripts*](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts) folder.  
Make sure your current working directory contains the script you’re trying to run.  
Note that the *hidapi* extension package is required for each script.


#### [hid_composite_monitor](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/hid_composite_monitory.py):
In the terminal with the device plugged in, enter: 
```powershell
py hid_composite_monitor.py
```
After running, you should see the following in your terminal:
```powershell
Status LED:      [0]
LED bitmap:      [0, 0, 0, 0, 0, 0, 0, 0]

Keypad bitmap:   [0, 0, 0, 0, 0, 0, 0, 0, 0]

V Slider bitmap: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
H Slider bitmap: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```
When a bit is 0, that represents the *OFF* state for the LEDs and the *RELEASED* state for the keypad & sliders. Each bit within the bitmaps will flip to 1 to represent either the *ON* state for the LEDs or the *Pressed* state for the keypad & sliders. You can easily test this by pressing and holding a button on the keypad and observing the keypad bitmap.   

#### [inumFinder](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/inumFinder.py):
In the terminal with the device plugged in, enter:
```powershell
py inumFinder.py
```
After running, you should see each interface number for the sub-devices enumerated. There should be 3 total numbers, corresponding to the 3 sub-devices:

| Device                | Interface Number |
| :-------------------: | :--------------: |
| Keyboard Interface    | 0                |
| Joystick Interface    | 1                |
| LED Control Interface | 2                |


#### [led_mask](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/led_mask.py):
In the terminal with the device plugged in, enter:
```powershell
py led_mask.py 0xAA
```
After running, the front-panel LEDs should update according to your integer input, so LEDs 2, 4, 6, and 8 should be *ON*. `0xAA` is just an example input, you may use any integer from 0-255.

> The integer can be inputed in different number formats (i.e. `0xFF`, `0b11111111`, or `255` will all set all LEDs to *ON*).


#### [led_gui_simple](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/Scripts/led_gui_simple.py):
In the terminal with the device plugged in, enter:
```powershell
py led_gui_simple.py
```
Use the LED toggle buttons to manually control the front-panel LEDs.

> Essentially just a stripped down version of `EVi_FrontPanel_GUI`.


---

[Home](Home)