# How to Use the EVi Front Panel Device

This guide covers how to install and run the GUI testing software for the EVi front panel, and how to verify that the LEDs, keypad switches, and joystick sliders are working properly.

## Before beginning

- **Hardware**
	- EVi front panel PCB (w/ ATxmega256A3U) connected to host PC via USB
	- "Test-Mode" switch on PortB, Pin4 to toggle between normal operation and testing mode

- **Software**
	- Python (w/ hidapi and Tkinter)
	- clone or download 'EVi_FrontPanel_GUI.py' from project repo (*scripts* folder)

## Installation & Setup

1. ### Install Python (if needed)
	1. Go to: [https://www.python.org/downloads/]
	2. Download the latest release (probably 3.x)
	3. Run the installer
		- Check the box 'Add Python 3.x to PATH'
		- Click install now

2. ### Open Windows PowerShell
	1. Navigate to the folder which contains 'EVi_FrontPanel_GUI.py'
	2. Shift + Right Click on the folder, click 'Open Powershell window here'

3. ### Install hidapi (if not already installed)
In your Powershell terminal, run:
```powershell
py -m pip install --upgrade pip
py -m pip install hidapi
```
> If you are getting errors here, try running: `py -m pip uninstall hid` first, then repeat step 3. If there are still issues, try also uninstalling `hidapi` and `pyhidapi` to remove potentially partial installs.

4. ### Run GUI script
	1. Plug the EVi front-panel device into the host PC using USB
	2. In your Powershell terminal, run:
	```powershell
	py EVi_FrontPanel_GUI.py
	```
	- A window titled **Front-Panel LEDs** should appear
	- If you see an error like `ModuleNotFoundError: No module named 'hid'`, try repeating **Step 3**

## Using the GUI
- The script auto-detects the LED, keypad, and joystick interfaces
- Click on the various on-screen buttons to toggle LEDs and interact with the device
- Monitor the LEDs, buttons, and joysticks in real-time as you interact with the hardware.
	- At the top, the LED indicators turn red when their corresponding LED is *ON*, and grey and their LED is *OFF*. The buttons immediately below the LED indicator can be used to manually toggle each LED.
	- The leftmost LED is the status LED, which has some unique behavior. The status LED's indicator turns yellow when *ON*.
	- The large square box with the dot inside is the joystick indicator. The small dots below and to the right of the box are the joystick button indicators, which correspond to the 12 vertical and 12 horizontal discrete buttons which can be pressed on each slider.
	- In the bottom and far right side are the keypad button indicators, colored in blue. 
	> These buttons are just indicators for front panels keypad buttons, so pressing them on the GUI will not trigger any action.
	- On the left, there are four special control buttons:
		- **All On:** sets all regular LEDs *ON*.
		- **ALL Off:** sets all regular LEDs *OFF*.
		- **Start/Stop:** starts or stops the idle LED sequence.
		- **Reset:** resets the keypad and joystick indicator memory tracking.
		> The status LED is not affected by the **All On** and **All Off** commands.

## Test Mode
- To enter test mode, you will need to attach a switch onto WP2 & GRND on the PCB (Port B, Pin 4 of the ATxmega256A3U microprocessor)
- When the switch is *SET*, the device will enter hardware test mode. In test mode, USB reports from the HID joystick and HID keyboard device will be rerouted from sending over USB to instead directly control the LEDs.
- While in test mode, the status LED will blink *ON* and *OFF* repeatedly.

---

[Home](Home)