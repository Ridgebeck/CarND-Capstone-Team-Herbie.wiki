#### Loading the Base Waypoints
* _waypoint_loader.py_ loads x and y coordinates of map waypoints from a csv file in the data folder (by default from _wp_yaw_const.csv_ for the highway simulation). This has to be changed for the parking lot simulation to _churchlot_with_cars.csv_. The path can be modified in the file _waypoint_loader.launch_.
* _waypoint_loader.py_ publishes a topic with the message type "lane" called /base_waypoints  
* The target speed (speed limit) is also defined in the file _waypoint_loader.launch_ in km/h, which is then converted into m/s and attached as individual velocity to each waypoint under `lane.waypoints.waypoints.twist.twist.linear.x`. This value should be changed for the different simulations.
* At the end of the course the velocity of each waypoint is decreased linear until it reaches 0 at the last waypoint. This is a default by Udacity to stop the car after one round. This can be commented out in order to test the car for multiple laps. It also helps to avoid additional efforts when reading the target velocity from /base_waypoints. 

#### Linear Deceleration
The idea is to decelerate the car with a linear profile or constant deceleration. The profile has to be created with modified waypoints based on the position of the red traffic light relative to the car's current position. Following an example including the formulas:

![Linear Deceleration Profile](https://github.com/Ridgebeck/CarND-Capstone-Team-Herbie/blob/master/imgs/wiki/linear_decel.png)

Based on the distance to the red light as well as the speed of the car, a decision can be made if the car should slow down or should keep the current speed (as it is far away from the light and doesn't have to slow down yet or it is too close to the red light and cannot safely brake). This decision can be made based on the steepness of the velocity profile, which is the deceleration of the car. If it is in between two limits, the car should slow down.

![Linear Deceleration Profile](https://github.com/Ridgebeck/CarND-Capstone-Team-Herbie/blob/master/imgs/wiki/slow_down.png)

The smoothness could be further improved by using an S profile instead of a linear deceleration, which would be jerk optimized and provide a higher comfort for the passengers.