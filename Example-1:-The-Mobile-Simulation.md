## Introduction

Before introducing you to the IHMC whole-body controller core, let's quickly explore the Simulation Construction Set (aka SCS). SCS is the simulation environment that we will use throughout the rest of this tutorial set. We will start by using a prexisting simulation of a child's mobile toy.

## Understanding the Contents of the Project

Before we hop into the simulation, let's try to understand the code a bit better. 

1. `MobileRobot.java` represents the child's mobile toy using a tree structure of 21 gimbal joints (63 degrees of freedom total). The class creates a top (fixed) link that serves as the base of the mobile, and then creates a gimbal joint at the top of the mobile, attaches a crossbar to the top gimbal joint, and proceeds to attach a new gimbal joint on each point of the cross bar. On each point of the smaller crossbar, another gimbal joint is added with a toy link attached. 

2. `MobileSimulation.java` sets up and starts (launches SCS) the simulation of mobile toy designed in `MobileRobot.java`.

For a more thorough explanation, I invite you to read through the code in the files. The code in each project of this tutorial has been notated heavily for user clarification, and to fully understand how the controllers work, it would be good practice to read through the provided class files before or after running the simulations. 

## Run the Simulation

Now we are ready to simulate the mobile. Open the file `MobileSimulation.java`:

![PackageExplorerSnapshot2](https://user-images.githubusercontent.com/44913703/82690222-6b85b500-9c21-11ea-8e06-96a3c7d0fe50.png)

In the newly opened Java editor, right click anywhere on the code then in the context menu select "Run As" > "Java Application":

![Screenshot from 2020-05-22 15-23-08](https://user-images.githubusercontent.com/44913703/82707115-0d68ca00-9c41-11ea-854f-8a7bd2873fad.png)

Soon enough, SCS should appear:

![Screenshot from 2020-05-22 15-20-52](https://user-images.githubusercontent.com/44913703/82707178-25d8e480-9c41-11ea-8f71-275cc34f5ec4.png)

Click on the Simulate button to see the mobile animate:  
![SCS-SimulateButton](https://user-images.githubusercontent.com/44913703/82707202-34bf9700-9c41-11ea-8192-5027004454ea.png)

When the simulation is done (the simulation time is set to `30s`), you can scrub through the simulation frames by left-clicking into a graph (e.g. the `t` time graph) holding down the mouse button and dragging left or right.

In the left region, under the search tab, variables can be searched for by name and added to a graph. SCS has a variety of useful features dedicated to efficiently debugging controllers. As part of a user-friendly feedback process, the WBCC creates tons of `YoVariable`s that are available via the Simulation Construction Set GUI. `YoVariable`s act just like regular variables, such as a `double` but is called `YoDouble`, but the real difference is that they can be monitored in SCS, allowing for the tracking of individual objectives and thus ensuring that every stage inside the program is behaving as expected. As an example, try searching for one of the joint positions by typing `q_gimbal_` and then drag and drop one of the variables into any one of the graphs. For reference, the notation of variable is as follows: 

For the joint state: 
- q: position or angle of a joint
- qd or qDot: linear or angular velocity
- qdd: acceleration of the joint
- tau: torque at the joint

For PD control gains:
- k or kp: proportional gain (stiffness)
- b or kd: derivative gain (dampening)

When you're ready, move on to the next example of this tutorial [Example 2: Robot Arm Simulation with Regular PD Controller](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-2:-Robot-Arm-Simulation-with-Regular-PD-Controller).