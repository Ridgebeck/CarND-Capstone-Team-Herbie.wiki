Following a simplified graph with the ROS nodes that are part of the project and the topics that are published and subscribed by the nodes. The code of the green colored nodes had to be changed, while the white ones were already established and could stay the same.

![simplified graph](https://github.com/Ridgebeck/CarND-Capstone-Team-Herbie/blob/master/imgs/wiki/simplified.png)

The overall ROS graph shows the additional nodes that were needed in the project but had not to be changed by us. The node _/waypoint_loader_ contained the complete waypoints and only published them once right after starting up the ROS master. The node _/pure_pursuit_ took the final waypoints and calculated the twist command for _/dbw_node_, which then calculated the steering, brake, and velocity command of the vehicle. Those topics were then received by _/styx_server_ which communicated directly with the simulator.


![ros graph](https://github.com/Ridgebeck/CarND-Capstone-Team-Herbie/blob/master/imgs/wiki/rosgraph_new.png)