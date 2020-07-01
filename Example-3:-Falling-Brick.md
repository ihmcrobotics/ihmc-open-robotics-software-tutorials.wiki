# UNDER CONSTRUCTION

## Introduction 

In this tutorial we will create a simulation of a brick falling on a wavy ground. You will gain more experience with specifying ground contact, terrain, and damping.

![fallingbrick](https://user-images.githubusercontent.com/44913703/86272628-7fafc100-bb94-11ea-82c6-58ec11cda06a.gif)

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

As stated above, `FallingBrickRobot.java` is a little different from `SimplePendulumRobot.java` in that it includes both the robot model and the controller in the class (acting like a combination of `SimplePendulumRobot.java` and `SimplePendulumController.java`). `FallingBrickRobot` extends `Robot`, which contains a lot of built in dynamics and graphics, thus providing an easy way to create a new robot model. `FallingBrickRobot` also implements `RobotController` (extends `RobotControlElement`), which is responsible for creating the feedback controller. Now, let's examine the methods included in `FallingBrickRobot`: 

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
  * `initControl()`: This method initializes the robot controller. From this method, we can see that we are going to be controlling the brick's angular accelerations in the x, y, and z directions and its energy.

Now let's take a look at the two busiest components of this class: the `doControl()` method and the constructor `FallingBrickRobot()`.

##### doControl() Method

This method is setting the energy and angular accelerations of the falling brick. From physics, we know that a falling body's energy is the sum of its potential, linear kinetic, and rotational kinetic energies. Thus, we have that:

`energy = m*g*h + 1/2*m*v^2 + 1/2*I*ω^2`

where m = mass of the brick, g = gravitational force, h = height of the brick, v = velocity of the brick, I = moment of inertia (rotational inertia) of the brick, and ω = angular velocity of the brick. Since we have motion in the x, y and z directions, we must consider kinetic and rotational energies in all three directions. Thus, our equation becomes: 

`energy = m*g*h + 1/2*m*vx^2 + 1/2*m*vy^2 + 1/2*m*vz^2 + 1/2*Ix*ωx^2 + 1/2*Iy*ωy^2 + 1/2*Iz*ωz^2`

Translating that into code and using the variables from the class, we have that: 
```sh
energy.set(M1 * G * q_z.getDoubleValue() + 0.5 * M1 * qd_x.getDoubleValue() * qd_x.getDoubleValue()
      + 0.5 * M1 * qd_y.getDoubleValue() * qd_y.getDoubleValue() + 0.5 * M1 * qd_z.getDoubleValue() * qd_z.getDoubleValue()
      + 0.5 * Ixx1 * qd_wx.getDoubleValue() * qd_wx.getDoubleValue() + 0.5 * Iyy1 * qd_wy.getDoubleValue() * qd_wy.getDoubleValue()
      + 0.5 * Izz1 * qd_wz.getDoubleValue() * qd_wz.getDoubleValue());
```

For a deeper explanation on the energy of falling body, I invite you to check out [this video](https://www.youtube.com/watch?v=m2j7ddWOfNA) that goes through some examples on systems that have potential, linear kinetic, and rotational kinetic energy. Now, let's understand how we set the angular accelerations in the x, y, and z directions. 

Let's now take a look at the constructor `FallingBrickRobot()`.

##### FallingBrickRobot()

In the constructor, there are some components that we have seen in the previous tutorial: creation of the robot model, initialization of the robot, and the initialization of the controller. The new components that we are going to focus on are the addition of ground contact points to the brick and the instantiation of the ground contact model.

Let's start by taking a look at the `GroundContactJoint` class. In this example, this class is used to add ground contact points to the brick. It is an extension of `ExternalForcePoint`, which is an extension of `Kinematic Point`. Let's understand the purpose and use of each of these to fully understand was `GroundContactPoint` does.

The creation of a point requires a name, offset, and a robot. The offset refers to the vector from the joint that the point will be attached to using the `addKinematicPoint()`, `addExternalForcePoint()`, or `addGroundContactPoint()` methods of `Joint`. The point will move with the Joint in the same way that a `Link` will move with the `Joint`. The three types of points specified above are as follows: 

* `KinematicPoint`: can monitor the Cartesian position and velocity of a point on the robot. When a `KinematicPoint` is created, `YoVariable`s for position (`name_x`, `name_y`, `name_z`), velocity (`name_dx`, `name_dy`, `name_dz`), angular velocity (`name_wx`, `name_wy`, `name_wz`), and offset (`nameoffx`, `nameoffy`, `nameoffz`) are automatically created (all in world coordinates). These variables get updated whenever the robot is updated.
* `ExternalForcePoint`: an extension of `KinematicPoint` that can apply an external force to the monitored point. When an `ExternalForcePoint` is created, the `YoVariable`s for force (`name_fx`, `name_fy`, `name_fz`), moment (`name_mx`, `name_my`, `name_mz`), and impulse (`name_px`, `name_py`, `name_pz`) are automatically created (all in world coordinates). These variables can be set by the user to simulate a force acting on the robot at that point, or can be set by a ground contact model, or other object if the `ExternalForcePoint` is being used to model a contact or other event.
* `GroundContactPoint`: an extension of `ExternalForcePoint` that can model ground contact at the monitored point. A `GroundContactPoint` also has the `YoVariable`s for touchdown location (`name_tdx`, `name_tdy`, `name_tdz`), slip (`name_slip`), collision count (`name_coll`), surface normal (`name_nx`, `name_ny`, `name_nz`), and footswitch (`name_fs`). Touchdown location refers to the location where the `GroundContactPoint` first contacts the ground. Footswitch specifies if the point is contacting the ground.  If `point.isInContact()` returns true, meaning that `fs.getDoubleValue() > 0.5`, then the `GroundContactPoint` is contacting the ground. If it returns false, the point is not contacting the ground. To turn the `GroundContactPoint` off, set `fs` equal to -1.0. This can be done using the `point.disable()` method.

To create a new `GroundContactPoint`, we use the following method: 

```sh
GroundContactPoint(String name, Vector3D offset, Robot rob)
```

where offset is the `Vector3D` from the parent joint. The forces applied to a `GroundContactPoint` are determined by the `GroundContactModel` which is set for the `Robot`. Notice that the ground model instantiated in this example is an instance of the class `LinearGroundContactModel`. 

```sh
GroundContactModel groundModel = new LinearGroundContactModel(this, 1422, 150.6, 50.0, 1000.0, getRobotsYoVariableRegistry());
```

Since `LinearGroundContactModel` implements the interface `GroundContactModel`, it defines the method `doGroundContact()`, which sets the ground contact forces given their positions, velocities, and the ground profile (applies to each `GroundContactPoint`). It also defines the methods `setGroundProfile3D()` and `getGroundProfile3D()`, which are responsible for setting and getting the ground profile respectively. Take a look at the `doGroundContact()` and `resolveContactForceZUp()` methods, which can be found in the file `LinearStickSlipGroundContactModel.java` (`LinearGroundContactModel` extends it). Notice that the ground is modeled as a linear spring-damper in the x and y directions and a non-linear spring and a linear damper in the z direction. Using a non-linear (hardening) spring in the z direction is a standard way to prevent ground chatter or bounce while still simulating a stiff ground. This `GroundContactModel` is a simple one and does not take into consideration the surface normal of the ground, or ground slipping. For this example simulation, that is okay, but in many instances, these effects are important. 

The last thing to look at before moving on is the `GroundProfile3D` instantiation in the constructor. 

```sh
GroundProfile3D profile = new WavyGroundProfile();
```

Notice how `GroundProfile3D` is an instance of the class `WavyGroundProfile()`. `GroundProfile3D` is responsible for defining the contour of the terrain. We will go through the ground profile further in the [WavyGroundProfile.java] section.

**For a more thorough explanation, I invite you to read through the code in the file**. The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the project works, it would be good practice to read through the provided class files before or after running the simulations.

#### WavyGroundProfile.java

As we stated in the previous section, this class is responsible for defining the contour of the terrain. Since `WavyGroundProfile` implements the interface `GroundProfile`, it defines the following methods:
* `heightAndNormalAt`: This method sets the surface normal and returns the height of the ground profile at the provided point.
* `heightAt`: This method returns the height of this ground profile, given the x, y, and z values. In this example, this function is defined as

```sh
1.0 * Math.exp(-Math.abs(2.0 * x)) * Math.exp(-Math.abs(2.0 * y)) * Math.sin(2.0 * Math.PI * 0.7 * x);
```
* `surfaceNormalAt`: This method sets the vector normal to be the surface normal of the ground at point (x,y,z). Straight up is the vector (0,0,1).
* `closestIntersectionTo`: This method sets the point intersection to be the closest intersection between the ground profile and the point at (x,y,z).
* `closestIntersectionAndNormalAt`: This method sets both the point intersection and surface normal. This method is redundant, but exists due to potential efficiency improvements by computing the intersection and surface normal at the same time. It is safe to implement this method by calling both `closestIntersectionTo` and `surfaceNormalAt`.
* `checkIfInside`: This method returns true if inside the ground object. If inside, must pack the intersection and normal. If not inside, packing those is optional.
* `isClose`: This method returns true if the ground contact point has penetrated this ground profile (if the point is close enough to warrant additional work). Otherwise it returns either true or false. It is used as an optimization pass. It checks wheather or not it's even necessary to perform more mathematically intense checks like `checkIfInside` or `heightAt`. It should always be a very fast check, and when complexity of implementation is  under consideration, one can always deem it acceptable to do a very efficient implementation that returns a false positive instead of a slower implementation that is more precise. Since it is used only for efficiency, it is always safe to return true.
* `getBoundingBox`: This method returns the boundaries of the ground profile based on the minimum and maximum coordinates set on instantiation. Everything outside this bound will be drawn at a height of zero. Inside this bound, the ground will be drawn as per the profile. The smaller the bound, the more detailed the graphics. This bound does not effect the resolution of the ground physics, however, which is only bounded by the precision of the numbers.
* `getHeightMapIfAvailable`: This method returns the created height map.

**For a more thorough explanation, I invite you to read through the code in the file**. The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the project works, it would be good practice to read through the provided class files before or after running the simulations.

## Run the Simulation 

Open `FallingBrickSimulation.java`. In the newly opened Java editor, right click anywhere on the code then in the context menu select _Run As_ > _Java Application_. Soon enough, SCS should appear. Now press the _Simulate_ button. 

![fallingbrick](https://user-images.githubusercontent.com/44913703/86272628-7fafc100-bb94-11ea-82c6-58ec11cda06a.gif)

## Experiment with the Simulation

#### Change the Velocity and Acceleration of the Brick
Try experimenting with the entry boxes in SCS. For example, set `qd_x` to 0.5 and `qd_z` to 4.0 to change the velocity of the block in the x and z directions. Press enter when done entering each value, and then click the _Simulate_ button to observe the brick jump over the large hump and roll down the other side of the hump. To speed up the simulation, comment out the following line that sets the simulation in real-time 

```sh
sim.setSimulateNoFasterThanRealTime(true);
```

#### Change the Stiffness of the Ground
Try experimenting with the damping constants defined in `FallingBrickRobot.java` when intantiating the `LinearGroundContactModel`. Note that as you lower the stiffnesses, greater penetration into the ground will occur. As you lower the damping constants, vibrations occur longer. However, if you increase the stiffness or damping constants too much, instabilities can occur due to numerical instabilities. As a general rule of thumb, ground stiffness and damping are tuned experimentally until an acceptable ground penetration and bounce is achieved. Try tuning the ground parameters for different ground penetration and bounce.

#### Change the Shape of the Brick
Try creating different shapes in the `base()` method in `FallingBrickRobot.java` and observe how they react to the wavy ground. Two other shapes (cube and cone) have been provided in the comments. Un-comment each to see a different behavior occur.

#### Change the Profile of the Terrain
Try changing the method `heightAt()` in `WavyGroundProfile.java`. Run the simulation and see how the profile of the ground changed. Some interesting ones we've discovered are:

1. `return 1.0 * Math.exp(-Math.abs(2.0 * x)) * Math.exp(-Math.abs(2.0 * y));`. Be sure to change the location of the brick so it's not starting within the ground and change the camera orientation to better see the simulation. We suggest changing the the initial position of the brick to (0, 0, 1.2). You can do this by changing the corresponding lines in `FallingBrickRobot.java` to have the following values: 

```sh 
q_x.set(0.0);
q_y.set(0.0);
q_z.set(1.2);
```
To change the camera position, change the following line in `FallingBrickSimulation.java` to: 
```sh
sim.setCameraPosition(9.0, -1.1, 3.8);
```

If done as we have, your simulation should look like this.

![funfallingbrick](https://user-images.githubusercontent.com/44913703/86274672-a9b6b280-bb97-11ea-8c15-99cf368df2ab.gif)

2. `return 1.0 * Math.exp(-Math.abs(2.0 * x)) * Math.cos(Math.PI * Math.pow(y, 2));` with a block position of (0.0, 0.4, 1.2) and a camera position of (7.5, 2.6, 6.0).

If done as we have, your simulation should look like this.

![thirdfallingbrick](https://user-images.githubusercontent.com/44913703/86279858-55640080-bba0-11ea-9d5c-1fb99e335f90.gif)

#### Check Out the Different Ground Profiles
Various `GroundProfile3D`s and `GroundContactModel`s are provided in the `us.ihmc.simulationconstructionset.util` package. You should examine the source code of these files in order to determine the model and profile best for your simulation, and to understand how to create your own custom ground contact model.