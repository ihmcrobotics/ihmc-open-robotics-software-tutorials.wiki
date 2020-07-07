## Introduction
Welcome! The purpose of this page is to set up the projects in your software environment. This is independent from the [Getting Started with Eclipse](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse) guide. **In other words, you shouldn't to go through [Getting Started With Eclipse](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse) to set up your workspace for tutorial use.** In fact, if the IHMC Open Robotics Software is checked out alongside the tutorials, the code will most likely not compile due to different versioning. Let's get started!

## Step 1: Install Java 8, JavaFX 8, and Eclipse 
1. If you haven't yet installed Java or Eclipse, please visit [Getting Started with Eclipse](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-With-Eclipse) and perform steps 1 - 5 to properly install all necessities. 

## Step 2: Setting up Git
Open up Eclipse. In the top right corner, click on the "Open Perspective" button:

![OpenPerspectiveSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-OpenPerspective.png)

Select Git. The layout will change to include several new views, one of which is "Git Repositories". We need to clone this repository to access our tutorial materials; get the [clone link here](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials) and copy it. In Eclipse, select "Clone a Git repository". A pop-up window should show up with the address to the repo already populated (If not, paste the URL copied into the URI blank in the `Location` block). Note, that you can leave the `Authentication` block blank since the repository is public.

![ClonePopupSnapshot1](https://user-images.githubusercontent.com/44913703/82689179-b0105100-9c1f-11ea-81a3-bc02c3c0fdaf.png)

Click "Next >". In the next pop-up, select the `master` branch and click "Next >". Make sure the repo is cloned at the desired location. The repo can be cloned inside the eclipse workspace directory. This is the directory you selected when starting up eclipse (e.g. `/home/YourHomeFolder/eclipse-workspace` on Ubuntu or `C:\Users\YourHomeFolder\eclipse-workspace` on Windows), and then click "Finish".

![ClonePopupSnapshot2](https://user-images.githubusercontent.com/44913703/82689334-e8b02a80-9c1f-11ea-9c6a-67a5d381ffe0.png)

Your Git Repositories view should look like this:

![GitRepositoriesViewSnapshot1](https://user-images.githubusercontent.com/44913703/82689377-f9f93700-9c1f-11ea-9159-ec45aedfd4dd.png)

## Step 3: Specify Gradle version
This specification is necessary for smooth progression through this tutorial. Open the preferences dialog using the menus: Window > Preferences, then go to Gradle section and select the version 5.6.4 as shown below:
![SetGradleVersionSnapshot](https://user-images.githubusercontent.com/44913703/82689544-3e84d280-9c20-11ea-97ef-b7a54e968238.png)

Finish by selected _Apply and Close_.