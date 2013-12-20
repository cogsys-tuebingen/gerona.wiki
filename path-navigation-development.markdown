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

**Note:** There is a little change to this sequence diagram in the actual implementation: As the controller itself makes (at least at the current state) no use of the feedback, it does not subscribe for it. Thus the follower only sends the final result.

Some questions that occur in this case:

* Paths of this case should also be executed with abort-mode (stop if path is not drivable; no replanning)?!
* If an unexpected path is received while there is a running action, do not abort the action, but drop the path (case 1 has priority).
* What shall be done if high level sends an goal while an unexpected path is executed? -> abort execution, case 1 has always priority.

### Some notes

#### Multiple Clients
First, I intended to design the controller in a way that it can handle new goals, aborting the current one, that are send from another client (mainly to cover the case when the client crashes and restarts for some reason). There were some problems with that and I do not yet completely understand what actionlib is doing in this case.
This are my observations so far: Suppose there are two clients A and B. A sends a goal to the server, which starts to execute this goal. If A sends another goal before the first goal is done, this first goal is automatically preempted, so both isPreemptRequested() and isNewGoalAvailable(). There is no need to explicitly check for new goals, as the preempt will abort the callback and then the new goal is automatically started (It would be possible to accept the new goal without aborting the execution of the current callback (thus, simply "changing" the goal), but this is not necessary here).
Unclear is the case if B sends a goal while the server sill executes A's goal. It seemed that there is no automatic preemption (isNewGoalAvailable() = true, but isPreemptRequested() = false), but after the fix of an other problem (see below) it is working now nonetheless.
So it seems that everything is fine now. (Anyway the case of two clients should not happen in practice, as there might be other problems)

There was an error with the server's state-machine ( _ERROR: To transition to a succeeded state, the goal must be in a preempting or active state, it is currently in state: 2_ ) of which I though it was caused by the multiple clients. The real problem, however, was that the two actions (highlevel to control / control to follower) where not properly coordinated. **It is very important that the follow_path action is finished, before the navigate_to_goal action finishes.**