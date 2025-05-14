# Ambulance simulation; pathfinding in real time using RC car
This project explores the development of a real-time pathfinding and obstacle avoidance assistance system for a human-driven RC car navigating towards a single designated point. While the operator retains direct control of the vehicle, our objective is to create a system that provides intelligent guidance, suggesting optimal paths and alerting the driver to potential obstacles in real-time. This involves integrating environmental sensors to perceive the surroundings, implementing algorithms to calculate efficient and safe paths to the target, identifying the location of the RC car, and developing a viewer to convey this information to the human driver. The project aims to enhance the operator's ability to navigate complex environments efficiently and safely by providing timely pathfinding assistance.

It simulates navigating an emergency vehicle through complex environments, such as a congested urban area. We implement this through a radio controlled car that navigates to a given destination using the shortest path on a pre-defined map, while intelligently re-routing to avoid obstacles.

The RC Car is driven on a pre-calculated short path through a 6m x 8m grid, which is displayed on the M5 Core2. A mobile node will be attached to the top of the RC car. As the car is driven through the grid, obstacles are detected and this data is sent via Bluetooth to the Base Node. This data is interpreted, and a new shortest path is calculated and the M5 Core2 is updated with the new path. Obstacle detection is done through two ultrasonic sensors that are rotated with a servo motor for a 360-degree sonar. 

# Team Members
### Rafay Anwar 
### Michael Mendoza
### Senuri Panadura Arachchige

# Repo Structure