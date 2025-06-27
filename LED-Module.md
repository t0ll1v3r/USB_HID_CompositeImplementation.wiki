This page details the **LED Module** within the EVi FrontPanel firmware, outlining its responsibilities, hardware interactions, and internal logic.

---

## Overview

The LED Module directly manages hardware interactions for front-panel LEDs. It provides functions to control LED states, manage LED sequences, and maintain the internal representation of LED status for software operations.

---

## Files

- **Implementation**: [`led.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.c)
- **Header**: [`led.h`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/led.h)

---

## Hardware Configuration

The module controls eight front-panel LEDs and one status LED configured as active-low outputs:

```
Front-panel LEDs: PORTA (bits 0–7)
Status LED: PORTB (bit 6)
```

---

## Functional Description

### Initialization

The module initializes GPIO pins and sets all LEDs to off by default:

```c
void led_init(void);
```

### Basic LED Operations

Primary control functions for front panel LEDs:

```c
void led_allOn(void);
void led_allOff(void);
void led_on(uint8_t mask);
void led_off(uint8_t mask);
void led_toggle(uint8_t mask);
void led_setState(uint8_t mask);
```

Control functions for status LED:

```c
void led_statusOn(void);
void led_statusOff(void);
void led_statusToggle(void);
```

Functions to update LED states internally without triggering activity detection:

```c
void led_quiet_allOn(void);
void led_quiet_allOff(void);
void led_quiet_setState(uint8_t mask);
```

### Idle Sequence Control

Drives the idle LED animation, which begins automatically when first plugged in.

```c
void idle_start(void);
void idle_stop(void);
void idle_poll(void);
bool idleStatus(void);
```
> The idle sequence disables automatically when user activity is detected. 

### LED State Mapping

Maintains an internal boolean array (`ledMap`) that tracks the state of each LED.

```c
void led_updateState(uint8_t mask, bool state);
uint16_t led_getMap(void);
```

---

## Integration with LED Control Interface

The LED module directly controls and maintains a bitmap of the 9 front panel LEDs (8 regular + 1 status). Many of the LED control functions are publicly available and utilized by other files (such as [`ui.c`](https://github.com/t0ll1v3r/USB_HID_CompositeImplementation/tree/master/CompositeImplementation/src/modules/ui.c)). The module also performs the startup sequence and manages the idle LED animation.

---

[Home](Home)