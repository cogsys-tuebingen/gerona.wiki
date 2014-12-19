## What is a Supervisor?

Supervisors are called before the robot controller in the execution loop. They watch over the robot while it drives along the path and fire an alert, if there is something wrong (e.g. some timeout expired). Such an alert will cause immediate abortion of the current path and send an stop command to the robot.

Currently implemented Supervisors:
* **WaypointTimeout:** Stops the robot, if the time needed to reach the next waypoint on the path exceeds a defined limit. This is only applicable with robot controllers that go stepwise from waypoint to waypoint!
* **DistanceToPath:** Stops the robot, if it moves too far away from the desired path (e.g. due to bad controlling)
* **[PathLookout](Supervisor-PathLookout):** Stops the robot, if there is an obstacle on the path somewhere ahead of the robot. This gives the opportunity to early discard the current path and replan.

Supervisors are not allowed to change the state of the robot and have no access to other modules. All information the need is passed to them in a `Supervisor::State` object.

## Supervisor Chain

Supervisors are not called directly but via the `SupervisorChain`. This allows the use of multiple supervisors at once. The supervisors in the chain are called in the order they were added. To stop the robot it is sufficient if one supervisor in the chain fires an alert. The process is aborted immediately in this case, so remaining supervisors are not called anymore.

### Add Supervisor to Chain
To add a new supervisor to the chain simply use the method `addSupervisor` of `SupervisorChain`. It is good practice to add an _use_xy_-parameter for the supervisor so it can easily be activated or deactivated as needed:

    if (opt_.use_path_lookout()) {
        supervisors_.addSupervisor( Supervisor::Ptr(new PathLookout) );
    }