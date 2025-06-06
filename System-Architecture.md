## How's the system constructed

The system is structured into four interdependent layers, ensuring smooth operation and coordination of warehouse robots: User Interface, Coordination, Task Execution, and Feedback & Communication.

### User Interface Layer

* Purpose: Provides a control point for user interaction with the system.
* Key Components: Task dashboard, RViz, status controls.
* Responsibilities: Enables task assignment, shows real-time robot status, and offers manual controls.

### Coordination Layer
* Purpose: Central decision-making unit that manages task distribution and system performance.
* Key Components: Task allocation module, global supervisor, task manager.
* Responsibilities: Assigns tasks, sends goals, monitors progress, and prevents collisions.

### Task Execution Layer
* Purpose: Handles robot-level actions like sensing, navigating, and item handling.
* Key Components: Perception, navigation, motion control using Nav2 and YOLO.
* Responsibilities: Performs object detection, path planning, and task execution with feedback.

### Feedback and Communication Layer
* Purpose: Closes the loop by collecting and relaying robot feedback for real-time control.
* Key Components: Status monitors, sensor processors, task notifiers.
* Responsibilities: Tracks performance, reports issues, and supports task completion tracking.

## How is the system communicating

![System Architcture](https://github.com/Prethivi1608/Smart_Factory/blob/main/smart_factory_ws/documentation_images/System%20Architecture%20Diagram.png)