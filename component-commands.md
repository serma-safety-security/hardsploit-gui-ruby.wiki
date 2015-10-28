# COMPONENT COMMANDS

* [INTRODUCTION](#introduction)
* [PARALLEL BUS](#parallel-bus)
  * [Parallel Dump](#parallel-dump)
  * [Parallel Full Dump](#parallel-full-dump)
* [SPI BUS](#spi-bus)
  * [SPI Dump](#spi-dump)
  * [SPI Full Dump](#spi-full-dump)
  * [SPI Interact](#spi-interact)
  * [SPI Command result](#spi-command-result)
* [I2C BUS](#i2c-bus)
  * [I2C BUS Scan](#i2c-bus-scan)
  * [I2C Dump](#i2c-dump)
  * [I2C Full Dump](#i2c-full-dump)
  * [I2C Interact](#i2c-interract)
  * [I2C Command result](#i2c-command-result)

### INTRODUCTION

Hardsploit was created to interact with components, chips of different sizes and purposes. All of them need specifics instructions to be able to communicate with you. Hardsploit offers you the possibility to interact with three types of BUS: Parallel, SPI and I2C. Trust us, it's just a beginning, more will come in the future ! Because every BUS is different we give you a different module for each BUS.

First, you don't need commands for the parallel BUS. The two available options are the Dump and Full Dump.

Then, SPI and I2C commands can be defined as the following:

* A name
* A description
* An array of bytes to send

And for every bytes in this array:

* An index (the position of the byte)
* A value (hexadecimal)
* A repetition value (Because we don't want you to create 100 rows with the exact same value)
* A description

It looks like this:

![component-cmd-example](pictures/component-commands/component-cmd-ex2.png)

![component-cmd-example](pictures/component-commands/component-cmd-ex1.png)

---

#### Be careful

  It can seems obvious but you need two things to use commands and dumps:
  1. The Hardsploit board needs to be plugged to your computer and detected by the Hardsploit GUI
  2. The component you want to work with must be [correctly wired](component-wiring) to the Hardsploit board
---

### PARALLEL BUS

![component-cmd-para](pictures/component-commands/component-cmd-para.png)

The first step is to give Hardsploit some information: the savable parameters. You can find them with the help of your component datasheet.

* Total size: Value in bytes, the total size of your component
* Latency: The maximum value is 1600 nanoseconds, you can use it or the one on  your component datasheet
* Word size: 8 or 16 bits

![component-cmd-data-para](pictures/component-commands/component-cmd-data-para.png)

Once it's done save them by clicking on the "Save" button
The parameters will be saved everytime you use the dump option (full or partial). In this way it's easier to change thoose values without having to click the save button each time.

#### Parallel Dump

##### Be careful
    Total size, latency and word size fields must be completed before executing a dump

 1. Enter the start address
 2. Enter the stop address
 3. Click the "Dump..." button
 4. Choose an emplacement on your disk to save the dump result
 5. Wait for Hardsploit to finish the dump !

#### Parallel Full Dump

##### Be careful
    Total size, latency and word size fields must be completed before executing a dump

  1. Click the "Full dump..." button
  2. Choose an emplacement on your disk to save the dump result
  3. Wait for Hardsploit to finish the dump !

### SPI BUS

![component-cmd-spi](pictures/component-commands/component-cmd-spi.png)

The SPI command interface is divided in three parts:

* The command table

    Here you can find all the commands you saved with their name and global description. You can filter the result by using the filter field in the top of the table.

* The savable parameters

    To avoid re-writing the same thing again and again everytime you launch Hardsploit to work on the same component, you can save some parameters in the database.

    1. The SPI mode
    2. Your component frequency
    3. Your component total size
    4. The SPI specific command read (3 by default)

    As always, you can find the right parameters by reading the datasheet of your SPI component

* The dump parameters

    Start and stop address for a partial dump, you just need the total size parameters to launch the full dump

#### SPI Dump

##### Be careful
    The mode, frequency, total size end SPI command read parameters must be
    entered before executing a dump

 1. Enter the start address
 2. Enter the stop address
 3. Click the "Dump..." button
 4. Choose an emplacement on your disk to save the dump result
 5. Wait for Hardsploit to finish the dump !

#### SPI Full Dump

##### Be careful
    The mode, frequency, total size end SPI command read parameters must be
    entered before executing a dump


  1. Click the "Full dump..." button
  2. Choose an emplacement on your disk to save the dump result
  3. Wait for Hardsploit to finish the dump !

#### SPI Interact

To create a new SPI command, click the "New" button at the bottom of the screen.

![component-cmd-characteristics](pictures/component-commands/component-cmd-characteristics.png)

1. The details about what chip we are currently working with, the bus and because it's a new command we have nothing in "current CMD"
2. Name of the command
3. Description of the command

When completed you can switch on the "Bytes" tab:

![component-cmd-bytes](pictures/component-commands/component-cmd-bytes.png)

1. The order represents the place of the byte in the array
2. The value in hexadecimal
3. The number of repetition to avoid creating a large number of row for the same byte
4. An optional description
5. If a row is selected you can clone it by using this button
6. Remove the selected row
7. Add a new row at the bottom of the array with default values
  * If you have entered a string in the field, it will convert it in bytes in the table:

![component-cmd-string2bytes](pictures/component-commands/component-cmd-string2bytes.png)

When the command is ready, click the "Add" button to add it to the main table.

By clicking on your command name in the table you will have 4 options:

1. Execute: Send the command to Hardsploit
2. Use as template: Use your command as a base to create another one
3. Edit: Edit your command
4. Delete: Delete your command and the associated bytes

#### SPI Command result

If your command is correctly formated and saved you can execute it. To achieve that, select your command in the Command Table and in the bottom list select "Execute". Then click the "Next" button

##### Remember

    / ! \ Before executing any command you obviously need to wire your component
    to the Hardsploit board / ! \

    Hardsploit need to be connected to enable the dumps and the command execution.
    If you don't have the "Execute" or dump options, quit the Hardsploit GUI, plug your card
    and re-launch the program. The message will indicate if the Hardsploit
    board is detected or not.

![component-cmd-execute](pictures/component-commands/component-cmd-execute.png)


### I2C BUS

![component-cmd-i2c](pictures/component-commands/component-cmd-i2c.png)

Like the SPI command interface, I2C interface is divided in three parts:

* (1) The command table

    Here you can find all the commands you saved with their name and global description. You can filter the result by using the filter field in the top of the table.

* (2) The savable parameters

    To avoid re-writing the same thing again and again everytime you launch Hardsploit to work on the same component, you can save some parameters in the database.

    1. The Write (W) base address
    2. The Read (R) base address
    3. The frequency
    4. The memory total size

    As always, you can find the right parameters by reading the datasheet of your I2C component

* (3) Command creator: See [I2C interact](#i2c-interract)

* (4) The dump parameters

    Start and stop address for a partial dump, you just need the total size parameters to launch the full dump

* (5) I2C Bus Scan: Just below

#### I2C Bus Scan

The I2C Bus Scan is an easy way to get the two bases addresses (R/W) of your component.
If your component is correctly wired and Hardsploit board connected, just click the "Bus scan" button. Hardsploit will get you the Read and Write addresses you need to create commands or use the dumps.

#### I2C Dump

##### Be careful
    The frequency, total size and Base address (W) parameters must be
    entered before executing a dump

 1. Enter the start address
 2. Enter the stop address
 3. Click the "Dump..." button
 4. Choose an emplacement on your disk to save the dump result
 5. Wait for Hardsploit to finish the dump !

#### I2C Full Dump

##### Be careful
    The frequency, total size and Base address (W) parameters must be
    entered before executing a dump

1. Click the "Full dump..." button
2. Choose an emplacement on your disk to save the dump result
3. Wait for Hardsploit to finish the dump !

#### I2C Interact

To create a new I2C command, it's easy:

##### You want to READ bytes from your component
  * Verify that the Base address (R) is saved
  * Enter the number of byte(s) you want to read in the "Payload size" field
  * Check "Read"
  * Press "Add command"

  In the new window, give your command a name and a description and take a look at the "Bytes" table:

  ![component-cmd-i2c-read](pictures/component-commands/component-cmd-i2c-read.png)

  Nothing to do ! We have already complete the byte table for you, just click the "Add" button and your new command will appear in the Command Table, ready to execute.

##### You want to WRITE bytes on your component
  * Verify that the Base address (W) is saved
  * Enter the number of byte(s) you want to write in the "Payload size" field
  * Check "Write"
  * Press "Add command".
  In the new window, give your command a name and a description and take a look at the "Bytes" table:

  ![component-cmd-i2c-write](pictures/component-commands/component-cmd-i2c-write.png)

  You just need to complete the 5 (in this example) bytes you want to write then click the "Add" button and your new command will appear in the Command Table, ready to execute !

  Of course you can always customize your command by adding / removing /cloning ("+" / "-" / "Clone" button) a byte row directly, but don't forget to update the payload size

  By clicking on your new command name in the Command table you will have 5 options:

  1. Execute: Send the command to Hardsploit
  2. Use as template: Use your command as a base to create another one
  3. Edit: Edit your command
  4. Delete: Delete your command and the associated bytes
  5. Concatenate:

    This one needs more details. Let's assume you want to read something on your component. You first need to write the start pointer before reading anything right ?
    Well that's two commands:

    * One for writing the pointer
    * One to read the bytes.

    And maybe you will need to write this pointer with another commands. To avoid you re-writing a command every time just click on your "Pointer" command, hold "Ctrl" and then click on the command you want to concatenate with it. When both are selected, choose the "Concatenate" option and click "Next".

    Voilà! You have a new command that write the pointer and then read what you need.
