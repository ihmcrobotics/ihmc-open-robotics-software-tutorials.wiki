Before introducing the IHMC whole-body controller core, let's go through one more example. The goal here, now that we have worked with the simulation environment SCS, is to introduce the basic concepts behind writing a robot controller. We will implement and manipulate a series of simple joint feedback controllers to control the joint positions of a 7-DoF (Degrees of Freedom) robot arm. To understand a bit more about degrees of freedom and robot arm movement, I invite you to watch this [short video](https://www.youtube.com/watch?reload=9&v=EjvdpkX9fD8) on the topics. 

Now let's import the `robot-arm-one` project in to our Eclipse workspace. This project is in the git repository that we already cloned, so we will be importing it in the same way we imported the `mobile-simulation` project.

File > Import... In the new window, select "existing Gradle Project":

![Eclipse-ImportPopup1](https://user-images.githubusercontent.com/44913703/82707282-5fa9eb00-9c41-11ea-98af-b6f27c6e59c4.png)

Then, for the "Project root directory" select the Browse option and find the "robot-arm-one" folder inside ihmc-open-robotics-software-tutorials:

![ImportPopupSnapshot3](https://user-images.githubusercontent.com/44913703/82692900-244df300-9c26-11ea-864c-a39eee98aa67.png)

After the import process is complete, you should have one new project in your Package Explorer: `robot-arm-one`. It contains the "meat" of this example. There are four Java files here:

1. `RobotArmOne.java`, which declares the `RobotArmOne` class. This class represents the physical model of the robot arm, which has a fixed base and 7 degrees of freedom. It creates all the joints and then attaches the links between joints. 
2. `RobotArmOneController.java`, which declares the feedback controller for the robot arm. 
3. `RobotArmOneSimulation.java`, which declares the simulation entrypoint. This sets up an SCS instance to simulate the `RobotArmOne` model with the `RobotArmOneController` set up for feedback control.
4. `SevenDoFArmParameters.java`, which defines several physical parameters for the robot arm model, such as mass properties and kinematic information.

Again, for a more thorough explanation, I invite you to read through the code in the files. The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the controllers work, it would be good practice to read through the provided class files before or after running the simulations.

Similarly to how we ran the Mobile simulation, open the `RobotArmOneSimulation` class, right-click in the code editor, and go down to Run As > Java Application:

![Eclipse-RunAsRobotArmOne](https://user-images.githubusercontent.com/44913703/82707378-9253e380-9c41-11ea-803e-cb6158421381.png)

SCS should launch after a moment and present you with the simulation GUI. If you press the Simulate button  
![SCS-SimulateButton](https://user-images.githubusercontent.com/44913703/82707399-9bdd4b80-9c41-11ea-8b85-a7bb1614914c.png), you should see something similar to this:

![SCS-7DoFArmOne](https://user-images.githubusercontent.com/44913703/82707343-7e0fe680-9c41-11ea-8048-b07ed089cc43.gif)

Unlike the previous example, we now have a controller class: `RobotArmOneController`, which implements the interface `RobotController`, which controls the robot arm movement. The `RobotConbtroller.doControl()` method is called every simulation tick, which can be implemented to do Proportional-Derivative (PD) control on each joint separately to calculate the position, velocity, acceleration, and torque of each joint. In this example, these PD controllers are used to get the shoulder yaw joint and the elbow pitch joint to follow two sine wave trajectories.

Feel free to play with some of the parameters. For reference, the notation of variable is as follows: 

For the joint state: 
- q: position or angle of a joint
- qd or qDot: linear or angular velocity
- qdd: acceleration of the joint
- tau: torque at the joint

For PD control gains:
- k or kp: proportional gain (stiffness)
- b or kd: derivative gain (dampening)

Click `New Graph` to create a graph in which we can plot both the desired and the actual shoulder yaw joint angle. Now, look for the variables `desiredPositionShoulderYaw` and `q_shoulderYaw` and drag them to the new plot. They both should describe a sine wave with the joint angle closely following the desired value. Next, look for the variable `kpShoulderYaw` and reduce it by a factor of `10`. You should see the tracking get worse as you decrease the gain. You can also change the value of `kdShoulderYaw`.

![SCS-7DoFArmOne_Tracking](https://user-images.githubusercontent.com/44913703/82707439-ab5c9480-9c41-11ea-8079-3350bfedb60e.png)

Once you're ready, let's move onto the next example which introduces the IHMC whole-body controller core [Example 3: Using the IHMC Whole Body Controller Core to Control the Robot Arm in Joint Space](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-3:-Using-the-IHMC-Whole-Body-Controller-Core-to-Control-the-Robot-Arm-in-Joint-Space).