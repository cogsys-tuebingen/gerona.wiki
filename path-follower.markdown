## Description

Gets the path from path_control via [action](http://wiki.ros.org/actionlib). Controls the robot to follow this path and report back to path_control.

## Parameters

Todo: Needs to be revised. Many of the following parameters are belonging to the Ackermann_Pid robot controller and might be meaningless if other controller is used. Make separate tables for controller parameters.

| Name | Type | Default | Description |
| -------- | -------- | -------- | -------- |
| ~waypoint_timeout | double | 10 | Time (in seconds) which the robot is given, to reach the next waypoint. If the robot does not reach the waypoint within this time, path execution is aborted. |
| ~world_frame | string | /map | Name of the world frame. |
| ~robot_frame | string | /base_link | Name of the robot frame. |
| ~obstacle_map_frame | string | /laser | Name of the frame of the obstacle map (only used, if ~use_obstacle_map := true) |
| ~controller | string | ackermann_pid | Name of the used robot controller. Currently only "ackermann_pid" is available but this will be extended in the near future. |
| ~use_obstacle_map | bool | false | Use a gridmap for obstacle detection instead of laser scans. Map has to be published to /obstacle_map. |
| ~use_vfh | bool | false | Use vector field histogram to avoid collisions. This is in experimental state. |
| ~dead_time | double | 0.1 | Used for pose prediction. |
| ~waypoint_tolerance | double | 0.2 | Distance tolerance for reaching the waypoint. |
| ~goal_tolerance | double | 0.15 | __unused?__ |
| ~l | double | 0.38 |  |
| ~steer_slow_threshold | double | 0.25 | Velocity is reduced, if the steering angle is grater than this value. |
| ~max_distance_to_path | double | 0.3 | Path execution is aborted, if the robot moves more than this distance away from the current path segment. |
| ~min_velocity | float | 0.4 | Minimal velocity. The robot will never drive slower than this value, even if lower velocities are requested. This is necessary, as the outdoor buggies cant cope with velocities below about 0.3-0.4 |
| ~max_velocity | float | 2.0 | Maximal velocity. If higher velocity is set, it is reduced to this max. value. |
| ~collision_box_width | float | 0.5 | Width of the collision box used for obstacle avoidance. The robot will stop, if there is an object within this box. |
| ~collision_box_min_length | float | 0.3 | Minimal length of the collision box used for obstacle avoidance. The robot will stop, if there is an object within this box. This is the length of the box, if the robot is driving with min_velocity. With increasing velocity, the box becomes longer. |
| ~collision_box_velocity_factor | float | | Factor, by which the length of the collision box is enlarged depending on the velocity. The length is calculated by the following formula: `length = min_length + factor * max(0, v - v_min)`. (Note that for `v <= v_min` the formula simplifies to `length = min_length`) |
| ~pid/ta | double | 0.03 | |
| ~pid/kp | double | 1.5 | |
| ~pid/ki | double | 0.001 | |
| ~pid/i_max | double | 0.0 | |
| ~pid/delta_max | double | 30.0 | |
| ~pid/e_max | double | 0.10 | |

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