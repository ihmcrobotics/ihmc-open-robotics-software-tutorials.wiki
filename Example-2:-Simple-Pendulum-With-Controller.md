# UNDER CONSTRUCTION

## Introduction 

Welcome! In the previous tutorial we had a simple pendulum swinging under the action of gravity and slowing down to its equilibrium position due to its damping. In this tutorial we will illustrate the action of a controller on joints by forcing the pendulum to keep an horizontal position. To this end we will write a simple PID controller that will adjust the torque of the PinJoint at the fulcrum. We will be using the same project from the last example, but now we will be examining and including `SimplePendulumController.java` in the simulation. If you haven't yet followed [Example 1: Simple Pendulum Without Controller](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-1:-Simple-Pendulum-without-Controller), I invite you to do so now.

## Understanding the Controller

First, let's understand the purpose of a controller. We wish to cause the fulcrum joint to follow a prescribed position trajectory, but the actuator is commanded in terms of torque, so we must use some kind of **control system** to compute appropriate actuator commands that will realize this desired motion. Almost always, these torques are determined by using **feedback** from the joint sensors to compute the torque required. (Source: Introduction to Robotics Mechanics, and Control Third Edition by John J. Craig)

For this example, we are using a PID, or a "proportional, integral, derivative" control law to compute this torque. PID controllers are a closed-loop scheme that use the feedback from the joint sensors, or the actual trajectory, to compute the torques (open-loop schemes are only a function of the desired trajectory and its derivatives). 

When we say feedback from the joint sensors, we mean using the servo error, which is the difference between the desired and actual position and the difference between desired and actual velocity. 

IMAGE 

The control system can then compute how much torque is required of the actuators as some function of the servo error. The basic idea is to compute actuator torques that would tend to reduce servo errors. 

## Understanding the Contents of the Project

Now let's break down `SimplePendulumController` before jumping back into the simulation. The class implements the interface `RobotController`, which extends the interface `RobotControlElement`. These two interfaces requires the implementation of the following five functions: 

* `initialize()`: initializes the controller. We will not be using it in this example.
* `doControl()`: This is where the meat of the controller code is written. The function is called each update, thus, constantly updating the actual values to match the desired values.
* `getYoVariableRegistry()`: returns a YoVariable registry object that you need to instantiate the controller. This object gives you access to the control variables. YoVariables are variables that act the same as regular primitive types, but they are able to be monitored in SCS.
* `getName()`: returns the name of the robot controller. We will not be using it in this example.
* `getDescription()`: returns the description of the robot controller. We will not be using it in this example.

Before we dive deeper in the controller, let's go over some components in `SimplePendulumRobot` that we'll need to implement `doControl()` in `SimplePendulumController`.

### SimplePendulumRobot.java
We are trying to control the fulcrum joint, so the variables we are interested in are the fulcrum joint's position, velocity, and torque. These variables need to be taken from `SimplePendulumRobot` and used in `SimplePendulumController` in order to set the proper torque to approach the desired position. First, in `SimplePendulumRobot` we need

```sh
private YoDouble tau_fulcrum, q_fulcrum, qd_fulcrum; 
```

above the constructor to store the current state of the fulcrum joint and 

```sh
q_fulcrum = fulcrumPinJoint.getQYoVariable();
qd_fulcrum = fulcrumPinJoint.getQDYoVariable();
tau_fulcrum = fulcrumPinJoint.getTauYoVariable();
```

to access and hold some properties of the joint using DoubleYoVariables. 

**Note on naming:** By convention, adding a prefix of 'q', 'qd', and 'tau', refers to the joint angle, joint velocity, and joint torque, respectively. E.g. `q_fulcrum`, `qd_fulcrum`, `tau_fulcrum`.

In `SimplePendulumRobot`, we also need to have some accessor methods in order to be able to use the variables in the `doControl()` method in `SimplePendulumController` and a mutator method to be able to set the torque in the `doControl()` method in `SimplePendulumController`.

```sh
public double getFulcrumAngularPosition();
public double getFulcrumAngularVelocity();
public double getFulcrumTorque();
public void setFulcrumTorque(double tau);
```

**For a more thorough explanation, I invite you to read through the code in the file.** The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the robot is built (both in the simulation and on the controller side), it would be good practice to read through the provided class files before or after running the simulations.

### SimplePendulumController.java

Now let's get back to the `SimplePendulumController` components. In the constructor, we instantiate and initialize control variables: proportional gain `p_gain`, derivative gain `d_gain`, and integral gain `i_gain`.

Now let's finally take a look at the `doControl()` method.

**For a more thorough explanation, I invite you to read through the code in the file.** The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the robot is built (both in the simulation and on the controller side), it would be good practice to read through the provided class files before or after running the simulations.

### SimplePendulumSimulation.java

The last step is to link the controller to the robot. In order for the control code to be accessed, it must be set in the Simulation Construction Set. Therefore, in the `SimplePendulumSimulation` class, we need the following line of code under the robot's instantiation line.

```sh
robot.setController(new SimplePendulumController(robot));
```

## Run the Simulation

Open `SimplePendulumSimulation.java`. Ensure that the line 

`robot.setController(new SimplePendulumController(robot));` 

is no longer commented out. In the newly opened Java editor, right click anywhere on the code then in the context menu select _Run As_ > _Java Application_. Soon enough, SCS should appear. As before, look for the `q_fulcrum` variable in the search tab of the Variable Viewer. Create a new graph and drag the `q_fulcrum` into it. Also, look for the `tau_fulcrum` variable and add it to a new graph. This latter variable represents the torque calculated by the controller to set the pendulum to its desired horizontal position.

Now press the _Simulate_ button. This time the pendulum should start moving and very rapidly stabilize toward its desired angle position value. Zoom in a little, notice that the graph accurately shows the trajectory of the pendulum at each time step.

ADD IMAGE

You can now experiment with different initial parameters and controller gains. If you would like another challenge, move on to [Simple Pendulum: Feedforward Control] to experiment with another controller for this pendulum.