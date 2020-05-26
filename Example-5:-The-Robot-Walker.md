In this final example we will be looking at a bipedal robot simulation as it moves through a quasi-static gait. We will need access to the project file `robot-walker-four` which, at this point, we are confident you can figure out how to import :)

Once the import completes, you should have a Robot Arm Four project in the package explorer. The files included in this project should be as follows:

1. `M2Robot.java` creates the physical model of the simulated robot.
2. `RobotWalkerFour.java` converts the simulated robot from `M2Robot` into an "inverse dynamics robot". As you may recall from our Example 2 description, an inverse dynamics robot represents the same robot as the simulated robot but offers a different set of features.
3. `RobotWalkerFourOptimizationSettings.java` contains all of the relevant parameters for configuring the optimization solver.
4. `RobotWalkerFourSimulation.java` as always, sets up and starts the simulation environment.
5. `RobotWalkerFourController.java` implements a small controller that uses the IHMC WBCC to make the `M2Robot` achieve quasi-static walking. In this controller, we use an additional set of features with respect to the previous examples: `PlaneContactStateCommand` requests the controller core to use a rigid-body for supporting the body weight (controls which foot is going to support the robot weight at a given time), `CenterOfMassFeedbackControlCommand` controls the robot's center of mass position, `SpatialAccelerationCommand` directly controls the rigid-body acceleration, and `StateMachine` creates a state machine framework that manages the different possible states of the robot and sets transitions to go from one controller to another. In this example, there are 5 states different states the robot could be in:
- `STANDING`: double support phase (both legs are supporting the robot) that maintains the robot's standing position.
- `TRANSFER_TO_LEFT`: double support phase that moves the center of mass from the right foot to the left foot.
- `TRANSFER_TO_RIGHT`: double support phase that moves the center of mass from the left foot to the right foot.
- `LEFT_SUPPORT`: single support phase (only the left leg is supporting the robot) where the center of mass stays still while the right leg is swung to the desired footstep location.
- `RIGHT_SUPPORT`: single support phase (only the right leg is supporting the robot) where the center of mass stays still while the left leg is swung to the desired footstep location.

The transitions between states are displayed through the following diagram:

![newStateMachine](https://user-images.githubusercontent.com/44913703/82925090-e103c500-9f42-11ea-8dbb-3af387268769.png)

Notice how the simulation starts in the `STANDING` state. As soon as the variable `walk` is set to true in the simulation GUI, the state machine will leave the `STANDING` state and transition into the `TRANSFER_TO_LEFT` state, causing the robot to start walking. The transitions from that point forward all happen "automatically" in the code once the needed changes in the state are completed. When the current state becomes `RIGHT_SUPPORT`, the machine transitions back to the `TRANSFER_TO_LEFT` state in order to create the continuous walking motion.

Now would be a good time to examine the code to fully understand how the the overall project is working.

Now let's run the `RobotWalkerFourSimulation` class to obtain the following simulation:

![SCS-RobotWalkerFour](https://user-images.githubusercontent.com/44913703/82708108-1bb7e580-9c43-11ea-97d5-963cbde6b5dc.gif)

To make the robot to start walking, search for the variable `walk` in the Simulation Construction Set GUI and set it to 1. To follow the robot as it moves out of frame, use the "A", "D", "W", and "S" keys to move the frame left, move the frame right, zoom in to the frame, and zoom out of the frame respectively. To see the state transitions, look up `stateMachineCurrentState` and click on the variable. In the very bottom left of the SCS GUI, you should see the state name, and by monitoring the current state, you can see the transitions between states. 

![currentState](https://user-images.githubusercontent.com/44913703/82926768-48bb0f80-9f45-11ea-9f21-063b69ec2763.png)

This walking controller is obviously far from being natural looking, dynamic, or robust, but its implementation is very simple and a great starting point for those interested in creating more complex controllers! 

Thanks for reading through this tutorial and exploring some of our work. The IHMC is always working on innovative projects in the robotics field, and if you enjoyed exploring this set of controllers, dig through our archive of open source software available here on github. 

If you are interested in using the IHMC Whole Body Controller Core we recommend looking at [Your Turn! Make a Project From Scratch using IHMC Open Source Software](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Your-Turn!-Make-a-Project-From-Scratch-using-IHMC-Open-Source-Software).

The IHMC Robotics Team