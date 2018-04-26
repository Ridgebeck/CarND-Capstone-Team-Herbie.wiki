Create a linear deceleration profile with waypoints based on the position of the red traffic light relative to the car's position.

![Linear Deceleration Profile](https://github.com/Ridgebeck/CarND-Capstone-Team-Herbie/blob/master/imgs/wiki/linear_decel.png)

Based on the distance to the red light as well as the speed of the car, a decision can be made if the car can keep the current speed as it is too far away from the light, start slowing down, or keep the speed again because there is no safe way to stop in time (e.g. the light just turned red in front of the car). This decision can be made based on the steepness of the velocity profile, which is the deceleration of the car. If it is in between two limits, the car should slow down.

![Linear Deceleration Profile](https://github.com/Ridgebeck/CarND-Capstone-Team-Herbie/blob/master/imgs/wiki/slow_down.png)

The smoothness could be further improved with an s profile which is jerk optimized for higher comfort of the passsengers.