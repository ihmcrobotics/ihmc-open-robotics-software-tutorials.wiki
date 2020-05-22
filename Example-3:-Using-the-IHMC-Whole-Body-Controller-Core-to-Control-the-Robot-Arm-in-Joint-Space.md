Now that we are familiar with the SCS, we can introduce the IHMC whole-body Controller Core (WBCC), and replicate the same feedback control concepts using the IHMC WBCC. As in the `robot-arm-one` example, we will use the same 7-DoF robot arm which is now controlled using the IHMC WBCC to track the same sine wave trajectories for the shoulder yaw and elbow pitch. This example highlights the protocol for setting the controller core and the possibility to run it with 3 different modes: 

1. **Inverse Dynamics**: Given desired accelerations and contact states, the controller core can compute desired joint torques. A QP solver is shaped to reconcile these objectives and to output the 'optimal' joint accelerations and external wrenches. This can then be consumed by an inverse dynamics calculator, converting to desired joint effort. This is the framework that we use on the humanoid robots: Atlas and Valkyrie.
2. **Inverse Kinematics**: Given desired velocities, the controller cor4e can integrate these velocities to output both desired joint velocities and positions. As with the Inverse Dynamics, a QP solver is shaped to reconcile these objectives and output desired joint velocities. An integrator is also available which uses the desired velocities to calculate the desired joint positions. We use this framework in our whole-body inverse kinematics solver and our whole-body trajectory planner.
3. **Virtual Model Control**: This control mode generalizes the "Jacobian transpose" control approach. Desired joint torques, desired end-effector virtual forces/torques, desired rate of change of momentum, and rigid-body parameters can be formulated as objectives. A QP solver is used to optimize the ground force distribution among the supporting bodies and outputs desired joint effort. We use this control framework in our locomotion controller for quadrupedal robots.

Even though this example applies the controller core on a simple system, the procedure for controlling a much more complicated robot system remains extremely similar. 

Let's go ahead and import the project. Follow the same project import steps from before to import the `robot-arm-two` project into our workspace (File > Import; Existing Gradle Project):

![ImportPopup4](https://user-images.githubusercontent.com/44913703/82695422-ac35fc00-9c2a-11ea-9d19-4e8f786b4e83.png)

Once the import completes, you should see a Robot Arm Two project in the package explorer. Here is the set of classes you should see in this project:
1. `RobotArmTwo.java` reuses the physical model from `RobotArmOne`, but now includes an additional representation of the robot: "inverse dynamics robot model" that is used by the IHMC WBCC. The variable `inverseDynamicsRobot` of type `InverseDynamicsJointsFromSCSRobotGenerator` is a generation tool used by the controller core that can convert the simulated robot into an "inverse dynamics robot", which represents the same robot but offers a different set of features. a `SCSToInverseDynamicsJointMap jointMap` is used to retrieve the joints in the inverse dynamics robot given a joint from the simulated robot. 
2. `RobotArmTwoOptimizationSettings.java` contains all of the relevant parameters for configuring the optimization solver.
3. `RobotArmTwoSimulation.java` sets up and starts the simulation environment. The `controlMode` variable of type `WholeBodyControllerCoreMode` in this class allows for the switching between the three control frameworks highlighted above (inverse dynamics, inverse kinematics, and virtual model).
4. `RobotArmTwoController.java` defines a feedback controller similar to the previous example, but this time using the controller core.

In addition to providing these control frameworks, the IHMC Whole-Body Controller Core also comes with a set of feedback controllers that are available independently from the active control mode. PID controllers allow for controlling the robot joints directly using `JointspaceFeedbackController`, or control the robot end-effector in taskspace using `OrientationFeedbackController`/`PointFeedbackController`/`SpatialFeedbackController`. It also allows for controlling the robot's center of mass using `CenterOfMassFeedBackController`. 

In the simulation we are about to observe, the robot is controlled by using a `JointspaceFeedbackCommand` which triggers a set of `JointspaceFeedbackController`s.


Now let's run the simulation. Launch the `RobotArmTwoSimulation.java` class (Right Click -> Run As -> Java Application)to enter the SCS simulation. If you press the Simulate button, ![SimulateButton](https://github.com/ihmcrobotics/dynamic-walking-tutorial-2018/wiki/images/SCS-SimulateButton.png) you should more or less see the same view as in the previous simulation:

![7DoFArmOne](https://github.com/ihmcrobotics/dynamic-walking-tutorial-2018/wiki/images/SCS-7DoFArmTwo.gif)

As part of a user-friendly feedback process, the WBCC creates tons of `YoVariable`s that are available via the Simulation Construction Set GUI. `YoVariable`s act just like regular variables, such as boolean and double but are called YoBoolean and YoDouble, but the real difference is that they can be monitored in SCS, allowing for the tracking of individual objectives and thus ensuring that every stage inside the controller core is behaving as expected. As an example, let's observe the tracking of the elbow pitch joint. For this, add a new graph. Search for the elbow pitch desired position variable: `desiredPositionElbowPitch` and drag it to the new graph, then do the same with the variable `q_elbowPitch` which represents the current joint position. The same variables are available for monitoring the joint velocity tracking: `desiredVelocityElbowPitch` and `qd_elbowPitch`.

Feel free to study the code and play with the Simulation Construction Set GUI. When you are ready, let's go on with the next example that introduces how to achieve an objective in taskspace [Example 4: Using the IHMC Whole Body Controller Core to Control the Robot Arm in Task Space](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-4:-Using-the-IHMC-Whole-Body-Controller-Core-to-Control-the-Robot-Arm-in-Task-Space).


