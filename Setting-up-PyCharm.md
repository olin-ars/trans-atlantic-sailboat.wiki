<img align="right" width="20%" src="https://d3nmt5vlzunoa1.cloudfront.net/pycharm/files/2015/12/PyCharm_400x400_Twitter_logo_white.png">[PyCharm by JetBrains](https://www.jetbrains.com/pycharm/) is a great integrated development environment (IDE), and we have free access to the pro version as students. Being an IDE, it gives us a nice code editor, debugger with breakpoints, Git integration, and so much more!

It's pretty straightforward to install, but getting it integrated nicely with ROS is a bit tricky. This is a full guide to get you up and running starting from square one.

## Installation

#### Ubuntu

To download and install PyCharm, run the following in a terminal:

   ```bash
   sudo snap install pycharm-professional --classic
   ```

#### Windows

ROS development on Windows is not recommended (it's easier and better supported on Linux), but if you really want to, you can download it from [here](https://www.jetbrains.com/pycharm/download/).

## Create a JetBrains student account

While that's downloading, head over to the [JetBrains student page](https://www.jetbrains.com/student/) and click Apply Now. Fill out the form and submit it. **Then check your email to verify you are a student and finish setting up your account.**

## Activation

Once you've created your account and installed PyCharm, go ahead and fire it up. It should ask you for your JetBrains username and password, so enter that.

## Integration with ROS

#### Configuring a virtual environment

Next you'll want to go back to your terminal and run the following command:

   ```bash
   sudo pip install virtualenv
   mkdir ~/.virtualenvs
   virtualenv -p python2.7 ~/.virtualenvs/oars --system-site-packages
   ```

This will set up what is called a "virtual environment" for Python. Basically it lets us keep everything Python-OARS related separate from everything else you do with Python on your system.

Next, we need to add a couple lines to load ROS stuff whenever we use this virtual environment. To do so, run the following:

   ```bash
   gedit ~/.virtualenvs/oars/bin/activate
   ```

and add the following lines to the end:

   ```text
   source /opt/ros/kinetic/setup.bash
   source ~/oars/catkin_ws/devel/setup.bash
   ```

(That's assuming your catkin workspace is in `~/oars/catkin_ws`. If it's not, update it accordingly. If you don't know what this means, it's probably in `~/oars/catkin_ws`.)

#### Configuring PyCharm to use the virtual environment

Now switch back to PyCharm and do the following:

  * Go to the File menu and then Settings
  * Search for Project Interpreter
  * Once that's selected, click on the gear icon to the right of the project interpreter drop-down
  * Select Add Local
  * Paste the following into the text box at the top of the window that pops up: `/home/username/.virtualenvs/oars/bin/python` replacing `username` with the name of your user on your computer
  * Click OK
  * Click OK again

Now if you just give PyCharm a couple minutes to update its package index, then you should be good to go for running and debugging ROS nodes on your computer.

## Running a Python file for the first time

To run a Python file for the first time, go up to the Run menu at the top of the window and then click on Run. In the window that pops up, click on the name of the file. Once you've done this once, you can run the file again using the green arrow in the top-right corner of the window. (The icon to the right of that will launch the Python script in debug mode, so you can use breakpoints, which is really cool if you've never done it before -- it's how real programmers debug, 1000x better than just adding `print` statements, IMHO.)

## Connecting to a Python interpreter on another computer

Coming soon