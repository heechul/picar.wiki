## Setting Up the Picar Repository on Your Computer
#### Preparations
(It is assumed that ROS Kinetic and all other necessary programs are installed on the user's computer.)

The following commands can be used to set up a catkin workspace and download the Git repository to your local Ubuntu machine.

     $ mkdir -p ~/catkin_ws/src
     $ cd ~/catkin_ws/src/
     $ git clone https://github.com/heechul/picar

#### Building the catkin workspace
     $ cd ~/catkin_ws
     $ catkin_make
  Navigate into the catkin directory, and build the workspace along with the picar_base package.

<br></br>

     $ catkin_make --source src/picar/src/
  Build the car_model package

     $ source ~/catkin_ws/devel/setup.bash
  This command overlays the workspace inside of your console environment.  This command has to be called in every terminal tab/window that you open after building the workspace.
  Alternatively, if you add this line to the bottom of your ~/.bashrc file in your home directory, then you will only need to call **source ~/.bashrc** once, and you will be good to go.


#### Opening the Car Model
     $ roslaunch car_model twist_driver.launch
This will open the car_model in RViz, allowing you to move the car using the teleop_twist_keyboard.
<br></br>

     $ roslaunch car_model gazebo.launch
This will open the car_model in Gazebo.
<br></br>


#### Running the Teleop Keyboard
_Open a new terminal window, and navigate into the picar directory._

     $ rosrun teleop_twist_keyboard teleop_twist_keyboard.py
Follow the instructions that appear in the console 

<br></br> <br></br> <br></br> 


## Useful ROS Commands
     $ roscore
activates a ROS master node (This is necessary for the teleop_twist_keyboard to run but not for RViz or Gazebo.)
<br></br>

     $ roscd _packageName_
navigate into the _packageName_ directory
<br></br>

     $ rospack find _packageName_
find a ROS package within the workspace
<br></br>

     $ rosnode
displays a list of commands for printing information about ROS Nodes
<br></br>

     $ rostopic
displays a list of commands for printing information about ROS Topics
<br></br>

     $ rosrun rqt_graph rqt_graph
a convenient GUI tool for visualizing the active ROS nodes, publishers and subscribers