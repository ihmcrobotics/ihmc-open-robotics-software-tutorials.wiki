## Introduction

Welcome! Let's get you set up with IHMC's software through Eclipse. Credit for this guide goes to Jerry Pratt. The purpose of this page is to detail every step required to fully set up a software environment with IHMC's software. The duration to complete setup is roughly 2 hours. For IHMC employees, if you are using it and anything is out of date/you are running into errors, ask on the #help-desk Slack channel for help. For the general public, if you are using it and anything is out of date/you are running into errors, post an issue on the Github page and we will try to work with you to update it. Let's get started! 

## Step 1: Start from a Fresh 64 bit Windows Computer
If you have Eclipse, Java JDK, or Gradle, ensure that they are Eclipse 2020-03, Java JDK 1.8 with JavaFX 8, and Gradle version 5.6.4. **Any wrong version of Gradle will probably crash**, so if you have a Gradle version installed already, please ensure it is version 5.6.4. If you don't have any/some of these installed, don't worry, we will be going over how to install them in a later step. 
## Step 2: Use Windows 10 Operating System
This guide assumes you use the Windows 10 operating system. There are a few things that are specific to Windows in the setup. If you are using a different operating system, then one of the other setup guides will be a better place to start.
## Step 3: Install Java JDK and JavaFX
**Important note: Without JavaFX, the workspace will not compile.**
1. Find the download link [here](https://www.azul.com/downloads/zulu-community/?architecture=x86-64-bit&package=jdk). Use the filter options to input the following parameters.

![image (2) 1](https://user-images.githubusercontent.com/44913703/83160929-6a470300-a0cd-11ea-966f-53e695d78767.png)

2. Create a folder called `Java` in Program Files, so the path should be `C:Program Files/Java/`.

![java folder](https://user-images.githubusercontent.com/44913703/83162911-01ad5580-a0d0-11ea-9f50-cc1edc2a0319.jpg)

3. Now, right click on the Java JDK download and choose "Extract All". Choose the directory just created to unzip into (`C:Program Files/Java/`). 

![extract all ](https://user-images.githubusercontent.com/44913703/83162904-ff4afb80-a0cf-11ea-84ca-b88e7664c722.jpg)

## Step 4: Set `JAVA_HOME`

Use [this link](https://javatutorial.net/set-java-home-windows-10) to get steps to set `JAVA_HOME` and ensure it was set up correctly. Do all the steps. The variable value should be the path to your Java JDK directory, which if done the same as in this guide, should be the following.

![{F0E08F54-8441-4760-BD98-AB2E3399F4EA} png](https://user-images.githubusercontent.com/44913703/83164403-cca20280-a0d1-11ea-8711-e7b7d9249024.jpg)

## Step 5: Install Eclipse 2020-03
Eclipse is an IDE (Integrated Development Environment). It is where you write and launch Java code. It has some nice plugins that allow you to do just about everything you need from Eclipse itself and rarely need to do anything from outside of Eclipse. This guide tries to do everything it can from inside Eclipse when possible.

1. Go to the Eclipse [Download page](https://www.eclipse.org/downloads/).
2. Find the Download 64 bit button for the most recent version. As of May 2020 it was Eclipse IDE 2020-03. Whatever the most recent is will likely work for the following instructions. 
3. Click on the "Download 64 bit" button. 
4. Click on "Download". `eclipse-inst-win64.exe` should download to your computer and show up in the bottom of your browser, or the downloads directory for your browser.
5. Run eclipse-inst-win64.exe. It will start the Eclipse installer, with lots of possible options. Choose the first one (Eclipse IDE for Java Developers)

![image2019-3-21_12-2-47](https://user-images.githubusercontent.com/44913703/83166341-666aaf00-a0d4-11ea-9c03-27f08054d73f.png)

If you get this pop-up, don't worry. 

![browse ](https://user-images.githubusercontent.com/44913703/83166977-4687bb00-a0d5-11ea-8d1b-47eb38d9c1b3.jpg)

Choose "Yes" and go to the place you extracted the Java JDK download into (`C:ProgramFiles\Java`). Now, look up "javaw.exe" in the top right search bar. Choose the first option and click "Open". 

![javaw found](https://user-images.githubusercontent.com/44913703/83167196-8ea6dd80-a0d5-11ea-8118-3c3b042b547d.jpg)

On the next screen, the "Java 1.8+ VM" path should already be found. Set the Installation Folder to C:\eclipse\java-2020-03 (change the 2020-03 to the version you are installing). 

**Note: You may have to create that directory using the File Explorer first if it is telling you it cannot write to that folder. Select to create a start menu entry and a desktop shortcut. Click on Install.**

![eclipse install real](https://user-images.githubusercontent.com/44913703/83168183-b2b6ee80-a0d6-11ea-812f-f1b66b572eef.jpg)

Accept all of the license agreements. Click on remember accepted licenses whenever the choice shows. Trust any certificates it asks you about.

Click on Launch when it is done. It will ask you for a workspace location. Type in C:\Workspaces\EclipseWorkspace and Click "Use this as the default and do not ask again". Click Launch.

![image2019-3-21_12-25-56](https://user-images.githubusercontent.com/44913703/83168587-4ee0f580-a0d7-11ea-9d7c-a5c3fcb07723.png)

A Welcome Screen will come up. This has a lot of tutorials and such. You might want to explore things later. But for now, X out of it, or click the Workbench arrow to get into eclipse. Exit Eclipse for now. We'll get back to it in a bit. Find the Eclipse launching icon, right click on it, and pin it to the taskbar on the bottom of your screen so you can quickly launch it later.

## Step 6: Make Changes for Long Paths in Windows
1. Follow the instructions #1 and #2 at [Long Paths in Windows](https://confluence.ihmc.us/display/HOWTO/Long+Paths+in+Windows).
2. Reboot to make sure all changes have taken place.

## Step 7: Fix Some Eclipse Settings
Some of these settings are required to do anything. Some will make your life easier. 

1. Exit Eclipse if it is running.
2. Edit the -Xms and -Xmx lines in your [eclipse installation directory]/eclipse.ini file (C:/eclipse/java-2019-03/eclipse/eclipse.ini if installed as described above). 

![config settings](https://user-images.githubusercontent.com/44913703/83170299-f0694680-a0d9-11ea-8a6b-c2327a5bd945.jpg)

Change them to read  -Xms1024m and -Xmx4096m . (You might need to adjust these depending on RAM capacity, 1g and 4g are good for computers with 16GB of RAM). This will give Eclipse more memory to work with.

![config file](https://user-images.githubusercontent.com/44913703/83170324-f9f2ae80-a0d9-11ea-8c37-6f1e104caaf8.jpg)

3. Start Eclipse. Go to Window→Preferences Select the General→Workspace tab. Set the text file encoding to UTF-8 and the New text file line delimiter to Other: Unix.

![preferences ](https://user-images.githubusercontent.com/44913703/83171066-278c2780-a0db-11ea-9320-d5027ee24fe9.jpg)

4. In Preferences, under Java→Compiler→Errors/Warnings, expand Deprecated and restricted API. Change "Forbidden reference (access rules)" from "Error" to "Ignore". Click Apply. Accept doing a full build if it asks you. Then click Apply and Close.

![restrict api ](https://user-images.githubusercontent.com/44913703/83171078-2c50db80-a0db-11ea-8c3e-65fc31a07112.jpg)

## Step 8: Clone IHMC Code Repositories
In this guide, we will do everything under a `repository-group`. The only purpose of the `repository-group` is to make it easy to get all the projects set up nicely. There is no actual code in repository-group. It sets up the framework for installing code from other repositories underneath it. The Gradle script for `repository-group` will clone necessary repositories for the projects beneath it and bundle them together cohesively. In other words, other projects will be cloned within `repository-group` and will then be treated as one code base in Eclipse. 

The code that will be cloned for `repository-group` will be enough to run most things. However, if you start to develop on a lot of projects at that point you will need to become more of an expert in git, repositories, etc. For now, do the following.

1. Run Eclipse. Open the Git Perspective. You can do this either by going to Window->Perspective→Open Perspective→Other... and Choosing Git, or clicking on the Open Perspective Button in the top right corner and choosing Git.

![image2019-3-21_12-35-28](https://user-images.githubusercontent.com/44913703/83173750-fe6d9600-a0de-11ea-9ae0-d5ff06451e75.png)

2. Make the directory on your computer  C:\repos\ Note: If you have a big and fast extra drive at D: or somewhere else, you can also put it there.

3. The IHMC repositories are on both Github and Bitbucket. We push our work to Bitbucket, and then mirror it on Github. Thus, you can clone `repository-group` from either location. To clone from Github, go to [this link](https://github.com/ihmcrobotics/repository-group) and click on the green "Clone or Download" button. Then, click on the boxed button in order to copy the link. 

![repo group](https://user-images.githubusercontent.com/44913703/83205027-09dab480-a113-11ea-981e-4b6d7d144bb8.jpg)

To clone from Bitbucket, go to [this link](https://stash.ihmc.us/projects/LIBS/repos/repository-group/browse) and click on the Clone button. 

![image2019-3-21_12-50-28](https://user-images.githubusercontent.com/44913703/83173928-3bd22380-a0df-11ea-9e52-a944168abd7d.png)

In the box that pops up, highlight the URL and do CTRL-C to copy it.

![image2019-3-21_12-52-2](https://user-images.githubusercontent.com/44913703/83173935-3e347d80-a0df-11ea-85f0-a6ee873dd519.png)

4. Go back to Eclipse. Make sure you are still in the Git Perspective. Click on the Clone Git Repository Button.

![image2019-3-21_12-39-32](https://user-images.githubusercontent.com/44913703/83179654-e77f7180-a0e7-11ea-9313-ac63a8bc5ae9.png)

5. A pop-up window should show up with the address to the repo already populated (If not, paste the URL copied into the URI blank in the `Location` block). Note that you can leave the `Authentication` block blank since the repository is public. Hit Next.

![image2019-3-21_12-54-50](https://user-images.githubusercontent.com/44913703/83179675-f0704300-a0e7-11ea-9893-15a22a489c7f.png)

6. Set the local directory to C:\repos\repository-group. Hit Finish.  repository-group should load on your computer. 

![image2019-3-21_12-56-25](https://user-images.githubusercontent.com/44913703/83179733-07af3080-a0e8-11ea-9e0c-bed5862c6f8e.png)

7. Now we need to clone the IHMC Open Robotics Software. To clone from Github, go to [this link] and follow the same steps as above to clone. To clone from Bitbucket, go to [this](https://stash.ihmc.us/projects/LIBS/repos/ihmc-open-robotics-software/browse) and follow the same steps as above to clone. 
8. Go back to Eclipse. Make sure you are still in the Git Perspective. Click on the Clone Git Repository Button. The info should be automatically entered. Click Next twice.

![second final git](https://user-images.githubusercontent.com/44913703/83180485-1b0ecb80-a0e9-11ea-9250-2233f61b0ee9.jpg)

9. Change the location to C:\repos\repository-group\ihmc-open-robotics-software. Click Finish. The software will be pulled. There is quite a bit, so be patient. It'll take about ten minutes to load it all.

![final git](https://user-images.githubusercontent.com/44913703/83180522-2b26ab00-a0e9-11ea-8035-697bb03cc3a1.jpg)

## Step 9: Import Gradle Project
Anytime you clone a repo or import new code, you need to import gradle project so that Eclipse knows about your code and sets up everything nicely. 

1. Run Eclipse. In Eclipse, go to File→Import → Gradle → Existing Gradle Project. Click Next. Click Next if the Gradle Welcome Page shows up.

![gradle import 1 ](https://user-images.githubusercontent.com/44913703/83181081-fe26c800-a0e9-11ea-8414-862ce172fd98.jpg)

2. Browse to the Project Root Directory C:\repos\repository-group. Click Next.

![gradle import 2 ](https://user-images.githubusercontent.com/44913703/83181086-febf5e80-a0e9-11ea-9ec6-54c8a53f909c.jpg)

3. Click on Configure Workspace Settings and Select "Specific Gradle version" and choose 5.6.4 as of May 2020. Select Apply and Close.

4. Import options should now look like this. If gradle version is not updated, select "Override workspace settings", select "Specific Gradle version", and then select 5.6.4.

![gradle 3](https://user-images.githubusercontent.com/44913703/83181450-873dff00-a0ea-11ea-8cac-fafac027f300.jpg)

5. Click Next. This will process the various Gradle files, jar files, and figure out the directory structure. Then click Finish. This will import the Gradle projects. These steps each take a few minutes. It will take a little while the first time you refresh the Gradle because it is downloading all the JARs necessary and configuring all the dependencies to put the project together. 
6. Wait until all of the Eclipse messages in the lower right of the Eclipse screen are done. It will do some synchronizing, etc. Be patient. 
7. Compile the Code. (Project→Build All or CTRL-B). Give it a few minutes to finish compiling. 
Make sure there are no compile errors. Check the Problems View Tab in the Java Perspective Window of Eclipse (Window->Perspective→Open Perspective→Other... Java(default) and Open.  Or click the J Java button on the top right of the screen.) Errors will be in red. There will be a lot of warnings. But if any errors, find Jerry to help fix them.
8. If you face the following errors, go to Windows→Preference→Java→Installed JREs and change the location.  

![image (1)](https://user-images.githubusercontent.com/44913703/83181900-24993300-a0eb-11ea-9623-4afc17e76f76.png)

## Step 10: Run SpringFlamingoSimulation and AtlasFlatGroundWalkingTrack
1. If Eclipse is not running, start it up.
2. Make sure you are in the Java Perspective Window of Eclipse. (Again, Window→Perspective→Open Perspective→Other... Java(default) and Open.  Or click the J Java button on the top right of the screen.)
3. Open SpringFlamingoSimulation.java. Easiest is CTRL-Shift-T and search for it and open it. Or you can do Navigate→Type and search for it.
4. Right Click. Select Run As→ Java Application. It may take a minute or two for the code base to compile if it isn't already compiled. *Note: Go to Run → Run Configurations. In the left sidebar, go to Java Application→SpringFlamingoSimulation. In tab "Classpath" check "Use temporary JAR to specify classpath ..." at the bottom if it is not checked. This will avoid long path issues.

![image2019-3-21_18-56-14](https://user-images.githubusercontent.com/44913703/83181994-472b4c00-a0eb-11ea-926a-beda454d394c.png)

5. Push the Simulate button to have it simulate. Hit stop. Then play. Play around with the interface. X it out when done.
6. To change view in the viewport. Left click to and move the mouse to rotate the model and right click to rotate the camera. Press the mouse wheel and move the mouse up or down to zoom in or out.
7. Play around with plotting variables. Click and drag them from the variable list to a graph window to plot a variable. 8. Double click on the graph to change plotting parameters for the graph.
9. Open AtlasFlatGroundWalkingTrack.java. Run it as a Java application. Select a robot config when prompted. Search for the YoVariable walkCSG and set it to true (1.0). Hit the simulate button and watch it walk.

![image2019-3-22_9-22-53](https://user-images.githubusercontent.com/44913703/83182138-7e016200-a0eb-11ea-96ac-c7b18d0b69df.png)

## Step 11 (Optional for General Public): Apply IHMC Code Style
1. Run Eclipse if it isn't running.
2. Open the Preferences Window (Window→Preferences).
3. Go to Java→Code Style→Formatter.
4. Click Import Button.

![image2019-3-22_9-29-31](https://user-images.githubusercontent.com/44913703/83183722-ea7d6080-a0ed-11ea-867d-bf6934842a85.png)

5. Import C:\repos\repository-group\ihmc-open-robotics-software\ihmc-java-toolkit\CodeFormatTemplates\IHMCEclipseFormatter.xml. Click Open. Then Click Apply and Close.

![image2019-3-22_9-30-53](https://user-images.githubusercontent.com/44913703/83183754-fc5f0380-a0ed-11ea-86ac-a8e2b5266235.png)

## Step 12: Pulling New Software
As IHMC employees update software, you need to pull the new software. You should do this often. When programming new stuff, you should do it several times a day. If just using other stuff you should do it each day you use it. You want to stay up to date with the develop branch. The following instructions show how to stay up to date on develop. Later will show you how to do your own branch and keep it up to date with other code and check new things in.

1. In Eclipse, open the Git  perspective (Button in the top right corner).
2. Under the Git Repositories tab is listed all your open repositories. 
3. One at a time, right click on a repository and select "Pull...".

![image2019-3-22_9-53-38](https://user-images.githubusercontent.com/44913703/83185286-552f9b80-a0f0-11ea-8f15-b01d8e1fc0b6.png)

4. The first time you do this for each repository, drop down When pulling: Rebase, click the "Configure upstream for push and pull" check box, and hit Finish.

![image2019-3-22_9-55-42](https://user-images.githubusercontent.com/44913703/83185288-5660c880-a0f0-11ea-867b-f9947e0f1658.png)

5. A window will pop up showing the results. If there are any errors mentioned, find Jerry to help fix them and update this guide.
6. Repeat for all of the listed repositories.
7. Go to the Java Perspective in Eclipse (Button in top right corner).
8. Find the Package Explorer Tab. If you can't find it, it might not be open. Do Window→Show View→Package Explorer.

![image2019-3-22_10-0-41](https://user-images.githubusercontent.com/44913703/83185373-7bedd200-a0f0-11ea-874a-97d2409bd07f.png)

9. In the Package Explorer Tab, right click on one of the projects (doesn't matter which one) and select Gradle→Refresh Gradle Project.

![image2019-3-22_10-2-1](https://user-images.githubusercontent.com/44913703/83185543-c40cf480-a0f0-11ea-81fe-3755c143f01b.png)

10. Give it a few minutes. While waiting count your blessings that you don't need to know all the magic happening behind the scenes. Progress will be shown in the bottom right. If you want to see more details, open the Progress View Tab.
11. Recompile the Code. (Project→Build All or CTRL-B). Give it a few minutes to finish compiling. Progress Tab will show when it is done.
12. Make sure there are no compile errors. Check the Problems View Tab. Errors will be in red. There will be a lot of warnings. But if any errors, find Jerry to help fix them.
13. Run what you have been running to make sure it still works as expected. If not, someone's commit may have broken your code. There are ways to revert to old versions that will be described below. For now find someone knowledgeable to help you if you think someone broke things.

## Step 13: Git through Eclipse
1. The instructions here are pretty good: [Eclipse EGit VCS Plugin](https://confluence.ihmc.us/display/HOWTO/Eclipse+EGit+VCS+Plugin)
2. Follow them the best you can. If you find errors on that page, fix them.

