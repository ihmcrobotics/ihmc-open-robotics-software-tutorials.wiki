## Introduction

Welcome! Let's get you set up with IHMC's software through Eclipse. Credit for this guide goes to Jerry Pratt. The purpose of this page is to detail every step required to fully set up a software environment with IHMC's software. The duration to complete setup is roughly 2 hours. For IHMC employees, if you are using it and anything is out of date/you are running into errors, ask on the #help-desk Slack channel for help. For the general public, if you are using it and anything is out of date/you are running into errors, email us at robotsupport@ihmc.us and we will try to work with you to update it. Let's get started with installation! 

## Step 1: Start from a Fresh 64 bit Windows Computer using Windows 10, Ubuntu 16.04, or Ubuntu 18.04 Operating System
If you have Eclipse, Java JDK, or Gradle, ensure that they are Eclipse 2020-03, Java JDK 1.8 with JavaFX 8, and Gradle version 5.6.4. **Any wrong version of Gradle will probably crash**, so if you have a Gradle version installed already, please ensure it is version 5.6.4. If you don't have any/some of these installed, don't worry, we will be going over how to install them in a later step. 

This guide assumes you use the Windows 10, Ubuntu 16.04, or Ubuntu 18.04 operating system. There are a few things that are specific to these operating systems in the setup. If you are using a different operating system, then one of the other setup guides will be a better place to start.
## Step 2: Install Java JDK and JavaFX 
**[Level: Java Beginner]**

**Important note: Without JavaFX, the workspace will not compile.**

