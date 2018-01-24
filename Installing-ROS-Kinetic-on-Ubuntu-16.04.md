The following instructions are an abbreviated, consolidated version of [the official ROS Kinetic installation guide](http://wiki.ros.org/kinetic/Installation/Ubuntu). Please refer to that if you need more information.

**Note: These instructions are for installing ROS on a laptop or desktop computer. If you need to install ROS on a Raspberry Pi, please follow [these instructions](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi).
If you were to use Twist from geometry_msgs.msg (or any other standard msg type) a common source of import errors is to forget to include the necessary ROS <run_depend> line in your package's package.xml file. In the case of Twist, the package.xml file has to include the line: 
<run_depend>geometry_msgs</run_depend>
so that it can be imported in the script. Another import error would happen, if you followed tutorial on the site linked above and didn't put the common messages into the src folder of your workspace. To use Twist, you would need to additionally download common messages from here: https://github.com/ros/common_msgs and place it in the src folder. Then run catkin_make in your workspace again. It will install all common message type including geometry_msgs. If you only want geometry messages then download the geometry_msgs folder. **

# Installation

## 1 Prerequisites
1. First you need to make sure Ubuntu is configured to access the repositories you'll need to install ROS. Open up Software and Updates on your computer (you can search for it from the Ubuntu equivalent of the Windows start menu). Make sure the checkboxes for **restricted**, **universe** and **multiverse** are selected.
![Ubuntu Software and Updates](https://imgur.com/G3ht4TS.png)

2. Add the public key for the ROS repo and update the APT package index
   ```bash
   sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
   sudo apt install dirmngr
   sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
   sudo apt-get update
   ```

## 2 Installing ROS

There are three prepackaged versions of ROS you can choose from. Which one you pick will depend on your needs for the computer you're installing ROS on.

  * **Desktop-Full Install (Recommended for laptops/desktops)**: ROS, [rqt](http://wiki.ros.org/rqt), [rviz](http://wiki.ros.org/rviz), robot-generic libraries, 2D/3D simulators, navigation and 2D/3D perception: `sudo apt-get install ros-kinetic-desktop-full`

  * **Desktop Install**: ROS, [rqt](http://wiki.ros.org/rqt), [rviz](http://wiki.ros.org/rviz) and robot-generic libraries: `sudo apt-get install ros-kinetic-desktop`

  * **ROS-Base (Bare Bones)**: ROS package, build and communication libraries. No GUI tools. **Good for installing on Raspberry Pis and ODROIDs**: `sudo apt-get install ros-kinetic-ros-base`

If you decide you need more packages at a later date, you can always install them. Refer to [the main guide](http://wiki.ros.org/kinetic/Installation/Ubuntu) for instructions.

## 3 Environment setup

1. First you'll need to initialize `rosdep` to easily install any dependencies you may need for packages.

   ```bash
   sudo rosdep init
   rosdep update
   ```

2. It's also convenient to have your terminal automatically set pertinent ROS environment variables whenever you open it.

   ```bash
   echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
   source ~/.bashrc
   ```

3. Lastly, if we want to build ROS packages, we'll need a few more programs installed.

   ```bash
   sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential
   ```

If you'd like to use Paul Ruvolo's robotic Neato vacuums, [follow the instructions here](https://sites.google.com/site/comprobo17/how-to/setting-up-your-environment) to get a copy of all his CompRobo code. Otherwise, that's it!