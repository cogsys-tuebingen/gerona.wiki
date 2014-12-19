**This page is outdated and has to be revised**

## Goal
A bundle of packages that provides functionality for path-based navigation. Input is only a map and a goal point on this map. Path planning and execution of the resulting path is done internally.

## Developement
There is a separate page for things concerning development: [Path Navigation Development](path-navigation-development)

## Structure
Four separate packages:
**path_control** - Gets goal from high level control and handles everything.
**path_planner** - Plans a path to the goal, using a given map.
**path_follower** - Gets the path and controls the robot to follow it.
**path_msgs** - Contains all the messages needed in this bundle

![image](https://gitlab.cs.uni-tuebingen.de/files/note/2/path-navigation_structure.png)

### path_control
This is the controller of the whole process. The high level controller (= any program that wants to move the robot) communicates only with this node. High Level sends a goal point using an [action](http://wiki.ros.org/actionlib) to path_control, which handles path planning and execution.
Together with the goal, a *mode* can be set, which defines how to handle unexpected obstacles:

 * abort: Stop moving, drop path and goal and report to High Level.
 * replan: Try to reach goal by creating a new path.
 * (wall following: Try to go round the obstacle and then resume following the current path.)

### path_planner
Gets the map via topic from High Level. If path_control gets a new goal, it is send via topic to path_planner which creates a path and sends this path back to path_control, again using a topic.
Use topics instead of a service, because goal and path can easily be displayed in Rviz then.

**This package is already existing.**

### path_follower
Gets the path from path_control via [action](http://wiki.ros.org/actionlib). Controls the robot to follow this path and report back to path_control.
Before driving, the path is checked with the map. If there is an obstacle on the path, report back to path_control, which will decide how to handle the obstacle, depending on the mode, set by High Level.

### path_msgs
Bundles all message definitions, needed by the packages listed above.