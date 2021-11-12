#### PD Controllers

Heavy credit for this explanation goes to Introduction to Robotics, Mechanics, and Control 3rd Edition: Chapter 9 Linear control of manipulators by John J. Craig.

PD controllers are a closed-loop scheme that use the feedback from the joint sensors, or the actual trajectory, to compute the torques (open-loop schemes are only a function of the desired trajectory and its derivatives). When we say feedback from the joint sensors, we mean using the servo error, which is the difference between the desired and actual position and the difference between desired and actual velocity. 

![servo error](https://user-images.githubusercontent.com/44913703/85301856-ff8bac00-b46d-11ea-9c81-3a938455545c.png)

The control system can then compute how much torque is required of the actuators as some function of the servo error. The basic idea is to compute actuator torques that would tend to reduce servo errors. So how do we find that function of servo error? Let's take a look at a basic spring-mass system with friction to help us get there.

#### Control of Second-Order Systems 

![mass spring](https://user-images.githubusercontent.com/44913703/85301882-09adaa80-b46e-11ea-8073-f1503406662f.png)

Consider this diagram of a block of mass _m_ attached to a spring of stiffness _k_ and subject to friction of coefficient _b_. Also, the diagram shows the zero position and positive sense of _x_, the block's position. Assuming a frictional force proportional to the block's velocity, a free-body diagram of the forces acting on the block leads directly to the equation of motion, 

![mass spring equation](https://user-images.githubusercontent.com/44913703/85301937-1a5e2080-b46e-11ea-8dbc-f814d9a4b409.png)

This one-degree-of-freedom system is described by a second-order linear constant-coefficient differential equation, where the solution is a time function that specifies the motion of the block depending on the block's initial conditions. Suppose that the natural response of our second-order mechanical system isn't what we want it to be. It could be underdamped and oscillatory, and we want it to be critically damped. Though the use of sensors, an actuator, and a control system, we can modify the system's behavior as desired. We can add an actuator with which we can apply a force _f_ to the block.

![mass spring equation w force](https://user-images.githubusercontent.com/44913703/85301902-103c2200-b46e-11ea-9ec1-b63280312756.png)

This free-body diagram leads to the equation:

![mass spring w force](https://user-images.githubusercontent.com/44913703/85301965-2518b580-b46e-11ea-8619-006b3055f04c.png)

Let's also assume that we have sensors capable of detecting the block's position and velocity. We now propose a control law which computes the force that should be applied by the actuator as a function of the sensed feedback.

![control law](https://user-images.githubusercontent.com/44913703/85301996-306be100-b46e-11ea-882c-1b56cdb23c30.png)

Using this logic, we can set the control gains, kv and kp, to cause the closed-loop system to appear to have any second system behavior that we want since we can control the amount of force being added to the system.

We just need to cover one more topic before reaching the final PD controller equation: control-law partitioning. 

#### Control-law Partitioning

This method partitions the controller into a model-based portion and a servo portion. Basically, our goal is to shield the system's parameters (_m_, _b_, and _k_) from the servo portion. This is done by having the model-based portion make use of the knowledge of _m_, _b_, and _k_ so that it can reduce it the system to appear like a unit mass to the servo portion. This heavily simplifies the servo portion by just having us chose gains to control a system composed of a single unit mass (no friction, stiffness, etc. to worry about). We do this by having the model-based portion appear in a control law of the form:

![model control law](https://user-images.githubusercontent.com/44913703/85302649-0ff05680-b46f-11ea-8c1f-5f16675c7892.png)

where we specifically choose _alpha_ and _beta_ so that if _f'_ is taken as a new function input to the system, the system appears to be a unit mass. If we set the two force equations equal to each other (equating the last two equations) we get that:

![force combined](https://user-images.githubusercontent.com/44913703/85302045-45e10b00-b46e-11ea-8b75-ea28c7374fcf.png)

Now, it's pretty clear that if we want the system to look like a unit mass from the _f'_ input, we need to choose alpha and beta as follows:

![a and b](https://user-images.githubusercontent.com/44913703/85302062-4c6f8280-b46e-11ea-83c8-dd92e4b344fa.png)

By plugging these in, we can see that:

![f' =  x dot dot](https://user-images.githubusercontent.com/44913703/85302079-51cccd00-b46e-11ea-8416-766b2e66b2d9.png)

This is the equation of motion for a unit mass. If we design a control law to compute _f'_ like we did for _f_ before, we get that _f'_ is also equal to: 

![f gains](https://user-images.githubusercontent.com/44913703/85302097-55f8ea80-b46e-11ea-91cd-85710f5b46b8.png)

If we combine the two equations for _f'_ and rearrange the variables, we get that 

![before pd](https://user-images.githubusercontent.com/44913703/85302123-5d1ff880-b46e-11ea-8138-6d76e4812e41.png)

#### Trajectory-following Control

Now, we can finally define the equation for a PD controller. The trajectory is given by a function of time, xd(t), that specified the desired position of the block. Let's assume the first two derivatives of the trajectory exist, meaning that the trajectory is smooth, and that they exist at all times t. Let's also define the servo error between desired and actual trajectory as 

![servo error pt  2](https://user-images.githubusercontent.com/44913703/85302167-6741f700-b46e-11ea-98f9-1f0448f04d36.png)

Thus, the servo-control law that will cause trajectory following is:

![servo control law](https://user-images.githubusercontent.com/44913703/85302175-6b6e1480-b46e-11ea-90e0-00288f904ce4.png)

If rearranged and combined with the equation we came up with for motion of a unit mass, we can see that:

![error equation](https://user-images.githubusercontent.com/44913703/85302192-70cb5f00-b46e-11ea-9472-a4cc7d3237b7.png)

We figured out what our force applied should be to the mass to make it reach a desired position. The torque applied should be difference between desired and actual since you only want to push it to desired position. This is a second-order differential equation for which we can choose the coefficients, so we can design any response we wish. Such an equation is sometimes said to be written in error space, because it describes the evolution of errors relative to the desired trajectory. 

#### Steady State Error

If our model portion is perfect (our knowledge _m_, _b_, and _k_) and if there is no noise or initial error, our block will follow the desired trajectory exactly. However, usually, there is some external disturbances or noise. Let's analyze how this looks in our PD error equation. With the additional input, _fdist_, a disturbance forcing function, to our closed-loop system, the error equation now takes the form: 

![error with force](https://user-images.githubusercontent.com/44913703/85302230-804aa800-b46e-11ea-9129-02f36ad6975d.png)

In this simple pendulum example, we know that _fdist_ is a constant. In this case, we can perform a steady-state analysis by analyzing the system at rest, meaning that the derivatives of all system variables are zero). Setting the derivatives to zero in the last equation yields the steady-state equation:

![steady](https://user-images.githubusercontent.com/44913703/85302244-86d91f80-b46e-11ea-80c5-cb169de00e19.png)

or

![steady pt  2](https://user-images.githubusercontent.com/44913703/85302260-8ccf0080-b46e-11ea-874e-d1e6e784a1e6.png)

The value of e given by the previous equation represents a steady-state error. Thus, it is clear that the higher the positional gain, the smaller the steady-state error will be. This is why we choose our positional gain to be 350.

#### PID Controller

Now, we are finally ready to introduce the integral term. In order to eliminate steady-state error, a modified control law is sometimes used. The modification involves the additional of an integral term to the control law, making it:

![integral added](https://user-images.githubusercontent.com/44913703/85302305-98222c00-b46e-11ea-813e-51f203d63b18.png)

which results in the error equation 

![error integral added](https://user-images.githubusercontent.com/44913703/85302319-9ce6e000-b46e-11ea-8b7b-131ca086a1d5.png)

The term is added so that the system will have no steady-state error in the presence of constant disturbances. It continuously sums error, pushing or pulling the process until the process variable equals the set point. With this control law, the system becomes a third-order system, and one can solve the corresponding third-order differential equation to work out the response of the system in initial conditions. Often, the integral gain (_ki_) is kept quite small so that the third-order system is "close" to the second-order system without this added term. This is why we set our integral gain is 10. Also, the 
![e dot dot](https://user-images.githubusercontent.com/44913703/85306158-b4749780-b473-11ea-9f74-6e0e18b05496.png) component is usually disregarded as it adds very little to the controller. This form of control law is the PID control law. 

![final pid form](https://user-images.githubusercontent.com/44913703/85306159-b4749780-b473-11ea-9063-7a00556ea6e9.png)