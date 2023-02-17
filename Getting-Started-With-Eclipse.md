## Introduction

Welcome! Let's get you set up with IHMC's software through Eclipse. Credit for this guide goes to Jerry Pratt. The purpose of this page is to detail every step required to fully set up a software environment with IHMC's software. The duration to complete setup is roughly 2 hours. For IHMC employees, if you are using it and anything is out of date/you are running into errors, ask on the _#help-desk_ Slack channel for help. For the general public, if you are using it and anything is out of date/you are running into errors, email us at robotsupport@ihmc.us and we will try to work with you to update it. Let's get started with installation! 

Software versions used:
* Eclipse 2022-12
* Java JDK 17
* Gradle 7.5.1

Guide Contents:
* [Step 1: Start from a Fresh 64 bit Windows Computer using Windows 10, Ubuntu 16.04, or Ubuntu 18.04+ Operating System](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-1-start-from-a-fresh-64-bit-windows-computer-using-windows-10-ubuntu-1604-or-ubuntu-1804-operating-system)
* [Step 2: Install Java JDK and JavaFX](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-2-install-java-jdk-and-javafx)
* [Step 3: Install Eclipse](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-3-install-eclipse-2020-03)
* [Step 4 (Windows Only): Make Changes for Long Paths in Windows](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-4-windows-only-make-changes-for-long-paths-in-windows)
* [Step 5: Fix Some Eclipse Settings](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-5-fix-some-eclipse-settings)
* [Step 6: Clone IHMC Code Repositories](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-6-clone-ihmc-code-repositories)
* [Step 7: Specify Gradle Version](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-7-specify-gradle-version)
* [Step 8: Import the Project](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-8-import-the-project)
* [Step 9: Run SpringFlamingoSimulation and AtlasFlatGroundWalkingTrack](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-9-run-springflamingosimulation-and-atlasflatgroundwalkingtrack)
* [Step 10: Git through Eclipse](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-10-git-through-eclipse)
* [Step 11 (Optional for General Public): Apply IHMC Code Style](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-11-optional-for-general-public-apply-ihmc-code-style)
* [Step 12 (Optional for General Public): Pulling New Software](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-12-optional-for-general-public-pulling-new-software)
* [Step 13 (IHMC Employees Only): Additional Setup](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-13-ihmc-employees-only-additional-setup)
* [Step 14 (Optional for All): Extra Setup Guidelines](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse#step-14-optional-for-all-extra-setup-guidelines)



## Step 1: Start from a Fresh 64 bit Windows Computer using Windows 10, Ubuntu 16.04, Ubuntu 18.04, or Ubuntu 19.04+ Operating System
If you have Eclipse, Java JDK, or Gradle, ensure that they are Eclipse 2020-03, Java JDK 1.8 with JavaFX 8, and Gradle version 7.4.2+. **Any wrong version of Gradle will probably crash**, so if you have a Gradle version installed already, please ensure it is version 7.4.2 or higher. If you don't have any/some of these installed, don't worry, we will be going over how to install them in a later step. 

This guide assumes you use the Windows 10, Ubuntu 16.04, Ubuntu 18.04, or Ubuntu 19.04+ operating system. There are a few things that are specific to these operating systems in the setup. 

## Step 2: Install Java JDK and JavaFX 
**[Level: Java Beginner]**

**Important note: Without JavaFX, the workspace will not compile.**

### Windows 
1. Find the download link [here](https://www.azul.com/downloads/zulu-community/?architecture=x86-64-bit&package=jdk). Use the filter options to input the following parameters.

![download](https://user-images.githubusercontent.com/44913703/83281385-a6e22f80-a19d-11ea-85e2-e2d9455c608b.png)

2. Create a folder called "Java" in Program Files, so the path should be `C:Program Files/Java/`.

![java folder](https://user-images.githubusercontent.com/44913703/83281719-1fe18700-a19e-11ea-91ab-cde1c92920bc.jpg)

3. Now, right click on the Java JDK download and choose _Extract All_. Choose the directory just created to unzip into (`C:Program Files/Java/`). 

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
sudo apt install openjfx=8u161-b12-1ubuntu2 libopenjfx-jni=8u161-b12-1ubuntu2 libopenjfx-java=8u161-b12-1ubuntu2
sudo apt-mark hold openjfx libopenjfx-jni libopenjfx-java
```

### Ubuntu 19.04+

We will use [SDKMAN!](https://sdkman.io/install) which is a package manager for Gradle, Java, and many other frameworks on Ubuntu. 

Following the SDKMAN! install instructions:

```
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

Before starting, a useful command to remember is "list" which shows all available versions:

```
sdk list java
```

Now install JavaFX and Gradle using SDKMAN!:

```
sdk install java 8.0.322.fx-zulu
sdk install gradle 7.4.2
```

## Step 3: Install Eclipse 2020-03
**[Level: Eclipse Beginner]**

Eclipse is an IDE (Integrated Development Environment). It is where you write and launch Java code. It has some nice plugins that allow you to do just about everything you need from Eclipse itself and rarely need to do anything from outside of Eclipse. This guide tries to do everything it can from inside Eclipse when possible.

### Windows 
1. Go to the Eclipse [Download page](https://www.eclipse.org/downloads/).
2. Find the _Download 64 bit_ button for the most recent version. As of May 2020 it was Eclipse IDE 2020-03. Whatever the most recent is will likely work for the following instructions. 
3. Click on the _Download 64 bit_ button. 
4. Click on _Download_. `eclipse-inst-win64.exe` should download to your computer and show up in the bottom of your browser, or the downloads directory for your browser.
5. Run `eclipse-inst-win64.exe`. It will start the Eclipse installer, with lots of possible options. Choose the first one (Eclipse IDE for Java Developers)

![eclipse dev](https://user-images.githubusercontent.com/44913703/83281969-86ff3b80-a19e-11ea-8af2-c9a3768564c3.png)

If you get this pop-up, don't worry. 

![browse ](https://user-images.githubusercontent.com/44913703/83166977-4687bb00-a0d5-11ea-8d1b-47eb38d9c1b3.jpg)

Choose _Yes_ and go to the place you extracted the Java JDK download into (`C:ProgramFiles\Java`). Now, look up `javaw.exe` in the top right search bar. Choose the first option and click _Open_. 

![javaw (2)](https://user-images.githubusercontent.com/44913703/83283061-31c42980-a1a0-11ea-89c8-44b5c196e0b8.jpg)

6. On the next screen, the _Java 1.8+ VM_ path should already be found. Set the _Installation Folder_ to `C:\eclipse\java-2020-03` (change the 2020-03 to the version you are installing). 

**Note: You may have to create that directory using the File Explorer first if it is telling you it cannot write to that folder. Select to create a start menu entry and a desktop shortcut. Click on _Install_.**

![install eclipse](https://user-images.githubusercontent.com/44913703/83283132-528c7f00-a1a0-11ea-8f1b-7bdd35eec7fc.jpg)

7. Accept all of the license agreements. Click on remember accepted licenses whenever the choice shows. Trust any certificates it asks you about.
8. Click on _Launch_ when it is done. It will ask you for a workspace location. For the general public, type in `C:\Workspaces\EclipseWorkspace`. For IHMC employees, we recommend `C:ProgramData\eclipse\workspace`. Click _Use this as the default and do not ask again_. Click _Launch_.

![eclipse workspace](https://user-images.githubusercontent.com/44913703/83283211-764fc500-a1a0-11ea-860a-f80a191d2100.png)

9. A _Welcome_ screen will come up. This has a lot of tutorials and such. You might want to explore things later. But for now, X out of it, or click the _Workbench_ arrow to get into eclipse. Exit Eclipse for now. We'll get back to it in a bit. Find the Eclipse launching icon, right click on it, and pin it to the taskbar on the bottom of your screen so you can quickly launch it later.

### Ubuntu 16.04 

1. Go to the [Eclipse Download page](https://eclipse.org/downloads/). When the eclipse installer window pops up, make sure to pick _Eclipse IDE for Java Developers_.
2. Find the _Download 64 bit_ button for the most recent version. As of May 2020 it was Eclipse IDE 2020-03. Whatever the most recent is will likely work for the following instructions.
3. Click on the _Download 64 bit_ button.
4. Click on _Download_. ` eclipse-inst-linux64.tar.gz` should download to your computer and show up in the bottom of your browser, or the downloads directory for your browser.
5. To run the installer after the download execute the following commands in a terminal:

```
cd ~/Downloads
tar -zxf eclipse-inst-linux64.tar.gz
cd eclipse-installer
./eclipse-inst
```
5. When the window pops up, choose the first option (_Eclipse IDE for Java Developers_). Choose _Install_. After installation, click _Launch_.
6. When launching Eclipse you must select a location for your new workspace before continuing. This folder will contain all projects and imports saved in the workspace. We recommend `/home/YourUsername/eclipse-workspace`.
7. A Welcome Screen will come up. This has a lot of tutorials and such. You might want to explore things later. Feel free to close the _Welcome_, _Task List_ and the _Outline_ views as well to clear some space on your monitor.
7. After the installation is finished and you have started Eclipse for the first time from the launcher you can right click the icon in the dock/launcher and select _Lock to Launcher_ to be able to easily start Eclipse again. If you skip this step, you can run Eclipse from a terminal using `./eclipse/java-oxygen/eclipse/eclipse` where you modify the path to the installation.

### Ubuntu 18.04/19.04+
1. Open _Ubuntu Software_ and search for Eclipse. Ensure you choose _Eclipse IDE for Software Developers_ and install the application. 
2. Once installed, launch the application. 
3. When launching Eclipse you must select a location for your new workspace before continuing. This folder will contain all projects and imports saved in the workspace. We recommend `/home/YourUsername/eclipse-workspace`.
4. A _Welcome_ screen will come up. This has a lot of tutorials and such. You might want to explore things later. Feel free to close the _Welcome_, _Task List_ and the _Outline_ views as well to clear some space on your monitor.
5. After the installation is finished and you have started Eclipse for the first time from the launcher you can right click the icon in the dock/launcher and select _Add to Favorites_ to be able to easily start Eclipse again. If you skip this step, you can run Eclipse from a terminal using `./eclipse/java-oxygen/eclipse/eclipse` where you modify the path to the installation.

## Step 4 (Windows Only): Make Changes for Long Paths in Windows
**[Level: Java Intermediate]**

1. Follow the instruction #1 at [Long Paths in Windows](https://confluence.ihmc.us/display/PUBLIC/Long+Paths+in+Windows).
2. Reboot to make sure all changes have taken place.

## Step 5: Fix Some Eclipse Settings
**[Level: Java Intermediate]**

Some of these settings are required to do anything. Some will make your life easier. 

1. Exit Eclipse if it is running.
2. Edit the -Xms and -Xmx lines in your [eclipse installation directory]/eclipse.ini file (If installed as described above, `C:/eclipse/java-2020-03/eclipse/eclipse.ini` for Windows 10 and `~/eclipse/java-2020-03/eclipse.ini` for Ubuntu 16.04/18.04/19.04+). 

### For Windows:

![eclipse folder](https://user-images.githubusercontent.com/44913703/83283367-bc0c8d80-a1a0-11ea-8258-f0b776cac160.jpg)

### For Ubuntu 16.04/18.04 (*NOT* Snap Install):

![ubuntu eclipse](https://user-images.githubusercontent.com/44913703/83423768-11d77480-a3f1-11ea-83a7-b8d11269c944.png)

Change them to read  -Xms1024m and -Xmx4096m . (You might need to adjust these depending on RAM capacity, 1g and 4g are good for computers with 16GB of RAM). This will give Eclipse more memory to work with.

![config settings](https://user-images.githubusercontent.com/44913703/83283424-d21a4e00-a1a0-11ea-8da8-084a4f562a30.jpg)

### For Ubuntu 19.04+ (Snap Install):

For Snap installs, we cannot modify the eclipse.ini file directly. As a workaround, follow these [instructions](https://linuxhint.com/install-menulibre-ubuntu-menu-editor/) to install MenuLibre:

```
sudo apt-get update
sudo add-apt-repository ppa:menulibre-dev/daily
sudo apt-get install menulibre
```

Now follow these instructions to modify eclipse.ini:

* Copy /snap/eclipse/current/eclipse.ini to somewhere you can edit it. Let us say, copy it to /home/USERNAME/eclipse.ini.
* Edit the arguments you want to update and save the file.
* Open Menulibre
* Search for "Eclipse."
* Click in the Eclipse icon.
* In the "Command" input, add the `--launcher.ini` option after the binary path. In our example, we would replace this line with:
```
    /snap/bin/eclipse %f
```
```
    /snap/bin/eclipse %f --launcher.ini /home/USERNAME/eclipse.ini 
```
* Click Menulibre's "Save" button.

3. In _Preferences_, under _Java→Compiler→Errors/Warnings_, expand _Deprecated and restricted API_. Change _Forbidden reference (access rules)_ from _Error_ to _Ignore_. Click _Apply_. Accept doing a full build if it asks you. Then click _Apply and Close_.

![warnings](https://user-images.githubusercontent.com/44913703/83283589-14dc2600-a1a1-11ea-88f4-f69c11b2809d.jpg)

4. (Windows Only) Start Eclipse. Go to _Window→Preferences_. Select the _General→Workspace_ tab. Set the text file encoding to _UTF-8_ and the New text file line delimiter to _Other: Unix_.

![edit](https://user-images.githubusercontent.com/44913703/83283531-f7a75780-a1a0-11ea-9bdd-31b71f9549c2.jpg)

5. (Ubuntu 18.04/19.04+ Only) In order to get JavaFX 8 to properly function, you must install e(fx)clipse. In Eclipse in the menu bar, choose _Help->Eclipse Marketplace..._ In the _Search_ tab, search for e(fx)clipse. Click _Install_ and accept all necessary fields.

![efxclipse](https://user-images.githubusercontent.com/44913703/83551624-305f6d80-a4ce-11ea-8a7a-34ffc44bd9bd.png)

6. Recent versions of Eclipse (2021-03 and more recent) come with their own JVM that corresponds to Java 15. We need to correct this to point to the Java 8 version that we installed. We need modify two parameters in _Window -> Preferences_, first is to specify the Java home path for Gradle to use:

![image](https://user-images.githubusercontent.com/15932806/128211032-136feccf-a71c-4736-9d99-ce726148d8ea.png)

Then we need to modify the JRE we want to use. Go to _Java -> Installed JREs_. By default, it should like this:

![image](https://user-images.githubusercontent.com/15932806/128211916-597fb39e-f533-4066-a917-05dd010ea703.png)

If your configuration doesn't look like the above screenshot and it points to the JDK 8 that you installed earlier, then you can skip this step, otherwise hang around.
Let's add our JRE by clicking _Add..._. We're going to choose _Standard VM_:

![image](https://user-images.githubusercontent.com/15932806/128212280-9fc9fd8d-ca7c-47ee-885a-9d50883b4f0d.png)

Click _Next_, then let's indicate where the JDK is installed by clicking on _Directory..._:

![image](https://user-images.githubusercontent.com/15932806/128212565-1da12746-5c04-4367-9d33-5d727763a38e.png)

Find and select the home directory where you installed the JDK:

For SDKMAN! installed JDK it will be under a hidden folder in this directory:
```
~/.sdkman/candidates/java/8.0.332.fx-zulu
```
![image](https://user-images.githubusercontent.com/15932806/128212750-9880299f-b043-44ce-b4b2-f86a14307c10.png)

Click _Finish_, the list of installed JREs should have been updated:

![image](https://user-images.githubusercontent.com/15932806/128212918-5ffbac69-bb05-477f-9772-83364fa3acca.png)

Now select the JDK 8 and then remove the other so the list looks like this:

![image](https://user-images.githubusercontent.com/15932806/128213077-959f724f-bbeb-410a-b8e0-10cce4751b9d.png)

When done, just click _Apply and Close_

## Step 6: Clone IHMC Code Repositories
**[Level: Git/Bitbucket Beginner]**

In this guide, we will do everything under a `repository-group`. The only purpose of the `repository-group` is to make it easy to get all the projects set up nicely. There is no actual code in repository-group. It sets up the framework for installing code from other repositories underneath it. The Gradle script for `repository-group` will clone necessary repositories for the projects beneath it and bundle them together cohesively. In other words, other projects will be cloned within `repository-group` and will then be treated as one code base in Eclipse. 

The code that will be cloned for `repository-group` will be enough to run most things. However, if you start to develop on a lot of projects at that point you will need to become more of an expert in git, repositories, etc. For now, do the following.

1. Run Eclipse. Open the _Git Perspective_. You can do this either by going to _Window->Perspective→Open Perspective→Other..._ and Choosing _Git_, or clicking on the _Open Perspective_ button in the top right corner and choosing _Git_.

![image2019-3-21_12-35-28](https://user-images.githubusercontent.com/44913703/83173750-fe6d9600-a0de-11ea-9ae0-d5ff06451e75.png)

2. Make the directory on your computer  `C:\repos\` for Windows 10 and `~\repos\` for Ubuntu 16.04/18.04 Note: If you have a big and fast extra drive at `D:` or somewhere else, you can also put it there.

3. The IHMC repositories are on both Github and Bitbucket. We push our work to Bitbucket, and then mirror it on Github. Thus, you can clone `repository-group` from either location (**Note: IHMC employees are expected to clone from Bitbucket only**). To clone from Github, go to [this link](https://github.com/ihmcrobotics/repository-group) and click on the green "Clone or Download" button. Then, click on the boxed button in order to copy the link. 

![repo group](https://user-images.githubusercontent.com/44913703/83205027-09dab480-a113-11ea-981e-4b6d7d144bb8.jpg)

To clone from Bitbucket, go to [this link](https://stash.ihmc.us/projects/LIBS/repos/repository-group/browse) and click on the Clone button. 

![clone one](https://user-images.githubusercontent.com/44913703/83283701-3d642000-a1a1-11ea-85a2-22f4e2c6451e.png)

In the box that pops up, highlight the URL and do CTRL-C to copy it.

![copy](https://user-images.githubusercontent.com/44913703/83283804-61276600-a1a1-11ea-8fb7-e08e9adbd14c.png)

4. Go back to Eclipse. Make sure you are still in the _Git Perspective_. Click on the _Clone Git Repository_ button.

![clone repo](https://user-images.githubusercontent.com/44913703/83283856-7d2b0780-a1a1-11ea-9af4-c65361d58b77.png)

5. A pop-up window should show up with the address to the repo already populated (If not, paste the URL copied into the URI blank in the _Location_ block). Note that you can leave the _Authentication_ block blank since the repository is public. Hit Next.

![repo group 2](https://user-images.githubusercontent.com/44913703/83283912-9633b880-a1a1-11ea-9749-c2a71c3e69dc.jpg)

6. Set the local directory to `C:\repos\repository-group` for Windows and `~\repos\repository-group` for Ubuntu 16.04/18.04. Hit Finish. `repository-group` should load on your computer. 

![repo group down](https://user-images.githubusercontent.com/44913703/83284135-eca0f700-a1a1-11ea-9a00-ed0fa7d29915.png)

7. Now we need to clone the IHMC Open Robotics Software. **As a reminder, IHMC employees are expected to clone the repositories from Bitbucket only**. To clone from Github, go to [this link](https://github.com/ihmcrobotics/ihmc-open-robotics-software) and follow the same steps as above to clone. To clone from Bitbucket, go to [this link](https://stash.ihmc.us/projects/LIBS/repos/ihmc-open-robotics-software/browse) and follow the same steps as above to clone. 
8. Go back to Eclipse. Make sure you are still in the _Git Perspective_. Click on the _Clone Git Repository_ button. The info should be automatically entered. Click _Next_ twice.

![open source repo](https://user-images.githubusercontent.com/44913703/83284183-004c5d80-a1a2-11ea-9de5-e17e58ba4a44.jpg)

9. Change the location to `C:\repos\repository-group\ihmc-open-robotics-software` for Windows 10 and `~\repos\repository-group\ihmc-open-robotics-software` for Ubuntu 16.04/18.04+. **Make sure to clone the repository such that it is located inside `repository-group`.** Click Finish. The software will be pulled. There is quite a bit, so be patient. It'll take about ten minutes to load it all.

![open source 2](https://user-images.githubusercontent.com/44913703/83284242-178b4b00-a1a2-11ea-8665-7e93591adf52.jpg)

## Step 7: Specify Gradle Version 
**[Level: Eclipse Beginner]**

Anytime you clone a repo or import new code, you need to import gradle project so that Eclipse knows about your code and sets up everything nicely. 

1. Open the preferences dialog using the menus: _Window -> Preferences_, then go to _Gradle_ section and select the version 7.4.2.

![Gradle_version_pic](https://user-images.githubusercontent.com/50928257/163231031-d509f4c9-c6d5-4424-9d72-c5ca91234c22.png)

2. Finish by selecting _Apply and Close_.

## Step 8: Import the Project
**[Level: Eclipse Beginner]**

1. Run Eclipse. In Eclipse, go to _File→Import→Gradle→Existing Gradle Project_. Click Next. Click _Next_ if the _Gradle Welcome_ page shows up.

![gradle exist](https://user-images.githubusercontent.com/44913703/83284500-515c5180-a1a2-11ea-9860-ce70fcbf302d.jpg)

2. Browse to the _Project Root Directory_ `C:\repos\repository-group` for Windows 10 and `~\repos\repository-group `for Ubuntu 16.04/18.04+. Click _Next_.

![another one](https://user-images.githubusercontent.com/44913703/83284651-9d0efb00-a1a2-11ea-9910-f0d5de9916cb.jpg)

3. Import options should now look like this. Make sure _Override workspace settings_ is unchecked (the _Specific Gradle version_ should be grayed out, note that the version may differ sometimes, it is fine).

![image](https://user-images.githubusercontent.com/15932806/128208738-dc1a7b56-3bd6-4883-ac8e-e0d5ae0db630.png)

4. Click _Next_. This will process the various Gradle files, jar files, and figure out the directory structure. Then click _Finish_. This will import the Gradle projects. These steps each take a few minutes. It will take a little while the first time you refresh the Gradle because it is downloading all the JARs necessary and configuring all the dependencies to put the project together. 
5. Wait until all of the Eclipse messages in the lower right of the Eclipse screen are done. It will do some synchronizing, etc. Be patient. 
6. Compile the Code. (_Project→Build All_ or CTRL-B). Give it a few minutes to finish compiling.
Make sure there are no compile errors. Check the _Problems View_ tab in the _Java Perspective_ window of Eclipse (_Window->Perspective→Open Perspective→Other... Java(default)_ and _Open_.  Or click the _J Java_ button on the top right of the screen.) Errors will be in red. There will be a lot of warnings.
7. If you face the following errors, go to _Windows→Preference→Java→Installed JREs_ and change the location.  

![image (1)](https://user-images.githubusercontent.com/44913703/83181900-24993300-a0eb-11ea-9623-4afc17e76f76.png)

8. (Optional) If you are still having errors, try to configure Gradle on the Windows/Ubuntu 16.04/Ubuntu 18.04+ platform by following [these steps](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Installing-and-Setting-Up-Gradle). Then, open _Command Prompt_/_Terminal_ and follow the path into `repository-group`. If you set it up the same way in this guide, run this command to get into `repository-group`.

```sh
cd repos\repository-group
```

Then run this command to build the repository. 

```sh
gradle --info --stacktrace
``` 

If you receive a `BUILD SUCCESSFUL`, you should be good to go. If not and you are an IHMC employee, post on the _#help-desk_ Slack channel for help. For the general public, please reach out to us at robotsupport@ihmc.us with your issue and we would be happy to help you.

## Step 9: Run SpringFlamingoSimulation and AtlasFlatGroundWalkingTrack
**[Level: Eclipse Beginner]**

1. If Eclipse is not running, start it up.
2. Make sure you are in the `Java Perspective` window of Eclipse. (Again, _Window→Perspective→Open Perspective→Other... Java(default)_ and _Open_.  Or click the _J Java_ button on the top right of the screen.)
3. Open `SpringFlamingoSimulation.java`. Easiest is CTRL-Shift-T and search for it and open it. Or you can do _Navigate→Type_ and search for it.
4. Right Click. Select _Run As→ Java Application_. It may take a minute or two for the code base to compile if it isn't already compiled. *Note: Go to _Run → Run Configurations_. In the left sidebar, go to J_ava Application→SpringFlamingoSimulation_. In tab _Classpath_ check _Use temporary JAR to specify classpath ..._ at the bottom if it is not checked. This will avoid long path issues.

![code](https://user-images.githubusercontent.com/44913703/83285139-5f5ea200-a1a3-11ea-8a14-929463103b94.png)

5. Push the _Simulate_ button to have it simulate. Hit stop. Then play. Play around with the interface. X it out when done.
6. To change view in the viewport. Left click to and move the mouse to rotate the model and right click to rotate the camera. Press the mouse wheel and move the mouse up or down to zoom in or out.
7. Play around with plotting variables. Click and drag them from the variable list to a graph window to plot a variable. 
8. Double click on the graph to change plotting parameters for the graph.
9. Open `AtlasFlatGroundWalkingTrack.java`. Run it as a Java application. Select a robot config when prompted. Search for the YoVariable `walkCSG` and set it to true (1.0). Hit the simulate button and watch it walk.

![atlas](https://user-images.githubusercontent.com/44913703/83279521-d8a5c700-a19a-11ea-8222-a59f47ef6773.jpg)

## Step 10: Git through Eclipse
**[Level: Git/Eclipse Expert]**

1. Use [these instructions](https://confluence.ihmc.us/display/PUBLIC/Eclipse+EGit+VCS+Plugin) to learn more about the Eclipse EGit VCS Plugin.
2. Follow them the best you can. For IHMC employees, if you find errors on that page, fix them.

## Step 11 (Optional for General Public): Apply IHMC Code Style
**[Level: Eclipse Beginner]**

1. Run Eclipse if it isn't running.
2. Open the _Preferences_ window (_Window→Preferences_).
3. Go to _Java→Code Style→Formatter_.
4. Click _Import_ Button.

![format 1](https://user-images.githubusercontent.com/44913703/83285382-bebcb200-a1a3-11ea-98ad-f7053d1b6376.png)

5. Import `C:\repos\repository-group\ihmc-open-robotics-software\ihmc-java-toolkit\CodeFormatTemplates\IHMCEclipseFormatter.xml` for Windows 10 and `~\repos\repository-group\ihmc-open-robotics-software\ihmc-java-toolkit\CodeFormatTemplates\IHMCEclipseFormatter.xml` for Ubuntu 16.04/18.04+. Click _Open_. Then click _Apply and Close_.

![format 2](https://user-images.githubusercontent.com/44913703/83285432-d1cf8200-a1a3-11ea-860e-cb9fd02fbf95.png)

## Step 12 (Optional for General Public): Pulling New Software
**[Level: Git/Bitbucket/Eclipse Beginner]**

As IHMC employees update software, you need to pull the new software. You should do this often. When programming new stuff, you should do it several times a day. If just using other stuff you should do it each day you use it. You want to stay up to date with the develop branch. The following instructions show how to stay up to date on develop. Later will show you how to do your own branch and keep it up to date with other code and check new things in.

1. In Eclipse, open the _Git Perspective_ (Button in the top right corner).
2. Under the _Git Repositories_ tab is listed all your open repositories. 
3. One at a time, right click on a repository and select _Pull..._.

![format 3](https://user-images.githubusercontent.com/44913703/83285525-f88db880-a1a3-11ea-9cf8-85fc74c100fc.png)

4. The first time you do this for each repository, drop down _When pulling_: _Rebase_, click the _Configure upstream for push and pull_ check box, and hit _Finish_.

![pull software](https://user-images.githubusercontent.com/44913703/83285994-da748800-a1a4-11ea-989b-e3955788d49a.png)

5. A window will pop up showing the results. For IHMC employees, if there are any errors mentioned, message in the #help-desk Slack channel. For general public, email us at robotsupport@ihmc.us and we will try to help.
6. Repeat for all of the listed repositories.
7. Go to the _Java Perspective_ in Eclipse (Button in top right corner).
8. Find the _Package Explorer_ Tab. If you can't find it, it might not be open. Do W_indow→Show View→Package Explorer_.

![image2019-3-22_10-0-41](https://user-images.githubusercontent.com/44913703/83185373-7bedd200-a0f0-11ea-874a-97d2409bd07f.png)

9. In the _Package Explorer_ tab, right click on one of the projects (doesn't matter which one) and select _Gradle→Refresh Gradle Project_.

![image2019-3-22_10-2-1](https://user-images.githubusercontent.com/44913703/83185543-c40cf480-a0f0-11ea-81fe-3755c143f01b.png)

10. Give it a few minutes. Progress will be shown in the bottom right. If you want to see more details, open the _Progress View_ tab.
11. Recompile the code. (_Project→Build All_ or CTRL-B). Give it a few minutes to finish compiling. _Progress_ tab will show when it is done.
12. Make sure there are no compile errors. Check the _Problems View_ Tab. Errors will be in red. There will be a lot of warnings. But if any errors, find Jerry to help fix them.
13. Run what you have been running to make sure it still works as expected. If not, someone's commit may have broken your code. There are ways to revert to old versions that will be described below. For now find someone knowledgeable to help you if you think someone broke things.

## Step 13 (IHMC Employees Only): Additional Setup 
**[Level: Git/Eclipse Intermediate]**

Please got to [Employee Only Additional Setup Guidelines](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Employee-Only-Additional-Setup-Guidelines) to get additional necessary set up guidelines specifically for IHMC employees.

## Step 14 (Optional for All): Extra Setup Guidelines 
**[Level: Git/Eclipse Intermediate]**

Check out the [Extra Setup Guidelines](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Extra-Setup-Guidelines) for more tips and tricks about setting up your software environment.
