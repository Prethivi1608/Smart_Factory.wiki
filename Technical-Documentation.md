# SMART FACTORY - MULTI-ROBOT WAREHOUSE SYSTEM USING TURTLE BOTS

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

### HARDWARE (Add Images of the Turtlebots)
### TURTLEBOT

### Top

### Rear

### Four sides

### Controls

### Indicators

### Movements


## INSTALLATION

### HARDWARE
(Add Images of the hardware) -- Labelled parts of TurtleBot

### Environment
(Add images of the environment)

### SOFTWARE

**Check the ROS2 version**
* Check the ROS2 version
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


## RUNNING THE SYSTEM

In a new terminal(CTRL+ALT+T)

* Run this command to launch the robot
```bash
ros2 launch smart_factory_bringup goal_bringup.launch.py
```

Follow the command line to enter the number of goals: (In this case -> Pick Red Pringles from Shelf 1 and drop it at Shelf 2)

Output:
```gnix
Enter the Number of Goals:
1
Choose the pickup location:
1. Shelf 1
2. Shelf 2
1
Choose the object name:
1. Red Pringles
2. Green Pringles
1
Choose the drop location:
1. Shelf 1
2. Shelf 2
2
```

After Adding goals, in a new terminal(CTRL+ALT+T)

* Run this command to launch the robot
```bash
ros2 launch smart_factory_bringup robot_bringup.launch.py
```

Follow the command line (For example - Robot ID : Its the number on top of Turtle-bot. Robot Number : Allocated number of the robot) 

(--Add the image of the turtlebot top showing RobotID--)

Output:
```gnix
Enter the Robot_ID: 13
Enter the Robot Number: 1
```
(example:Robot13's lidar should start spinning. This means that Robot has started. (Robot will navigate to the pick up location))
