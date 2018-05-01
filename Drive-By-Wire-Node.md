#### Calculating braking torque:

* Torque = Force * radius / T = F * r
* Force = mass * acceleration / F = m * a

* Torque = mass * acceleration * radius / T = m * a * r

#### Where can we change the target speed (speed limit)?
The speed limit can be changed in the waypoint_loader.launch file, line 5. The standard value is 40 km/h, which is equivalent to 24.85 mph.

`<param name="velocity" value="40" />`


#### Possible input of motion profile in form of waypoints:

See: https://github.com/Ridgebeck/CarND-Capstone-Team-Herbie/wiki/Waypoint-Updater-Node