## Description
This is the controller of the whole process. The high level controller (= any program that wants to move the robot) should communicate only with this node. High Level sends a goal point using an [action](http://wiki.ros.org/actionlib) to path_control, which handles path planning and execution.


## Parameters
| Name | Type | Default | Description |
| -------- | -------- | ---------- | ---------------- |
| ~num_replan_attempts | int | 5 | Max. number of replaning attempts, when FAILURE_MODE_REPLAN is used (otherwise this parameter is meaningless). |

## Actions
Sets up action server "navigate_to_goal" to receive goals from high level nodes and sends actions to server "follow_path" of [path follower](path_follower)

## Topics
### publishes
| Name | Type | Description |
| -------- | -------- | ---------------- |
| /speech | std_msgs::String | Status messages for speech synthesiser. |