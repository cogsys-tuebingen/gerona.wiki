## Goal
A bundle of packages that provides functionality for path-based navigation. Input is only a map and a goal point on this map. Path planning and execution of the resulting path is done internally.

## Structure
Four separate packages:
1. **path_control** - Gets goal from high level control and handles everything.
2. **path_planner** - Plans a path to the goal, using a given map.
3. **path_follower** - Gets the path and controls the robot to follow it.
4. **path_msgs** - Contains all the messages needed in this bundle

