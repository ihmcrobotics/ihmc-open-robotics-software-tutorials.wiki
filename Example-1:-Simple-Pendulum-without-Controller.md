## Introduction 

Welcome! In this tutorial, we will create a simple simulation of a simple pendulum. Going through this first tutorial will help familiarize you with the structure of an SCS simulation program, and by the end of the tutorial you should be able to create and simulate simple passive systems with pin joints. Let's get to the steps.

## Clone and Import The Project
1. Clone git repository.
2. Import `simple-pendulum` project.
3. Ensure correct gradle.

## Understanding the Contents of the Project

Now let's browse the `simple-pendulum` project. There are three Java files here:

1. `SimplePendulumSimulation.java`, which declares the simulation entrypoint. This sets up an SCS instance to simulate the `SimplePendulumRobot` model with the `SimplePendulumController` set up for feedback control.
2. `SimplePendulumRobot.java` represents the physical model of the simple pendulum.
3. `SimplePendulumController.java`, which declares the feedback controller for the simple pendulum.

Let's take a deeper look at the contents of each file, starting with `SimplePendulumSimulation.java`. 

#### SimplePendulumSimulation.java

Every SCS simulation requires an instance of `us.ihmc.simulationconstructionset.SimulationConstructionSet` and a thread to run it. IHMC's convention is to create a 'simulation' class which instantiates an instance of `SimulationConstructionSet` and starting a new thread to run it. 

```
sim = new SimulationConstructionSet();
sim.startOnAThread();
```
With the import statements, these two lines of code in the constructor, and a main method to call the constructor, we are able to generate the following SCS GUI.

![scs gui](https://user-images.githubusercontent.com/44913703/83822256-225c4900-a696-11ea-83e0-46df68663382.png)

Before adding a robot, there are some basic parameters and settings for SCS that we should get familiar with. I invite you to look through [SCS Tools](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/SCS-Tools) if you haven't yet done so. **Also, for a more thorough explanation for this example, I invite you to read through the code in the file**. The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the project fully functions, it would be good practice to read through the provided class files before or after running the simulations.

#### SimplePendulumRobot.java

Let's add a robot to the mix. Robots in SCS extend the `us.ihmc.simulationconstructionset.Robot` class and are made up of joints and links. The class Robot is included in Simulation Construction Set and has built in graphics, dynamics, etc. Extending the class is an easy way to make a new type of robot. We will start with creating one of the simplest robots possible: a pendulum.

![pendulum](https://user-images.githubusercontent.com/44913703/84695233-2303a380-af10-11ea-8439-1c53624cff58.png)

A pendulum is a weight suspended from a pivot so that it can swing freely. When a pendulum is displaced sideways from its resting, equilibrium position, it is subject to a restoring force due to gravity that will accelerate it back toward the equilibrium position. When released, the restoring force combined with the pendulum's mass causes it to oscillate about the equilibrium position, swinging back and forth. The time for one complete cycle, a left swing and a right swing, is called the period. The period depends on the length of the pendulum and also to a slight degree on the amplitude, the width of the pendulum's swing. (Source: Wikipedia)

In order to build this pendulum for our simulation, we will use two SCS objects: one `Link` and one `Joint`.

The `Link` object describes the physical properties (`Mass`, `Center of Mass offset` vector, `Moment of Inertia`, ...) of a rigid body.

The `Joint` object is used to model the connections between links. Joints describes the motion constraint between `Link`s and the physics simulation. SCS provides a variety of `Joint`s used to build robots such as: `FloatingJoint`, `FreeJoint`, `FloatingPlanarJoint`, `PinJoint`, or `SliderJoint`. To represent the pendulum's pivot, we will use a `PinJoint` which is a rotational joint with a single degree of freedom. Pin joints allow rotation around a single axis specified upon creation (the Y-axis in this case). 

**For a more thorough explanation, I invite you to read through the code in the file.** The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the robot is built (both in the simulation and on the controller side), it would be good practice to read through the provided class files before or after running the simulations.

## Run the Simulation

Before implementing the controller, let's see what happens when we simulate it. Open `SimplePendulumSimulation.java`. Ensure that the line 

`robot.setController(new SimplePendulumController(robot));` 

is commented out. In the newly opened Java editor, right click anywhere on the code then in the context menu select _Run As_ > _Java Application_:

![run as](https://user-images.githubusercontent.com/44913703/82707115-0d68ca00-9c41-11ea-854f-8a7bd2873fad.png)

Soon enough, SCS should appear. In the Variable Search field press the space bar. This will show all ten variables in the SCS system. Look for the `q_FulcrumPin` variable in the search tab of the Variable Viewer, create a new graph and drag the `q_FulcrumPin` into it. This variable represents the value of the pivot angle in radians and should oscillate between -π/2 and π/2. Notice that it starts in the initial state we specified: an angle of 90 degrees, which translates to 1.57 in radians. 

![start pend](https://user-images.githubusercontent.com/44913703/84707048-9f53b200-af23-11ea-8b42-893581442cfa.png)

Now, press the _Simulate_ button. To see the names of each button, hover over them. For a description of what each button does, I invite you to look through [SCS Tools](). The pendulum should start swinging very rapidly and finally stop after converging to its equilibrium position. Why is it doing anything without a controller implemented? Without a controller implemented, the torque isn't manually set, and instead, is set naturally from the gravitational force just like any natural system. Thus, the pendulum swings as it would with no external forces other than gravity.

The simulation should stop shortly after the pendulum position has converged. That's perfectly normal. If you remember we had set the simulation time parameter to 60 seconds and in simulate mode, SCS will run as fast as possible, in this case, faster than real-time. 

![pend](https://user-images.githubusercontent.com/44913703/84705113-83024600-af20-11ea-82b0-e9d1cf68aced.png)

Notice how the graph accurately shows the oscillations of the pendulum at each time step. To get a closer look, click on the _Zoom in_ button (plus sign).

![pend 2](https://user-images.githubusercontent.com/44913703/84707054-a1b60c00-af23-11ea-8585-4069d8be3eee.png)

Click and drag your mouse cursor on the graph to position the current time stamp to the beginning of the simulation (a black vertical bar should follow your movement as you drag the mouse on the graph and the pendulum should also move) or Press the _Goto In Point_ button to rewind to the start of the simulation. If you press the _Play_ button, the simulation will playback in real-time. Click on the _Play_ button, now the pendulum will swing back and forth and stop after 60 seconds. Interestingly you will notice that if you run the same simulation code twice in a row, it will produce the exact same trajectories due to starting from exactly the same initial conditions. If you were to start from slightly different conditions, it should produce different behavior.

## Experiment with the Simulation

You can now experiment with different initial parameters and damping. Feel free to comment in and out the controller. For example first reset the sim to time 0, change a value such as `b_damp_FulcrumPinJoint` and press the Simulate button again to see how it affects the convergence time of the pendulum.

Additionally in the robot class experiment with different lengths, damping values, masses, and center of mass locations until you are comfortable with this simulation.

## Adding a Controller

Now let's take a look at the simulation when we add a controller to the mix in [Example 2: Simple Pendulum with Controller](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-2:-Simple-Pendulum-With-Controller).