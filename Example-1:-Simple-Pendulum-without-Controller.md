## SimplePendulumSimulation.java

Let's walk through the contents of each file, starting with `SimplePendulumSimulation.java`. Every SCS simulation requires an instance of `us.ihmc.simulationconstructionset.SimulationConstructionSet` and a thread to run it. IHMC's convention is to create a 'simulation' class which instantiates an instance of `SimulationConstructionSet` and starting a new thread to run it. 

```
sim = new SimulationConstructionSet();
sim.startOnAThread();
```
With the import statements, these two lines of code in the constructor, and a main method to call the constructor, we are able to generate the following SCS GUI.

![scs gui](https://user-images.githubusercontent.com/44913703/83822256-225c4900-a696-11ea-83e0-46df68663382.png)

Before adding a robot, there are some basic parameters and settings for SCS that we should get familiar with. Take a look at the comments within `SimplePendulumSimulation.java` to see the other settings that create the simulation parameters and sets its properties. 