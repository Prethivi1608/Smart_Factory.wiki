# SMART FACTORY - MULTI-ROBOT WAREHOUSE SYSTEM USING TURTLE BOTS - WAFFLE
## TECHNICAL DOCUMENTATION

### 1. OVERVIEW
### 2. DEPENDENCIES
* ###   SOFTWARE 
* ###   HARDWARE
### 3. INSTALLATION
* ###   SOFTWARE 
* ###   HARDWARE




***




## OVERVIEW

The project focuses on building a multi-robot warehouse system. The objective is to ease the warehouse operations. Justifying the objective, basically the a warehouse needs a robot performing the following tasks repeatedly:
* moves to the pickup location
* identifies and picks the object to be picked
* drops it in the drop location

The ultimate goal is to make the 'n' number of robots to perform the above task with coordination and without collision. 

## DEPENDENCIES

### SOFTWARE

### TURTLE-BOT 

### Basic

``` bash
ros-humble-turtlebot3
ros-humble-turtlebot3-bringup
ros-humble-turtlebot3-description
ros-humble-turtlebot3-navigation2
ros-humble-turtlebot3-slam
ros-humble-turtlebot3-msgs
```

### Navigation and Mapping

``` bash
ros-humble-nav2-bringup
ros-humble-slam-toolbox
```

### Sensor and Messages

``` bash
ros-humble-sensor-msgs
ros-humble-geometry-msgs
ros-humble-nav-msgs
```

### Simulation (Gazebo)
``` bash
ros-humble-gazebo-ros-pkgs
ros-humble-turtlebot3-gazebo
```

### Utilities and Development Tools
``` bash
ros-humble-rclcpp
ros-humble-std-msgs
ros-humble-rqt
ros-humble-rqt-graph
ros-humble-rviz2
```

### HARDWARE
### TURTLEBOT

### Top

### Rear

### Four sides

### Controls

### Indicators

### Movements


## INSTALLATION

### HARDWARE

### Environment

### SOFTWARE

**Check the ROS2 version**
* Check the ROS2 version
``` bash
printenv | grep ROS_DISTRO
```
* Expected Output
``` ini
ROS_DISTRO=humble
```
This means ROS2 is correctly installed.

If output:

``` gnix
Command 'ros2' not found
```
means ROS2 is not correctly installed. [Install ROS2 ](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

**Cloning the repository**
* Clone the project repository
``` bash
git clone https://github.com/Prethivi1608/Smart_Factory
```

**Setting up the environment**
* Setup the ROS_DOMAIN_ID and Turtlebot3 Model
```bash
export ROS_DOMAIN_ID=<any number>
export TURTLEBOT3_MODEL=waffle
```

**Sourcing the environment**
* Source the package
``` bash
source ~/Smart_Factory/smart_factory_ws/install/setup.bash
```

* Source the package
``` bash
source ~/Smart_Factory/smart_factory_ws/install/setup.bash
```

* Load the cmmand to .bashrc file (No need to run the source everytime when terminal is opened)
``` bash
echo "source ~/Smart_Factory/smart_factory_ws/install/setup.bash" >> ~/.bashrc 
echo "export ROS_DOMAIN_ID=<any number>" >> ~/.bashrc 
echo "export TURTLEBOT3_MODEL=waffle" >> ~/.bashrc 
```

**Declaring the dependencies**
* In `package.xml`
```xml
<depend>rclpy</depend>
<depend>sensor_msgs</depend>
<depend>turtlebot3_msgs</depend>
<depend>geometry_msgs</depend>
<depend>nav2_bringup</depend>
<depend>smart_factory</depend>
<depend>smart_factory_services</depend>
```

* In `CMakeLists.txt`
```cmake
find_package(rclpy REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(nav2_msgs REQUIRED)
find_package(smart_factory REQUIRED)
find_package(smart_factory_services REQUIRED)
```

**Installing all Dependencies**

```bash
cd ~/Smart_Factory/smart_factory_ws
rosdep install --from-paths src --ignore-src -r -y
```
