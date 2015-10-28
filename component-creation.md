# COMPONENT CREATION

  * [INTRODUCTION](#introduction)
  * [PACKAGE](#package)
  * [CHARACTERISTICS](#characteristics)
  * [PINS](#pins)
  * [MISC](#misc)

### INTRODUCTION

The component creation window (or Chip Wizard) can be resumed with a simple sentence:

`"Read the Datasheet."`

You may know that every component you can find on an electronic circuit have it's own unique characteristics. In fact by reading the chip reference and searching for this term on your favorite search engine, you will have strong chance to find the datasheet you need. Inside it, all you have to know about your component.

![component-reference](pictures/component-creation/component-ref.png)

Now let's see what we need to know about your chip

### PACKAGE

![component-package](pictures/component-creation/component-package.png)

  Before creating a new package, check in the list if yours doesn't already exists. If not you can create a new one just by completing the fields with the right informations. The new package will be saved with your chip and you will be able to use it again for another component later. If something went wrong with one of your package, you can delete it by using the button on the side of the list after selecting your package

#### Please be careful
    / ! \ By deleting a specific package you will delete all the components linked to him / ! \

  Let's create a new package ! If you take a look at your datasheet you may find something like this:

![component-datasheet-package](pictures/component-creation/component-datasheet-package.png)

  This is what are looking for:
  1. Package name
  2. Number of pins (total)
  3. Signal name (we don't need this information now but you will need it in the pin section later)
  4. The shape, here rectangular. If your chip have pins on the top and bottom side too, check the square option

### CHARACTERISTICS

![component-package](pictures/component-creation/component-characteristics.png)

It's a pretty easy one, as always all is in the datasheet:

![component-datasheet-charac](pictures/component-creation/component-datasheet-charac.png)

1. The Manufacturer
2. The component type
3. The component reference
4. The component voltage (here between 2.5V & 5.5V)

Here again you can find existing Manufacturer or Type that you can delete if you have made a mistake

#### Please be careful
    / ! \ By deleting a Type / Manufacturer you will delete all the components linked to him / ! \

### PINS

![component-pins](pictures/component-creation/component-pins.png)

The "Pins" tab is composed of one single table. The row number depends on the number previously assigned in the "Package" tab. It can be changed everytime. To complete this tab, we take back our package description in the datasheet.

We know that we are working with an SPI memory (the BUS). When a bus is selected the signal list is automatically updated with the corresponding signals

![component-pins-bus](pictures/component-creation/component-pins-bus.png)
![component-pins-datasheet](pictures/component-creation/component-pins-datasheet.png)

Sometimes, to interact with a component you will not need to precise all the pins. Just the one that are proposed in the signal list. Put the pin you don't need on the "NA" (Non assigned) bus or let the bus on the default option "Bus...". Hardsploit will directly set it on NA when saving the component

Here is the result for the six first pins:

![component-pins-spi](pictures/component-creation/component-pins-spi.png)
![component-datasheet-spi](pictures/component-creation/component-datasheet-spi.png)

Almost there ! Last tab.

### MISC

![component-misc](pictures/component-creation/component-misc.png)

Because sometimes you have to precise more information about a component, just type them here.

We are ready to save our component, just click the "Add" button.
If all goes right your new component should appear in the main window table.

We know how to create a component, it's time to learn [how to communicate with it !](component-commands)
