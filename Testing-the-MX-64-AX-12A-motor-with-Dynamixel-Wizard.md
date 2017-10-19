# Things needed up front
- ROBOTIS Dynamixel MX-64 or AX-12A (obviously :))
- ROBOTIS USB to Dynamixel Adapter
- 12V Power Supply
- DC-Jack-to-Dynamixel's-3-pin-connector cable
- Cable with Dynamixel's-3-pin-connector on each side
- RoboPlus Software which includes the Dynamixel Wizard: 
http://en.robotis.com/BlueAD/board.php?bbs_id=downloads&mode=view&bbs_no=1152561&page=1&key=&keyword=&sort=&scate=SOFTWARE

# Testing the motor
1. Connect the things together like this:
![setup for testing](https://drive.google.com/uc?export=view&id=0B6nX4L7O0mXaN1NHRUR2eUQ3M00)
2. Find out which serial port the USB2Dynamixel Adapter uses
3. Start the Dynamixel Wizard
4. Select the serial port that the USB2Dynamixel Adapter uses in the upper left listbox: 
![dynamixel wizard](https://drive.google.com/uc?export=view&id=0B6nX4L7O0mXaUjBZODlkSDZBNEU)
5. Press the Connect button from the toolbar
6. Search for 1000000 and 57.... bandwidth. After the Dynamixel Wizard found a motor, it will display its ID in the left tree view. If you see all the connected motors you want to see there you can stop the search.
7. By double clicking on the motor ID in the tree you see all its current register values. If you apply changes here, the motor will change its behavior according to the value you put in.
8. "Torque enabled" ON/OFF is basically the on/off switch for the motor
Both motors have these two modes:
- Wheel mode: By setting the moving speed, it spins like a wheel would do
- Joint mode: By setting a goal position it will turn to this position

MX-64 also has 
- Multi Turn Mode: Its some kind of joint mode, where you can enter values up to 32000. A value of 720 for example means that it turns to position 0 by rotating twice.
- Torque Control: This allows to specify a goal torque, overrides joint or wheel mode and just uses this torque value to operate
9. To let the MX-64 spin like a wheel you need to enter a torque limit higher than at least 25 to allow for some torque to be applied. Then you enable Torque by turning it ON and enter a Moving Speed Value between 0 and 1023 (again you will need a value higher then at least 25 to see some movement). By applying the Moving Speed Value the motor should turn.
10. To let the AX-12 spin like a wheel you don't need to enter a torque limit as this motor doesn't have torque control. So it should be enough to just set the mode and the moving speed/ goal position.

# Datasheets
https://docs.isy.liu.se/pub/VanHeden/DataSheets/MX-64T.pdf
https://docs.isy.liu.se/pub/VanHeden/DataSheets/AX-12.pdf

Additional documentation can be found in the google drive folder "OARS Team Share\2017-18\Electrical_Software\Motors Dynamixel"

For later reference: http://forums.trossenrobotics.com/showthread.php?8130-Is-it-easy-to-use-MX-64-MX-28-AX-12A-all-together&p=72384#post72384