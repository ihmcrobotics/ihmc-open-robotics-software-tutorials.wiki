This guide is Jerry's preferred software setup guide. It is what he uses whenever he sets up a new computer. I make updates each time I set things up again. If you are using it and anything is out of date, let me know and I'll work with you to update it. The intent is to document in a detailed manner every single step required. This should allow new folks to be up and running from a fresh computer in about 2 hours. This guide assumes you have a new 64 bit computer with Windows installed, but nothing else.

## Step 0: Get Set Up on Accounts
Make sure you have accounts on Confluence, Stash, Jira, Slack, and an email account that you will use for any software related emails. Get set up on all of those before going forward.
## Step 1: Start from a Fresh 64 bit Windows Computer
If you already have things installed on your computer, first uninstall Eclipse, Java JDK, any Git or Gradle you might have installed. This guide might work if you have those things installed but probably better chance and better setup if you uninstall old versions first.
## Step 2: Use Windows 10 Operating System
This guide assumes you use the Windows 10 operating system. There are a few things that are specific to Windows in the setup. If you are using a different operating system, then one of the other setup guides will be a better place to start.
## Step 3: Install Java JDK
1. Find the download link [here](https://www.azul.com/downloads/zulu-community/?architecture=x86-64-bit&package=jdk). Use the filter options to input the following parameters.

![image (2) 1](https://user-images.githubusercontent.com/44913703/83160929-6a470300-a0cd-11ea-966f-53e695d78767.png)

2. Create a folder called `Java` in Program Files, so the path should be `C:Program Files/Java/`.

![java folder](https://user-images.githubusercontent.com/44913703/83162911-01ad5580-a0d0-11ea-9f50-cc1edc2a0319.jpg)

3. Now, right click on the Java JDK download and choose "Extract All". Choose the directory just created to unzip into (`C:Program Files/Java/`). 

![extract all ](https://user-images.githubusercontent.com/44913703/83162904-ff4afb80-a0cf-11ea-84ca-b88e7664c722.jpg)

## Step 4: Set `JAVA_HOME`

Use [this link](https://javatutorial.net/set-java-home-windows-10) to set `JAVA_HOME` and ensure it was set up correctly. Do all the steps. 
1. Right click on "This PC" and select "Properties". Then choose "Advanced system settings" in the left sidebar. Under "System variables" click the "New…" button and enter `JAVA_HOME` as "Variable name" and the path to your Java JDK directory under "Variable value".

![{F0E08F54-8441-4760-BD98-AB2E3399F4EA} png](https://user-images.githubusercontent.com/44913703/83164403-cca20280-a0d1-11ea-8711-e7b7d9249024.jpg)

2. Now we need to update our system PATH. In “Environment Variables” window under “System variables” select Path and click on “Edit…”. In “Edit environment variable” window click “New...” and type in  `%JAVA_HOME%\bin`.

## Step 5: Install Eclipse
Eclipse is an IDE (Integrated Development Environment). It is where you write and launch Java code. It has some nice plugins that allow you to do just about everything you need from Eclipse itself and rarely need to do anything from outside of Eclipse. This guide tries to do everything it can from inside Eclipse when possible.

1. Go to the Eclipse [Download page](https://www.eclipse.org/downloads/)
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

Note: You may have to create that directory using the File Explorer first if it is telling you it cannot write to that folder. Select to create a start menu entry and a desktop shortcut. Click on Install.

![eclipse install real](https://user-images.githubusercontent.com/44913703/83168183-b2b6ee80-a0d6-11ea-812f-f1b66b572eef.jpg)

Accept all of the license agreements. Click on remember accepted licenses whenever the choice shows. Trust any certificates it asks you about.

Click on Launch when it is done. It will ask you for a workspace location. Type in C:\Workspaces\EclipseWorkspace and Click "Use this as the default and do not ask again". Click Launch.

![image2019-3-21_12-25-56](https://user-images.githubusercontent.com/44913703/83168587-4ee0f580-a0d7-11ea-9d7c-a5c3fcb07723.png)

A Welcome Screen will come up. This has a lot of tutorials and such. You might want to explore things later. But for now, X out of it, or click the Workbench arrow to get into eclipse. Exit Eclipse for now. We'll get back to it in a bit. Find the Eclipse launching icon, right click on it, and pin it to the taskbar on the bottom of your screen so you can quickly launch it later.

## Step 6: Make Changes for Long Paths in Windows
- Follow the instructions #1 and #2 at [Long Paths in Windows](https://confluence.ihmc.us/display/HOWTO/Long+Paths+in+Windows).
- You can skip #3 (Set Git’s core.longpaths = true) Seems like this is no longer necessary if you follow the instructions above.Reboot to make sure all changes have taken place.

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

5. Open Preferences again and under General→Keys, click on Binding to sort on order of binding. Find F11, which by default is set to Debug. Change that one to CTRL-F11 by clicking in the binding box and hitting those keys. This will show that there is a conflict with Run. Select Run and change it from CTRL-F11 to F11. This will make it easy to run things repeatedly by just hitting F11. Select Apply and Close.

![pre key change ](https://user-images.githubusercontent.com/44913703/83172304-0298b400-a0dd-11ea-9b92-b959b13742a8.jpg)

6. Open Preferences again and select Run/Debug→Launching. Select Always on Save required dirty editors before launching; Select Always launch the previously launched application. Should look like this. Select Apply and Close.

![final preferences change ](https://user-images.githubusercontent.com/44913703/83172652-8652a080-a0dd-11ea-968c-df338248c30e.jpg)

## Step 8: Clone IHMC Code Repositories
In this guide, we will do everything under a repository-group. This will make it easy to get all the projects set up nicely. The code that will be cloned will be enough to run most things. However, if you start to develop on a lot of projects at that point you will need to become more of an expert in git, repositories, etc. For now, do the following.

1. Run Eclipse. Open the Git Perspective. You can do this either by going to Window->Perspective→Open Perspective→Other... and Choosing Git, or clicking on the Open Perspective Button in the top right corner and choosing Git.

![image2019-3-21_12-35-28](https://user-images.githubusercontent.com/44913703/83173750-fe6d9600-a0de-11ea-9ae0-d5ff06451e75.png)

2. Make the directory on your computer  C:\repos\ Note: If you have a big and fast extra drive at D: or somewhere else, you can also put it there.
3. In a Web Browser log into your account at stash.ihmc.us 
4. Click on Repositories→View All Public Repositories

![image2019-3-21_12-48-24](https://user-images.githubusercontent.com/44913703/83173844-1a713780-a0df-11ea-94db-3bdaa8745d87.png)

5. Find and Click on Repository Group. It should take you here: https://stash.ihmc.us/projects/LIBS/repos/repository-group/browse
6. Click the Clone button.

![image2019-3-21_12-50-28](https://user-images.githubusercontent.com/44913703/83173928-3bd22380-a0df-11ea-9e52-a944168abd7d.png)

7. In the box that pops up, highlight the URL and do CTRL-C to copy it.

![image2019-3-21_12-52-2](https://user-images.githubusercontent.com/44913703/83173935-3e347d80-a0df-11ea-85f0-a6ee873dd519.png)

8. Go back to Eclipse. Make sure you are still in the Git Perspective. Click on the Clone Git Repository Button

![image2019-3-21_12-39-32](https://user-images.githubusercontent.com/44913703/83179654-e77f7180-a0e7-11ea-9313-ac63a8bc5ae9.png)

9. Fill in your stash username and password. Click on the store in secure store button Hit Next.

![image2019-3-21_12-54-50](https://user-images.githubusercontent.com/44913703/83179675-f0704300-a0e7-11ea-9893-15a22a489c7f.png)

10. Set the local directory to C:\repos\repository-group. Hit Finish.  repository-group should load on your computer. There is no actual code in repository-group. It sets up the framework for installing code underneath it that will then be treated as one code base in Eclipse.

![image2019-3-21_12-56-25](https://user-images.githubusercontent.com/44913703/83179733-07af3080-a0e8-11ea-9e0c-bed5862c6f8e.png)

11. Go back to your browser and back to the stash.ihmc.us page. Click on Repositories→View All Public Repositories again and this time find IHMC Open Source Libraries / IHMC Open Robotics Software. It will send you [here](https://stash.ihmc.us/projects/LIBS/repos/ihmc-open-robotics-software/browse).
12. Click on the clone button as above and CTRL-C [this URL](https://stash.ihmc.us/scm/libs/ihmc-open-robotics-software.git).
13. Go back to Eclipse. Make sure you are still in the Git Perspective. Click on the Clone Git Repository Button. The info should be automatically entered. Your stash user name and password should still be filled in. Click Next twice.

![second final git](https://user-images.githubusercontent.com/44913703/83180485-1b0ecb80-a0e9-11ea-9250-2233f61b0ee9.jpg)

14. Change the location to C:\repos\repository-group\ihmc-open-robotics-software. Click Finish. The software will be pulled. There is quite a bit, so be patient. It'll take about ten minutes to load it all.

![final git](https://user-images.githubusercontent.com/44913703/83180522-2b26ab00-a0e9-11ea-8035-697bb03cc3a1.jpg)

## Step 9: Import Gradle Project
Anytime you clone a repo or import new code, you need to import gradle project so that Eclipse knows about your code and sets up everything nicely. A ton of things go on behind the scenes and several people spent a lot of time making the magic happen.

1. Run Eclipse. In Eclipse, go to File→Import → Gradle → Existing Gradle Project. Click Next. Click Next if the Gradle Welcome Page shows up.

![gradle import 1 ](https://user-images.githubusercontent.com/44913703/83181081-fe26c800-a0e9-11ea-8414-862ce172fd98.jpg)

2. Browse to the Project Root Directory C:\repos\repository-group. Click Next.

![gradle import 2 ](https://user-images.githubusercontent.com/44913703/83181086-febf5e80-a0e9-11ea-9ec6-54c8a53f909c.jpg)

3. Click on Configure Workspace Settings and Select "Specific Gradle version" and choose 5.6.4 as of May 2020. Select Apply and Close.

4. Import options should now look like this. If gradle version is not updated, select "Override workspace settings", select "Specific Gradle version", and then select 5.6.4.

![gradle 3](https://user-images.githubusercontent.com/44913703/83181450-873dff00-a0ea-11ea-8cac-fafac027f300.jpg)

5. Click Next. This will process the various Gradle files, jar files, and figure out the directory structure. Then click Finish. This will import the Gradle projects. These steps each take a few minutes. Be patient and count your blessings that you don't have to understand what is going on right now.
6. Wait until all of the Eclipse messages in the lower right of the Eclipse screen are done. It will do some synchronizing, etc. Be patient. If there are any errors, find Jerry to help fix them.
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

![image2019-3-22_9-22-53](https://user-images.githubusercontent.com/44913703/83182138-7e016200-a0eb-11ea-96ac-c7b18d0b69df.png)

7. Play around with plotting variables. Click and drag them from the variable list to a graph window to plot a variable. 8. Double click on the graph to change plotting parameters for the graph.
9. Open AtlasFlatGroundWalkingTrack.java. Run it as a Java application. Select a robot config when prompted. Search for the YoVariable walkCSG and set it to true (1.0). Hit the simulate button and watch it walk.

## Step 11: Import Java Code Style Format
1. Run Eclipse if it isn't running.
2. Open the Preferences Window (Window→Preferences).
3. Go to Java→Code Style→Formatter.
4. Click Import Button.

![image2019-3-22_9-29-31](https://user-images.githubusercontent.com/44913703/83183722-ea7d6080-a0ed-11ea-867d-bf6934842a85.png)

5. Import C:\repos\repository-group\ihmc-open-robotics-software\ihmc-java-toolkit\CodeFormatTemplates\IHMCEclipseFormatter.xml. Click Open. Then Click Apply and Close.

![image2019-3-22_9-30-53](https://user-images.githubusercontent.com/44913703/83183754-fc5f0380-a0ed-11ea-86ac-a8e2b5266235.png)

## Step 12: Pulling New Software
As people update software, you need to pull the new software. You should do this often. When programming new stuff, you should do it several times a day. If just using other stuff you should do it each day you use it. You want to stay up to date with the develop branch. The following instructions show how to stay up to date on develop. Later will show you how to do your own branch and keep it up to date with other code and check new things in.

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

## Step 13: Fixing global git ignore files 
Git in eclipse can have trouble with ignoring obj graphics files, since it thinks they are obj compiled c files. Therefore:

1. Search for any files named gitignore_global.txt on your drive. One example place to look is C:\Users\JerryPratt\Documents
2. If you find any, see if they contain *.obj
3. If so, delete that line and save.

![image2019-3-26_12-23-34](https://user-images.githubusercontent.com/44913703/83185801-2665f500-a0f1-11ea-90ed-745b74ec95b6.png)

## Step 14: Step 13: Setup for Multiple Screen Operation
You'll want to use 2-3 monitors for Eclipse. If you only use 1 monitor for your computer, get a second monitor or more. If you don't think it is important, consider a different line of work. 

1. If you don't have two monitors or more monitors, get them and get them set up. Four is preferable if your computer can handle them.
2. If you don't have a good keyboard and mouse, get them and get them set up. 
3. If you don't have a good desk and ergonomic setup that you like, get it and get it set up.
4. Start Eclipse. 
5. Click on the Java Perspective Button in the upper right (or do Window->Perspective→Open Perspective→Other and Select the Java(default) perspective).
6. There should be a bunch of views and such showing up. Click and drag on the Bar containing the Problems, Javadoc, and Declaration View tabs and drag it to another monitor. A new window will show up with just those tabs in it. 

![image2019-3-27_13-48-43](https://user-images.githubusercontent.com/44913703/83186501-38946300-a0f2-11ea-996c-4b15b4431c7c.png)

7. Drag the other bars into the new window; all except for the cod bar. Leave that in the original window. Maximize the new window and rearrange the bars nicely and sizing the various sections the way you like them. Below is how Jerry sets it up:

![image2019-3-27_13-52-14](https://user-images.githubusercontent.com/44913703/83186528-434ef800-a0f2-11ea-9f12-1cbd65888d06.png)

8.  If you don't have the following views, they might be helpful: Package Explorer, Problems, Console, Progress, Tasks, Breakpoints, JUnit, Debug, Play around and look through the other potential views and see if they would be good to put in the second window.
9. Only the Code Tabs should be in the first window. Anything else move out to the second window.
10. On the Perspective Button in the upper right, right click and select Save As...  Give it a good name, like JerryJava.
11. Close the original Java Perspective Button by right clicking on it and select close.
12. Close Eclipse and Restart it and make sure that it defaults to your new perspective.
13. Repeat the process above with the Git Perspective. For this one I like to do 3 windows. One with Code, Search Console, Etc. and the Git Repositories. One with only the history view tab. And one with Git Staging Tab. 

![image2019-3-27_13-58-9](https://user-images.githubusercontent.com/44913703/83186547-4ba73300-a0f2-11ea-80ef-33f39ad55cdb.png)

14. Save that perspective with a good name and close the original Git perspective. Restart eclipse and make sure that the perspectives are set up correctly.
15. If you ever accidentally mess up a window, you can right click on the perspective and Select "Reset". That will bring it back to the state in which you last saved it. 
16. IF you make more changes later, remember to right click and Save As... to save your perspective.

## Step 15: Git through Eclipse
1. The instructions here are pretty good: [Eclipse EGit VCS Plugin](https://confluence.ihmc.us/display/HOWTO/Eclipse+EGit+VCS+Plugin)
2. Follow them the best you can. Ask Jerry or Duncan for help. If you find errors on that page, fix them.

## Step 16: JavaFX, SceneBuilder, etc. 
If you are going to do any GUI layout, it is best to use good tools. SceneBuilder is one of these. You'll need to incorporate JavaFX into Eclipse.

1. Read over the instructions [here](https://www.eclipse.org/efxclipse/install.html)
2. Install e(fx)clipse by running Eclipse and going to Help→Eclipse Marketplace and searching for JavaFX.

![image2019-7-10_10-13-35](https://user-images.githubusercontent.com/44913703/83186925-e99afd80-a0f2-11ea-8c05-deeed729d93c.png)

3. Click on Install. Accept licenses. Etc. Restart Eclipse.

The following is to configure Eclipse for using SceneBuilder that is GUI design tool. If you think you will not be designing GUIs, then you can skip the following and jump to Step 17.

1. Download and Install SceneBuilder for Java 8 Windows 64 bit install from Gluon [here](https://gluonhq.com//products/scene-builder/).
2. It'll automatically run. Kill it.
3. In Eclipse, go to Window->Preferences→JavaFX and enter where the SceneBuilder executable got installed. 

![image2019-7-10_10-21-37](https://user-images.githubusercontent.com/44913703/83187504-e0f6f700-a0f3-11ea-8ab2-2ff0f5674e92.png)

4. Apply and Close. 
5. Now you should be able to find a fxml file in the Package Explorer and right click on it and say Open with Scene Builder.

![image2019-7-10_10-23-57](https://user-images.githubusercontent.com/44913703/83187509-e2282400-a0f3-11ea-8152-c37064b6e55a.png)

6. When you get to the point where you might want to do some GUI layout, find a good tutorial and go through it. [Here](https://code.makery.ch/library/javafx-tutorial/) is a good looking one.
7. There are also lots of video tutorials for SceneBuilder. [Here](https://www.youtube.com/watch?v=FLkOX4Eez6o&feature=emb_logo) is a good playlist of JavaFX in general, with Scene Builder about 34 into the list. 
8. To see some good examples of JavaFX in action, install and Run Ensemble8. You can run it from a WebStart application by clicking on the link on [here](https://www.oracle.com/technetwork/java/javase/overview/javafx-samples-2158687.html). You can also get an executable jar file from there. 

## Step 17:  Stash Username and Password in Gradle Properties
1. In order to install some of the closed source software, you need to have your Stash username and password in a file on your computer.
2. Find and open in a text editor $HOME/.gradle/gradle.properties, where $HOME is where Windows puts your files. For example, C:\Users\jerry\.gradle\gradle.properties
3. If that file does not exist, create it.
4. Add the line: artifactoryUsername=jpratt (substituting your username) and the line artifactoryPassword=password (substituting your password).

## Step 18: Running the Atlas "Whole Enchilada" Simulation
1. As in the steps above for cloning a repository, clone the additional following repositories. Make sure to put them all in the repository-group location: [ihmc-internal-software](https://stash.ihmc.us/scm/icsl/ihmc-internal-software.git), [impulse-series-4-controller](https://stash.ihmc.us/scm/icsl/impulse-series-4-controller.git), [atlas-hardware-drivers](https://stash.ihmc.us/scm/icsl/atlas-hardware-drivers.git), and [atlas-user-interface](https://stash.ihmc.us/scm/icsl/atlas-user-interface.git).
2. Do Gradle Refresh and build the project. These will each take a few minutes. 
3. Check the Problems Tab when done building to see if any errors. If so, try to figure them out and if cannot, make sure to go over all the previous instructions to make sure you didn't do anything wrong. If still can't figure it out, ask Jerry to fix these instructions.
4. Go to [DDS Domain ID Registry](https://confluence.ihmc.us/display/HOWTO/DDS+Domain+ID+Registry) and find your Domain ID. If not listed, choose a new one and add it. Make sure different than others or you will break stuff.
5. Run NetworkParametersCreator. Set most of the things to localhost (127.0.0.1) as in the picture, with ROS master URL http://127.0.0.1:11311. Set the RTPSDomainID on the bottom to be the one assigned to you (replace -1). 

![image2019-7-13_22-49-47](https://user-images.githubusercontent.com/44913703/83189509-c2462f80-a0f6-11ea-8e33-ed362e474f81.png)

6. Click Save.
7. Run AtlasObstacleCourseDemo. This will bring up a Launch window. Drop down DEFAULT on the location. Make sure the following check boxes are checked: Simulation, SensorModule, NetworkProcessor. Click OK.
8. This will bring up an SCS simulation with Atlas. Make sure it seems to be running ok, by plotting t.
9. Run AtlasOperatorUserInterface. Wait for it to come up and make sure you can see the camera view on the left side.
10. Play around with the interface. 

    *   Click the third button on the LIDAR Control buttons to show LIDAR. 
    *   Once LIDAR shows up some, right click on the ground in the right viewport to have some footsteps show up. Click space to take the footsteps.
    *   Play around by clicking things and figuring it out. You can't break things. That's the beauty of simulation.
11. Run LidarBasedREAStandaloneLauncher. This will run REA and bring up a GUI. Use the middle mouse wheel to zoom out. 
12. Watch and be amazed as Planar Regions appear. Click on the Octree tab and the clear button to erase them and watch them form again.
13. In AtlasOperatorUserInerface click the third LIDAR button again to hide LIDAR points and click the fifth button to show the planar regions. Be amazed as they show up in the UI!
14. Click on the SNAP button on Footstep Controls. Now when you right click on a planar region, the footsteps should snap to the planar region.
15. AtlasOperatorUserInterface is the interface we used for the DRC and still use a lot for many things. You can keep it running as you try the things below, but if you're computer lags, you also can kill it but keep REA running.
16. Run AtlasFootstepPlannerUI. Another GUI will pop up. Make sure "Accept New Planar Regions" check box is clicked in the Main tab. Zoom out and center on the robot and planar regions. Use Shift-Click to center and ASDW to navigate.
17. Click on Place Goal. Place the Goal and the heading direction in the UI somewhere. Click Compute Path. Be amazed as footstep path is generated. Click on send plan to send it.
18. Play around more. Once you are comfortable, find when someone is running a robot next and ask them to give you a lesson on how to operate it. Practice in sim first.
19. If your sims are sluggish and you are going to be doing a lot of development, probably should get a faster computer. To speed some things up, do the following:

    *   In AtlasObstacleCourseDemo, set recordFrequencySpeedup = 10 (or even 100 if you wish) and AtlasRobotVersion version = AtlasRobotVersion.ATLAS_UNPLUGGED_V5_NO_HANDS;
    *   *** Do not check those changes in to the repository. Only change them locally. ***
    *   If you want to walk on stairs or partial contacts, set addExtraContactPoints = true; Otherwise, keep it false.
    *   Set SwingTime lower (say 0.6) and TransferTime (say 0.1) in the GUIs.
21. Run AtlasBehaviorUIAndModule. Play around with the behaviors.
