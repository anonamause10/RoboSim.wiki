# Documentation

## How to set up a script

```python
from robosim3d import Robot
import time
robot = Robot()
while(not robot.connected):
    robot.wait()
while(not robot.started):
    robot.wait()

#Actual script goes here

robot.stop()
```

A script should always be set up like this. The first two lines import needed modules, like the robot class to control the robot and the time module to be able to wait for certain amounts of time. The first while loop waits for a connection to be established, and the second one waits for you to hit the "Start Script" button in the RoboSim app. After this, you write what you want the robot to do, and after that, call the stop method to properly stop the program. Whenever you use a while loop, you MUST use the robot.wait() function inside of it, which is needed to handle errors and stop the program properly in case the connection between the script and the RoboSim app gets broken.

## Robot class
The robot class is what allows the script that you write to interact with the RoboSim app. Here are the methods to interact with it.

`Robot()` This method will create a robot object, which can interact with the RoboSim app.

`setMaxForwardVel()` This method sets the maximum possible forward/backwards velocity of the robot, in units per second.

`setMaxSideVel()` This method sets the maximum possible left/right velocity of the robot, in units per second.

`setMaxTurnVel()` This method sets the maximum possible turning velocity of the robot, in degrees per second.

`getMaxForwardVel()` This method returns the maximum possible forward/backwards velocity of the robot, in units per second.

`getMaxSideVel()` This method returns the maximum possible left/right velocity of the robot, in units per second.

`getMaxTurnVel()` This method returns the maximum possible turning velocity of the robot, in degrees per second.

`setForwardVel()` This method sets the forward/backwards velocity of the robot, as a fraction of the maximum possible forwardVel. For example, if set to 0.5, the robot will move at half its maximum speed forward, and if set to -1, the robot will move at its maximum speed backwards. Setting this value to 0 stops the robot.

`setSideVel()` This method sets the left/right velocity of the robot as a fraction of the maximum possible sideVel, just like setForwardVel()

`setTurnVel()` This method sets the turn velocity of the robot as a fraction of the maximum possible turnVel, just like setForwardVel(). A positive value will turn to the right, where a negative value will turn to the left.

`getForwardVel()` This method returns the forward/backwards velocity of the robot, in units per second. If the maximum forward velocity was set to 5, and you used setForwardVel(0.5), this method will return 2.5.

`getSideVel()` This method returns the left/right velocity of the robot, in units per second.

`getTurnVel()` This method returns the turning velocity of the robot, in degrees per second.

`getTrueVel()` This method returns a tuple (X,Y,Z) representing the true velocity vector of the robot. X and Z are the horizontal and forward/back axes, respectively, and Y is vertical.

`getTrueAngularVelocity()` This method returns the true angular velocity of the robot relative to the vector pointing straight up from the robot. A positive value would be turning to the right, with a negative value turning to the left.

`getGyroAngle()` This method returns the angle between the robot's forward direction when the game is first opened and the robot's current forward direction. Keep in mind, the initial forward position is 0, but if you turn 1 degree to the left, the value 359 will be returned, as the value of 0 when concerning degrees is at the same position on a circle as 360, and this is the wraparound point.

`getForwardDist()` This method will shoot a ray from the distance sensor of the robot(small box on its underside) straight in the robots forward direction, until it hits something. It will then return the distance that the ray traveled, effectively giving you the distance from the center of the robot to whatever is in front of it. If the ray never hits anything, meaning nothing is in front of the robot(this won't happen unless the robot is tilted somehow) it will return a value of 0.

`getLeftDist()` This method will do the same thing as `getForwardDist()`, just towards the left of the robot.

`getRightDist()` This method will do the same thing as `getForwardDist()`, just towards the right of the robot.

`getBackDist()` This method will do the same thing as `getForwardDist()`, just towards the back of the robot.

`wait()` This method effectively does nothing, but is needed inside any while loops in order to properly stop the program in case the connection between the script and the RoboSim app gets broken.

`stop()` This method stops the connection between the script and RoboSim app.


