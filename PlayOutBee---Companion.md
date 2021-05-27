# Installing Companion

1. Make sure apt and all installed packages are up-to-date.

   ```bash
   sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get autoclean -y && sudo apt-get autoremove
   ```

1. Install some required packages.

   ```bash
   sudo apt-get install libgusb-dev git build-essential cmake libudev-dev libusb-1.0-0-dev curl -y
   ```

   :information*source: \_If you haven't already done so, make sure to install the latest version of the eeprom update tool to ensure you've got the latest firmware for the USB controller chip:*
   ```bash
   sudo apt install rpi-eeprom rpi-eeprom-images
    ```
   _You'll need to reboot immediately_ (`sudo reboot`) _after updating this package to finalize the installation and firmware update._

1. Install nodejs

   ```bash
   curl -fsSL https://deb.nodesource.com/setup_12.x | sudo -E bash -
   sudo apt-get install -y nodejs
   ```

1. Because it is never recommended to run things on Linux as the root user, you will need to add a udev rule.

   ```bash
   sudo nano /etc/udev/rules.d/50-companion.rules
   ```

   Add these lines to that new file

   ```
   SUBSYSTEM=="input", GROUP="input", MODE="0666"
   SUBSYSTEM=="usb", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="0060", MODE:="666", GROUP="plugdev"
   KERNEL=="hidraw", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="0060", MODE:="666", GROUP="plugdev"
   SUBSYSTEM=="usb", ATTRS{idVendor}=="ffff", ATTRS{idProduct}=="1f40", MODE:="666", GROUP="plugdev"
   KERNEL=="hidraw", ATTRS{idVendor}=="ffff", ATTRS{idProduct}=="1f40", MODE:="666", GROUP="plugdev"
   SUBSYSTEM=="usb", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="0063", MODE:="666", GROUP="plugdev"
   KERNEL=="hidraw", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="0063", MODE:="666", GROUP="plugdev"
   SUBSYSTEM=="usb", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="006c", MODE:="666", GROUP="plugdev"
   KERNEL=="hidraw", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="006c", MODE:="666", GROUP="plugdev"
   SUBSYSTEM=="usb", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="006d", MODE:="666", GROUP="plugdev"
   KERNEL=="hidraw", ATTRS{idVendor}=="0fd9", ATTRS{idProduct}=="006d", MODE:="666", GROUP="plugdev"
   SUBSYSTEM=="usb", ATTRS{idVendor}=="ffff", ATTRS{idProduct}=="1f41", MODE:="666", GROUP="plugdev"
   KERNEL=="hidraw", ATTRS{idVendor}=="ffff", ATTRS{idProduct}=="1f41", MODE:="666", GROUP="plugdev"
   ```

1. Either reboot your Raspberry Pi (`sudo reboot`) or reload the udev rules `sudo udevadm control --reload-rules`

1. Install yarn and update your PATH variable

   ```bash
   sudo npm install yarn -g
   export PATH="$HOME/.yarn/bin:$HOME/.config/yarn/global/node_modules/.bin:$PATH"
   ```

   :warning: _The output from the `export` command is silent. You will not see any results from this command other than a fresh command prompt after executing the command._

1. Now we're ready to clone the repository and build. These commands will clone the repository, move into the `companion` directory, update all dependencies and modules, and create a fresh build.

Note: From this point on, you do not need to use npm again. Doing so will give you the wrong dependencies and will probably break things

   ```bash
   cd ~
   git clone https://github.com/bitfocus/companion.git
   cd companion
   yarn update
   ./tools/build_writefile.sh
   ```

1. Follow the instructions here to create a service which will start Companion automatically at system boot: [auto start companion using systemd](https://github.com/bitfocus/companion/wiki/Auto-Start-Companion-on-Linux-Using-systemd).

1. Reboot your Raspberry Pi (`sudo reboot`), wait a couple minutes, and you should be able to access the Companion UI on port 8000 of your Raspberry Pi's IP address (i.e. `http://192.168.1.2:8000`)

# Adding a Desktop User Interface

After rebooting your Pi post-install, we can add a Desktop User Interface by following these steps:

1. Let's install some more applications:

   ```bash
   cd ~
   sudo apt install lightdm xfce4 xfce4-terminal rc-gui chromium filezilla
   ```

2. Once those are done installing, you'll need to tweak some settings in the `raspi-config` command-line utility:
   - Set the Pi to automatically boot to the desktop: `3 Boot Options` --> `B1 Desktop / CLI` --> `Desktop` or `Desktop Autologin`
   - Set your locale: `4 Localisation Options` --> all sub-menu items should be adjusted to match your locale
   - Set your default desktop resolution: `7 Advanced Options` --> `A5 Resolution`
   - Network-facing system name: `2 Network Options` --> `N1 Hostname`
     - You must reboot for this change to take effect

# Updating Companion

Instructions for updating Companion on your Raspberry Pi can be found here: [[Updating Companion on your Raspberry Pi]]
