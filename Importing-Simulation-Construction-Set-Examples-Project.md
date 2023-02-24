## Import `simulation-construction-set-examples` Project
Open Eclipse and go to the Java perspective. In the top right corner of the screen click on the button: ![JavaPerspectiveButtonSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-JavaPerspectiveButton.png).

Go to: _File -> Import..._
In the new window, select _existing Gradle Project_:

![ImportPopupSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-ImportPopup1.png)

When prompted for the _Project root directory_ select the Browse option.

**IMPORTANT**: Select the folder _simulation-construction-set-examples_ inside the _ihmc-open-robotics-software-tutorials_ folder inside your eclipse workspace folder:

![image](https://user-images.githubusercontent.com/109972505/221023676-5315f726-8407-45f4-a597-d336c45d7cc4.png)

Click _Next_, make sure the "Override workspace settings" is unchecked:

![image](https://user-images.githubusercontent.com/15932806/128208738-dc1a7b56-3bd6-4883-ac8e-e0d5ae0db630.png)

Click _Next_ again and then _Finish_. We use Gradle to manage our dependencies, meaning that it will find and download the Jars (compiled Java libraries) required for the project and automatically set them up. This might take several minutes. At the bottom right corner of the IDE, you can see that Gradle is setting up the project in the background. Once the progression bar is gone, your _Package Explorer_ view should look like this:

![scs examples](https://user-images.githubusercontent.com/44913703/87187526-e595fa00-c2b2-11ea-90ba-76f2091b7a5e.png)

Now that all the examples for this tutorial set are imported, it's time to start looking at the them, starting with [Example 1: Mobile Simulation](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-1:-The-Mobile-Simulation)!