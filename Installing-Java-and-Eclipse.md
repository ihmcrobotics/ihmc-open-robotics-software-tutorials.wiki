## Introduction

Welcome! Let's get you set up with IHMC's software through Eclipse. Credit for this guide goes to Jerry Pratt. The purpose of this page is to detail every step required to fully set up a software environment with IHMC's software. The duration to complete setup is roughly 2 hours. For IHMC employees, if you are using it and anything is out of date/you are running into errors, ask on the #help-desk Slack channel for help. For the general public, if you are using it and anything is out of date/you are running into errors, post an issue on the Github page and we will try to work with you to update it. Let's get started with installation! 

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
sudo apt install openjdk-8-source
```
2. Install JavaFX 8 by running the following in a terminal.

```sh
sudo apt install libopenjfx-java=8u161-b12-1ubuntu2 libopenjfx-java-doc=8u161-b12-1ubuntu2 libopenjfx-jni=8u161-b12-1ubuntu2 openjfx=8u161-b12-1ubuntu2 openjfx-source=8u161-b12-1ubuntu2
```
3. You may need to purge your existing OpenJFX installation. Do so by running the following in a terminal. 

```sh
sudo apt purge openjfx*
sudo apt purge libopenjfx*
```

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
tar -xf eclipse-inst-linux64.tar.gz
cd eclipse-installer
./eclipse-inst
```
5. When the window pops up, choose the first option (Eclipse IDE for Java Developers).
6. When launching Eclipse you must select a location for your new workspace before continuing. This folder will contain all projects and imports saved in the workspace. For the general public, we recommend `/home/YourUsername/eclipse-workspace`. For IHMC employees, we recommend `~/tools/eclipse/workspace`. Once that's done, close the "Welcome" tab. Feel free to close the "Task List" and the "Outline" views as well to clear some space on your monitor.
7. After the installation is finished and you have started Eclipse for the first time from the launcher you can right click the icon in the dock/launcher and select `Lock to Launcher` to be able to easily start Eclipse again. If you skip this step, you can run Eclipse from a terminal using `./eclipse/java-oxygen/eclipse/eclipse` where you modify the path to the installation.

### Ubuntu 18.04
1. Open "Ubuntu Software" and search for Eclipse. Ensure you choose "Eclipse IDE for Software Developers" and install the application. 
2. Once installed, launch the application. 
3. You can right click the icon in the dock/launcher and select `Add to Favorites` to be able to easily start Eclipse again. If you skip this step, you can run Eclipse by clicking on "Activities" in the top left of your computer and search "Eclipse". Click on the icon to launch.