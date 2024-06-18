This repository provides a navigation configuration for robotino robots from Festo Didactic.
It is set up to seamlessly integrate with [our webots simulation](https://github.com/carologistics/rcll_simulation_webots/tree/main)
as well as with real robots controlled via [this ROS 2 driver](https://github.com/robocup-logistics/ros2-robotino).

It is configured for Robotinos that are extended by lidar sensors and this repository presents an example setup using two SICK tim571 lidars, mounted using 3D printed parts [as shown here](https://github.com/carologistics/hardware/tree/master/pictures) (CAD models for the mounts can be found there as well).

## Premise
This repository has been tested on [ROS2 Humble] It is recommended to use the same versions to avoid any issues;
These instructions assume that you have already installed ROS2 Humble on your machine. If not, please follow the recommended Ubuntu installation tutorial.


