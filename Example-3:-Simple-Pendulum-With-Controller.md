## Introduction 

Welcome! In the previous tutorial we had a simple pendulum swinging under the action of gravity and slowing down to its equilibrium position due to its damping. In this tutorial we will illustrate the action of a controller on joints by forcing the pendulum to keep an horizontal position. 

![](https://ihmcrobotics.github.io/img/scs-tutorials/simple-pendulum/simple_pendulum_controller.gif)

To this end we will write a simple PID controller that will adjust the torque of the PinJoint at the fulcrum. We will be using the same project from the last example, but now we will be examining and including `SimplePendulumController.java` in the simulation. If you haven't yet followed [Example 2: Simple Pendulum Without Controller](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-2:-Simple-Pendulum-without-Controller), I invite you to do so now.

## Understanding the Controller

First, let's understand the purpose of a controller. We wish to cause the fulcrum joint to follow a prescribed position trajectory, but the actuator is commanded in terms of torque, so we must use some kind of **control system** to compute appropriate actuator commands that will realize this desired motion. Almost always, these torques are determined by using **feedback** from the joint sensors to compute the torque required. (Source: Introduction to Robotics Mechanics, and Control Third Edition by John J. Craig)

For this example, we are using a PID, or a "proportional, integral, derivative" control law to compute this torque. We will explain further later in the page.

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

Now let's get back to the `SimplePendulumController` components. In the constructor, we instantiate and initialize control variables: proportional gain `p_gain`, derivative gain `d_gain`, and integral gain `i_gain`, and set them to 250, 100, and 10 respectively. To understand why we choose these numbers, we must get a deeper understanding of PID controllers. Let's start with PD controllers. 

#### doControl() Method

Let's take a look at the `doControl()` method. The method is using the equation we just derived in order to set the torque. `postionError` is computed as the difference between the desired position of the pendulum and its current position. `integralError` is computed by summing the `positionError` multiplied by the duration of that error. Since the pendulum is swinging in the y-direction and not rotating around the joint, there should be no angular velocity. Thus, the derivative error is calculated as 0 - current angular velocity. These three components are summed in other to set the torque, just as shown in the equation we derived above: 

![final pid form](https://user-images.githubusercontent.com/44913703/85306159-b4749780-b473-11ea-9063-7a00556ea6e9.png)

**For a more thorough explanation, I invite you to read through the code in the file.** The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the robot is built (both in the simulation and on the controller side), it would be good practice to read through the provided class files before or after running the simulations.

### SimplePendulumSimulation.java

The last step is to associate the controller to the robot in SCS.

```sh
robot.setController(new SimplePendulumController(robot));
```

## Run the Simulation

Open `SimplePendulumSimulation.java`. Ensure that the line 

`robot.setController(new SimplePendulumController(robot));` 

is no longer commented out. In the newly opened Java editor, right click anywhere on the code then in the context menu select _Run As_ > _Java Application_. Soon enough, SCS should appear. As before, look for the `q_fulcrumPin` variable in the search tab of the Variable Viewer. Create a new graph and drag the `q_fulcrumPin` into it. Also, look for the `tau_fulcrumPin` variable and add it to a new graph. This latter variable represents the torque calculated by the controller to set the pendulum to its desired horizontal position.

Now press the _Simulate_ button. This time the pendulum should start moving and very rapidly stabilize toward its desired angle position value.

![](https://ihmcrobotics.github.io/img/scs-tutorials/simple-pendulum/simple_pendulum_controller.gif)

## Experiment with the Simulation 
You can now experiment with different initial parameters. We encourage you to modify the gains to see the implication of each gain. If you would like another challenge, move on to [Simple Pendulum: Feedforward Compensation](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Simple-Pendulum:-Feedforward-Compensation) to experiment with another controller for this pendulum.