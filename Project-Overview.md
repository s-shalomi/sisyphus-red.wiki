# Deliverables and Key Performance Indicators
1. **Shortest Path Navigation**: RC car will reach a pre-determined destination using the shortest available path, determined using **Dijksta/A***, on a known map. RC car will reach the destination within 10% of the optimal path length.
2. **Obstacle Avoidance**: RC car will re-route to avoid obstacles with 90% accuracy
3. **Obstacle detection**: Ultrasonic sensor will detect objects near the car with an error margin of 2cm.
4. **Data fusion**: Position of the car will be determined based on data using an accelerometer and wheel odometry.
5. **Wireless Communication**: BLE communication between the sensors on the car and base node with successful updates each 500ms-1s.
6. **Web Dashboard**: Real-time (500ms-1s delay) map position and velocity of the car and distance to obstacles near the car.
7. **M5 Core2 Viewer**: The position of the car and path is displayed on the M5 Core2 viewer. This is updated in realtime with a 500ms-1s delay. 

# System Overview
## Equipment
- RC Stunt Car
- Ultrasonic Sensor
- Accelerometer
- Servo motor
- M5 Core2 Display
- nrf52840 DK
- B-L475E-IOT / Thingy52
- Wheel encoders

## Sensor Integration
- Ultrasonic sensor to detect nearby objects which are rotated using a servo motor.
- Accelerometer used to the detect the movement of the RC car, sends that data to estimate car positioning
- Wheel Odometry to count the amount of wheel rotations to help with position estimation.

**What type of data is required? How are
the sensors integrated?
**

## Algorithm Schemes
- Fusion of accelerometer readings with wheel odometry data **using... Kalman??**

## Hardware Architecture
![](https://github.com/s-shalomi/sisyphus-red/blob/main/img/Block%20diagram.png)

## Software flow chart
## PC
![image](https://github.com/user-attachments/assets/07af1354-dc10-4334-8334-e28b9515adc8)
## M5 Core2
![image](https://github.com/user-attachments/assets/e48b4a35-3da5-4ca6-84e0-631bc3977062)
## Sensors and B-L475E-IOT
![image](https://github.com/user-attachments/assets/5d5cd3bf-aaf8-483a-86e9-86cea9e23fbd)
## NRF52840DK
![image](https://github.com/user-attachments/assets/64f039b2-fd86-4cf7-81c8-80a95cebe7bb)


# Network Communication
## Network Topology and IoT Protocols
The B-L475E-IOT will be placed on the RC car and will be integrated with wheel encoders and ultrasonic sensors attached to the car. This will act as the mobile node and will send information to the base node, the NFM52840DK, via Bluetooth. The base node will then send data over UART to the PC which will connect with a web dashboard and the M5 Core2 via HTTPS and TCP protocols respectively. 
- **Bluetooth**: B-L475E-IOT transmits position and obstacle data over BLE to the base node
- **Bluetooth**: NRF52840 receives position and obstacle data from the mobile node via BLE
- **UART**: Base node serializes data and sends it to the PC over UART
- **HTTPS**: HTTPS is used between the PC and web dashboard to display the position and obstacle data
- **TCP**: TCP is used between PC and M5 Core2 to display the position of the car and the path to take

## Message Protocol Diagram
![image](https://github.com/user-attachments/assets/51b5a970-37d1-4089-a186-fdba8a6c8eaf)

## Data
Data will be sent between nodes using the following JSON structure.
### B-L475E-IOT
```
{
  "wheel_encoder": {
    "ticks_left": 12452,
    "ticks_right": 12387
  },
  "ultrasonic": {
    "angle": 90,
    "distance": 12
  },
  "accelerometer": {
    "x": 0.12,
    "y": -0.03,
    "z": 9.81
  }
  “time”: {
     “time”: 12:12:12,
  }
}
```

### NRF5284DK
```
{
  "position": {
    "x": 30,
    "y": 45
  },
  “time”: {
    “time”: 12;12;12
  },
  "path": [
    { "x": 3, "y": 5 },
    { "x": 4, "y": 5 },
    { "x": 5, "y": 5 },
    { "x": 5, "y": 6 }
  ]
}
```

# DIKW Pyramid Abstraction

1. Data: 
- Ultrasonic sensor readings: distance measurements
- Accelerometer readings: raw (x,y,z) acceleration values 
- Wheel encoder ticks: counts of wheel rotation
- Time: time of position measurement
2. Information
- Position of RC car: calculated through data fusion of wheel encoder ticks and accelerometer readings
- Velocity of RC car: calculated using position of RC car over time 
- Distance and direction of obstacles: calculated from ultrasonic readings 
- Re-routed path: calculated through consideration of current position of RC car and nearby obstacles 
3. Knowledge 
- Determination of most optimal path to destination 
- Real time obstacle avoidance behaviour 
4. Wisdom 
- Realtime pathfinding and obstacle avoidance assistance system