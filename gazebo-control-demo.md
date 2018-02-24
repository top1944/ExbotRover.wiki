cd ~/catkin_ws/src  
git clone https://github.com/ros-simulation/gazebo_ros_demos  -b kinetic-devel 
cd ..  
catkin_make  


Quick Start

Rviz:

roslaunch rrbot_description rrbot_rviz.launch
Gazebo:

roslaunch rrbot_gazebo rrbot_world.launch
ROS Control:

roslaunch rrbot_control rrbot_control.launch
Example of Moving Joints:

rostopic pub /rrbot/joint2_position_controller/command std_msgs/Float64 "data: -0.9"










https://github.com/ros-simulation/gazebo_ros_demos
