ROS is a great platform for connecting various systems together on a robot, but it is admittedly not particularly straightforward to get started. This page hopes to provide a quickstart guide for using ROS in the context of OARS.

# What exactly is ROS?

ROS is, [per Wikipedia](https://en.wikipedia.org/wiki/Robot_Operating_System), a "collection of software frameworks for robot software development." It provides a standard method of communication between various software systems (called "nodes") and provides tools to aid in development, testing, and debugging complex systems.

# A basic example: RC motor control

For a simple example, let's look at how we might use ROS to control an RC sailboat. (Granted, ROS is overkill for a simple RC sailboat, but using ROS will allow our code to scale as complexity grows.)

We could break up our tasks into two: receiving commands from the RC controller and moving the correct motors to the correct position. We could then have a code module/component that is responsible for each task.

In ROS, each module is called a "node," and nodes communicate over by sending "messages" over "topics" (which are just message channels). Therefore, we could diagram our system like so:

![RC sailboat ROS implementation system diagram](https://imgur.com/94vMUHO.png)

#### RC Listener

The RC listener node is responsible for listening for input events from the controller. Whenever it receives an event, it "publishes" (sends) a message to the topic `/sail_pos` if it's a sail-position adjustment event or `/rudder_pos` if it's a rudder position adjustment event (all ROS topic names start with a forward slash).

#### Motor Controller

The motor controllers are responsible for "subscribing" (listening) to the pertinent topic. When they receive an message telling them to move to a given position, they'll send the appropriate command to the motor they're controlling.

## So what's the code look like?

If you want detailed instructions for creating a ROS node, you can check out the [Creating a ROS Node]() guide. Otherwise, the gist is that each node will have its own Python file. For examples, take a look in the 'oars_gdy/scripts' folder.