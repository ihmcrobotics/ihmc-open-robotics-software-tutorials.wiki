## Introduction 

This page will help you import the `whole-body-controller-core` project in Eclipse.

## Step 1: Setup Environment for Tutorials 
Go to [Setting up the Development Environment for Tutorials](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Setting-up-the-Development-Environment-for-Tutorials) to properly install Java and Eclipse, clone the `ihmc-open-source-software-tutorials` repository, and set up the Gradle.

## Step 2: Import the `whole-body-controller-core` project
Open Eclipse and go to the Java perspective. In the top right corner of the screen click on the button: ![JavaPerspectiveButtonSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-JavaPerspectiveButton.png).

Start by importing the first simulation so we can get to know the Simulation Construction Set (SCS), our interactive GUI.
Go to: _File -> Import..._
In the new window, select _existing Gradle Project_:

![ImportPopupSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-ImportPopup1.png)

When prompted for the _Project root directory_ select the Browse option. Inside your eclipse workspace folder, find and open _ihmc-open-robotics-software-tutorials_, inside of which is the folder _whole-body-controller-core_:

![newWBCCfolder](https://user-images.githubusercontent.com/44913703/83813675-6e51c280-a683-11ea-8007-653922fab63e.png)

Click _Next_ twice and then _Finish_. We use Gradle to manage our dependencies, meaning that it'll find and download the Jars (compiled Java libraries) required for the project and automatically set them up. This might take several minutes. At the bottom right corner of the IDE, you can see that Gradle is setting up the project in the background. Once the progression bar is gone, your _Package Explorer_ view should look like this:

![wbcc final](https://user-images.githubusercontent.com/44913703/83813701-7f9acf00-a683-11ea-9e69-b6f3123ea346.png)

Now that all the examples for this tutorial set are imported, it's time to start looking at the them, starting with [Example 1: The Mobile Simulation!](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-1:-The-Mobile-Simulation)