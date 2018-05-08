# Requirements
* Ubuntu 14.04
* [ROS Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)
* [Catkin tools](http://catkin-tools.readthedocs.io/en/latest/installing.html)
* [OpenCV 3.3.0](https://github.com/opencv/opencv/archive/3.3.0.zip)
* Gazebo 2.2.x

# .bashrc
Add the following to your bashrc (or zshrc):
* export KINECT1=true  
* export GAZEBO_MODEL_PATH=${HOME}/catkin_ws/vision_suturo_1718/vision/models  
* export PATH=$PATH:the/path/to/your/opencv-3.3.0/build/bin

# Setup
* Install gazebo: `sudo apt-get install ros-indigo-pr2-simulator`

* If problems occur, update gazebo to 2.2.6:

    *`sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu trusty main" > /etc/apt/sources.list.d/gazebo-latest.list'`

    *`wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -`

    *`sudo apt-get update`

* Install OpenCV 3.3.0
    * `mkdir build`
    * `cd build/`
    * `cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D FORCE_VTK=ON -D WITH_TBB=ON -D WITH_V4L=ON -D WITH_QT=ON -D WITH_OPENGL=ON -D WITH_CUBLAS=ON -D CUDA_NVCC_FLAGS="-D_FORCE_INLINES" -D WITH_GDAL=ON -D WITH_XINE=ON -D BUILD_EXAMPLES=ON ..`
    * `make -j $(($(nproc) + 1))`
    * `sudo make install`

* Clone the following packages into the src folder of a [catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace):
    * [vision_suturo_1718](https://github.com/menanuni/vision_suturo_1718) (this package)
    * [msgs_suturo_1718](https://github.com/menanuni/msgs_suturo_1718)
* Use "catkin build object_detection" to build the message dependencies beforehand.
* Use "catkin build" to build everything else as well.
* Make sure you are in /vision when starting the node if you want to load classifier savefiles.

At this point, you should be good to go.

## Using Kinect
* `sudo apt install ros-indigo-freenect-launch freenect libfreenect-bin`
*  `roslaunch freenect_launch freenect-registered-xyzrgb.launch`
* (Optional) `roslaunch vision vision_kinect.launch`

## Save files
* `rosrun pcl_ros pointcloud_to_pcd input:=/camera/depth_registered/point`
