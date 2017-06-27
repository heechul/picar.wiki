## Setting Up the Picar Repository on Your Computer
#### Preparations
The following commands can be used to set up a catkin workspace and download the Git repository to your local Ubuntu machine.
* mkdir -p ~/catkin_ws/src
* cd ~/catkin_ws/src/
* git clone https://github.com/heechul/picar

#### Building the catkin workspace
* cd ~/catkin_ws
* catkin_make
* source ~/catkin_ws/devel/setup.bash
  * This command overlays the workspace inside of your console environment.  This command has to be called in every terminal tab/window that you open after building the workspace.
  * Alternatively, if you add this line to the bottom of your ~/.bashrc file in your home directory, then you will only need to call **source ~/.bashrc** once, and you will be good to go.


#### Opening the Car Model
* roslaunch car_model display.launch
* roslaunch car_model gazebo.launch


#### Running the Teleop Keyboard
* _Open a new terminal window, and navigate into the picar directory._
* python src/teleop_twist_keyboard.py


<br></br> <br></br> <br></br> 


## Useful ROS Commands
* roscd _packageName_
  * navigate into the _packageName_ directory
* rospack find _packageName_
  * find a ROS package within the workspace