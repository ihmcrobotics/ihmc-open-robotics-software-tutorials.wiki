## Open Files

## SimplePendulumSimulation.java

Let's walk through the contents of each file, starting with `SimplePendulumSimulation.java`. Every SCS simulation requires an instance of `us.ihmc.simulationconstructionset.SimulationConstructionSet` and a thread to run it. IHMC's convention is to create a 'simulation' class which instantiates an instance of `SimulationConstructionSet` and starting a new thread to run it. 

```
sim = new SimulationConstructionSet();
sim.startOnAThread();
```
With the import statements, these two lines of code in the constructor, and a main method to call the constructor, we are able to generate the following SCS GUI.

![scs gui](https://user-images.githubusercontent.com/44913703/83822256-225c4900-a696-11ea-83e0-46df68663382.png)

Before adding a robot, there are some basic parameters and settings for SCS that we should get familiar with. Take a look at the comments within `SimplePendulumSimulation.java` to see the other settings that create the simulation parameters and sets its properties. 

## SimplePendulumRobot.java

Let's add a robot to the mix. Robots in SCS extend the `us.ihmc.simulationconstructionset.Robot` class and are made up of joints and links. The class Robot is included in Simulation Construction Set and has built in graphics, dynamics, etc. Extending the class is an easy way to make a new type of robot. We will start with creating one of the simplest robots possible: a pendulum.

![pendulum](https://user-images.githubusercontent.com/44913703/84695233-2303a380-af10-11ea-8439-1c53624cff58.png)

A pendulum is a weight suspended from a pivot so that it can swing freely. When a pendulum is displaced sideways from its resting, equilibrium position, it is subject to a restoring force due to gravity that will accelerate it back toward the equilibrium position. When released, the restoring force combined with the pendulum's mass causes it to oscillate about the equilibrium position, swinging back and forth. The time for one complete cycle, a left swing and a right swing, is called the period. The period depends on the length of the pendulum and also to a slight degree on the amplitude, the width of the pendulum's swing. (Source: Wikipedia)

In order to build this pendulum for our simulation, we will use two SCS objects: one `Link` and one `Joint`.

The `Link` object describes the physical properties (`Mass`, `Center of Mass offset` vector, `Moment of Inertia`, ...) of a rigid body.

The `Joint` object is used to model the connections between links. Joints describes the motion constraint between `Link`s and the physics simulation. SCS provides a variety of `Joint`s used to build robots such as: `FloatingJoint`, `FreeJoint`, `FloatingPlanarJoint`, `PinJoint`, or `SliderJoint`. To represent the pendulum's pivot, we will use a `PinJoint` which is a rotational joint with a single degree of freedom. Pin joints allow rotation around a single axis specified upon creation (the Y-axis in this case). Now, I invite you to take a look at `SimplePendulumRobot.java` for more line-by-line explanation.