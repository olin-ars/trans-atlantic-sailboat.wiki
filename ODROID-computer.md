The ODROID is a little computer (like a Raspberry Pi) that we use to control the boat. It runs Ubuntu (a Linux distribution) and can do most things you'd expect a laptop or desktop computer to do (just a lot more slowly, since it's got basically a cellphone processor).

## Setting up an ODROID

If you ever need to set up or configure an ODROID, you can find guides over at the [Olin Robotics Lab's Wiki](https://github.com/olinrobotics/Odroid_Setup/wiki).

## Logging into an Existing ODROID

The eMMC card is set up with an installation of Ubuntu 16.04 (installed 10/20/17). Pop that into either of the ODROIDs, hook up 5V and the unmarked (no yellow tape) ODROID WiFi dongle and wait for it to boot. If in range of OLIN-GUEST, it should connect within a minute. The username is `oars` and the password is `oars`. You can connect via SSH by entering `ssh oars@192.168.34.248` into your terminal (Linux/Mac) or by using an SSH client such as [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or [Bitvise](https://www.bitvise.com/ssh-client-download) (Windows).

There should be a copy of this repo in the `oars` home directory already (which you can verify by using the `ls` command). Update the code using `git pull`.