## Introduction 

Welcome to the IHMC Open Robotics Software Tutorial: Whole Body Controller Core Introduction!

These tutorials will give a basic overview of the IHMC software developed in pursuit of modeling efficient and dynamic walking movement. Our hope is that this tutorial set will provide an understanding of the whole-body controller core’s structure that we use here at IHMC, and will allow others to use and adapt this software to their own projects.

Let's start with an introduction to the Simulation Construction Set (SCS). SCS is a full-featured software package for easily and quickly creating simulations of mechanical devices, biomechanical systems, and robots. With it you can:

- Accurately and quickly (Order N) simulate rigid body physics.
- Access all joint positions, velocities, and torques.
- Define ground contour and ground contact models.
- Plot real-time graphs of any variable.
- Playback and rewind your simulations.
- Record and save data.
- Easily generate 3D graphics with texture mapping and camera controls.
- Import graphics from 3ds and vrml file formats.
- Modify parameters as your simulation is running.
- Expand your simulations using the Java based Application Programmers Interface (API).
- Output JPG images and QuickTime Movies with the click of a button.

SCS is easy to use, yet powerful enough for quickly creating complex simulations of robotic devices. Arbitrary control can be added to these devices as each degree of freedom automatically has a simulated actuator associated with it. For power users, the simulations are easily extensible, as they are implemented 100% in Java, with a documented Application Programmers Interface (API). With SCS, you can be on your way to simulating complex robotic systems without going through the tedious and error prone process of manually calculating equations of motion. You'll get immediate instantaneous feedback through both cartoon animations of your simulation, and through plots of any simulation variable. You'll have the power to quickly tweak your robot designs and control systems by the easy modification of your simulations. 

Overall, SCS is a very powerful tool that we will be using to simulate the design and motion of robotic devices. For more experience using SCS, we invite you to check out [Getting Started with Simulation Construction Set](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Simulation-Construction-Set). Using SCS, we will analyze the components and format of a standard PID controller. This is the industry’s most commonly used control system but, as with any stand-alone system, it has its shortcomings. So in the second half of the tutorial, we transition to the whole-body controller core (WBCC).

Unlike a lone controller, the WBCC has the flexibility to switch between different control frameworks (inverse dynamics, inverse kinematics, and virtual model), and provides feedback controllers which can be accessed independent of the active control mode. The WBCC also has a robust variable feedback system that simplifies the tracking of objectives and results.

We will briefly outline the purpose of each control framework, and observe how the controller core carries out a command in joint-space and in task-space. The final simulation demonstrates a quasi-static walking gait with a simple bipedal robot. This execution is made possible by the state machine framework, a feature responsible for the transitions between the sub-controllers that perform the micro-actions involved in walking (standing, transferring weight to one leg, and supporting one leg).

Resources concerning control theory concepts relevant to this tutorial can be found on the [Useful Additional Sources](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Useful-Additional-Resources) page. 

Let's get started with [Setting Up The Development Environment](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Setting-up-the-Development-Environment)!