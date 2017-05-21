## Description
This is the controller of the whole process and the interface to the user. The user can communicate only with path_control without sending any messages directly to [path_planner](path-planner) or [path_follower](path-follower).

## Usage

To make the robot drive to some goal point, you have to send this goal via the ROS [action](http://wiki.ros.org/actionlib) interface to the `path_follower_node`.

 1. Make sure, all necessary nodes are running (see [Quick Start Guide](https://gitlab.cs.uni-tuebingen.de/apps/navigation/wikis/home#quick-start)).
 2. Connect to the "navigate_to_goal" action server (see [ROS wiki](http://wiki.ros.org/actionlib) for more information on the actionlib)
 3. Send the goal pose to the action server.

Everything else is handled automatically by the `path_control_node`, that is the goal is forwarded to the [path planner](path-planner) and the resulting plan is sent to the [follower](path-follower). During the whole process, feedback messages are sent back via the action interface, informing about the current status and things like observed obstacles.


## Parameters
| Name | Type | Default | Description |
| -------- | -------- | ---------- | ---------------- |
| ~num_replan_attempts | int | 5 | Max. number of replaning attempts, when FAILURE_MODE_REPLAN is used (otherwise this parameter is meaningless). |

## Actions
Sets up action server "navigate_to_goal" to receive goals from high level nodes and send actions to the servers "plan_path" ([path planner](path-planner)) and "follow_path" ([path follower](path-follower)).

### The navigate_to_goal action server
Send an action to this server to make the robot drive to the desired goal.
See [path-msgs](path-msgs) for more details.


## Topics
### publishes
| Name | Type | Description |
| -------- | -------- | ---------------- |
| move_base_simple/accepted_goal | geometry_msgs/PoseStamped | The current goal pose when using the planner in _POSE_ mode. |
| speech | std_msgs/String | Status messages for speech synthesiser. |