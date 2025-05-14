# RC Ambulance Simulation: An Obstacle Aware Shortest Pathfinding Vehicle
A new ambulance service has been implemented however all the ambulances don't have access to GPS. In order to solve this issue, a new way finding the shortest route has been designed. The ambulances can communicate to Base and find a new route by providing data about nearby surroundings through this data collection, Base HQ can provide a real-time short path update essentially mimicking Google Maps. This project simulates this situation with an RC Stunt Car.

This project simulates navigating an emergency vehicle through complex environments, such as a congested urban area. We implement this through a radio controlled car that navigates to a given destination using the shortest path on a pre-defined map, while intelligently re-routing to avoid obstacles.

The RC Car is driven on a pre-calculated short path through a 6m x 8m grid, which is displayed on the M5 Core2. A mobile node will be attached to the top of the RC car. As the car is driven through the grid, obstacles are detected and this data is sent via Bluetooth to the Base Node. This data is interpreted, and a new shortest path is calculated and the M5 Core2 is updated with the new path. Obstacle detection is done through two ultrasonic sensors that are rotated with a servo motor for a 360-degree sonar. 

# Team Members
### Rafay Anwar 
### Michael Mendoza
### Senuri Panadura Arachchige

# Repo Structure