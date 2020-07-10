## Introduction 

This page will help you import the `whole-body-controller-core` project in Eclipse.

## Step 1: Setup Environment for Tutorials 
Go to [Setting up the Development Environment for Tutorials](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Setting-up-the-Development-Environment-for-Tutorials) to properly install Java and Eclipse, clone the `ihmc-open-source-software-tutorials` repository, and set up the Gradle.

## Step 2: Import the `whole-body-controller-core` project
Open Eclipse and go to the Java perspective. In the top right corner of the screen click on the button: ![JavaPerspectiveButtonSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-JavaPerspectiveButton.png).

Go to: _File -> Import..._
In the new window, select _existing Gradle Project_:

![ImportPopupSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-ImportPopup1.png)

When prompted for the _Project root directory_ select the Browse option. Inside your eclipse workspace folder, find and open _ihmc-open-robotics-software-tutorials_, inside of which is the folder _whole-body-controller-core_:

![newWBCCfolder](https://user-images.githubusercontent.com/44913703/83813675-6e51c280-a683-11ea-8007-653922fab63e.png)

Click _Next_. Ensure that _Specific Gradle version_ is selected with 5.6.4. If not, click _Override workspace settings_, select _Specific Gradle version_, and then select 5.6.4. 

![new scs gradle](https://user-images.githubusercontent.com/44913703/87187523-e2027300-c2b2-11ea-9281-7d49433ea489.png)

Click _Next_ again and then _Finish_. We use Gradle to manage our dependencies, meaning that it will find and download the Jars (compiled Java libraries) required for the project and automatically set them up. This might take several minutes. At the bottom right corner of the IDE, you can see that Gradle is setting up the project in the background. Once the progression bar is gone, your _Package Explorer_ view should look like this:

![new wbcc package](https://user-images.githubusercontent.com/44913703/87187864-78cf2f80-c2b3-11ea-98e8-91278cb3b637.png)

Now that all the examples for this tutorial set are imported, it's time to start looking at the them, starting with [Example 1: Robot Arm Simulation with Regular PD Controller!](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-1:-Robot-Arm-Simulation-with-Regular-PD-Controller)