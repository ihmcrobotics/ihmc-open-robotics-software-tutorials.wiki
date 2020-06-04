## SimplePendulumSimulation.java

Let's walk through the contents of each file, starting with `SimplePendulumSimulation.java`. Every SCS simulation requires an instance of `us.ihmc.simulationconstructionset.SimulationConstructionSet` and a Thread to run it. IHMC's convention is to create a 'simulation' class which instantiates an instance of `SimulationConstructionSet` and starting a new `Thread` to run it. 

```
package us.ihmc.exampleSimulations.simplePendulum;

import us.ihmc.simulationconstructionset.SimulationConstructionSet;

/**
 * SimplePendulumSimulation
 */
public class SimplePendulumSimulation
{
   private SimulationConstructionSet sim;

   public SimplePendulumSimulation()
   {
      sim = new SimulationConstructionSet();

      Thread myThread = new Thread(sim);
      myThread.start();
   }

   public static void main(String[] args)
   {
      new SimplePendulumSimulation();
   }
}

```