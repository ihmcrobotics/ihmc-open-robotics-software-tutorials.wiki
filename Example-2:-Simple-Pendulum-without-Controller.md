## Introduction 

Welcome! In this tutorial, we will create a simple simulation of a simple pendulum. 

![simplePendulum](https://user-images.githubusercontent.com/109972505/220685864-7bd1399e-9bb1-45e6-a5cd-eba6d3c575ed.gif)

If you haven't done so already, visit [Importing Simulation Construction Set Project](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Importing-Simulation-Construction-Set-Examples-Project) to set up the project in your development environment.

## Understanding the Contents of the Project

Now let's browse the `simple-pendulum` project. There are three Java files here:

1. `SimplePendulumSimulation.java`, which declares the simulation entrypoint. This sets up an SCS2 instance to simulate the model of the simple pendulum defined in `SimplePendulumDefinition` with the `SimplePendulumController` set up for feedback control.
2. `SimplePendulumDefinition.java` defines the physical model of the simple pendulum.
3. `SimplePendulumController.java`, which declares the feedback controller for the simple pendulum.

`SimplePendulumSimulation.java` will look similar to `MobileSimulation.java`, so if you would like a deeper understanding of how to simulate a project, I invite  you to check out [Example 1: Mobile Simulation](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-1:-The-Mobile-Simulation). We will be going over `SimplePendulumController.java` in the next example, so let's hop into `SimplePendulumDefinition.java`.

#### SimplePendulumDefinition.java

We will heavily walk through the creation of one of the simplest robots possible: a pendulum. For more information on a simple pendulum, we invite you to check out [this Wikipedia link](https://en.wikipedia.org/wiki/Pendulum_(mathematics)).

![pendulum](https://user-images.githubusercontent.com/44913703/84695233-2303a380-af10-11ea-8439-1c53624cff58.png)

In order to build this pendulum for our simulation, we will use only two SCS2 objects: one `JointDefinition` and one `RigidBodyDefinition`.

As described in [Example 1: Mobile Simulation](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-1:-The-Mobile-Simulation), the `RigidBodyDefinition` object defines the physical properties (`Mass`, `Center of Mass offset` vector, `Moment of Inertia`, ...) of a robot link and the `JointDefintion` object is used to define the connections between robot links. To represent the pendulum's pivot, we will use a `RevoluteJointDefinition` which is a rotational joint with a single degree of freedom. Revolute joints (also called hinge joints) allow rotation around a single axis specified upon creation (the Y-axis in this case). 

**For a more thorough explanation, I invite you to read through the code in the files.** The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the robot is built (both in the simulation and on the controller side), it would be good practice to read through the provided class files before or after running the simulations.

## Run the Simulation

Before implementing the controller, let's see what happens when we simulate it. Open `SimplePendulumSimulation.java`. Ensure that the line 

`pendulumRobot.addController(penulumController);` 

is commented out. In the newly opened Java editor, right click anywhere on the code then in the context menu select _Run As_ > _Java Application_:

![image](https://user-images.githubusercontent.com/109972505/220689562-4598379b-9a37-498f-a683-582a986048bc.png)

Soon enough, SCS should appear. In the Variable Search field press the space bar. This will show all ten variables in the SCS system. Look for the `q_FulcrumPin` variable in the search tab of the Variable Viewer, create a new graph and drag the `q_FulcrumPin` into it. This variable represents the value of the pivot angle in radians and should oscillate between -π/2 and π/2.

![start pend](https://user-images.githubusercontent.com/44913703/84707048-9f53b200-af23-11ea-8b42-893581442cfa.png)

Now, press the _Simulate_ button. The pendulum should start swinging very rapidly as expected and damp out to its equilibrium position. SCS will run for 60 seconds as we defined in the code.

![pend](https://user-images.githubusercontent.com/44913703/84705113-83024600-af20-11ea-82b0-e9d1cf68aced.png)

## Experiment with the Simulation

You can now experiment with different robot initial parameters (lengths, masses, center of mass locations, etc.) and damping. Feel free to comment in and out the controller. For example first reset the sim to time 0, change a value such as `b_damp_FulcrumPinJoint` and press the Simulate button again to see how it affects the convergence time of the pendulum.

## Adding a Controller

Now let's take a look at the simulation when we add a controller to the mix in [Example 3: Simple Pendulum with Controller](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-3:-Simple-Pendulum-With-Controller).