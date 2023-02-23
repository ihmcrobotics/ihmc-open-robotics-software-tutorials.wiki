## Operating Systems

This setup was tested with 
* Windows 10
* Ubuntu 16.04/18.04 (not yet tested, instructions copied from previous wiki)

## Install Java
If Java is already installed on your machine, ensure that it is at least Java 17. If you need to install Java, download it here: [Java 17 Download](https://www.azul.com/downloads/?version=java-17-lts&os=windows&package=jdk). (Ubuntu users please check the Ubuntu specific instructions for a package source alternative)

>#### Ubuntu 16.04/18.04
>
>**OpenJDK**
> You may decide to skip everything else in the "Install Java" section and install OpenJDK. For 16.04, simply run the following in a terminal:
>
>      sudo apt-get install openjdk-8-jdk
> For 18.04, we use the provided version 11:
>
>      sudo apt-get install openjdk-11-jdk
>This will install OpenJDK on your system which will be fine for running everything in this tutorial. This option will require you to trust some additional certificates during the installation of Eclipse later.
>
>**Oracle JDK**
> If you would rather install the Oracle JDK from the website above do not execute the `apt-get` shortcut-command and follow these steps:
>
> After downloading the tar.gz file from the website go to a terminal and execute the following commands (the commands are valid if you downloaded version `jdk-8u171-linux-x64.tar.gz` otherwise adjust the commands to reflect the correct version of Java):
>
>     cd /usr/
>     sudo mkdir java
>     cd java/
>     sudo mv ~/Downloads/jdk-8u171-linux-x64.tar.gz .
>     sudo tar zxf jdk-8u171-linux-x64.tar.gz
>
> This will install Java to your system. To use it, you must execute the following commands:
>
>     sudo update-alternatives --install "/usr/bin/java" "java" "/usr/java/jdk1.8.0_171/bin/java" 1
>     sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/java/jdk1.8.0_171/bin/javac" 1
>     sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/java/jdk1.8.0_171/bin/javaws" 1
>     sudo update-alternatives --set java /usr/java/jdk1.8.0_171/bin/java
>     sudo update-alternatives --set javac /usr/java/jdk1.8.0_171/bin/javac
>     sudo update-alternatives --set javaws /usr/java/jdk1.8.0_171/bin/javaws
>
> You can test if the setup was successful by running `javac -version` and `java -version` and making sure the commands exist and display the correct version of Java.

## Install Eclipse

Everything in this project will require Eclipse, a free IDE that supports GUI integration. Download Eclipse here: [Eclipse Download](https://eclipse.org/downloads/). When the eclipse installer window pops up, make sure to pick "Eclipse IDE for Java Developers".

When launching Eclipse you must select a location for your new workspace before continuing. This folder will contain all projects and imports saved in the workspace. Once that's done, close the "Welcome" tab. Feel free to close the "Task List" and the "Outline" views as well to clear some space on your monitor.

>#### Ubuntu 16.04/18.04
> To run the installer after the download execute the following commands:
>
>      cd ~/Downloads
>      tar -xf eclipse-inst-linux64.tar.gz
>      cd eclipse-installer
>      ./eclipse-inst
>
> After the installation is finished and you have started Eclipse for the first time from the launcher you can right click the icon in the launcher and select `Lock to Launcher` to be able to easily start Eclipse again. If you skip this step you can run Eclipse from a terminal using `./eclipse/java-oxygen/eclipse/eclipse` where you modify the path to the installation.

## Setting up Git

In the top right corner, click on the "Open Perspective" button and select Git.

![image](https://user-images.githubusercontent.com/109972505/219814468-56d35b0f-b355-463d-9b7a-879146632e61.png)

The layout will change to include several new views, one of which is "Git Repositories". We need to clone this repository to access our tutorial materials; get the clone link and copy it: https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials.git In Eclipse, select "Clone a Git repository", a pop-up window should show up with the address to the repo already populated. Note, that you can leave the `Authentication `block blank since the repository is public.

![image](https://user-images.githubusercontent.com/109972505/219815318-ffd5c25e-115f-4fa7-ac7d-a952997b02d4.png)

In the third step of this process, make sure the repo is cloned at the desired location. The repo can be cloned inside the eclipse workspace directory. This is the directory you selected when starting up eclipse (e.g. `/home/user/eclipse-workspace` on Ubuntu or `C:\EclipseWorkspace\ihmcTutorials` on Windows).

![image](https://user-images.githubusercontent.com/109972505/219815830-f00af75a-b1b7-40f4-8433-dd979524a31e.png)

Your Git Repositories view should look something (depending on your folder name and location) like this:

![image](https://user-images.githubusercontent.com/109972505/219816035-b2e92a79-9811-44d0-a088-ab5440fc16cc.png)

## Specify Gradle version
This specification is necessary for smooth progression through this tutorial. Open the preferences dialog using the menus: Window > Preferences, then go to Gradle section and select the version 7.5.1 as shown below. Also, make sure to set the Java home folder correctly:

![image](https://user-images.githubusercontent.com/109972505/219816212-6b5fb56d-3c7e-4033-8afe-6deaf497f22b.png)

It is also a good idea to double check if the installed Java JRE is correctly selected:

![image](https://user-images.githubusercontent.com/109972505/219816320-b57ccd8b-29be-46d4-9fc1-fc29208b3284.png)

## Import the mobile simulation project

Now it's time to go back to the Java perspective. In the top right corner click on the button: ![image](https://user-images.githubusercontent.com/109972505/220398036-3790d3e5-e328-45be-adb9-a47cb69f1c07.png)
.

Start by importing the first simulation so we can get to know the Simulation Construction Set (SCS), our interactive GUI. Go to: File > Import... In the new window, select "existing Gradle Project":

![image](https://user-images.githubusercontent.com/109972505/219816437-1cba83ef-4222-4a06-acd2-fef950cd1231.png)

When prompted for the "Project root directory" select the Browse option. Inside your eclipse workspace folder, find and open "ihmc-open-robotics-software-tutorials", inside of which is the folder "simulation-construction-set-examples":

Click OK and then Finish. We use Gradle to manage our dependencies, meaning that it'll find and download the Jars (compiled Java libraries) required for the project and automatically set them up. This might take several minutes. At the bottom right corner of the IDE, you can see that Gradle is setting up the project in the background. Once the progression bar is gone, you should see the imported project in the Package Explorer.
 
Proceed to the next step of this tutorial [import simulation construction set examples project](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Importing-Simulation-Construction-Set-Examples-Project).