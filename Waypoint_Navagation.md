# Waypoint Navagation
## How to use
* Open sensors and odometry
	```
	$ cp Subt/settings /usr/local/zed
	$ roslaunch ugv sensors.launch
	$ roslaunch ugv wheel_odometry.launch
	```
* Open avoid obstacles waypoint navagation  
	* using rviz 2D Nav Goal to set the waypoints and rosservie to start
		```
		$ roslaunch ugv a_star.launch odom_topic:=/husky_velocity_controller/odom
		$ rosservice call /StartWaypt
		```
	* Rviz could visualize the goal point, waypoint list and ideal path
## Demo video in gazebo
* [gazebo github](https://github.com/tonycar12002/husky_gazebo)
* [video](https://drive.google.com/file/d/1_ODtVj0rFam4BUXWaUhdomqLbCqK1-CC/view?usp=sharing)	
## System
* System flowchart
	* velodyne -> remove outlier and vehicle points -> remove ground -> cloud to laser scan -> scan to grid map -> A star planning -> control
	
* [pcl_preprocessing](https://github.com/tonycar12002/ugv/tree/master/catkin_ws/src/perception/pcl_perception)
	* Remove the cloud point with range and xyz value.
	* input: pcl_preprocessing/velodyne_points
	* output: pcl_preprocessing/velodyne_points_preprocess
* [pcl_ground_segmentation](https://github.com/tonycar12002/ugv/tree/master/catkin_ws/src/perception/pcl_perception)
	* Remove ground cloud
	* input: pcl_ground_segmentation/velodyne_points
	* output: pcl_ground_segmentation/cloud_remove_ground
* [pointcloud_to_laserscan](https://github.com/tonycar12002/ugv/tree/master/catkin_ws/src/perception/pointcloud_to_laserscan)
	* 3D pointcloud to 2d laser scan
	* input: cloud_in
	* ouput: scan
* [scan_to_localmap](https://github.com/tonycar12002/ugv/tree/master/catkin_ws/src/perception/pcl_perception)
	* Laser scan to local grid map
	* input:
		* scan_to_localmap/scan
		* scan_to_localmap/odom
	* output: scan_to_localmap/map
* [path_planning](https://github.com/tonycar12002/ugv/tree/master/catkin_ws/src/navagation/path_planning)
	* A star path planning
	* input:
		* path_planning/odom
		* path_planning/map
		* path_planning/goal
	* output: 
		* path_planning/global_path
		* path_planning/arive
* [control](https://github.com/tonycar12002/ugv/tree/master/catkin_ws/src/control)
	* PID control
	* input: 
		* odometry/ground_truth
		* planning_path
		* arrive
	* ouput:
		* subt_pid/cmd_vel