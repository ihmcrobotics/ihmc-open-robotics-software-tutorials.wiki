The next technique we're going to explore is how to use the Whole-Body Controller Core (WBCC) for task space control of the arm end effector.

First, follow the same steps as before to import the `robot-arm-three` project in to our workspace (File > Import; Existing Gradle Project):

![robotarmthree](https://user-images.githubusercontent.com/44913703/82708039-f1662800-9c42-11ea-9620-f9909428e70f.png)

Once the import completes, you should have a Robot Arm Three project in the package explorer. If you launch the `RobotArmThreeSimulation.java` class (Right Click -> Run As -> Java Application), you should see a familiar SCS simulation. However, if you press the Simulate button ![SimulateButton](images/SCS-SimulateButton.png) you should see a different simulation from before: The robot arm will trace a trajectory through task space as animated in the simulation GUI:

![7DoFArmThree](https://raw.githubusercontent.com/wiki/ihmcrobotics/dynamic-walking-tutorial-2018/images/SCS-7DoFArmThree.gif)

We are reusing the model and optimization parameters from the previous exercise (the build files establish a link between the previous project and the current one). There is a new Simulation entrypoint (`RobotArmThreeSimulation`) that we've already explored, but the major differences are found in the Controller (`RobotArmThreeController.java`)

The major difference is the usage of the `SpatialFeedbackControlCommand` which we use to define feedback control goals for a given rigid body (in this case, the arm's end effector) in task-space rather than defining a collection of joint space goals.

Once again, the control mode for the WBCC is defined in `RobotArmThreeSimulation` and can be changed to test the different modes.

In addition to now formulating an objective for the end-effector instead of the joints, note that we use the additional command: `PrivilegedConfigurationCommand`. This command triggers an extra feature of the WBCC that can exploit the redundancy of a robot. It could, for example, 'attract' the joints towards the middle of the robot's range of motion range while the end-effector objective is still held as the highest priority. In other words, by using the `PrivilegedConfigurationCommand` you can provide the WBCC with a preferred robot joint configuration that is then added as a secondary objective which is optimized for without disturbing the main objectives.


This example also highlights a feature of SCS: the `YoGraphic`. These `YoGraphic`s can be used to dynamically display and update 3D graphics in the simulation's 3D view, which can be extremely useful in providing intuitive feedback while debugging a complicated controller. It is used here to display the trajectory that the robot is tracking and the coordinate system oriented to the end-effector.


When you're ready, let's keep going with the next and final example [Example 5: The Robot Walker](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-5:-The-Robot-Walker).
