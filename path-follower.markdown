## Description

Gets the path from path_control via [action](http://wiki.ros.org/actionlib). Controls the robot to follow this path and report back to path_control.

## Parameters

Todo: Needs to be revised. Many of the following parameters are belonging to the Ackermann_Pid robot controller and might be meaningless if other controller is used. Make separate tables for controller parameters.

| Name | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| ~waypoint_timeout | double | 10 | Time (in seconds) which the robot is given, to reach the next waypoint. If the robot does not reach the waypoint within this time, path execution is aborted. |
| ~world_frame | string | /map | Name of the world frame. |
| ~robot_frame | string | /base_link | Name of the robot frame. |
| ~controller | string | ackermann_pid | Name of the used robot controller. Currently only "ackermann_pid" is available but this will be extended in the near future. |
| ~use_obstacle_map | bool | false | Use a gridmap for obstacle detection instead of laser scans. Map has to be published to /obstacle_map. |
| ~use_vfh | bool | false | Use vector field histogram to avoid collisions. This is in experimental state. |
| ~use_path_lookout | bool | true | Use path lookout to detect obstacles on the path ahead of the robot. |
| ~dead_time | double | 0.1 | Used for pose prediction. |
| ~waypoint_tolerance | double | 0.2 | Distance tolerance for reaching the waypoint. |
| ~goal_tolerance | double | 0.15 | __unused?__ |
| ~l | double | 0.38 |  |
| ~steer_slow_threshold | double | 0.25 | Velocity is reduced, if the steering angle is grater than this value. |
| ~max_distance_to_path | double | 0.3 | Path execution is aborted, if the robot moves more than this distance away from the current path segment. |
| ~min_velocity | float | 0.4 | Minimal velocity. The robot will never drive slower than this value, even if lower velocities are requested. This is necessary, as the outdoor buggies cant cope with velocities below about 0.3-0.4 |
| ~max_velocity | float | 2.0 | Maximal velocity. If higher velocity is set, it is reduced to this max. value. |
| ~abort_if_obstacle_ahead | bool | false | If set to true, path execution is immediately aborted, if an obstacle is detected within the collision box. |
| ~collision_box_width | float | 0.5 | Width of the collision box used for obstacle avoidance. The robot will stop, if there is an object within this box. |
| ~collision_box_min_length | float | 0.3 | Minimal length of the collision box used for obstacle avoidance. The robot will stop, if there is an object within this box. This is the length of the box, if the robot is driving with min_velocity. With increasing velocity, the box becomes longer. |
| ~collision_box_velocity_factor | float | | Factor, by which the length of the collision box is enlarged depending on the velocity. The length is calculated by the following formula: `length = min_length + factor * max(0, v - v_min)`. (Note that for `v <= v_min` the formula simplifies to `length = min_length`) |
| ~obstacle_scale_distance | float | 1.0 | Adjust the weight of obstacles in path lookout. Stop if there is an obstacle within this distance (in meters). See [below](#path-lookout) |
| ~obstacle_scale_lifetime | float | 10.0 | Adjust the weight of obstacles in path lookout. Stop if there is an obstacle on the path for more than the defined duration (in seconds). See [Path Lookout](#path-lookout) |
| ~path_width | float | 0.5 | Width of the path (in meters), used by [Path Lookout](#path-lookout) |
| ~obstacle_tracker/max_dist | float | 0.3 | Maximum displacement (in meter) of an tracked obstacle. If distance between two updates is higher, tracking is lost and the obstacle is added as new one. See [Path Lookout](#path-lookout). |
| ~obstacle_tracker/lost_lifetime | float | 1.0 | Obstacle is kept in the list for this duration (in seconds) after tracker lost it (so the tracker keeps track of obstacles, that leave the path for a short time). See [Path Lookout](#path-lookout). |
| ~pid/ta | double | 0.03 | |
| ~pid/kp | double | 1.5 | |
| ~pid/ki | double | 0.001 | |
| ~pid/i_max | double | 0.0 | |
| ~pid/delta_max | double | 30.0 | |
| ~pid/e_max | double | 0.10 | |
| ~coursepredictor/buffer_size | int | 5 | Number of former positions kept in buffer of course prediction. |
| ~coursepredictor/update_interval | float | 0.1 | Update interval of course prediction (in seconds). |

## Actions
Sets up action server "follow_path" which receives paths from the [controller](path_control).

## Topics
### subscribes
| Name | Type | Description |
| -------- | -------- | ---------------- |
| /odom | nav_msgs::Odometry | Odometry |
| /scan | sensor_msgs::LaserScan | Laser scan for obstacle detection (only if ~use_obstacle_map := false) |
| /obstacle_map | nav_msgs::OccupancyGrid | Obstacle map for obstacle detection (only if ~use_obstacle_map := true) |

### publishes
| Name | Type | Description |
| -------- | -------- | ---------------- |
| /cmd_vel | geometry_msgs::Twist | |


## Obstacle Detection

There are two independent obstacle detectors working:

### Collision Box
This is implemented by the class ObstacleDetector and its child classes. The robot controller decides which variant is used, so this can be adapted to the particular robot model.
Only obstacles right in front of the robot are detected, but this is done independent of the path execution, so it yields a kind of emergency break mechanism. 

The idea is simple: A somehow formed box in front of the robot is checked for obstacles. This is done using the obstacle map, if it is used, or the simple laser scan otherwise. If there is any object within this box, the robot stops immediately, waiting for either the object to disappear or the timeout to expire (which will abort path execution).

The size, form and position of the box can dynamically be changed, adapting to the current speed and direction of movement.
For new variants, the class ObstacleDetectorPolygon can be inherited. It needs only the definition of an arbitrary polygon and will use this for obstacle checks.

### Path Lookout
The path lookout mechanism is called by the path follower base, it is always running, independent of the used robot controller.
Other than the collision box mechanism, the path lookout watches only for obstacles lying on the path, this is, however, done also for more distant obstacles.
A simple tracker watches the obstacles over time. Visible obstacles are reported to the path controller via feedback messages.

In each iteration a weight is computed for each obstacle, increasing quadratically the nearer the obstacle is to the robot and the longer it is visible on the path. If this weight gets bigger than 1 for any obstacle, path execution is aborted immediately, giving the path controller the chance to find a new path, avoiding the obstacle.

The weight function can be adjusted by the parameters ''~obstacle_scale_distance'' and ''~obstacle_scale_lifetime''. They define the minimum distance/maximum time after which the weight exceeds the threshold, of the other factor is ignored (i.e. if distance=3, lifetime=10, the robot will stop in any case if there is an obstacle within 3m distance, no matter how long it is tracked, or if the obstacle is watched for over 10 seconds, no matter how far away).
Additionally using ''~path_width'', the width of the path can be defined.