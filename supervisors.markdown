What is a Supervisor?
=====================

Supervisors are called before the robot controller in the execution loop. They watch over the robot while it drives along the path and fire an alert, if there is something wrong (e.g. some timeout expired). Such an alert will cause immediate abortion of the current path and send an stop command to the robot.

Currently implemented Supervisors:
* **WaypointTimeout:** Stops the robot, if the time needed to reach the next waypoint on the path exceeds a defined limit. This is only applicable with robot controllers that go stepwise from waypoint to waypoint!
* **DistanceToPath:** Stops the robot, if it moves too far away from the desired path (e.g. due to bad controlling)
* **[PathLookout](Supervisor-PathLookout):** Stops the robot, if there is an obstacle on the path somewhere ahead of the robot. This gives the opportunity to early discard the current path and replan.

Supervisors are not allowed to change the state of the robot and have no access to other modules. All information the need is passed to them in a `Supervisor::State` object.