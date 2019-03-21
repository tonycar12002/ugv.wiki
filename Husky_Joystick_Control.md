# Husky Joystick Control
## How to run
* Open Husky ros node on Husky
	```
	[husky] $ sudo service ros stop
	[husky] $ cd ~/husky_fake/catkin_ws/devel
	[husky] $ source setup.bash
	[husky] $ roslaunch husky_base base.launch
	```
	The light in the back of husky should be green
* Open joynode in laptop
	```
        [laptop] $ export ROS_MASTER_URI=http://192.168.2.101 && export ROS_IP=[your_ip]
	[laptop] $ cd
	[laptop] $ git clone https://github.com/tonycar12002/husky_gazebo.git
	[laptop] $ cd husky_gazebo/catkin_ws
	[laptop] $ catkin_make
	[laptop] $ source ~/husky_gazebo/environment.sh
	[laptop] $ roslaunch husky_control teleop.launch
	```
	press A(slow) or X(fast) and left Axis stick to control husky
	