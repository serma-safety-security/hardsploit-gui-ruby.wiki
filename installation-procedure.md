# INSTALLING THE GUI

* Step by step installation

  * Open a new terminal on the Kali' desktop

  ![open-terminal](pictures/installation-procedure/terminal.png)

  * Install cmake package with the following command:

  ```
  apt-get install cmake libsqlite3-dev dfu-util 
  ```

  * Install the gems needed with the command

  ```ruby
  gem install qtbindings activerecord libusb sqlite3
  ```

   For the Hardsploit GUI you can directly install the gem with the command

   ```ruby
   gem install hardsploit_gui-1.0.5.gem
   ```
   or download the last gem package [here](http://gitlab.opale-security.eu/hardsploit-developpers/hardsploit-gem/blob/master/) and install it manually

   That's it ! Hardsploit is now ready to be launched. Connect your board by USB and type in the terminal

   ```
   hardsploit_gui
   ```

   You should see one of the following message:

   ![usb-ok](pictures/installation-procedure/usb_ok.png) ![usb-nok](pictures/installation-procedure/usb_nok.png)

  If you have the red one, please check your USB connectivity. Don't forget that if you are using a virtual machine you will have to attach Hardsploit to it.
  Hardsploit doesn't manage hotswap yet so you will have to close the GUI, connect your board and then to launch the GUI again.

  Hardsploit can be used without being connected but you will not have the possibility to execute commands or to use the wiring helper

For the next part [it's this way](component-management)
