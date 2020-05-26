Now that you've seen some of the tools that the IHMC software uses to advance its work, here is some advice for those wanting to implement those tools themselves. We'll quickly outline how to create your own project and how to give it the support of IHMC software libraries.

1. The easiest way to create a new project is using your OS preferred tool to create a directory with the name of your project and add three files inside of it: `settings.gradle.kts`, `build.gradle.kts`, and `gradle.properties`. Information about these can be found on the [IHMC Build Plugin page](https://github.com/ihmcrobotics/ihmc-build). You can also look at these identically named files, as they were declared in every example we observed in the earlier tutorial.
2. When the directory and the files have been created, you can import the directory as a Gradle project into Eclipse just as we've done throughout this tutorial. Note that the convention we use for the main source file is : `src/main/java`.
3. Here is a subset of the libraries that IHMC software provides:
   - euclid-core and euclid: These are libraries for general vector math and geometry.
   - simulation-construction-set: This library contains the simulation software.
   - simulation-construction-set-tools and ihmc-simulation-toolkit: These libraries provide extra tools for simulation. However, they are more experimental and are likely to evolve in the near future.
   - ihmc-robotics-toolkit: This library contains a large variety of tools: filters, rigid-body dynamics algorithms, linear algebra tools, etc.
   - ihmc-common-walking-control-modules: This is where the IHMC whole-body controller core and the IHMC walking controller live.

Using the structural information from this tutorial, you can use these tools and libraries to set your own objectives and simulate 3D outcomes. Be sure to send your projects our way so we can see how our software helps others! 

The IHMC Robotics team
