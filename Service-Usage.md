# Services
## vision_main/objectPoint
* returns a [PointStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PointStamped.html) and an error code.
* Doesn't take arguments
* Uses [VisObjectInfo.srv](https://github.com/menanuni/msgs_suturo_1718/blob/master/object_detection/srv/VisObjectInfo.srv)

## vision_main/objectPose (WIP)
* returns a bool about whether an object which was found is standing or lying, as well as a string for further information.  
* Doesn't take arguments;   
* Uses [GetObjectInfo.srv] (https://github.com/menanuni/msgs_suturo_1718/blob/master/vision_msgs/srv/GetObjectInfo.srv)

## rosservice
You can manually call services using

`rosservice call vision_main/objectPoint`

or

`rosservice call vision_main/objectPose`