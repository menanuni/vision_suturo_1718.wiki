# Introduction
vision_suturo_1718 is essentially using the following two catkin packages:  
    * [vision_suturo_1718](https://github.com/menanuni/vision_suturo_1718) (this package)  
    * [msgs_suturo_1718](https://github.com/menanuni/msgs_suturo_1718)  

After bulding, to start the simulation with vision_suturo_node (and pr2 in gazebo):

`roslaunch vision_suturo node_with_pr2.launch`

start vision_suturo_node only:

`roslaunch vision_suturo node_only.launch`

start simulation without vision node:

`roslaunch vision pr2_only.launch`

