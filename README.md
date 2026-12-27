# SB Robotics Simulation

Shared Gazebo simulation packages for SB Robotics robots. Each robot keeps its own Gazebo setup in `<robot>_simulation`. Not needed on the robot computer.

## Packages

- **sbrobotics_worlds**: Worlds and the Gazebo server configuration
  - `simple`: Open ground with a small depot
  - `room`: Closed room with obstacles, for mapping and navigation
  - `empty`: Ground only

> Note: The name inside each world file matches its file name, so a launch file only needs the name.
