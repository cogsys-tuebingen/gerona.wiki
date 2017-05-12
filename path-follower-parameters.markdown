# Path Follower Parameters

Todo: Needs to be revised. Some of the following parameters are belonging to the Ackermann_Pid robot controller and might be meaningless if other controller is used. Make separate tables for controller parameters.

| Name | Type | Default | Description |
| -------- | -------- | -------- | -------- |
~abort_if_obstacle_ahead	| 0	| If set to true, path execution is aborted, if an obstacle is detected on front of the robot. If false, the robot will stop, but not abort (the obstacle might move away).
~controller	| ackermann_pid	| Defines, which controller is used.
~coursepredictor/buffer_size	| 5	| Number of last positions that are kept in the buffer.
~coursepredictor/update_interval	| 0.1	| Update interval (in sec) of the course prediction.
~dead_time	| 0.1	| 
~goal_tolerance	| 0.15	| 
~l	| 0.38	| Not sure... distance between front and rear wheels?
~max_velocity	| 2	| Maximum velocity (to prevent the high level control from running amok).
~min_velocity	| 0.4	| Minimum speed of the robot (needed, as the outdoor buggys can't handle velocities below about 0.3).
~obstacle_avoider/collision_box/crit_length	| 0.3	| 
~obstacle_avoider/collision_box/max_length	| 1	| Maximum length of the collision box for obstacle avoidance.
~obstacle_avoider/collision_box/min_length	| 0.5	| Minimum length of the collision box for obstacle avoidance (grows with increasing velocity).
~obstacle_avoider/collision_box/velocity_factor	| 1	| This factor determines, how much the length of the box is increased, depending on the velocity.
~obstacle_avoider/collision_box/velocity_saturation	| -1	| The velocity for which the maximum length should be used. If set to a value < 0, the max. velocity is used.
~obstacle_avoider/collision_box/width	| 0.5	| Width of the collision box for obstacle avoidance.
~obstacle_avoider/use_collision_box	| 1	| Use the collision box obstacle avoider ('ObstacleDetector')
~obstacle_tracker/lost_lifetime	| 1	| Duration (in seconds) for which a lost obstacle is still tracked at its last known position.
~obstacle_tracker/max_dist	| 0.3	| Only match new observation with tracked obstacle, if the position change is less than this threshold.
~pid/delta_max	| 30	| Not used in current implementation...
~pid/e_max	| 0.1	| Not used in current implementation...
~pid/i_max	| 0	| Limit to the integral part of the PID controller.
~pid/ki	| 0.001	| Integral coefficient of the PID controller.
~pid/kp	| 1.5	| Proportional coefficient of the PID controller.
~pid/ta	| 0.03	| Update interval of the PID controller.
~robot_frame	| /base_link	| Name of the robot frame.
~steer_slow_threshold	| 0.25	| 
~supervisor/distance_to_path/max_dist	| 0.3	| Maximum distance the robot is allowed to depart from the path. If this threshold is exceeded, the distance_to_path superv will abort.
~supervisor/path_lookout/min_number_of_points	| 3	| Minimum number of points on one obstacle (smaller clusters are ignored).
~supervisor/path_lookout/obstacle_scale_distance	| 1	| 
~supervisor/path_lookout/obstacle_scale_lifetime	| 10	| 
~supervisor/path_lookout/path_width	| 0.5	| Width of the path in meters (should be at least the width of the robot).
~supervisor/path_lookout/scan_cluster_max_distance	| 0.5	| Maximum distance of a scan point to it's neighbour (in terms of scan angle), to combine them to the same cluster.
~supervisor/path_lookout/segment_step_size	| 5	| Number of segments that are merged together for speed up.
~supervisor/use_distance_to_path	| 1	| Set to `true` to activate supervisor _distance to path_.
~supervisor/use_path_lookout	| 1	| Set to `true` to activate supervisor _path lookout_ (check if there are obstacles somewhere on the path ahead of the robot).
~supervisor/use_waypoint_timeout	| 1	| Set to `true` to activate supervisor _waypoint timeout_.
~supervisor/waypoint_timeout/time	| 10	| If the robot needs more than this time (in seconds), supervisor WaypointTimeout will stop the path execution.
~waypoint_tolerance	| 0.2	| 
~world_frame	| /map	| Name of the world frame.

## Controller Parameters

[Kinematic HBZ](controller-parameters-kinematic-hbz)

* `input_scaling`: A controller using a certain mathematical scaling of the input in its derivation, hence the self-forged name "input-scaling". Except for the well-known implementation for car-like vehicles, we also offer a self-derived implementation for unicycles (tested on a differential and a skid-steered platform), and a self-derived implementation for bi-steerable vehicles.
      - References:
        1. De Luca, Alessandro, Giuseppe Oriolo, and Claude Samson. "Feedback control of a nonholonomic car-like robot." Robot motion planning and control. Springer Berlin Heidelberg, 1998. 171-253.
* `pure_pursuit`: The well known pure pursuit controller. The implementation variety is the same as for the input-scaling controller.
  - References:
    1. Coulter, R. Craig. Implementation of the pure pursuit path tracking algorithm. No. CMU-RI-TR-92-01. CARNEGIE- MELLON UNIV PITTSBURGH PA ROBOTICS INST, 1992.
* `stanley`: The DARPA-Challenge-winning Stanley controller. We offer the standard implementation for car-like vehicles, as well as a self-derived implementation for bi-steerable vehicles.
  * References:
    1. Thrun, Sebastian, et al. "Stanley: The robot that won the DARPA Grand Challenge." Journal of field Robotics 23.9 (2006): 661-692.
    2. Snider, Jarrod M. "Automatic steering methods for autonomous automobile path tracking." Robotics Institute, Pittsburgh, PA, Tech. Rep. CMU-RITR-09-08 (2009).
* `orthexp`: A self-made controller from our department, based on the work of several colleagues.The algorithm is using an orthogonal projection and an exponential law for control, hence the name "orthogonal-exponential (orthexp)"
  - References:
    1. Goran Huskić, Sebastian Buck, and Andreas Zell. A simple and efficient path following algorithm for wheeled mobile robots. In Intelligent Autonomous Systems (IAS), The 14th International Conference on, Shanghai, CN, July 2016.
    2. Sebastian Buck, Richard Hanten, Goran Huskić, Gerald Rauscher, Alina Kloss, Jan Leininger, Eugen Ruff, Felix Widmaier, and Andreas Zell. Conclusions from an object-delivery robotic competition: Sick robot day 2014. In Advanced Robotics (ICAR), The 17th International Conference on, pages 137-143, Istanbul, TR, July 2015.
    3. Mojaev, A., Zell, A.: Tracking control and adaptive local navigation for nonholonomic mobile robot. In: Intelligent Autonomous Systems (IAS-8). pp. 521{528. IOS Press, Amsterdam, Netherlands (Mar 2004)


