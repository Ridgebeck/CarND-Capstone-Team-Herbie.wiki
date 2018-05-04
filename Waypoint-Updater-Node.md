Create a linear deceleration profile with waypoints based on the position of the red traffic light relative to the car's position.

![Linear Deceleration Profile](https://github.com/Ridgebeck/CarND-Capstone-Team-Herbie/blob/master/imgs/wiki/linear_decel.png)

Based on the distance to the red light as well as the speed of the car, a decision can be made if the car should slow down or should keep the current speed (as it is far away from the light and doesn't have to slow down yet or it is too close to the red light and cannot safely brake). This decision can be made based on the steepness of the velocity profile, which is the deceleration of the car. If it is in between two limits, the car should slow down.

![Linear Deceleration Profile](https://github.com/Ridgebeck/CarND-Capstone-Team-Herbie/blob/master/imgs/wiki/slow_down.png)

The smoothness could be further improved by using an S profile instead of a linear deceleration, which would be jerk optimized and provide a higher comfort for the passengers.