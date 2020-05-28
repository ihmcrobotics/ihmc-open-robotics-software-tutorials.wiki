This guide is Jerry's preferred software setup guide. It is what I use whenever I set up a new computer. I make updates each time I set things up again. If you are using it and anything is out of date, let me know and I'll work with you to update it. The intent is to document in a detailed manner every single step required. This should allow new folks to be up and running from a fresh computer in about 2 hours. This guide assumes you have a new 64 bit computer with Windows installed, but nothing else.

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

