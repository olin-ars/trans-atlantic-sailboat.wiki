At OARS, we use Raspberry Pis to power our boats. Here's a step-by-step guide for getting a new one set up to power a boat.

# Install Raspbian
If you don't already have an OS on the SD card for the Raspberry Pi, or if you'd like to start fresh, go ahead and do the following:

1) Download [Ubuntu MATE](https://ubuntu-mate.org/download/) for Raspberry Pi.
2) Follow [these instructions](https://github.com/olinrobotics/Odroid_Setup/wiki/Flashing-SD-cards-with-Etcher) to flash the OS image to the SD card.
3) Once that's done, pop the SD card into the computer and boot it up.
4) Go to the raspberry icon (top left corner) and click on Preferences > Raspberry Pi Configuration.
5) Change the password, enable SSH, and set the timezone, locale, keyboard, etc.
6) Connect to WiFi (icon in the top right).

# Clone the Git repo

1) Open a terminal and run the following:
```bash
mkdir -p catkin_ws/src && cd catkin_ws/src
https://github.com/olin-robotic-sailing/trans-atlantic-sailboat.git
cd trans-atlantic-sailing
```
2) Run the setup script to install 