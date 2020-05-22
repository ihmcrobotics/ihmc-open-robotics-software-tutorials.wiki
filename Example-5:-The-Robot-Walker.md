In this final example we will be looking at a bipedal robot simulation as it moves through a quasi-static gait. We will need access to the project file `robot-walker-four` which, at this point, we are confident you can figure out how to import ;)

Once the project is imported, run the `RobotWalkerFourSimulation` class to obtain the following simulation:

![SCS-RobotWalkerFour](https://user-images.githubusercontent.com/44913703/82708108-1bb7e580-9c43-11ea-97d5-963cbde6b5dc.gif)

To make the robot to start walking, search for the variable `walk` in the Simulation Construction Set GUI and set it to 1.

Below is a basic list of how our whole body controller has been changed to support the walking algorithm simulation model. 

1. The state machine framework using `StateMachine`. This framework allows for the management of multiple sub-controllers.  In this example, these controllers may include: one for standing, one for transferring the robot weight from one leg to the other, and one for swinging the leg. Using transition conditions, the state machine switches automatically from one controller to the next as necessary.   
2. The geometry framework based on `ReferenceFrame`. This is a simple but powerful geometric tool, as it allows us to clearly define reference frames. As we saw before, one has its origin anchored to the center of mass of the robot, which simplifies things like defining a 3D point's coordinates in a given reference frame using `FramePoint3D`. The coordinates of this point can then be easily transformed such that the same point is expressed in a different frame, converted using `FramePoint3D.changeFrame(ReferenceFrame)`.
3. We use the command `PlaneContactStateCommand` to control which foot is going to supporting the robot weight at a given time.
4. And as indicated by the name, `CenterOfMassFeedbackControlCommand` controls the robot's center of mass position.

This walking controller is obviously far from being natural looking, dynamic, or robust, but its implementation is very simple and a great starting point for those interested in creating more complex controllers! 

Thanks for reading through this tutorial and exploring some of our work. The IHMC is always working on innovative projects in the robotics field, and if you enjoyed exploring this set of controllers, dig through our archive of open source software available here on github. 

In addition to providing these control frameworks, the IHMC Whole-Body Controller Core also comes with a set of feedback controllers that are available independently from the active control mode. PID controllers allow for controlling the robot joints directly using `JointspaceFeedbackController`, or control the robot end-effector in taskspace using `OrientationFeedbackController`/`PointFeedbackController`/`SpatialFeedbackController`. It also allows for controlling the robot's center of mass using `CenterOfMassFeedBackController`. In the simulation we are about to observe, the robot is controlled by using a `JointspaceFeedbackCommand` which triggers a set of `JointspaceFeedbackController`s.


If you are interested in using the IHMC Whole Body Controller Core we recommend looking at the [What's Next?](https://github.com/ihmcrobotics/dynamic-walking-tutorial-2018/wiki/What's-Next%3F-Making-a-Project-from-Scratch-and-Depending-on-IHMC-Software) wiki page.

The IHMC Robotics Team