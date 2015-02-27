What is a Robot Controller?
---------------------------

The _robot controller_ encapsulates the kinematic model of the robot (Ackermann, omnidirectional drive, differential drive, ...) and the controlling algorithm, that makes the robot drive on the desired path (PID controller, "OrthExp" controller, ...). Those two parts are combined in one module, as the variables controlled by the controller can heavily depend on the kinematic model of the robot.

The controller basically takes care of the following tasks:

 * Compute a _unified move command_ (see below)
 * Convert the unified command to a model specific command and publishes it on the appropriate
  topic (e.g. a `geometry_msgs::Twist` on /cmd_vel)
 * Provide a "emergency break" functionality that allows other modules to immediately stop the robot, for example if an obstacle was detected.

In the common process cycle, first the controller is asked to compute a new move command. This command is passed to the [obstacle avoider](Obstacle-Avoider), who may modify it to avoid collisions. Finally the (maybe modified) command is passed back to the controller who converts it to a ROS message and publishes it.


The Unified Move Command
------------------------

The move command is stored in a unified format, defined by the class `MoveCommand`. It contains desired direction and velocity, as well rotation (if supported), without defining any model specific variables. Thus the move command can be processed outside of the controller by the [obstacle avoider](Obstacle-Avoider) without knowledge about the used controller, allowing us to define model/controller-independent obstacle avoiders and exchange them easily.


Implement new Controllers
-------------------------

To implement a new controller, create class that inherits from `RobotController`. The interface itself is not yet finished and may change a little in the near future (especially the methods concerning the behaviour system are likely to be removed).

### Naming Convention

The name of the class should satisfy the following template:     

    RobotController_{KinematicModel}_{ControllerType}
    
For example the PID controller for car-like robots (Ackermann drive) is called `RobotController_Ackermann_PID`.

### The Interface

There are three abstract methods, each controller has to implement, one for each of the three tasks listed above:

 * `virtual MoveControllStatus computeMoveCommand(MoveCommand* cmd)` 
   Checks if the goal is reached and computes a new move command, returned via the output parameter `cmd`. The returned status can be one of `MC_OKAY, MC_REACHED_GOAL, MC_ERROR`, where MC_OKAY states, that the robot is still driving, while the other two mean, that the driving is finished, either because the goal is reached or because there was some error.
 * `virtual void publishMoveCommand(const MoveCommand &cmd) const` 
   Takes a move command, converts it to a ROS message and publishes it. Use the publisher stored in `RobotController::cmd_pub_` for publishing. Overwrite `initPublisher()` if the default publisher does not fit for your controller (see below).
 * `virtual void stopMotion()` 
   Immediately publishes a appropriate command to the robot, that stops any movement. Make sure, that the stop command is really published right away from within this method and not only queued  until the next control cycle.
   
Further, there are some optional methods that can be implemented, if needed:

 * `virtual void initPublisher(ros::Publisher* pub) const`:
    Initializes the publisher to send `geometry_msgs::Twist` messages to _/cmd_vel_. Overwrite this method, if you need an other message type and/or topic.
 * `virtual bool isOmnidirectional()`: should return true, if the kinematic model allows omnidirectional movement (defaults to false).
 * `virtual void start()`: is called when the execution of a new path is started. Can be used for initialization stuff.
 * `virtual void reset()`: is called at several points, if new path is set or movement is aborted.
 * Several methods concerning the behaviour system. Those methods are likely to be removed from the general controller interface in the future.
 
### Integrate the Controller

Once the controller class is implemented, it has to be integrated into the framework. To achieve this, open the file `src/pathfollower.cpp`. There are two things, you have to edit in this file:

 1. Add your controller to the includes
 2. Search for the line
 
        // Choose robot controller
        
    in the constructor of the class `PathFollower` and add your controller in the following `if`-block.
    
**Example:** Assume, you implemented a new controller for Ackermann robots and you have called it _ackermann_awesome_:

    
    #include <path_follower/legacy/robotcontroller_ackermann_pid.h>
    #include <path_follower/controller/robotcontroller_ackermann_awesome.h>  // <-- add this
    
    ...
    
    // Choose robot controller
    if (opt_.controller() == "ackermann_pid") {
        ...
        controller_ = new RobotController_Ackermann_Pid(this);
    } else if (opt_.controller() == "ackermann_awesome") {                   // <-- add
        controller_ = new RobotController_Ackermann_Awesome(this);           // <-- this
    } else if ...
 
### Specialized Launch File

When you add a new controller, make also sure also to add a specialized launch file to the path_follower package, to run the follower with this controller. The file has to be named `follower_CONTROLLER_NAME.launch`. It has to start the path_follower_node and set at least the parameter `controller` to the name of your new controller. See the launch files of the existing controllers for examples.

Once the specialized launch file is set up, you can use the new controller by setting the environment variable `ROBOT_CONTROLLER` before running the navigation launch files. The launch file of your controller will then automatically be used.

Example:

    export ROBOT_CONTROLLER=ackermann_awesome
    roslaunch navigation_launch full.launch