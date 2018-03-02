# Services
## vision_suturo/objects_information
* Uses [objects.srv](https://github.com/menanuni/msgs_suturo_1718/blob/master/vision_msgs/srv/objects.srv).
* returns a [ObjectsInfo.msg](https://github.com/menanuni/msgs_suturo_1718/blob/master/vision_msgs/msg/ObjectsInfo.msg).
* Doesn't take arguments

## vision_suturo/objects_poses
* Uses [poses.srv](https://github.com/menanuni/msgs_suturo_1718/blob/master/vision_msgs/srv/poses.srv).
* Returns a geometry_msgs/PoseStamped.
* Takes a label (string) and an index (int16)

## Call Service

* `rosservice call vision_suturo/objects_information`
* `rosservice call vision_suturo/objects_poses`