## Description

Gets the path from path_control via [action](http://wiki.ros.org/actionlib). Controls the robot to follow this path and report back to path_control.

## Parameters
As the list is quite long, it has been moved to a [separate page](path-follower-parameters).

## Actions
Sets up action server "follow_path" which receives paths from the [controller](path_control).

## Topics
### subscribes
| Name | Type | Description |
| -------- | -------- | ---------------- |
| /odom | nav_msgs::Odometry | Odometry |
| /obstacle_cloud | ObstacleCloud (pcl::PointCloud, see path_follower/utils)) | Point cloud where each point represents an obstacle (e.g. from a laser scan). Can be seen as a "sparse map" and is used for obstacle avoidance. |

### publishes
| Name | Type | Description |
| -------- | -------- | ---------------- |
| /cmd_vel | geometry_msgs::Twist | |


## Obstacle Detection

**This is out-dated!**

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