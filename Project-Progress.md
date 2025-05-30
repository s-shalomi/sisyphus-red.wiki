This page is a live document, detailing the implementation of the project.

# Project Planning
### Task Allocation

| Task | Description | Member |
|-----------------|-----------------|-----------------|
| Wheel Odometry Integration (Sensor on RC car) | Count wheel rotations to estimate distance | Michael    |
| Accelerometer Integration (Sensor on RC car) | 	Capture acceleration for position estimation | Rafay     |
| Ultrasonic Sensor Integration (Sensor on RC car) | Detect nearby obstacles and return distance and direction | Michael     |
| Servo-controlled Sonar (on RC Car) | Moves the ultrasonic sensors for 360 degrees obstacle detection | Michael     |
| Map input and parsing (Base node) | Load and parse map grid/graph for pathfinding | Senuri |
| Pathfinding (Base node) | Find initial shortest path | Senuri     |
| BLE communication (Sensors) | Send data from sensors on RC car to base every 500ms | Rafay     |
| BLE communication (Base node) | Receive data from sensors on RC car | Rafay     |
| Sensor data fusion | Calculate position of car | Rafay |
| UART to PC | Send data to PC | Senuri     |
| PC to Dashboard | Create and receive data on dashboard | Senuri     |
| GPS on M5 Core2 | Display path | Michael     |
| System Integration and Testing | All components work together | All |

### Timeline
View the project timeline [here](https://github.com/users/s-shalomi/projects/2)

# Progress Flow
## 10/05/2025
- Initialised wiki to create KPI's and deliverables. 

## 11/05/2025
- Started creating project block diagrams and planning implementation.

## 19/05/2025
- Started implementing A* for pathfinding

## 20/05/2025
- Completed shortest path algorithm
- Base node can receive data via BLE

## 23/05/2025
- Completed servo control
- Ultrasonic sensors sends data over bluetooth
- Decided to remove M5 core display from KPI due to time constraints

## 27/05/2025
- Completed Kalman Filter implementation
- Created web dashboard

## 28/05/2025
- Started integration of components