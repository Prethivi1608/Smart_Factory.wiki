## Overview

The project focuses on building a multi-robot warehouse system. The objective is to ease the warehouse operations. Justifying the objective, basically, the a warehouse needs a robot performing the following tasks repeatedly:
* moves to the pickup location
* identifies and picks the object to be picked
* drops it in the drop location

The ultimate goal is to make 'n' number of robots perform the above task with coordination and without collision in both simulation and real world.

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
![Subsystem Coordination](https://sdmntpreastus.oaiusercontent.com/files/00000000-bb60-61f9-8885-512d25aa8def/raw?se=2025-05-18T06%3A18%3A06Z&sp=r&sv=2024-08-04&sr=b&scid=00000000-0000-0000-0000-000000000000&skoid=02b7f7b5-29f8-416a-aeb6-99464748559d&sktid=a48cca56-e6da-484e-a814-9c849652bcb3&skt=2025-05-18T00%3A32%3A35Z&ske=2025-05-19T00%3A32%3A35Z&sks=b&skv=2024-08-04&sig=c2K68vWqTQqv7ewihKu%2B0ev/VbL0vlGh99Ro7t2hUwI%3D)