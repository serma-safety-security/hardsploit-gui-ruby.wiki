# COMPONENT WIRING

* [INTRODUCTION](#introduction)
* [WIRING EXAMPLE](#wiring-example)
* [POWER CONNECTIVITY](#power-connectivity)

## Introduction

The Hardsploit wiring module was created to help you connect your component on our board.

You can find 64 pins corresponding to different signals for different buses. For each pins, an associated led that will turn on when you need to use it.

#### Be careful
      /!\ You need to connect the Hardsploit board to you computer in order to use the wiring helper

![component-wiring-led](pictures/component-wiring/component-wiring-leds.png) K2000_STYLE


After creating your component, the Wiring module will take the shape of it and the number of pin to draw it, like in a datasheet:

![component-wiring-example](pictures/component-wiring/component-wiring-ex.png)

## Wiring example

For this example we are working on a [24LC64 I²C Memory](http://ww1.microchip.com/downloads/en/DeviceDoc/21189T.pdf). We will not go through the process of desoldering your component (not always needed). We assume it is already prepare to be connected.

The package (datasheet):

![component-wiring-i2c](pictures/component-wiring/component-wiring-i2c.png)

The chip:

![component-wiring-i2c-chip](pictures/component-wiring/component-wiring-i2c-chip.png)

First, we open the Wiring Helper of our component by clicking on the component reference in the main table, then by selecting the "Wiring" option and "Next"

![component-wiring-open](pictures/component-wiring/component-wiring-open.png)

Here is the representation of our component:

![component-wiring-i2c-wh](pictures/component-wiring/component-wiring-i2c-wh.png)

---

#### Remember
  Hardsploit wiring helper will not help you found the VCC signals to power your component

  Check the [power connectivity](#power-connectivity) for more detail

---

Each signal different to "NA" have a corresponding led / header on the Hardsploit board.
By entering the wiring mode, all the leds should turned off.

For our component we have 2 pins to connect:
* The clock (I2C_CLK)
* The SDA

Now just click on the signal name / signal number you wan't to connect and look at the result directly on the Hardsploit board.

![component-wiring-click](pictures/component-wiring/component-wiring-click.png)

## Power connectivity

To power your component, you can find headers on both sides of the Hardsploit board.

* Top header -> 5.0V
* Middle header -> 3.3V
* Bottom header -> 0V / GND

![component-wiring-power](pictures/component-wiring/component-wiring-power.jpg)
