# uC FIRMWARE UPDATE

If an update of the Hardsploit micro controler is available:

## Bootloader mode for Hardsploit

First if Hardsploit is plugged, unplug it.

Find the two "USB BOOTLOADER" pins (top left part of the Hardsploit board) and connect them together with the jumper.

Connect Hardsploit to your computer and start it. Don't worry about the first red message.

## dfu-util

In order to upload the new firmware, you need to install the dfu-util package on your distribution with the command:

```
  apt-get intall dfu-util
```

## Updating

Once it's done you can use the "Option" menu in the Hardsploit GUI and launch the "Firmware update" option

![firmware-update-menu](pictures/firmware-update/firmware-update-menu.png)

The update proceed in the background. When it's done, unplug Hardsploit, remove the bootloader jumper and reconnect it.
