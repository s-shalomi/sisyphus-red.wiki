# Deliverables and Key Performance Indicators
1. Shortest Path Navigation: RC car will reach a pre-determined destination using the shortest available path, determined using **Dijksta/A***, on a known map. RC car will reach the destination within 10% of the optimal path length.
2. Obstacle Avoidance: RC car will re-route to avoid obstacles with 90% accuracy
3. Ultrasonic sensor integration: Sensor will detect objects near the car with an error margin of 2cm.
4. Data fusion: Position of the car will be determined based on data using an accelerometer and wheel odometry.
5. Wireless Communication: BLE communication between the sensors on the car and base node with successful updates each 500ms-1s.
6. Web Dashboard: Real-time (500ms-1s delay) map position and velocity of the car and distance to obstacles near the car.
7. Both the finalised map and the position of the radio controlled car is displayed on the m2 core viewer

## Project Limitations

# System Overview
## Equipment
- RC Stunt Car
- Ultrasonic Sensor
- Accelerometer
- Servo motor
- M5 Core2 Display
- nrf52840 DK
- B-L475E-IOT / Thingy52

## Sensor Integration
- Ultrasonic sensor to detect nearby objects which are rotated using a servo motor.
- Accelerometer used to the detect the movement of the RC car, sends that data to estimate car positioning
- Wheel Odometry to count the amount of wheel rotations to help with position estimation.

## Algorithm Schemes
- Fusion of accelerometer readings with wheel odometry data **using...**

## Hardware Architecture
![](https://github.com/s-shalomi/sisyphus-red/blob/main/img/Block%20diagram.png)

## Software flow chart
![4011 drawio](https://github.com/user-attachments/assets/02524750-7c1c-4781-b857-43bbb864eb8f)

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

# DIKW Pyramid Abstraction

