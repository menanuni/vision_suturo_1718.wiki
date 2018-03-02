# vision_suturo/visualization_cloud
* Shows what objects are currently being perceived
## Usage
* Start the node: `rosrun vision_suturo vision_node`
* Call the service at least once: `rosservice call vision_suturo/objects_information`
* Start `rviz`
* Press "Add"
* In the "By topic" tab, choose "vision_suturo/visualization_cloud"

If you can't find the topic in rviz, the node isn't running properly. If objects are missing, try to rearrange them and then recall the service.