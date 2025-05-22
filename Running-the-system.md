# Simulation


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

## Setting up on the Host Machine

### Adding Goals

In a new terminal(CTRL+ALT+T)

* Run this command to launch the goals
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

### Launching Robots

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
