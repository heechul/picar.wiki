# PiCar and ROS Simulation

This page outlines the PiCar project as it relates to the Robot Operating System and the simulation environments that it provided.  Included are detailed descriptions of the car model and its design; some of the important ROS tools that were used within the project; summaries of the various Python scripts that were written for the simulations; and suggestions for ways to expand the project for further utilization of the ROS framework.


## Contents

[ROS Basics](#ros-basics)

[Car Model Simulation](#car-model)

[Further Work](#further-work)

[Useful Links](#useful-links)

</br>

## ROS Basics
#### Packages
	In the ROS filesystem, packages are the main unit of organizing software.

The PiCar base project is composed of two packages.  The Picar_Base package deals primarily with the physical RC-car and the real-world control of that car.  The Car_Model package is cenetered on the ROS simulation aspects of the project.

#### Nodes
	Nodes are processes that perform various computations within a given ROS package.  Nodes are comparable to executable files within a given package, and they are able to communicate with each other.

Most of the ROS-based Python executables in the PiCar repository are nodes.

#### Messages
	Messages are the principal means by which ROS Nodes communicate with each other.  They are simple data structures comprised of various typed fields.

One message type that is used throughout this project is the Twist message.  A Twist message has linear and angular x, y, and z components that are used to represent a velocity vector in free space.  Another example is an Odometry message, which is used to represent a position vectory in free space along with velocity.

#### Topics
	Topics are the main transport mechanisms by which ROS Messages are published.  Nodes can subscribe to or publish to a particular topic, allowing them to receive or send messages, respectively.  Nodes are also able to interact with multiple topics at the same time

</br>

#### Useful ROS Commands
     $ roscore
activates a ROS master node (This is necessary for the teleop_twist_keyboard to run but not for RViz or Gazebo.)

     $ roscd _packageName_
navigate into the _packageName_ directory

     $ rospack find _packageName_
find a ROS package within the workspace

     $ rosnode
displays a list of commands for printing information about ROS Nodes

     $ rostopic
displays a list of commands for printing information about ROS Topics

</br>

     $ rosrun rqt_graph rqt_graph
a convenient GUI tool for visualizing the active ROS nodes, publishers and subscribers

Example: Twist Driver
![(Image: Car Model: Twist Driver RQT_Graph)](https://www.github.com/heechul/picar/blob/master/images/twist_driver_rqtgraph.png?raw=true)
Here, one can see that the "teleop_twist_keyboard" node is publishing messages on the "cmd_vel" topic to "twist_driver."  This node is, in turn, publishing messages on the "joint states" and "odom" topics.

</br>

## Car Model
### RViz
![(Image: Car Model RViz)](https://github.com/heechul/picar/blob/master/images/car_model.png?raw=true "The car model, as it appears in RViz")

RViz is an ROS application that is used for 3D Visualization of robot movement.

Two car models can be found within the [URDF Folder of the car_model package](https://github.com/heechul/picar/tree/master/src/car_model/urdf).  [carModel.xacro](https://github.com/heechul/picar/tree/master/src/car_model/urdf/carModel.xacro) is the version that is used in the RViz-based Python scripts described below, and [gazeboCar.xacro](https://github.com/heechul/picar/tree/master/src/car_model/urdf/gazeboCar.xacro) was created for Gazebo simulations.

The car models' designs are fairly straightforward, with the black box at the front of the car representing a camera that publishes images from within Gazebo.  Both car models can be moved using Twist messages.


#### Twist Driver
Running the [teleop_twist_keyboard](https://www.github.com/heechul/picar/tree/master/src/teleop_twist_keyboard.py) file allows the user to send Twist messages from the keyboard.  These messages will then be received by the [Twist_Driver](https://www.github.com/heechul/picar/tree/master/src/car_model/src/twist_driver.py) file, which will use the messages to manually control the RViz car model.

	$ roslaunch car_model twist_driver.launch
	$ rosrun teleop_twist_keyboard teleop_twist_keyboard.py
Runing these two commands from separate terminal windows will allow the user to steer the car model from within RViz.

![(Image: Teleop_Twist_Keyboard Running in Terminal)](https://www.github.com/heechul/picar/blob/master/images/teleop_twist_keyboard.png?raw=true "Teleop_Twist_Keyboard Running in Terminal")

![(Image: Twist Driver Running in RViz)](https://www.github.com/heechul/picar/blob/master/images/twist_driver_rviz.png?raw=true "Twist Driver Running in RViz")



</br>

##### Visualizing Nodes and Topics
	rosrun rqt_graph rqt_graph
RQT_Graph is an ROS tool that is used to visualize the running nodes and topics.


</br>

#### Video Driver
![(Image: RViz Video Driver)](https://www.github.com/heechul/picar/blob/master/images/video_driver_rviz.png?raw=true)

	$ roslaunch car_model video_driver.launch

The [VideoDriver](https://www.github.com/heechul/picar/tree/master/deeptesla-directory/video_driver.py) code is based on the [Model Training](https://github.com/heechul/picar/wiki/Model-Training-and-Testing) portion of the PiCar project.  Using a pre-recorded video of the RC car driving autonomously, the VideoDriver will record the DeepTesla model's angle predictions.  VideoDriver will then include those angles within Twist messages so that the RViz car will mimic the real car's motion.

VideoDriver will also publish the video frames as sensor messages, which can also be viewed within RViz.  After the car has finished moving, the RViz window will automatically close after five seconds.

The [CarPublisher](https://github.com/heechul/picar/tree/master/src/car_model/src/car_publisher.py) program acts like the TwistDriver and will receive Twist messages and use them to publish information to alter the RViz car model.  The main difference is that TwistDriver will continuously send information to RViz while CarPublisher will only send information when a new Twist message is received.

![(Image: VideoDriver RQT_Graph)](https://www.github.com/heechul/picar/blob/master/images/video_driver_rqtgraph.png?raw=true "Graphical representation of VideoDriver and other active nodes")

In this example, the VideoDriver will publish twist messages on the "SelfDriver/cmd_vel" topic and images on the "sensor_msgs/Image" topic.  CarPublisher will then interact with RViz.

</br>

### Gazebo

![(Image: Stationary Car Model Within Gazebo)](https://www.github.com/heechul/picar/blob/master/images/gazebo_base.png?raw=true "A stationary car model spawned within an empty Gazebo environment")

Gazebo is a robot simulation program that can be used to design robots along with complex environments in which the robots will be tested.

The car can be controlled within the Gazebo world by using the teleop_twist_keyboard program or a custom program that publishes messages to the "cmd_vel" topic.

[gazeboCar.xacro](https://www.github.com/heechul/picar/tree/master/src/car_model/urdf/gazeboCar.xacro) contains a Gazebo plugin that will take images of the area directly in front of the car.  One can view these objects by opening RViz using the following commands:

    $ roscd car_model
    $ rosrun rviz rviz -d rviz/gazebo.rviz
The images below show a Gazebo environment with random geometric objects placed around the car and the RViz window displaying the camera images.

![(Image: Gazebo Car Model with Objects)](https://www.github.com/heechul/picar/blob/master/images/gazebo_with_objects.png?raw=true "Gazebo Car Model with Objects")

![(Image: RViz with Gazebo Camera Open)](https://www.github.com/heechul/picar/blob/master/images/gazebo_rviz_camera.png?raw=true)

</br>

## Further Work

#### Navigation Setup
Ideally, as part of the autonomous driving functionality, the ROS car model should be able to detect a starting point and a goal point within its simulation environment and be able to execute a moving plan that will allow it to navigate a path between the two points.  It could also be useful to design a map within the simulation environment in order to see how the path planning algorithms respond when there are obstacles in the way.

Publishing more accurate sensor information from the PiCar's camera can help the system better recognize its position in relation to nearby objects and avoid crashing.

Using the [ROS Navigation Stack](http://wiki.ros.org/navigation/Tutorials/RobotSetup), one can configure a robot to control itself within a simulation environment.  The provided link defines all of the various components that are required to build a proper navigation system for a given robot.

#### Stream Driver
An incomplete [StreamDriver](https://github.com/heechul/picar/tree/master/deeptesla-directory/stream_driver.py) Python file exists that has similar functionality to VideoDriver.  Using SSH, access the RC car's Raspberry Pi, and turn on the car's web streaming and manual control.

	$ roslaunch picar_base picar_base.launch

Then, from the computer, open the StreamDriver in RViz.

	$ roslaunch car_model stream_driver.launch

Rviz will display a live feed from the PiCar's camera.  This program can be used to test the autonomous driving code.  As the PiCar is steered manually, one can look at RViz and determine how well the program is able to detect and mimic the physical motion based only on the camera feed.

</br>

## Useful Links

[(Setting Up the PiCar Repository on Your Computer)](https://www.github.com/heechul/picar/wiki/ROS-Tutorial "PiCar Wiki: ROS Tutorial")

[(More Information on ROS Concepts)](http://wiki.ros.org/ROS/Concepts)

[(ROS Navigation Tutorials)](http://wiki.ros.org/navigation#Tutorials)

</br>
