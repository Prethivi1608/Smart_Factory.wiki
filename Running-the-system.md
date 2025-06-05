# Simulation
### Launch the Multi-bot
```bash
ros2 launch smart_factory_simulations multi_robot_bringup.launch.py 
```

### Launch the Nav2 Instance
```bash
ros2 launch smart_factory_simulations multi_robot_nav2.launch.py 
```

Output Images are added in Output and results sections

# Real World
## Setting up the Turtlebots
### Available Turtlebots - ROS2 Compatible
* Turtlebot 11
* Turtlebot 12
* Turtlebot 13
* Turtlebot 14
* Turtlebot 20
* Turtlebot 21

### Connecting it to a network
The host machine and the turtlebots have to be on the same network

### Connecting to the turtlebot via ssh

Terminal 1(CTRL+ALT+T)

```bash
ssh ubuntu@192.168.0.2<robot_ID>
```

Output
* It asks for the password of the turtlebot
* Enter the password and press ENTER.
```gnix
password:
```

### Setting up ROS DOMAIN ID
```bash
export ROS_DOMAIN_ID=<number>
```

### Launch the robot
```bash
ros2 launch multi_robot_bringup namespaced_robot.launch.py namespace:=<robot_name>
```

Terminal 2(CTRL+ALT+T)

```bash
ssh ubuntu@192.168.0.2<robot_ID>
```

Output
* It asks for the password of the turtlebot
* Enter the password and press ENTER.

```gnix
password:
```

### Setting up ROS DOMAIN ID
```bash
export ROS_DOMAIN_ID=<number>
```

### Run the camera node
```bash
ros2 run camera_ros camera_node --ros-args -p format:=<MJPEG><RGB888> --ros-args -p width:=180 --ros-args -p height:=120 --ros-args -r camera/image_raw:=<robot_name>/camera/image_raw
```

## Launching Goals and Multi-Robots

After Setting up the robots(applies to both simulation and real world), perform the following steps.

### Adding Goals

In a new terminal(CTRL+ALT+T)

* Run this command to launch the goals
```bash
ros2 run smart_factory goal_assigner.py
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

### Launching Nav2 Instance
* Run this command to launch the nav2
```bash
ros2 launch turtlebot3_multi_robot multi_robot_nav2_bringup.launch.py
```

### Launching Robots

After Adding goals, in a new terminal(CTRL+ALT+T)

* Run this command to launch the robot
```bash
ros2 launch smart_factory_bringup robot_bringup.launch.py
```

Follow the command line (For example - Robot ID : Its the number on top of Turtle-bot. Robot Number : Allocated number of the robot) 

![Turtlebot](https://github.com/Prethivi1608/Smart_Factory/blob/main/smart_factory_ws/documentation_images/TUETLEBOT.jpg) 

From the Above image 13 is the RobotID

Output:
```gnix
Enter the Robot_ID: <robot_id>
Enter the Robot Number: <robot_number>
```

Enter the robot_id and robot_number.

(Robot<robot_id> will move to the pick up point)

**Repeat the same for the second robot**