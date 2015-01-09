The Navigation Project
======================

This project contains a set of [ROS](ros.org) packages which provide a navigation suite, including path planning on a given map, controlling of the robot to follow this path and obstacle avoidance while driving.

The packages are build with the goal to get a modular, easily extensible framework, where new modules (e.g. kinematic model of a new robot, new obstacle avoidance algorithms, etc) can be added with minimal effort.


Usage
-----
__Note: this section is still in work and may be incomplete.__

The interface to use the navigation project from outside (e.g. from some high level control node) is completely provided by the _path_control_node_ of the [path_control](path-control) package.
The program that wants to move the robot should only communicate with this package and never send any data directly to path_planner or path_follower. path_control manages the communication between them and reports status changes to the high level node.

To use the navigation package make sure at least the following nodes are running:

 * _path_control_node_ of package [path_control](path-control)
 * _path_planner_node_ of package [path_planner](path-planner)
 * _path_follower_node_ of package [path_follower](path-follower)
 * some SLAM algorithm, that provides map and localization (not included in this project)
 
While not absolutely required, it is strongly recommended to provide a obstacle point cloud for collision avoidance. The simplest way is to use the _scan2cloud_ package of this project that converts laser scans to point clouds, but you can use custom nodes to integrate data of other sources (3D sensors, camera, ...).

All the high level node has to do then, is to set up a `SimpleActionClient` (see [ROS actionlib](http://wiki.ros.org/actionlib) and connect to the "navigate_to_goal" action server provided by _path_control_node_.
Once the client is set up, goal poses can be send to the path controller. Planning a path to this goal and controlling the robot is all done internally. The high level node is, however, informed of any relevant events via the action feedback messages.

The package [path_control](path-control) contains a node _highlevel_dummy_node_ that can be used as a simple example of how to use the navigation packages (the node receives goal poses on the topic _/rviz_goal_ and sends them to path_control using the action interface).

The following graphic shows the connection between the different nodes. Blue nodes are contained in the navigation project, green and grey nodes have to be provided by the user.

![navigation_package](https://gitlab.cs.uni-tuebingen.de/uploads/apps/navigation/98c91d194c/navigation_package.png)

TODO: This section could more be explicit with examples, topic names, etc


Packages
--------

The main work is done in the packages path_control, path_planner and path_follower. The other packages mostly provide some useful helper nodes.

* [path_control](path-control): Controller of the whole process. External nodes should only communicate with path_control and never send anything directly to the planner or follower.
* [path_planner](path-planner): Plans the path on a given map.
* [path_follower](path-follower): Controls the robot to drive on the path and tries to avoid obstacles while doing so.
* [path_msgs](path-msgs): Bundles all message types used by the other packages.
* navigation_launch: Bundles several launch files
* costmap: A simple costmap generator.
* roimap: Get a region of interest defined by the boundaries of a known area.
* scan2cloud: Convert laser scans to point cloud, so it can be used as ObstacleCloud for the [obstacle avoider](Obstacle-Avoider). If present, scans of front and back laser are combined into one cloud.



Miscellaneous
------------
* [First draft of the project structure](path-navigation). __NOTE:__ This page is __outdated__ and things mentioned there may not be true anymore.
