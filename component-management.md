# COMPONENT MANAGEMENT

![main-window](pictures/component-management/main-window.png)

With Harsploit, all begin with a component (a chip) that you wan't to communicate with.

That's why the first screen will show you all the chip you have already created. You can filter them with three criteria: Name / Manufacturer and Type.

![search-filters](pictures/component-management/search-filters.png)

Of course if it's your first time using Hardsploit you will need to create your own components. To help you with that we give you three existing components that you can use as an example.

* P33-65nm parallel memory
* 25LC640 SPI memory
* 24LC64 I2C memory

We will see how to create your component in the next step of this tutorial.
For now you can see two disabled elements "Action..." and "Next". To know what actions are available for an existing component just click on a reference in the table

Note that if Hardsploit is not connected, the "Wiring" action will disapear.

![action-available](pictures/component-management/actions-available.png)

Here is a quick explenation for each action available:

### Wiring
    The "Wiring" action open the wire helper.
    We will have more detail about it in the [COMPONENT WIRING](component-wiring) section

### Commands
    The "Command" action open the wire helper.
    We will have more detail about it in the [COMPONENT COMMANDS](component-commands) section

### Use as template
    If you have two components that just are slightly different, you can with this option create a clone your first component and modify it to match your second one

### Edit
    The name speak for itself, use this option to edit the selected component

### Delete
    Use this option to delete the selected component

When your action is selected, the "Next" button become enable.
Now click on "Create new" and let's see [how to create a new component](component-creation) !
