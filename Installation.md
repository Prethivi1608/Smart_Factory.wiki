## Hardware

![Turtlebot Images](https://github.com/Prethivi1608/Smart_Factory/blob/main/smart_factory_ws/TUETLEBOT.jpg)

## Environment
(Add images of the environment)

## Software

### Operating System
``` bash
lsb_release -a
```

Expected output
``` gnix
Distributor ID: Ubuntu
Description:    Ubuntu 22.04.4 LTS
Release:        22.04
Codename:       jammy
```
The Ubuntu version should be 22.04. [Ubuntu Installation guide](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview)

### Ultralytics for Perception
Install ultralytics
``` bash
pip install --upgrade pip
pip install ultralytics
```

Check the version
``` bash
yolo --version
```

Expected output
``` gnix
Ultralytics YOLOv8.0.x 🚀 Python-3.x Torch-x.x CUDA:x.x (if GPU available)
```

Additional Dependencies
``` gnix
pip install opencv-python numpy
sudo apt install ros-humble-cv-bridge ros-humble-image-transport
```

### ROS2 version
Check the ROS2 version
``` bash
printenv | grep ROS_DISTRO
```
Expected Output
``` ini
ROS_DISTRO=humble
```
This means ROS2 is correctly installed.

If output:

``` gnix
Command 'ros2' not found
```
means ROS2 is not correctly installed. [Install ROS2 ](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

### Opening a new terminal
CTRL+ALT+T opens a new terminal

Expected output (in terminal)
``` bash
user@ubuntu:~$
``` 

### Clone the repository
Clone the project repository
``` bash
git clone https://github.com/Prethivi1608/Smart_Factory
```
### Building the package
Build the package
```bash
cd ~/Smart_Factory/smart_factory_ws
colcon build
```
### Set up the environment
Setup the ROS_DOMAIN_ID and Turtlebot3 Model
```bash
export ROS_DOMAIN_ID=<any number>
export TURTLEBOT3_MODEL=waffle
```

### Sourcing
Source the package
``` bash
source ~/Smart_Factory/smart_factory_ws/install/setup.bash
```

Load the cmmand to .bashrc file (No need to run the source everytime when terminal is opened)
``` bash
echo "source ~/Smart_Factory/smart_factory_ws/install/setup.bash" >> ~/.bashrc 
echo "export ROS_DOMAIN_ID=<any number>" >> ~/.bashrc 
echo "export TURTLEBOT3_MODEL=waffle" >> ~/.bashrc 
```

### Declare the dependencies
In `package.xml`
```xml
<depend>rclpy</depend>
<depend>sensor_msgs</depend>
<depend>turtlebot3_msgs</depend>
<depend>geometry_msgs</depend>
<depend>nav2_bringup</depend>
<depend>smart_factory</depend>
<depend>smart_factory_services</depend>
```

In `CMakeLists.txt`
```cmake
find_package(rclpy REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(nav2_msgs REQUIRED)
find_package(smart_factory REQUIRED)
find_package(smart_factory_services REQUIRED)
```

### Install the Dependencies
To install all the dependencies listed above

```bash
cd ~/Smart_Factory/smart_factory_ws
rosdep install --from-paths src --ignore-src -r -y
```