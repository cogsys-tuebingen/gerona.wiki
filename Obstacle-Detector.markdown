Obstacle Detection via transformed collision box
================================================

The _ObstacleDetector_ interface implements a simple [obstacle avoider](Obstacle-Avoider) (OA) that checks a defined area directly in front of the robot for obstacles and stops the robot if there is one.

This is just a kind of emergency break. The robot will stop, but no attempt is made to drive around the robot. Therefore it can be seen as a basic fallback OA that is mostly model independet and can always be used, if there is no other, more sophisticated OA is available.

The idea behind the _ObstacleDetector_ is, do define an box in front of the robot that is transformed depending on the movement of the robot (look farther ahead when driving with higher speed, look more to the side when in curves, etc).
As good transformations can depend on the robot model, the basic `ObstacleDetector` class is abstract and thus can not be used directly. Instead, there are implementations for different robot models (currently Ackermann and omnidirectional drive).

The Parameters
--------------

A class that implements ObstacleDetector must implement a method

    virtual bool checkOnCloud(ObstacleCloud::ConstPtr obstacles,
                              float width,
                              float length,
                              float course_angle,
                              float curve_enlarge_factor)
                              
where the parameters have the following meaning:

 * obstacles: This is the obstacle cloud used for the detection
 * width: Width of the box
 * length: Length of the box
 * couse_angle: angular direction of movement, relative to the robots orientation
 * curve_enlarge_factor: Factor by which the box is enlarged to the side, when driving in curves (not used for omni-drive)


ObstacleDetectorPolygon
-----------------------

To simplify implementation for different collision boxes, there is a interface `ObstacleDetectorPolygon` that extends the original interface with a point-in-polygon-test for the obstacle detection. Classes that inherit `ObstacleDetectorPolygon` only have to define a arbitrary polygon which is then used as collision box.

The polygon is visualized in rviz via markers.