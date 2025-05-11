# Roles

# Task Allocation

| Task | Description | Member |
|-----------------|-----------------|-----------------|
| Wheel Odometry Integration (Sensor on RC car) | Count wheel rotations to estimate distance | Row 1 Col 3     |
| Accelerometer Integration (Sensor on RC car) | 	Capture acceleration for position estimation | Row 2 Col 3     |
| Ultrasonic Sensor Integration (Sensor on RC car) | Detect nearby obstacles and return distance and direction | Row 2 Col 3     |
| Map input and parsing (Base node) | Load and parse map grid/graph for pathfinding | Senuri |
| Pathfinding (Base node) | Find initial shortest path | Senuri     |
| BLE communication (Sensors) | Send data from sensors on RC car to base every 500ms | Row 2 Col 3     |
| BLE communication (Base node) | Receive data from sensors on RC car | Row 2 Col 3     |
| Sensor data fusion | Calculate position of car | Row 2 Col 3     |
| UART to PC | Send data to PC | Senuri     |
| PC to Dashboard | Create and receive data on dashboard | Senuri     |
| GPS on M5 Core2 | Display path | Row 2 Col 3     |
| System Integration and Testing | All components work together | All |

# Timeline
View the project timeline [here](https://github.com/users/s-shalomi/projects/2)