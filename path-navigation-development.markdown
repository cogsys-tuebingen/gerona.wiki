### Two cases of input
There are two cases how a new goal can be set:

1. Goal send by some high level control via actionlib (this is the regular way)
2. "Unexpected" path published on the path-topic. This should also be handled somehow.

#### Case 1: Goal send via actionlib
This is the regular way, how the path controller should be used. Some high level control sends a goal point via actionlib to path_control. path_control handles everything and reports back to high level control.

![Sequence Diagram Case 1](https://gitlab.cs.uni-tuebingen.de/files/note/5/navigation_highlevel_sd.png)

#### Case 2: Unexpected path published via topic
As path_control receives the path from path_planner on a regular topic, it is possible that some other node publishes a path on this topic. In this case path_control will receive the path although it is not in a running action process. The path is then handled as in case 1 but as there is no high level control, path_control will not report any feedback or results.

![Sequence Diagram Case 2](https://gitlab.cs.uni-tuebingen.de/files/note/6/navigation_unexpected_path_sd.png)

Some questions that occur in this case:

* Paths of this case should also be executed with abort-mode (stop if path is not drivable; no replanning)?!
* If an unexpected path is received while there is a running action, do not abort the action, but drop the path (case 1 has priority).
* What shall be done if high level sends an goal while an unexpected path is executed? -> abort execution, case 1 has always priority.