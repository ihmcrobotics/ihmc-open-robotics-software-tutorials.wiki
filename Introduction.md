Welcome to the "IHMC Robotics: Dynamic Walking Tutorial 2018" on the IHMC Whole-body Controller Core (WBCC)!

This tutorial is a basic overview of the IHMC software developed in the pursuit of modeling efficient and dynamic walking movement. Our hope is that an understanding of the whole-body controller core’s structure, as provided by this tutorial, will allow others to use and adapt this software to their own projects.

Once introduced to the Simulation Construction Set, a user interface that provides real time 3D observation, we will analyze the components and format of a standard PID controller. This is the industry’s most commonly used control system but, as with any stand-alone system, it has its shortcomings. So in the second half of the tutorial, we transition to the whole-body controller core.

Unlike a lone controller, the WBCC has the flexibility to switch between different control frameworks, and provides feedback controllers which can be accessed independent of the active control mode. The WBCC also has a robust variable feedback system that simplifies the tracking of objectives and results. 

We will briefly outline the purpose of each control framework, and observe how the controller core carries out a command in joint-space and in task-space. The final simulation demonstrates a quasi-static walking gait with a simple bipedal robot. This execution is made possible by the state machine framework, a feature responsible for the transitions between the sub-controllers that perform the micro-actions involved in walking. 

Resources concerning control theory concepts relevant to this tutorial are listed below. These materials are not affiliated with the IHMC and all intellectual work belongs to the respective authors. 

[Introduction to Control Theory]( https://www.slideshare.net/MohammudHanifDewan/basic-control-theory)  
[PID Controllers](https://www.autonomousrobotslab.com/pid-control.html)  
[Task Space]( https://www.sciencedirect.com/topics/engineering/task-space
)   
[Joint Space](https://robotics.stackexchange.com/questions/2422/is-configuration-space-same-as-joint-space)   
[Task Space Control, Inverse Kinematics, and Whole Body Control](https://www.ncbi.nlm.nih.gov/books/NBK299036/
)  



Let's get started with the [Step 1](https://github.com/ihmcrobotics/dynamic-walking-tutorial-2018/wiki/Step-1-Setting-up-the-development-environment) wiki page!

