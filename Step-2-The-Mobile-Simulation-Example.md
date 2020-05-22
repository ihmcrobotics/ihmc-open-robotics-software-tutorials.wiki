Before introducing you to the IHMC whole-body controller core, let's quickly explore the Simulation Construction Set (aka SCS). SCS is the simulation environment that we will use throughout the rest of this tutorial. We will start by using a prexisting simulation of a child's mobile toy.

Open the class `MobileSimulation.java`:

![PackageExplorerSnapshot2](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-PackageExplorer2.png)

In the newly opened Java editor, right click anywhere on the code then in the context menu select "Run As" > "Java Application":

![RunAsSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-RunAs1.png)

Soon enough, SCS should appear:

![MobileSimulationSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/SCS-MobileSimulation1.png)

Click on the Simulate button to see the mobile animate:  
![SimulateButtonSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/SCS-SimulateButton.png)

When the simulation is done (the simulation time is set to `30s`), you can scrub through the simulation frames by left-clicking into a graph (e.g. the `t` time graph) holding down the mouse button and dragging left or right.

In the left region, under the search tab, variables can be searched for by name and added to a graph. For instance, try searching for one of the joint positions by typing `q_gimbal_` and then drag and drop one of the variables into any one of the graphs. SCS has a variety of useful features dedicated to efficiently debugging controllers. Easy variable plotting is one of them.

Note: The code in each project of this tutorial has been notated for user clarification, and to fully understand how the controllers work, it would be good practice to read through the provided class files before or after running the simulations. 

When you're ready, move on to the next step of this tutorial [Step 3](https://github.com/ihmcrobotics/dynamic-walking-tutorial-2018/wiki/Step-3-Robot-Arm-Simulation-with-Regular-PD-Controller).