# Requirements
* Ubuntu 14.04
* [ROS Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)
* [Catkin tools](http://catkin-tools.readthedocs.io/en/latest/installing.html)

# .bashrc
Add the following to your bashrc (or zshrc):
* export KINECT1=true  
* export GAZEBO_MODEL_PATH=${HOME}/catkin_ws/vision_suturo_1718/vision/models  
* export GAZEBO_RESOURCE_PATH=${HOME}/catkin_ws/vision_suturo_1718/vision/worlds  

**Use "catkin build object_detection" to build the messages-package beforehand.**

# Setup