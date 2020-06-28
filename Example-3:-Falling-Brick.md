# UNDER CONSTRUCTION

## Introduction 

In this tutorial we will create a simulation of a brick falling on a wavy ground. You will gain more experience with specifying ground contact, terrain, and damping.

## Clone and Import The Project
1. Clone git repository.
2. Import `falling-brick` project.
3. Ensure correct gradle.

## Understanding the Contents of the Project

Now let's browse the `falling-brick` project. There are three Java files here:

1. `FallingBrickSimulation.java`, which declares the simulation entrypoint. This sets up an SCS instance to simulate the `FallingBrickRobot.java` model.
2. `FallingBrickRobot.java` represents the physical model of the falling brick.
3. `WavyGroundProfile.java`, which creates a ground contact model.

Let's take a deeper look at the contents of each file, starting with `FallingBrickSimulation.java`. 

#### FallingBrickSimulation.java

Two main changes from `simple-pendulum`:

* `sim.setupEntryBox(varname)`: Adds an entry box for the specified variable.  This only occurs if a GUI is present and the specified variable exists.
* Ground appearance: creates the different textures.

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