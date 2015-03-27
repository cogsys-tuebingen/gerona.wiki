The Navigation Project
======================

This project contains a set of [ROS](ros.org) packages which provide a navigation suite, including path planning on a given map, controlling of the robot to follow this path and obstacle avoidance while driving.

The packages are build with the goal to get a modular, easily extensible framework, where new modules (e.g. kinematic model of a new robot, new obstacle avoidance algorithms, etc) can be added with minimal effort.

Quick Start
-----------

_This is only a really quick "quick start" guide. For more detailed explanations, see below._

### Send goals from some ROS node
To start the complete navigation project as well as nodes for SLAM and obstacle detection (using 2d laser), simply run

    roslaunch navigation_launch full.launch

Now everything is set up and your node can connect to the _navigate_to_goal_ [action server](http://wiki.ros.org/actionlib) and send goals.

### Set goals manually using Rviz
If you want to set goal poses manually using Rviz (e.g. for testing or demonstration purposes), run

    roslaunch navigation_launch rviz_controlled_full.launch
    
### Select robot controller/model
By default the PID controller for car-like robots is used (_ackermann_pid_). To change this, simply set the environment variable `ROBOT_CONTROLLER` with the name of the controller you want to use.
For example, to use the omni-drive orthexp controller:

    export ROBOT_CONTROLLER=omni_orthexp
    roslaunch navigation_launch full.launch
    

Usage
-----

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


### Launch Files

Each of the main packages has one launch file to start its node (with exception of path_follower, which has a separate launch file for each robot controller). Further there is a package _navigation_launch_ that contains several launch files for nodes that are not included in the navigation project (SLAM, laser filter, ...) as well as a few convenience launch files that simply include the launch files of the other packages to start all at once. The important once are:

 * **navigation.launch:** Starts only the core of the navigation project. The user has to make sure that external requirements (map, localization and obstacle point cloud) are provided by additional nodes
 * **full.lauch:** Starts `navigation.launch` as well as bunch of nodes which provide the external requirements. This gives you a complete setup and nothing more is needed to navigate the robot.
 * **rviz_controlled_full.launch:** Starts `full.launch` and the highlevel_dummy node of [path_control](path-control). The dummy receives goals from Rviz (set via the "2D Nav Goal" button)
   and passes them on to the _path_control_node_ using the action interface. Using this launch file is the fastest way to test the navigation process or do some presentation.

To change parameters, edit the launch file of corresponding package. For example to change the number of replan attempts, go to _/path_control/launch/path_control.launch_ and change the value in this file.

#### Select Robot Controller

The [path_follower](path-follower) package has a separate launch file for each robot controller, all following the name pattern `follower_CONTROLLER_NAME.launch` (e.g. follower_ackermann_pid.launch). **These launch files should, however, not be used directly**, but there is an general file `follower.launch` which will include the proper launch file, depending on the value of the environment variable `ROBOT_CONTROLLER`.

To select a controller, set `ROBOT_CONTROLLER` accordingly before running roslaunch. For example:

    export ROBOT_CONTROLLER=omni_orthexp
    roslaunch navigation_launch full.launch

This allows you to change the controller without having to modify any launchfile.

If `ROBOT_CONTROLLER` is not set, the controller _ackermann_pid_ is used as default.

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


Unit Tests
----------
There are some unit test (currently only for [path_follower](path-follower)). To run them, go to the root of your catkin workspace and run

    catkin_make run_tests


Miscellaneous
------------
* [First draft of the project structure](path-navigation). __NOTE:__ This page is __outdated__ and things mentioned there may not be true anymore.
