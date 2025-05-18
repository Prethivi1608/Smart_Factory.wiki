## Overview

The project focuses on building a multi-robot warehouse system. The objective is to ease the warehouse operations. Justifying the objective, basically, the a warehouse needs a robot performing the following tasks repeatedly:
* moves to the pickup location
* identifies and picks the object to be picked
* drops it in the drop location

The ultimate goal is to make 'n' number of robots perform the above task with coordination and without collision. 

## Features

1. Autonomous Navigation: Robots navigate autonomously to pickup and drop locations. 
2. Object Identification: Robots detect objects using machine learning object detection models. 
3. Collision avoidance: With the help of sensor data integration, the robot avoids collisions with other robots and objects.
4. Coordination: Robots work with coordination to complete all the tasks given by the user.
5. Different modes of Task Allocation: The User can use two modes to make the robot perform the tasks. 
* By order of the goals: The Robot does the task on a FIFO basis. The goals are executed in order. It's a slow method.
* By Distance: The Robot does the task based on the minimum distance. The goals near the robot are executed first. It's a fast method.

## Subsystems

The whole system is divided into the following subsystems:
1. Task Allocation: Responsible for allocating the tasks to the robot.
2. Autonomous Navigation: This navigates the robots to the specific points
3. Object Detection: Responsible for detecting the objects. 

### Communication of the subsystems
