In this final example we will be looking at a bipedal robot simulation as it moves through a quasi-static gait. We will need access to the project file `robot-walker-four` which, at this point, we are confident you can figure out how to import :)

Once the import completes, you should have a Robot Arm Four project in the package explorer. The files included in this project should be as follows:

1. `M2Robot.java` creates the physical model of the simulated robot.
2. `RobotWalkerFour.java` converts the simulated robot from `M2Robot` into an "inverse dynamics robot". As you may recall from our Example 2 description, an inverse dynamics robot represents the same robot as the simulated robot but offers a different set of features.
3. `RobotWalkerFourController.java` 
4. `RobotWlakerFourOptimizationSettings.java` contains all of the relevant parameters for configuring the optimization solver.
5. `RobotWalkerFourSimulation.java` uses the IHMC WBCC to implement a controller for achieving quasi-static walking using the `M2Robot` model. As always, this file sets up and starts the simulation environment.

Now, run the `RobotWalkerFourSimulation` class to obtain the following simulation:

![SCS-RobotWalkerFour](https://user-images.githubusercontent.com/44913703/82708108-1bb7e580-9c43-11ea-97d5-963cbde6b5dc.gif)

To make the robot to start walking, search for the variable `walk` in the Simulation Construction Set GUI and set it to 1.

Below is a basic list of how our whole body controller has been changed to support the walking algorithm simulation model. 

1. The state machine framework using `StateMachine`. This framework allows for the management of multiple sub-controllers.  In this example, these controllers may include: one for standing, one for transferring the robot weight from one leg to the other, and one for swinging the leg. Using transition conditions, the state machine switches automatically from one controller to the next as necessary.   
2. The geometry framework based on `ReferenceFrame`. This is a simple but powerful geometric tool, as it allows us to clearly define reference frames. As we saw before, one has its origin anchored to the center of mass of the robot, which simplifies things like defining a 3D point's coordinates in a given reference frame using `FramePoint3D`. The coordinates of this point can then be easily transformed such that the same point is expressed in a different frame, converted using `FramePoint3D.changeFrame(ReferenceFrame)`.
3. We use the command `PlaneContactStateCommand` to control which foot is going to supporting the robot weight at a given time.
4. And as indicated by the name, `CenterOfMassFeedbackControlCommand` controls the robot's center of mass position.

This walking controller is obviously far from being natural looking, dynamic, or robust, but its implementation is very simple and a great starting point for those interested in creating more complex controllers! 

Thanks for reading through this tutorial and exploring some of our work. The IHMC is always working on innovative projects in the robotics field, and if you enjoyed exploring this set of controllers, dig through our archive of open source software available here on github. 

If you are interested in using the IHMC Whole Body Controller Core we recommend looking at [Your Turn! Make a Project From Scratch using IHMC Open Source Software](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Your-Turn!-Make-a-Project-From-Scratch-using-IHMC-Open-Source-Software).

The IHMC Robotics Team