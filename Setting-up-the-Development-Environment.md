## Introduction
Welcome! The purpose of this page is to set up the first example in your software environment. Let's get started!

## Step 1: Install Java 8, JavaFX 8, and Eclipse 
1. If you haven't yet installed Java or Eclipse, please visit [Installing Java and Eclipse](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Installing-Java-and-Eclipse) to get a step-by-step guide before continuing with the next steps.

## Step 2: Setting up Git
Open up Eclipse. In the top right corner, click on the "Open Perspective" button:

![OpenPerspectiveSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-OpenPerspective.png)

Select Git. The layout will change to include several new views, one of which is "Git Repositories". We need to clone this repository to access our tutorial materials; get the [clone link here](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials) and copy it. In Eclipse, select "Clone a Git repository". A pop-up window should show up with the address to the repo already populated (If not, paste the URL copied into the URI blank in the `Location` block). Note, that you can leave the `Authentication` block blank since the repository is public.

![ClonePopupSnapshot1](https://user-images.githubusercontent.com/44913703/82689179-b0105100-9c1f-11ea-81a3-bc02c3c0fdaf.png)

Click "Next >". In the next pop-up, select the `master` branch and click "Next >". Make sure the repo is cloned at the desired location. The repo can be cloned inside the eclipse workspace directory. This is the directory you selected when starting up eclipse (e.g. `/home/georg/eclipse-workspace` on Ubuntu or `C:\Users\georg\eclipse-workspace` on Windows), and then click "Finish".

![ClonePopupSnapshot2](https://user-images.githubusercontent.com/44913703/82689334-e8b02a80-9c1f-11ea-9c6a-67a5d381ffe0.png)

Your Git Repositories view should look like this:

![GitRepositoriesViewSnapshot1](https://user-images.githubusercontent.com/44913703/82689377-f9f93700-9c1f-11ea-9159-ec45aedfd4dd.png)

## Step 3: Specify Gradle version
This specification is necessary for smooth progression through this tutorial. Open the preferences dialog using the menus: Window > Preferences, then go to Gradle section and select the version 5.6.4 as shown below:
![SetGradleVersionSnapshot](https://user-images.githubusercontent.com/44913703/82689544-3e84d280-9c20-11ea-97ef-b7a54e968238.png)

Finish by selected "Apply and Close".

## Step 4: Import the mobile simulation project
Now it's time to go back to the Java perspective. In the top right corner of the screen click on the button: ![JavaPerspectiveButtonSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-JavaPerspectiveButton.png).

Start by importing the first simulation so we can get to know the Simulation Construction Set (SCS), our interactive GUI.
Go to: File > Import...
In the new window, select "existing Gradle Project":

![ImportPopupSnapshot1](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-ImportPopup1.png)

When prompted for the "Project root directory" select the Browse option. Inside your eclipse workspace folder, find and open "ihmc-open-robotics-software-tutorials", inside of which is the file "mobile-simulation":

![ImportPopupSnapshot2](https://user-images.githubusercontent.com/44913703/82689581-52303900-9c20-11ea-816d-13588e5afc51.png)

Click OK and then Finish. We use Gradle to manage our dependencies, meaning that it'll find and download the Jars (compiled Java libraries) required for the project and automatically set them up. This might take several minutes. At the bottom right corner of the IDE, you can see that Gradle is setting up the project in the background. Once the progression bar is gone, your "Package Explorer" view should look like this:

![PackageExplorerSnapshot1](https://user-images.githubusercontent.com/44913703/82689658-77bd4280-9c20-11ea-9f3b-3e6a0fd9bd19.png)

Now that you are all set up, it's time to start looking at the examples, starting with [Example 1: The Mobile Simulation!](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Example-1:-The-Mobile-Simulation)