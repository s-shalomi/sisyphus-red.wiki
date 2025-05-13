# RC Ambulance Simulation: An Obstacle Aware Shortest Pathfinding Vehicle
A new ambulance service has been implemented however all the ambulances don't have access to GPS. In order to solve this issue, a new way finding the shortest route has been designed. The ambulances can communicate to Base and find a new route by providing data about nearby surroundings through this data collection, Base HQ can provide a real-time short path update essentially mimicking Google Maps. This project simulates this situation with an RC Stunt Car.

The RC Car is driven on a pre-calculated short path through a 6m x 8m grid, which is displayed on the M5 Core2. A mobile node will be attached to the top of the RC car. As the car is driven through the grid, obstacles are detected sending the data via Bluetooth to the Base Node. This data is interpreted, and a new shortest path is calculated and the M5 Core2 is updated with the new path. Obstacle detection is done through two ultrasonic sensors that are rotated with a servo motor for a 360-degree sonar,

- project overview + scenario  
This project simulates an emergency **autonomous**??? vehicle navigating an urban area using intelligent pathfinding and real-time object detection.
- goal
- ML model
- concepts used?

# Deliverables and Key Performance Indicators
1. Shortest Path Navigation: RC car will reach a pre-determined destination using the shortest available path, determined using **Dijksta/A***, on a known map. RC car will reach the destination within 10% of the optimal path length.
2. Obstacle Avoidance: RC car will re-route to avoid obstacles with 90% accuracy
3. Ultrasonic sensor integration: Sensor will detect objects near the car with an error margin of 2cm.
4. Data fusion: Position of the car will be determined based on data using an accelerometer and wheel odometry.
5. Wireless Communication: BLE communication between the sensors on the car and base node with successful updates each 500ms-1s.
6. Web Dashboard: Real-time (500ms-1s delay) map position and velocity of the car and distance to obstacles near the car.
7. Both the finalised map and the position of the radio controlled car is displayed on the m2 core viewer

# System Overview
## Hardware Architecture
![](https://github.com/s-shalomi/sisyphus-red/blob/main/img/Block%20diagram.png)

## Software flow chart
![image](https://github.com/user-attachments/assets/e9e063b1-fe9b-4132-b964-71069c2964b8)
![image](https://github.com/user-attachments/assets/adefb68b-dd37-4b3d-bd89-ba0fb59243c8)
![image](https://github.com/user-attachments/assets/5b0625a2-80ba-4724-a08a-e5bf8b474511)
![image](https://github.com/user-attachments/assets/0465ff8b-9d61-41c4-8f11-98348c1a1fae)
![4011 drawio](https://github.com/user-attachments/assets/02524750-7c1c-4781-b857-43bbb864eb8f)




# Equipment
- RC Stunt Car
- Ultrasonic Sensor
- Accelerometer
- Servo motor
- M5 Core2 Display
- nrf52840 DK
- B-L475E-IOT / Thingy52

# Sensor Integration
- Ultrasonic sensor to detect nearby objects which are rotated using a servo motor.
- Accelerometer used to the detect the movement of the RC car, sends that data to estimate car positioning
- Wheel Odometry to count the amount of wheel rotations to help with position estimation.

# Network Communication
- What is the network topology or IoT protocols used? 
- What protocols are used and how?
- What sort of data rate is required? 
- You must also include a message protocol diagram. 

## Network Topology and IoT Protocols
- base node...
- RC car transmits position and obstacle status over BLE to base node
- Base node serializes data using JSON and sends it to the PC over UART
- HTTPS is used between the PC and web dashboard to display the position and obstacle data

## Data

## Message Protocol Diagram

# Algorithm Schemes

# DIKW Pyramid Abstraction

