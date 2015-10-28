# COMPONENT WIRING

* [INTRODUCTION](#introduction)
* [WIRING EXAMPLE](#wiring-example)
* [POWER CONNECTIVITY](#power-connectivity)

## Introduction

The Hardsploit wiring module was created to help you connect your component on our board.

You can find 64 pins corresponding to different signals for different buses. For each pins, an associated led that will turn on when you need to use it.

![component-wiring-led](pictures/component-wiring/component-wiring-leds.png) K2000_STYLE


After creating your component, the Wiring module will take the shape of it and the number of pin to draw it, like in a datasheet:

![component-wiring-example](pictures/component-wiring/component-wiring-ex.png)

## Wiring example

For this example we are working on a [24LC64 I²C Memory](http://ww1.microchip.com/downloads/en/DeviceDoc/21189T.pdf). We will not go though the process of desoldering your component. We assume it is already prepare to be connected.

The package:

![component-wiring-i2c](pictures/component-wiring/component-wiring-i2c.png)

The chip:

![component-wiring-i2c-chip](pictures/component-wiring/component-wiring-i2c-chip.png)

## Power connectivity

![component-wiring-power](pictures/component-wiring/component-wiring-power.png)
