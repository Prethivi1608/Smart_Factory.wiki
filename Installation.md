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