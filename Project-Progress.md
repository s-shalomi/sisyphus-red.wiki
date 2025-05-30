This page is a live document, detailing the implementation of the project.

# Project Planning
### Task Allocation

| Task | Description | Member |
|-----------------|-----------------|-----------------|

| Ultrasonic Sensor Integration (Sensor on RC car) | Detect nearby obstacles and return distance and direction | Michael     |
| Servo-controlled Sonar (on RC Car) | Moves the ultrasonic sensors for 180 degrees obstacle detection | Michael     |
| Bluetooth Mouse Integration (Sensor on RC car) | Use bluetooth mouse to estimate position| Rafay   |
| Accelerometer Integration (Sensor on RC car) | 	Capture acceleration for position estimation | Rafay     |
| Sensor accuracy | Sensor values tuned to improve accuracy     | Rafay     |
| Sensor data fusion | Calculate position of car using kalman filter for integration | Rafay |
| BLE communication (Sensors) | Send data from sensors on RC car to base every 200ms | Rafay     |
| BLE communication (mobile node) | Send mouse and ultrasonic data from mobile node to base every 200 ms | Rafay     |
| Map input and parsing (Base node) | Load and parse map grid/graph for pathfinding | Senuri |
| Pathfinding (Base node) | Find initial shortest path | Senuri     |
| BLE communication (Base node) | Receive data from sensors on RC car | Senuri |
| UART to PC | Send data to PC | Senuri     |
| PC to Dashboard | Create and receive data on dashboard | Senuri     |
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
- The mouse can connect to the mobile node and send its velocity
- The velocity of the mouse is crudely converted to position

## 20/05/2025
- Completed shortest path algorithm
- Base node can receive data via BLE

## 21/05/2025
- Accelerometer on Thingy:52 is interfaced with
- Accelerometer data is crudely converted to position
- Thingy:52 advertises position data over BLE

## 23/05/2025
- Completed servo control
- Ultrasonic sensors sends data over bluetooth
- Decided to remove M5 core display from KPI due to time constraints

## 27/05/2025
- Completed Kalman Filter implementation
- Created web dashboard
- Mouse and Accelerometer data is smoothed out and made far more accurate using 2 different Kalman filters
- Mouse data is broadcasted to the base node

## 28/05/2025
- Started integration of components
- Both mouse and ultrasonic node data is combined into a packet on the mobile node and sent to the base node
- The mouse's position and the accelerometers position is combined into a weighted sum that reflects accuracy