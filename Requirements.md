## Hardware
Turtlebots - Waffle


## Software
### 1. Operating System
Ubuntu 22.04 LTS (recommended for ROS 2 Humble or newer)
### 2. ROS 2 Distribution
ROS 2 Humble Hawksbill
Installation guide: https://docs.ros.org/en/humble/Installation.html
### 3. Build Tools
* colcon (build system for ROS 2)
* vcstool (to manage multi-repo workspaces)
* rosdep (to install dependencies)
### 4. Development Tools
* Python 3.10+ (comes with Ubuntu 22.04)
* C++17 or newer (for C++ ROS 2 nodes)
* Visual Studio Code with ROS 2 extensions
### 5. Simulation & Visualisation
* Gazebo with ROS 2 integration (ros_gz packages)
* rviz2 (for visualization)
### 6. Perception / Object Detection
* YOLOv11
* Requires: PyTorch, OpenCV, numpy, cv_bridge.
### 7. Navigation & SLAM
* `nav2_bringup`
* `slam_toolbox`
* `amcl`
* `map_server`
### 8. Sensor Integration
* image_transport
* camera_info_manager
* realsense2_camera
* depthimage_to_laserscan (if using RealSense or depth cameras)
* imu_filter_madgwick or equivalent for IMU
### 9. Message Packages
* `std_msgs`
* `sensor_msgs`
* `geometry_msgs`
* `nav_msgs`
* `tf2_ros`
### 10. Service Packages
`smart_factory_services`
### 11. Version Control
* Git
* GitHub
