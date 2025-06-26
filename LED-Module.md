# LED Module

This page details the **LED Module** within the EVi FrontPanel firmware, outlining its responsibilities, hardware interactions, and internal logic.

---

## Overview

The LED Module directly manages hardware interactions for front-panel LEDs. It provides functions to control LED states, manage LED sequences, and maintain the internal representation of LED status for software operations.

---

## Files

- **Implementation**: `led.c`
- **Header**: `led.h`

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
void led_allOn(void);            // Turns all LEDs on
void led_allOff(void);           // Turns all LEDs off
void led_on(uint8_t mask);       // Turns specified LEDs on
void led_off(uint8_t mask);      // Turns specified LEDs off
void led_toggle(uint8_t mask);   // Toggles specified LEDs
void led_setState(uint8_t mask); // Directly sets the specified LED states
```

### Status LED Operations

```c
void led_statusOn(void);
void led_statusOff(void);
void led_statusToggle(void);
```

### Silent LED Control

Functions to update LED states internally without triggering activity detection:

```c
void led_quiet_allOn(void);
void led_quiet_allOff(void);
void led_quiet_setState(uint8_t mask);
```

### LED State Mapping



### Idle Sequence Control

```c
void idle_start(void);
void idle_stop(void);
void idle_poll(void);
bool idleStatus(void);
```

### LED State Tracking

The module maintains an internal boolean array (`ledMap`) that tracks the state of each LED:

```c
static bool ledMap[16];
uint16_t led_getMap(void);
```

---

## Dependencies

- `io.c/h`: GPIO initialization and configuration.
- `ui.c/h`: Manages high-level LED activities and sequences.

---

[Home](Home)