# COMPONENT MANAGEMENT

![full-window](pictures/component-management/full-window.png)

With Harsploit, all begin with a component (a chip) that you wan't to communicate with.

That's why the first screen will show you all the chip you have already created. You can filter them with three criteria: Name, Manufacturer and Type.

Of course if it's your first time using Hardsploit you will need to create your own components. To help you with that we give you some components that you can use as an example.

To load your first component in the "Current chip" tree, double click his reference.

![tree-loaded](pictures/component-management/tree-loaded.png)

Here is a quick explanation for each action available:

## Manage node:

### Wiring
  The "Wiring" action open the wire helper.
  We will have more detail about it in the [COMPONENT WIRING](component-wiring) section

### Edit
  The name speak for itself, use this option to edit the selected component

  ![edit-window](pictures/component-management/edit-window.png)

### Template
  If you have two components that are slightly different, you can create the second one by reusing the main characteristics of the first component

### Delete
  Use this option to delete the selected component

## Bus name node
  In this node you will find all the possible actions available for a given bus

### Settings
  The window to save all the characteristics of your component related to this bus. These data will be reused when interacting with the component so be sure that they are right by reading your component datasheet (RTFD).

  ![settings-window](pictures/component-management/settings-window.png)

### Commands
  The window to create and edit all your custom command with the command editor.
  We will have more detail about this in the [COMPONENT COMMANDS](component-commands) section

  ![command-window](pictures/component-management/command-window.png)

### Import
  This is the generic import action. You can use to write a binary file on your connected target.

  ![import-window](pictures/component-management/import-window.png)

### Export
  This is the generic export action. You can use to put the data of the connected target on a file (dump).

  ![export-window](pictures/component-management/export-window.png)

To open the window corresponding to the action, just double click on it.

The list of the available actions will evolve in the future with more BUS and more action available for them and the existing ones !

Now click on "Create component" and let's see [how to add a new component](component-creation) !
