This is the second and last example we will go through before introducing the IHMC whole-body controller core. The goal here, now that we have worked with the simulation environment SCS, is to introduce the basic concepts behind writing a robot controller. We will implement and manipulate a series of simple joint feedback controllers to control the joint positions of a 7-DoF (Degrees of Freedom) robot arm.

Let's import the `robot-arm-one` project in to our Eclipse workspace. This project is in the git repository that we already cloned, so we will be importing it in the same way we imported the `mobile-simulation` project.

File > Import... In the new window, select "existing Gradle Project":

![ImportPopupSnapshot1](images/Eclipse-ImportPopup1.png)

Then, for the "Project root directory" select the Browse option and find the "robot-arm-one" folder inside dynamic-walking-2018:

![ImportPopupSnapshot3](images/Eclipse-ImportPopup3.png)

After the import process is complete, you should have one new project in your Package Explorer: `robot-arm-one`. It contains the "meat" of this example. There are four Java files here:

1. `RobotArmOne.java`, which declares the `RobotArmOne` class. This class represents the physical model of the robot arm.
2. `RobotArmOneController.java`, which declares the feedback controller for the robot arm.
3. `RobotArmOneSimulation.java`, which declares the simulation entrypoint. This sets up an SCS instance to simulate the `RobotArmOne` model with the `RobotArmOneController` set up for feedback control.
4. `SevenDoFArmParameters.java`, which defines several physical parameters for the robot arm model, such as mass properties and kinematic information.

Similarly to how we ran the Mobile simulation, open the `RobotArmOneSimulation` class, right-click in the code editor, and go down to Run As > Java Application:

![RunAs2](images/Eclipse-RunAs2.png)

SCS should launch after a moment and present you with the simulation GUI. If you press the Simulate button  
![SimulateButton](images/SCS-SimulateButton.png),  
you should see something similar to this:

![7DoFArm1](images/SCS-7DoFArmOne.gif)

Unlike the previous example, we now have a controller class: `RobotArmOneController`, which implements the interface `RobotController`. This is where the controller is to be implemented. This controller illustrates how the `RobotConbtroller.doControl()` can be implemented to do Proportional-Derivative (PD) control on each joint separately. These PD controllers are used to get the shoulder yaw joint and the elbow pitch joint to follow two sine wave trajectories.

Feel free to play with some of the parameters. For example, the controller gain for the shoulder yaw joint can be modified on the fly. Click `New Graph` to create a graph in which we can plot both the desired and the actual shoulder yaw joint angle. Now, look for the variables `desiredPositionShoulderYaw` and `q_shoulderYaw` and drag them to the new plot. They both should describe a sine wave with the joint angle closely following the desired value. Next, look for the variable `kpShoulderYaw` and reduce it by a factor of `10`. You should see the tracking get worse as you decrease the gain. You can also change the value of `kdShoulderYaw`.

![PDTracking](images/SCS-7DoFArmOne_Tracking.png)

Once you're ready, let's move onto the next step which introduces the IHMC whole-body controller core [Step 4](https://github.com/ihmcrobotics/dynamic-walking-tutorial-2018/wiki/Step-4-Using-the-IHMC-Whole-Body-Controller-Core-to-Control-the-Robot-Arm-in-Joint-Space).