### Windows 
1. Find the download link [here](https://www.azul.com/downloads/zulu-community/?architecture=x86-64-bit&package=jdk). Use the filter options to input the following parameters.

![download](https://user-images.githubusercontent.com/44913703/83281385-a6e22f80-a19d-11ea-85e2-e2d9455c608b.png)

2. Create a folder called `Java` in Program Files, so the path should be `C:Program Files/Java/`.

![java folder](https://user-images.githubusercontent.com/44913703/83281719-1fe18700-a19e-11ea-91ab-cde1c92920bc.jpg)

3. Now, right click on the Java JDK download and choose "Extract All". Choose the directory just created to unzip into (`C:Program Files/Java/`). 

![extract (2)](https://user-images.githubusercontent.com/44913703/83282514-4fdd5a00-a19f-11ea-8323-9d8d311e1b78.jpg)

4. Set `JAVA_HOME`. Use [this link](https://javatutorial.net/set-java-home-windows-10) to get steps to set `JAVA_HOME` and ensure it was set up correctly. Do all the steps. The variable value should be the path to your Java JDK directory, which if done the same as in this guide, should be the following.

![java_home (2)](https://user-images.githubusercontent.com/44913703/83282605-77342700-a19f-11ea-91f6-ffbaba8d70fe.jpg)

### Ubuntu 16.04 

1. Install Java 8 and JavaFX 8 by simply runnning the following in a terminal. This will install OpenJDK and JavaFX on your system. This option will require you to trust some additional certificates during the installation of Eclipse later.

```sh
sudo apt-get install openjdk-8-jdk openjfx
```
### Ubuntu 18.04

1. Install Java 8 by running the following in a terminal. 

```sh
sudo apt install openjdk-8-jdk
```

2. If you already have a version of JavaFX installed that isn't JavaFX 8, you may need to purge your existing OpenJFX installation. Do so by running the following in a terminal. 

```sh
sudo apt purge openjfx*
sudo apt purge libopenjfx*
```
3. Install JavaFX 8 by running the following in a terminal. The second command will prevent Ubuntu from automatically updating JavaFX to version 11.

```sh
apt install openjfx=8u161-b12-1ubuntu2 libopenjfx-jni=8u161-b12-1ubuntu2 libopenjfx-java=8u161-b12-1ubuntu2
apt-mark hold openjfx libopenjfx-jni libopenjfx-java
```

**Note: For Ubuntu 18.04, there is another necessary step to get JavaFX to properly work in Eclipse, but that step comes later in this guide after the installation of Eclipse.**

## Step 3: Install Eclipse 2020-03
**[Level: Eclipse Beginner]**

Eclipse is an IDE (Integrated Development Environment). It is where you write and launch Java code. It has some nice plugins that allow you to do just about everything you need from Eclipse itself and rarely need to do anything from outside of Eclipse. This guide tries to do everything it can from inside Eclipse when possible.

### Windows 
1. Go to the Eclipse [Download page](https://www.eclipse.org/downloads/).
2. Find the Download 64 bit button for the most recent version. As of May 2020 it was Eclipse IDE 2020-03. Whatever the most recent is will likely work for the following instructions. 
3. Click on the "Download 64 bit" button. 
4. Click on "Download". `eclipse-inst-win64.exe` should download to your computer and show up in the bottom of your browser, or the downloads directory for your browser.
5. Run eclipse-inst-win64.exe. It will start the Eclipse installer, with lots of possible options. Choose the first one (Eclipse IDE for Java Developers)

![eclipse dev](https://user-images.githubusercontent.com/44913703/83281969-86ff3b80-a19e-11ea-8af2-c9a3768564c3.png)

If you get this pop-up, don't worry. 

![browse ](https://user-images.githubusercontent.com/44913703/83166977-4687bb00-a0d5-11ea-8d1b-47eb38d9c1b3.jpg)

Choose "Yes" and go to the place you extracted the Java JDK download into (`C:ProgramFiles\Java`). Now, look up "javaw.exe" in the top right search bar. Choose the first option and click "Open". 

![javaw (2)](https://user-images.githubusercontent.com/44913703/83283061-31c42980-a1a0-11ea-89c8-44b5c196e0b8.jpg)

6. On the next screen, the "Java 1.8+ VM" path should already be found. Set the Installation Folder to C:\eclipse\java-2020-03 (change the 2020-03 to the version you are installing). 

**Note: You may have to create that directory using the File Explorer first if it is telling you it cannot write to that folder. Select to create a start menu entry and a desktop shortcut. Click on Install.**

![install eclipse](https://user-images.githubusercontent.com/44913703/83283132-528c7f00-a1a0-11ea-8f1b-7bdd35eec7fc.jpg)

7. Accept all of the license agreements. Click on remember accepted licenses whenever the choice shows. Trust any certificates it asks you about.
8. Click on Launch when it is done. It will ask you for a workspace location. For the general public, type in `C:\Workspaces\EclipseWorkspace`. For IHMC employees, we recommend `C:ProgramData\eclipse\workspace`. Click "Use this as the default and do not ask again". Click Launch.

![eclipse workspace](https://user-images.githubusercontent.com/44913703/83283211-764fc500-a1a0-11ea-860a-f80a191d2100.png)

9. A Welcome Screen will come up. This has a lot of tutorials and such. You might want to explore things later. But for now, X out of it, or click the Workbench arrow to get into eclipse. Exit Eclipse for now. We'll get back to it in a bit. Find the Eclipse launching icon, right click on it, and pin it to the taskbar on the bottom of your screen so you can quickly launch it later.

### Ubuntu 16.04 

1. Go to the [Eclipse Download page](https://eclipse.org/downloads/). When the eclipse installer window pops up, make sure to pick "Eclipse IDE for Java Developers".
2. Find the Download 64 bit button for the most recent version. As of May 2020 it was Eclipse IDE 2020-03. Whatever the most recent is will likely work for the following instructions.
3. Click on the "Download 64 bit" button.
4. Click on "Download". ` eclipse-inst-linux64.tar.gz` should download to your computer and show up in the bottom of your browser, or the downloads directory for your browser.
5. To run the installer after the download execute the following commands in a terminal:

```
cd ~/Downloads
tar -zxf eclipse-inst-linux64.tar.gz
cd eclipse-installer
./eclipse-inst
```
5. When the window pops up, choose the first option (Eclipse IDE for Java Developers). Choose "Install". After installation, click "Launch".
6. When launching Eclipse you must select a location for your new workspace before continuing. This folder will contain all projects and imports saved in the workspace. We recommend `/home/YourUsername/eclipse-workspace`.
7. A Welcome Screen will come up. This has a lot of tutorials and such. You might want to explore things later. Feel free to close the "Welcome", "Task List" and the "Outline" views as well to clear some space on your monitor.
7. After the installation is finished and you have started Eclipse for the first time from the launcher you can right click the icon in the dock/launcher and select `Lock to Launcher` to be able to easily start Eclipse again. If you skip this step, you can run Eclipse from a terminal using `./eclipse/java-oxygen/eclipse/eclipse` where you modify the path to the installation.

### Ubuntu 18.04
1. Open "Ubuntu Software" and search for Eclipse. Ensure you choose "Eclipse IDE for Software Developers" and install the application. 
2. Once installed, launch the application. 
3. When launching Eclipse you must select a location for your new workspace before continuing. This folder will contain all projects and imports saved in the workspace. We recommend `/home/YourUsername/eclipse-workspace`.
4. A Welcome Screen will come up. This has a lot of tutorials and such. You might want to explore things later. Feel free to close the "Welcome", "Task List" and the "Outline" views as well to clear some space on your monitor.
5. After the installation is finished and you have started Eclipse for the first time from the launcher you can right click the icon in the dock/launcher and select `Add to Favorites` to be able to easily start Eclipse again. If you skip this step, you can run Eclipse from a terminal using `./eclipse/java-oxygen/eclipse/eclipse` where you modify the path to the installation.

## Step 4 (Windows Only): Make Changes for Long Paths in Windows
**[Level: Java Intermediate]**

1. Follow the instructions #1 and #2 at [Long Paths in Windows](https://confluence.ihmc.us/display/PUBLIC/Long+Paths+in+Windows).
2. Reboot to make sure all changes have taken place.

## Step 5: Fix Some Eclipse Settings
**[Level: Java Intermediate]**

Some of these settings are required to do anything. Some will make your life easier. 

1. Exit Eclipse if it is running.
2. Edit the -Xms and -Xmx lines in your [eclipse installation directory]/eclipse.ini file (If installed as described above, C:/eclipse/java-2020-03/eclipse/eclipse.ini for Windows 10 and ~/eclipse/java-2020-03/eclipse.ini for Ubuntu 16.04/18.04). 

For Windows:

![eclipse folder](https://user-images.githubusercontent.com/44913703/83283367-bc0c8d80-a1a0-11ea-8258-f0b776cac160.jpg)

For Ubuntu 16.04/18.04:

![ubuntu eclipse](https://user-images.githubusercontent.com/44913703/83423768-11d77480-a3f1-11ea-83a7-b8d11269c944.png)

Change them to read  -Xms1024m and -Xmx4096m . (You might need to adjust these depending on RAM capacity, 1g and 4g are good for computers with 16GB of RAM). This will give Eclipse more memory to work with.

![config settings](https://user-images.githubusercontent.com/44913703/83283424-d21a4e00-a1a0-11ea-8da8-084a4f562a30.jpg)

3. In Preferences, under Java→Compiler→Errors/Warnings, expand Deprecated and restricted API. Change "Forbidden reference (access rules)" from "Error" to "Ignore". Click Apply. Accept doing a full build if it asks you. Then click Apply and Close.

![warnings](https://user-images.githubusercontent.com/44913703/83283589-14dc2600-a1a1-11ea-88f4-f69c11b2809d.jpg)

4. (Windows Only) Start Eclipse. Go to Window→Preferences Select the General→Workspace tab. Set the text file encoding to UTF-8 and the New text file line delimiter to Other: Unix.

![edit](https://user-images.githubusercontent.com/44913703/83283531-f7a75780-a1a0-11ea-9bdd-31b71f9549c2.jpg)

5. (Ubuntu 18.04 Only) In order to get JavaFX 8 to properly function, you must install e(fx)clipse. In Eclipse in the menu bar, choose "Help"->"Eclipse Marketplace..." In the Search tab, search for e(fx)clipse. Click "Install" and accept all necessary fields.

![efxclipse](https://user-images.githubusercontent.com/44913703/83551624-305f6d80-a4ce-11ea-8a7a-34ffc44bd9bd.png)

## Step 6: Clone IHMC Code Repositories
**[Level: Git/Bitbucket Beginner]**

In this guide, we will do everything under a `repository-group`. The only purpose of the `repository-group` is to make it easy to get all the projects set up nicely. There is no actual code in repository-group. It sets up the framework for installing code from other repositories underneath it. The Gradle script for `repository-group` will clone necessary repositories for the projects beneath it and bundle them together cohesively. In other words, other projects will be cloned within `repository-group` and will then be treated as one code base in Eclipse. 

The code that will be cloned for `repository-group` will be enough to run most things. However, if you start to develop on a lot of projects at that point you will need to become more of an expert in git, repositories, etc. For now, do the following.

1. Run Eclipse. Open the Git Perspective. You can do this either by going to Window->Perspective→Open Perspective→Other... and Choosing Git, or clicking on the Open Perspective Button in the top right corner and choosing Git.

![image2019-3-21_12-35-28](https://user-images.githubusercontent.com/44913703/83173750-fe6d9600-a0de-11ea-9ae0-d5ff06451e75.png)

2. Make the directory on your computer  C:\repos\ for Windows 10 and ~\repos\ for Ubuntu 16.04/18.04 Note: If you have a big and fast extra drive at D: or somewhere else, you can also put it there.

3. The IHMC repositories are on both Github and Bitbucket. We push our work to Bitbucket, and then mirror it on Github. Thus, you can clone `repository-group` from either location. To clone from Github, go to [this link](https://github.com/ihmcrobotics/repository-group) and click on the green "Clone or Download" button. Then, click on the boxed button in order to copy the link. 

![repo group](https://user-images.githubusercontent.com/44913703/83205027-09dab480-a113-11ea-981e-4b6d7d144bb8.jpg)

To clone from Bitbucket, go to [this link](https://stash.ihmc.us/projects/LIBS/repos/repository-group/browse) and click on the Clone button. 

![clone one](https://user-images.githubusercontent.com/44913703/83283701-3d642000-a1a1-11ea-85a2-22f4e2c6451e.png)

In the box that pops up, highlight the URL and do CTRL-C to copy it.

![copy](https://user-images.githubusercontent.com/44913703/83283804-61276600-a1a1-11ea-8fb7-e08e9adbd14c.png)

4. Go back to Eclipse. Make sure you are still in the Git Perspective. Click on the Clone Git Repository Button.

![clone repo](https://user-images.githubusercontent.com/44913703/83283856-7d2b0780-a1a1-11ea-9af4-c65361d58b77.png)

5. A pop-up window should show up with the address to the repo already populated (If not, paste the URL copied into the URI blank in the `Location` block). Note that you can leave the `Authentication` block blank since the repository is public. Hit Next.

![repo group 2](https://user-images.githubusercontent.com/44913703/83283912-9633b880-a1a1-11ea-9749-c2a71c3e69dc.jpg)

6. Set the local directory to C:\repos\repository-group for Windows and ~\repos\repository-group for Ubuntu 16.04/18.04. Hit Finish.  repository-group should load on your computer. 

![repo group down](https://user-images.githubusercontent.com/44913703/83284135-eca0f700-a1a1-11ea-9a00-ed0fa7d29915.png)

7. Now we need to clone the IHMC Open Robotics Software. To clone from Github, go to [this link](https://github.com/ihmcrobotics/ihmc-open-robotics-software) and follow the same steps as above to clone. To clone from Bitbucket, go to [this link](https://stash.ihmc.us/projects/LIBS/repos/ihmc-open-robotics-software/browse) and follow the same steps as above to clone. 
8. Go back to Eclipse. Make sure you are still in the Git Perspective. Click on the Clone Git Repository Button. The info should be automatically entered. Click Next twice.

![open source repo](https://user-images.githubusercontent.com/44913703/83284183-004c5d80-a1a2-11ea-9de5-e17e58ba4a44.jpg)

9. Change the location to C:\repos\repository-group\ihmc-open-robotics-software for Windows 10 and ~\repos\repository-group\ihmc-open-robotics-software for Ubuntu 16.04/18.04. Click Finish. The software will be pulled. There is quite a bit, so be patient. It'll take about ten minutes to load it all.

![open source 2](https://user-images.githubusercontent.com/44913703/83284242-178b4b00-a1a2-11ea-8665-7e93591adf52.jpg)

## Step 7: Specify Gradle Version 
**[Level: Eclipse Beginner]**

Anytime you clone a repo or import new code, you need to import gradle project so that Eclipse knows about your code and sets up everything nicely. 

1. Open the preferences dialog using the menus: Window -> Preferences, then go to Gradle section and select the version 5.6.4.

![gradle](https://user-images.githubusercontent.com/44913703/83284335-27a32a80-a1a2-11ea-92e0-bcc70f92141f.jpg)

2. Finish by selecting "Apply and Close".

## Step 8: Import the Project
**[Level: Eclipse Beginner]**

1. Run Eclipse. In Eclipse, go to File→Import → Gradle → Existing Gradle Project. Click Next. Click Next if the Gradle Welcome Page shows up.

![gradle exist](https://user-images.githubusercontent.com/44913703/83284500-515c5180-a1a2-11ea-9860-ce70fcbf302d.jpg)

2. Browse to the Project Root Directory C:\repos\repository-group for Windows 10 and ~\repos\repository-group for Ubuntu 16.04/18.04. Click Next.

![another one](https://user-images.githubusercontent.com/44913703/83284651-9d0efb00-a1a2-11ea-9910-f0d5de9916cb.jpg)

3. Import options should now look like this. If gradle version is not updated, select "Override workspace settings", select "Specific Gradle version", and then select 5.6.4.

![next](https://user-images.githubusercontent.com/44913703/83284698-af893480-a1a2-11ea-91a0-23f1b32df6de.jpg)

4. Click Next. This will process the various Gradle files, jar files, and figure out the directory structure. Then click Finish. This will import the Gradle projects. These steps each take a few minutes. It will take a little while the first time you refresh the Gradle because it is downloading all the JARs necessary and configuring all the dependencies to put the project together. 
5. Wait until all of the Eclipse messages in the lower right of the Eclipse screen are done. It will do some synchronizing, etc. Be patient. 
6. Compile the Code. (Project→Build All or CTRL-B). Give it a few minutes to finish compiling.
Make sure there are no compile errors. Check the Problems View Tab in the Java Perspective Window of Eclipse (Window->Perspective→Open Perspective→Other... Java(default) and Open.  Or click the J Java button on the top right of the screen.) Errors will be in red. There will be a lot of warnings.
7. If you face the following errors, go to Windows→Preference→Java→Installed JREs and change the location.  

![image (1)](https://user-images.githubusercontent.com/44913703/83181900-24993300-a0eb-11ea-9623-4afc17e76f76.png)

8. (Optional) If you are still having errors, try to configure Gradle on the Windows/Ubuntu 16.04/Ubuntu 18.04 platform by following [these steps](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Installing-and-Setting-Up-Gradle). Then, open "Command Prompt"/"Terminal" and follow the path into `repository-group`. If you set it up the same way in this guide, run this command to get into `repository-group`.

```sh
cd repos\repository-group
```

Then run this command to build the repository. 

```sh
gradle --info --stacktrace
``` 

If you receive a "BUILD SUCCESSFUL", you should be good to go. If not, please reach out to us at robotsupport@ihmc.us with your issue.

## Step 9: Run SpringFlamingoSimulation and AtlasFlatGroundWalkingTrack
**[Level: Eclipse Beginner]**

1. If Eclipse is not running, start it up.
2. Make sure you are in the Java Perspective Window of Eclipse. (Again, Window→Perspective→Open Perspective→Other... Java(default) and Open.  Or click the J Java button on the top right of the screen.)
3. Open SpringFlamingoSimulation.java. Easiest is CTRL-Shift-T and search for it and open it. Or you can do Navigate→Type and search for it.
4. Right Click. Select Run As→ Java Application. It may take a minute or two for the code base to compile if it isn't already compiled. *Note: Go to Run → Run Configurations. In the left sidebar, go to Java Application→SpringFlamingoSimulation. In tab "Classpath" check "Use temporary JAR to specify classpath ..." at the bottom if it is not checked. This will avoid long path issues.

![code](https://user-images.githubusercontent.com/44913703/83285139-5f5ea200-a1a3-11ea-8a14-929463103b94.png)

5. Push the Simulate button to have it simulate. Hit stop. Then play. Play around with the interface. X it out when done.
6. To change view in the viewport. Left click to and move the mouse to rotate the model and right click to rotate the camera. Press the mouse wheel and move the mouse up or down to zoom in or out.
7. Play around with plotting variables. Click and drag them from the variable list to a graph window to plot a variable. 8. Double click on the graph to change plotting parameters for the graph.
9. Open AtlasFlatGroundWalkingTrack.java. Run it as a Java application. Select a robot config when prompted. Search for the YoVariable walkCSG and set it to true (1.0). Hit the simulate button and watch it walk.

![atlas](https://user-images.githubusercontent.com/44913703/83279521-d8a5c700-a19a-11ea-8222-a59f47ef6773.jpg)

## Step 10: Git through Eclipse
**[Level: Git/Eclipse Expert]**

1. Use [these instructions](https://confluence.ihmc.us/display/PUBLIC/Eclipse+EGit+VCS+Plugin) to learn more about the Eclipse EGit VCS Plugin.
2. Follow them the best you can. For IHMC employees, if you find errors on that page, fix them.

## Step 11 (Optional for General Public): Apply IHMC Code Style
**[Level: Eclipse Beginner]**

1. Run Eclipse if it isn't running.
2. Open the Preferences Window (Window→Preferences).
3. Go to Java→Code Style→Formatter.
4. Click Import Button.

![format 1](https://user-images.githubusercontent.com/44913703/83285382-bebcb200-a1a3-11ea-98ad-f7053d1b6376.png)

5. Import C:\repos\repository-group\ihmc-open-robotics-software\ihmc-java-toolkit\CodeFormatTemplates\IHMCEclipseFormatter.xml for Windows 10 and ~\repos\repository-group\ihmc-open-robotics-software\ihmc-java-toolkit\CodeFormatTemplates\IHMCEclipseFormatter.xml for Ubuntu 16.04/18.04. Click Open. Then Click Apply and Close.

![format 2](https://user-images.githubusercontent.com/44913703/83285432-d1cf8200-a1a3-11ea-860e-cb9fd02fbf95.png)

## Step 12 (Optional for General Public): Pulling New Software
**[Level: Git/Bitbucket/Eclipse Beginner]**

As IHMC employees update software, you need to pull the new software. You should do this often. When programming new stuff, you should do it several times a day. If just using other stuff you should do it each day you use it. You want to stay up to date with the develop branch. The following instructions show how to stay up to date on develop. Later will show you how to do your own branch and keep it up to date with other code and check new things in.

1. In Eclipse, open the Git  perspective (Button in the top right corner).
2. Under the Git Repositories tab is listed all your open repositories. 
3. One at a time, right click on a repository and select "Pull...".

![format 3](https://user-images.githubusercontent.com/44913703/83285525-f88db880-a1a3-11ea-9cf8-85fc74c100fc.png)

4. The first time you do this for each repository, drop down When pulling: Rebase, click the "Configure upstream for push and pull" check box, and hit Finish.

![pull software](https://user-images.githubusercontent.com/44913703/83285994-da748800-a1a4-11ea-989b-e3955788d49a.png)

5. A window will pop up showing the results. For IHMC employees, if there are any errors mentioned, message in the #help-desk Slack channel. For general public, email us at robotsupport@ihmc.us and we will try to help.
6. Repeat for all of the listed repositories.
7. Go to the Java Perspective in Eclipse (Button in top right corner).
8. Find the Package Explorer Tab. If you can't find it, it might not be open. Do Window→Show View→Package Explorer.

![image2019-3-22_10-0-41](https://user-images.githubusercontent.com/44913703/83185373-7bedd200-a0f0-11ea-874a-97d2409bd07f.png)

9. In the Package Explorer Tab, right click on one of the projects (doesn't matter which one) and select Gradle→Refresh Gradle Project.

![image2019-3-22_10-2-1](https://user-images.githubusercontent.com/44913703/83185543-c40cf480-a0f0-11ea-81fe-3755c143f01b.png)

10. Give it a few minutes. Progress will be shown in the bottom right. If you want to see more details, open the Progress View Tab.
11. Recompile the Code. (Project→Build All or CTRL-B). Give it a few minutes to finish compiling. Progress Tab will show when it is done.
12. Make sure there are no compile errors. Check the Problems View Tab. Errors will be in red. There will be a lot of warnings. But if any errors, find Jerry to help fix them.
13. Run what you have been running to make sure it still works as expected. If not, someone's commit may have broken your code. There are ways to revert to old versions that will be described below. For now find someone knowledgeable to help you if you think someone broke things.

## Step 13 (IHMC Employees Only): Additional Setup 
**[Level: Git/Eclipse Intermediate]**

Please follow [this link](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Temporary-Employee-Only-Page) to get additional necessary set up guidelines specifically for IHMC employees.

## Step 14 (Optional for All): Extra Setup Guidelines 
**[Level: Git/Eclipse Intermediate]**

Check out the [Extra Setup Guidelines](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Extra-Setup-Guidelines) for more tips and tricks about setting up your software environment.
