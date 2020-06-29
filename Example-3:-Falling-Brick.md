# UNDER CONSTRUCTION

## Introduction 

In this tutorial we will create a simulation of a brick falling on a wavy ground. You will gain more experience with specifying ground contact, terrain, and damping.

## Clone and Import The Project
If you haven't done so already, visit [Importing Simple Pendulum Project](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Importing-Simple-Pendulum-Project) to see how to set up a project in your development environment, and pattern-match to set up the `falling-brick` project.

## Understanding the Contents of the Project

Now let's browse the `falling-brick` project. There are three Java files here:

1. `FallingBrickSimulation.java`, which declares the simulation entrypoint. This sets up an SCS instance to simulate the `FallingBrickRobot.java` model.
2. `FallingBrickRobot.java` represents the physical model of the falling brick.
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

Methods: 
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

#### WavyGroundProfile.java

**For a more thorough explanation, I invite you to read through the code in the file**. The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the project works, it would be good practice to read through the provided class files before or after running the simulations.

## Run the Simulation 

Open `FallingBrickSimulation.java`. In the newly opened Java editor, right click anywhere on the code then in the context menu select _Run As_ > _Java Application_. Soon enough, SCS should appear. Now press the _Simulate_ button. 

ADD GIF OF THE FALLING BRICK

## Experiment with the Simulation 

Try setting `qd_x`, `qd_y`, and `qd_z` each to 2. Watch some funky stuff happen.