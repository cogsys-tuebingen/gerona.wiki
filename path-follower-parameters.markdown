# Path Follower Parameters

Common parameters for the Path Follower package are listed here.

| Name | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| ~abort_if_obstacle_ahead      | bool  | 0     | If set to true, path execution is aborted, if an obstacle is detected on front of the robot. If false, the robot will stop, but not abort (the obstacle might move away). |
| ~collision_avoider    | string        |       | Defines, which collisison avoider is used. |
| ~coursepredictor/buffer_size  | int   | 5     | Number of last positions that are kept in the buffer. |
| ~coursepredictor/update_interval      | double        | 0.1   | Update interval (in sec) of the course prediction. |
| ~goal_tolerance       | double        | 0.15  |  |
| ~max_velocity | double        | 2     | Maximum velocity (to prevent the high level control from running amok). |
| ~min_velocity | double        | 0.4   | Minimum speed of the robot (needed, as the outdoor buggys can't handle velocities below about 0.3). |
| ~odom_frame   | string        | odom  | Name of the odometry frame. |
| ~robot_frame  | string        | base_link     | Name of the robot frame. |
| ~steer_slow_threshold | double        | 0.25  | Robot slows down, when steering angle exceeds this threshold. May not be supported by all robot controllers. |
| ~supervisor/distance_to_path/max_dist | double        | 10    | Maximum distance the robot is allowed to depart from the path. If this threshold is exceeded, the distance_to_path superv will abort. |
| ~supervisor/use_distance_to_path      | bool  | 0     | Set to `true` to activate supervisor _distance to path_. |
| ~supervisor/use_path_lookout  | bool  | 0     | Set to `true` to activate supervisor _path lookout_ (check if there are obstacles somewhere on the path ahead of the robot). |
| ~supervisor/use_waypoint_timeout      | bool  | 0     | Set to `true` to activate supervisor _waypoint timeout_. |
| ~supervisor/waypoint_timeout/time     | double        | 30    | If the robot needs more than this time (in seconds), supervisor WaypointTimeout will stop the path execution. |
| ~waypoint_tolerance   | double        | 0.2   |  |
| ~world_frame  | string        | map   | Name of the world frame. |



