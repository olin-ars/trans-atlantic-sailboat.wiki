# Connecting

To connect to the Neatos, we'll need to follow a slightly modified version of Paul Ruvolo's [official instructions for CompRobo](https://sites.google.com/site/comprobo17/how-to/neato-etiquette#TOC-Switching-the-Neato-s-Batteries). Basically, just make sure your computer is connected to OLIN or OLIN-ROBOTICS do the following:

1. Open up a terminal and run `roscore`
2. Open up a new terminal window/tab and run `roslaunch neato_node bringup.launch use_udp:=false host:=IP_ADDRESS_OF_YOUR_ROBOT`, replacing IP_ADDRESS_OF_YOUR_ROBOT with the IP address displayed on the robot's display.