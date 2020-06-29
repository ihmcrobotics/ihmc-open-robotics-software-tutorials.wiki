# UNDER CONSTRUCTION

## Introduction 

In this tutorial we will create a simulation of a brick falling on a wavy ground. You will gain more experience with specifying ground contact, terrain, and damping.

## Clone and Import The Project
If you haven't done so already, visit [Importing Simple Pendulum Project](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Importing-Simple-Pendulum-Project) to see how to set up a project in your development environment, and pattern-match to set up the `falling-brick` project.

## Understanding the Contents of the Project

Now let's browse the `falling-brick` project. There are three Java files here:

1. `FallingBrickSimulation.java`, which declares the simulation entrypoint. This sets up an SCS instance to simulate the `FallingBrickRobot.java` model.
2. `FallingBrickRobot.java` represents the physical model and declares the feedback controller of the falling brick.
3. `WavyGroundProfile.java`, which creates a ground contact model.

Let's take a deeper look at the contents of each file, starting with `FallingBrickSimulation.java`. 

#### FallingBrickSimulation.java

This class has a few new SCS tools implemented that we didn't see in `simple-pendulum`:

* `sim.setupEntryBox(String varname)`: This method adds an entry box for the specified variable `varname`.  Entry boxes appear at the bottom of the main GUI frame and allow the user to modify variable values during simulation. This only occurs if a GUI is present and the specified variable exists.
* `sim.setupGraph(String varname)`: This method adds a graph for the specified variable `varname`. Graphs show the relation between the specified variable and time. They appear above the entry boxes in SCS.
* `sim.setCameraTracking(boolean track, boolean trackX, boolean trackY, boolean trackZ)`: This function modifies the camera tracking state for the selected viewport.  Tracking can be enabled or disabled in a general sense as well as in a specific axis. For example, assuming track were enabled, if `trackx` were disabled the camera would not follow a target with a changing x co-ordinate. A camera set to track will not move. Instead it will rotate to keep the target in view. The parameters do the following: 
  * `track`: Enable or disable tracking for this camera.
  * `trackX`: Enable or disable tracking in the x direction.
  * `trackY`: Enable or disable tracking in the y direction.
  * `trackZ`: Enable or disable tracking in the z direction.
* `sim.setCameraDolly(boolean track, boolean trackX, boolean trackY, boolean trackZ)`: This function modifies the camera dolly state for the selected viewport.  Dolly can be enabled or disabled in a general sense and in terms of specific axis. For example, if dolly were enabled overall but disabled in the x direction the camera would not follow if its target moved on the x axis. A camera with dolly enabled will move to keep its target in view from the same orientation. The parameters do the following: 
  * `dolly`: Enable or disable dolly for this camera.
  * `dollyX`: Enable or disable dolly in the x direction.
  * `dollyY`: Enable or disable dolly in the y direction.
  * `dollyZ`: Enable or disable dolly in the z direction.

**For a more thorough explanation, I invite you to read through the code in the file**. The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the project works, it would be good practice to read through the provided class files before or after running the simulations.

#### FallingBrickRobot.java

As stated above, `FallingBrickRobot.java` is a little different from `SimplePendulumRobot.java` in that it includes both the robot model and the controller in the class (acting like a combination of `SimplePendulumRobot.java` and `SimplePendulumController.java`. `FallingBrickRobot` extends `Robot`, which contains a lot of built in dynamics and graphics, thus providing n easy way to create a new robot model. `FallingBrickRobot` also implements `RobotController` (extends `RobotControlElement`), which is responsible for creating the feedback controller. Now, let's examine the methods included in `FallingBrickRobot`: 

* Methods required by the `RobotControlElement` interface:
  * `initialize()`: This method initializes the controller. We will not be using it in this example.
  * `getYoVariableRegistry()`: This method returns a YoVariable registry object that you need to instantiate the controller. This object gives you access to the control variables. YoVariables are variables that act the same as regular primitive types, but they are able to be monitored in SCS.
  * `getName()`: This method returns the name of the robot controller. It is implemented in the `Robot` class, and since `FallingBrickRobot` extends the class, it doesn't need to create a new `getName()` method.
  * `getDescription()`: This method returns the description of the robot controller. 
* Methods required by the `RobotController` interface:
  * `doControl()`: This method is required by the `RobotController` interface. This is where the meat of the controller code is written. The function is called each update, thus, constantly updating the actual values to match the desired values. We will revisit this method shortly. 
* Other methods: 
  * `base(String name, AppearanceDefinition appearance)`: This method creates and returns a brick link instance. It creates a pyramid cube to represent the brick.
  * `initRobot()`: This method get the position, velocity, and acceleration variables of the brick from the YoVariable registry and sets their initial values.
  * `initControl()`: This method initializes the robot controller. From this method, we can see that we are going to be controlling the robot's energy and accelerations in the x, y, and z directions.

Now let's take a look at the two busiest components of this class: the constructor `FallingBrickRobot()` and the `doControl()` method.

##### FallingBrickRobot()


`GroundContactJoint`: The class GroundContactPoint is an extension of ExternalForcePoint. GroundContactPoints also have the YoVariables tdx, tdy, tdz which is the location where the GroundContactPoint first contacts the ground and fs, which is a footswitch. If fs.val equals 1.0, then the GroundContactPoint is contacting the ground, if it equals 0.0, the point is not contacting the ground. To turn the GroundContactPoint off, set fs.val equal to -1.0.

Given a KinematicPoint, ExternalForcePoint, or GroundContactPoint, you can extract the automatically created variables.

For example the following code will create an ExternalForcePoint, attach it to a Joint, and apply a force of 1.0 in the Z direction:

```sh
point1 = ExternalForcePoint("efp1", new Vector3d(), rob);
previousJoint.addExternalForcePoint(point1);
YoVariable efp1_fz = point1.fz;
efp1_fz.val = 1.0;
```

**For a more thorough explanation, I invite you to read through the code in the file**. The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the project works, it would be good practice to read through the provided class files before or after running the simulations.

##### doControl()


#### WavyGroundProfile.java

**For a more thorough explanation, I invite you to read through the code in the file**. The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the project works, it would be good practice to read through the provided class files before or after running the simulations.

## Run the Simulation 

Open `FallingBrickSimulation.java`. In the newly opened Java editor, right click anywhere on the code then in the context menu select _Run As_ > _Java Application_. Soon enough, SCS should appear. Now press the _Simulate_ button. 

ADD GIF OF THE FALLING BRICK

## Experiment with the Simulation 

Try setting `qd_x`, `qd_y`, and `qd_z` each to 2 in SCS. Watch some funky stuff happen.

Try also experimenting with the damping constants in `WavyGroundProfile.java`. Note that as you lower the stiffnesses, greater penetration into the ground will occur. As you lower the damping constants, vibrations occur longer. However, if you increase the stiffness or damping constants too much, instabilities can occur due to numerical instabilities. As a general rule of thumb, ground stiffness and damping are tuned experimentally until an acceptable ground penetration and bounce is achieved. Try tuning the ground parameters for different ground penetration and bounce.

Various `GroundProfile3D`s and `GroundContactModel`s are provided in the `us.ihmc.simulationconstructionset.util` package. You should examine the source code of these files in order to determine the model and profile best for your simulation, and to understand how to create your own custom ground contact model.