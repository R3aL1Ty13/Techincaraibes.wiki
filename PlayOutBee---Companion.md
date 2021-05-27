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

1.Editing Auto Start Companion on Linux Using systemd
# Unit File

File name: /etc/systemd/system/companion.service  
Command: `sudo nano /etc/systemd/system/companion.service` (copy the below code into the file, then save)

```
[Unit]
Description=Bitfocus Companion (v2.0.0)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/companion
ExecStart=node /home/pi/companion/headless_ip.js 0.0.0.0
Restart=on-failure
KillSignal=SIGINT
TimeoutStopSec=60

[Install]
WantedBy=multi-user.target
```

> Don't forget to enable the service with `sudo systemctl enable companion.service` and reboot `sudo reboot`  
> When using the network-online.target with systemd make sure this service is enabled;  
> `sudo systemctl enable systemd-networkd-wait-online.service`

# CompanionPi Unit File

More information about the CompanionPi project can be found here: [[CompanionPi Documentation]]  
This is the unit file included in the CompanionPi flashable images. This is meant as a point of reference only. This file will not work with a standard manual installation of Companion. Note the difference in `WorkingDirectory` and `ExecStart`.

File name: /etc/systemd/system/companion.service  
Command: `sudo nano /etc/systemd/system/companion.service`

```
[Unit]
Description=Bitfocus Companion (v2.0)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/usr/local/src/companion
ExecStart=node /usr/local/src/companion/headless_ip.js 0.0.0.0
Restart=on-failure
KillSignal=SIGINT
TimeoutStopSec=60

[Install]
WantedBy=multi-user.target
```

When using the network-online.target with systemd make sure this service is enabled;
`sudo systemctl enable systemd-networkd-wait-online.service`

