# Introduction
After bulding, to start the simulation with vision_main node (and gazebo):

`roslaunch vision vision_main_sim.launch`

start simulation without vision node:

`roslaunch vision vision_main_pr2_sim_only.launch`


# Services
## vision_main/objectPoint
* Uses [VisObjectInfo.srv](https://github.com/menanuni/msgs_suturo_1718/blob/master/object_detection/srv/VisObjectInfo.srv)
* Doesn't take arguments; returns a [PointStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PointStamped.html) and an error code.
## vision_main/objectPose
* Uses [GetObjectInfo.srv](https://github.com/menanuni/msgs_suturo_1718/blob/master/vision_msgs/srv/GetObjectInfo.srv)
* Doesn't take arguments; returns a bool about whether an object which was found is standing or lying, as well as a string for further information.
* **Is WIP and might not work yet.**
## rosservice
You can manually call services using

`rosservice call vision_main/objectPoint`

or

`rosservice call vision_main/objectPose`