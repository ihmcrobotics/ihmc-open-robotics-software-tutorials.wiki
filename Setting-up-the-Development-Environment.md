## Operating Systems
This setup was tested with
* Ubuntu 16.04/18.04
* Windows 10

Note: There are some additional instructions and shortcuts for Ubuntu users on this page that are unnecessary for Windows users.

## Step 1: Install Java
#### Option 1: Download Java From Link
If Java is already installed on your machine, ensure that it is at least Java 8. If you need to install Java, download it here: [Java 8 Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). (**Ubuntu users** please check the Ubuntu specific instructions for a package source alternative)

### Ubuntu 16.04/18.04

#### Option 2: OpenJDK
You may decide to **skip everything in the "Install Java" section** and install OpenJDK.
For 16.04, simply run the following in a terminal:

```sh
sudo apt-get install openjdk-8-jdk openjfx
```

For 18.04, we use the provided version 11:

```sh
sudo apt-get install openjdk-11-jdk openjfx
```

This will install OpenJDK and JavaFX on your system which will be fine for running everything in this tutorial. This option will require you to trust some additional certificates during the installation of Eclipse later.

#### Option 3: Oracle JDK

If you would rather install the Oracle JDK from the website above do not execute the `apt-get` shortcut-command and follow these steps:

After downloading the `tar.gz` file from the website go to a terminal and execute the following commands (the commands are valid if you downloaded version `jdk-8u171-linux-x64.tar.gz` otherwise adjust the commands to reflect the correct version of Java):

```sh
cd /usr/
sudo mkdir java
cd java/
sudo mv ~/Downloads/jdk-8u171-linux-x64.tar.gz .
sudo tar zxf jdk-8u171-linux-x64.tar.gz
```

This will install Java to your system. To use it, you must execute the following commands in a terminal:

```
sudo update-alternatives --install "/usr/bin/java" "java" "/usr/java/jdk1.8.0_171/bin/java" 1
sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/java/jdk1.8.0_171/bin/javac" 1
sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/java/jdk1.8.0_171/bin/javaws" 1
sudo update-alternatives --set java /usr/java/jdk1.8.0_171/bin/java
sudo update-alternatives --set javac /usr/java/jdk1.8.0_171/bin/javac
sudo update-alternatives --set javaws /usr/java/jdk1.8.0_171/bin/javaws
```
You can test if the setup was successful by running `javac -version` and `java -version` in terminal and making sure the commands exist and display the correct version of Java.

##### JavaFX

Depending on the version of Java installed, you might need to force a specific version of JavaFX.

- Ubuntu 16.04

    Nothing to do here

- Ubuntu 18.04

    Install version 8 by running 
    ```sh
    sudo apt install libopenjfx-java=8u161-b12-1ubuntu2 libopenjfx-java-doc=8u161-b12-1ubuntu2 libopenjfx-jni=8u161-b12-1ubuntu2 openjfx=8u161-b12-1ubuntu2 openjfx-source=8u161-b12-1ubuntu2
    ```
    in terminal. Note that the JavaFX update version (8u161) does not need to perfectly match the JDK version.

    You may need to purge your existing OpenJFX installation:

    ```sh
    sudo apt purge openjfx*
    sudo apt purge libopenjfx*
    ```

## Step 2: Install Eclipse
### Windows 10/Ubuntu 16.04/Option 1 for Ubuntu 18.04
Everything in this project will require Eclipse, a free IDE that supports GUI integration.
Download Eclipse here: [Eclipse Download](https://eclipse.org/downloads/). When the eclipse installer window pops up, make sure to pick "Eclipse IDE for Java Developers".

When launching Eclipse you must select a location for your new workspace before continuing. This folder will contain all projects and imports saved in the workspace. Once that's done, close the "Welcome" tab. Feel free to close the "Task List" and the "Outline" views as well to clear some space on your monitor.

### Ubuntu 16.04/Ubuntu 18.04
To run the installer after the download execute the following commands in a terminal:

```
cd ~/Downloads
tar -xf eclipse-inst-linux64.tar.gz
cd eclipse-installer
./eclipse-inst
```

After the installation is finished and you have started Eclipse for the first time from the launcher you can right click the icon in the dock/launcher and select `Lock to Launcher` for Ubuntu 16.04 or `Add to Favorites` for Ubuntu 18.04 to be able to easily start Eclipse again. If you skip this step, you can run Eclipse from a terminal using `./eclipse/java-oxygen/eclipse/eclipse` where you modify the path to the installation.

### Option 2 for Ubuntu 18.04
Open "Ubuntu Software" and search for Eclipse. Ensure you choose "Eclipse IDE for Software Developers" and install the application. Once installed, launch the application. You can right click the icon in the dock/launcher and select `Add to Favorites` to be able to easily start Eclipse again. If you skip this step, you can run Eclipse by clicking on "Activities" in the top left of your computer and search "Eclipse". Click on the icon to launch.

## Step 3: Setting up Git
In the top right corner, click on the "Open Perspective" button:

![OpenPerspectiveSnapshot](https://github.com/ihmcrobotics/dynamic-walking-2018/wiki/images/Eclipse-OpenPerspective.png)

Select Git. The layout will change to include several new views, one of which is "Git Repositories". We need to clone this repository to access our tutorial materials; get the [clone link here](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials) and copy it. In Eclipse, select "Clone a Git repository". A pop-up window should show up with the address to the repo already populated (If not, paste the URL copied into the URI blank in the `Location` block). Note, that you can leave the `Authentication` block blank since the repository is public.

![ClonePopupSnapshot1](https://user-images.githubusercontent.com/44913703/82689179-b0105100-9c1f-11ea-81a3-bc02c3c0fdaf.png)

Click "Next >". In the next pop-up, select the `master` branch and click "Next >". Make sure the repo is cloned at the desired location. The repo can be cloned inside the eclipse workspace directory. This is the directory you selected when starting up eclipse (e.g. `/home/georg/eclipse-workspace` on Ubuntu or `C:\Users\georg\eclipse-workspace` on Windows), and then click "Finish".

![ClonePopupSnapshot2](https://user-images.githubusercontent.com/44913703/82689334-e8b02a80-9c1f-11ea-9c6a-67a5d381ffe0.png)

Your Git Repositories view should look like this:

![GitRepositoriesViewSnapshot1](https://user-images.githubusercontent.com/44913703/82689377-f9f93700-9c1f-11ea-9159-ec45aedfd4dd.png)

## Step 4: Specify Gradle version
This specification is necessary for smooth progression through this tutorial. Open the preferences dialog using the menus: Window > Preferences, then go to Gradle section and select the version 5.6.4 as shown below:
![SetGradleVersionSnapshot](https://user-images.githubusercontent.com/44913703/82689544-3e84d280-9c20-11ea-97ef-b7a54e968238.png)

Finish by selected "Apply and Close".

## Step 5: Import the mobile simulation project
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