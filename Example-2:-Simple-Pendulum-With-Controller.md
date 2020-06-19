# UNDER CONSTRUCTION

## Introduction 

Welcome! In the previous tutorial we had a simple pendulum swinging under the action of gravity and slowing down to its equilibrium position due to its damping. In this tutorial we will illustrate the action of a controller on joints by forcing the pendulum to keep an horizontal position. To this end we will write a simple PID controller that will adjust the torque of the PinJoint at the fulcrum. We will be using the same project from the last example, but now we will be examining and including `SimplePendulumController.java` in the simulation. If you haven't yet followed [Example 1: Simple Pendulum Without Controller](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-1:-Simple-Pendulum-without-Controller), I invite you to do so now.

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

Now let's get back to the `SimplePendulumController` components. In the constructor, we instantiate and initialize control variables: proportional gain `p_gain`, derivative gain `d_gain`, and integral gain `i_gain`, and set them to 250, 100, and 10 respectively. To understand why we choose these numbers, we must get a deeper understanding of PID controllers. Let's start with PD controllers. If you have an understanding of PID controllers, skip ahead to [How This Applies to This Example]().

#### PD Controllers

**Heavy credit for this explanation goes to Introduction to Robotics, Mechanics, and Control 3rd Edition: Chapter 9 Linear control of manipulators by John J. Craig**

PD controllers are a closed-loop scheme that use the feedback from the joint sensors, or the actual trajectory, to compute the torques (open-loop schemes are only a function of the desired trajectory and its derivatives). When we say feedback from the joint sensors, we mean using the servo error, which is the difference between the desired and actual position and the difference between desired and actual velocity. 

IMAGE SERVO ERROR 

The control system can then compute how much torque is required of the actuators as some function of the servo error. The basic idea is to compute actuator torques that would tend to reduce servo errors. So how do we find that function of servo error? Let's take a look at a basic spring-mass system with friction to help us get there.

DIAGRAM MASS SPRING

Consider this diagram of a block of mass _m_ attached to a spring of stiffness _k_ and subject to friction of coefficient _b_. Also, the diagram shows the zero position and positive sense of _x_, the block's position. Assuming a frictional force proportional to the block's velocity, a free-body diagram of the forces acting on the block leads directly to the equation of motion, 

IMAGE MASS SPRING EQUATION

This one-degree-of-freedom system is described by a second-order linear constant-coefficient differential equation, where the solution is a time function that specifies the motion of the block depending on the block's initial conditions. Suppose that the natural response of our second-order mechanical system isn't what we want it to be. It could be underdamped and oscillatory, and we want it to be critically damped. Though the use of sensors, an actuator, and a control system, we can modify the system's behavior as desired. We can add an actuator with which we can apply a force _f_ to the block.

IMAGE MASS SPRING EQUATION W FORCE

This free-body diagram leads to the equation 

IMAGE MASS SPRING W FORCE 

Let's also assume that we have sensors capable of detecting the block's position and velocity. We now propose a control law which computes the force that should be applied by the actuator as a function of the sensed feedback.

IMAGE CONTROL LAW

Using this logic, we can set the control gains, kv and kp, to cause the closed-loop system to appear to have any second system behavior that we want since we can control the amount of force being added to the system.

We just need to cover one more topic before reaching the final PD controller equation: control-law partitioning. 

This method partitions the controller into a model-based portion and a servo portion. Basically, our goal is to shield the system's parameters (_m_, _b_, and _k_) from the servo portion. This is done by having the model-based portion make use of the knowledge of _m_, _b_, and _k_ so that it can reduce it the system to appear like a unit mass to the servo portion. This heavily simplifies the servo portion by just having us chose gains to control a system composed of a single unit mass (no friction, stiffness, etc. to worry about). We do this by having the model-based portion appear in a control law of the form:

IMAGE MODEL CONTROL LAW

where we specifically choose _alpha_ and _beta_ so that if _f'_ is taken as a new function input to the system, the system appears to be a unit mass. If we set the two force equations equal to each other (equating the last two equations) we get that:

IMAGE FORCE COMBINED

Now, it's pretty clear that if we want the system to look like a unit mass from the _f'_ input, we need to choose alpha and beta as follows:

IMAGE A AND B

By plugging these in, we can see that:

IMAGE F' = x dot dot

This is the equation of motion for a unit mass. If we design a control law to compute _f'_ like we did for _f_ before, we get that _f'_ is also equal to: 

IMAGE F GAINS

If we combine the two equations for _f'_ and rearrange the variables, we get that 

IMAGE BEFORE PD 

Now, we can finally define the equation for a PD controller. The trajectory is given by a function of time, xd(t), that specified the desired position of the block. Let's assume the first two derivatives of the trajectory exist, meaning that the trajectory is smooth, and that they exist at all times t. Let's also define the servo error between desired and actual trajectory as 

IMAGE servo error pt. 2

Thus, the servo-control law that will cause trajectory following is 

IMAGE SERVO CONTROL LAW

Combine that with the equation we came up with for motion of a unit mass 

JUMP TO final equation.

We figured out what our force applied should be to the mass to make it reach a desired position. The torque applied should be difference between desired and actual since you only want to push it to desired position. This is a second-order differential equation for which we can choose the coefficients, so we can design any response we wish. Such an equation is sometimes said to be written in error space, because it describes the evolution of errors relative to the desired trajectory. 

Now let's **finally** take a look at the `doControl()` method.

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