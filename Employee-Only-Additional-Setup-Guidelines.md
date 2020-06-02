## Introduction
The purpose of this page is to place some additional information for software setup that is specific to IHMC employees.

## Setting Up Git
View this [link](https://confluence.ihmc.us/display/HOWTO/Git) for guidance on setting up git for easy usage.

## Pushing Code onto Bitbucket
At IHMC, we use Bitbucket for version control of our project repositories. We use Github to mirror the repositories in Bitbucket, but we want to push our work to Bitbucket, not Github. If you are unfamiliar with how to push onto Bitbucket, I invite you to check out [this link](https://confluence.atlassian.com/bitbucket/push-updates-to-a-repository-221449525.html). 

## Stash Username and Password in Gradle Properties
In order to install some of the closed source software, you need to have your Stash username and password in a file on your computer. 

### Windows 10 
1. Find and open in a text editor `$HOME/.gradle/gradle.properties`, where `$HOME` is where Windows puts your files. For example, `C:\Users\jerry\.gradle\gradle.properties`
2. If that file does not exist, create it.
3. Add the line: `artifactoryUsername=jpratt` (substituting your username) and the line `artifactoryPassword=password`(substituting your password).

### Ubuntu 16.04/18.04
1. Navigate to your user home directory. 
2. Show hidden files using the command `ls -a`. Ensure the existence of the file `~/.gradle/gradle.properties`. This file's settings will override project and system level settings.
3. Though most IHMC software is freely available, the proprietary parts will require an IHMC Crowd account. To authenticate, the ihmc-build plugin loads these credentials as Gradle properties. Set them:

`artifactoryUsername=<your_crowd_username>`

`artifactoryPassword=<your_crowd_password>`

## Running the Atlas "Whole Enchilada" Simulation
1. Clone the additional following repositories. Make sure to put them all in the `repository-group` location: [ihmc-internal-software](https://stash.ihmc.us/scm/icsl/ihmc-internal-software.git), [impulse-series-4-controller](https://stash.ihmc.us/scm/icsl/impulse-series-4-controller.git), [atlas-hardware-drivers](https://stash.ihmc.us/scm/icsl/atlas-hardware-drivers.git), and [atlas-user-interface](https://stash.ihmc.us/scm/icsl/atlas-user-interface.git). For reference on how to clone the repositories and put them in the `repository-group` location, refer to [Getting Started with Eclipse](https://github.com/ihmcrobotics/ihmc-open-robotics-software-tutorials/wiki/Getting-Started-with-Eclipse).
2. Do _Gradle Refresh_ and build the project. These will each take a few minutes. 
3. Check the _Problems_ tab when done building to see if any errors. If so, try to figure them out and if cannot, make sure to go over all the previous instructions to make sure you didn't do anything wrong. If still can't figure it out, ask in the _#help-desk_ Slack channel.
4. Go to [DDS Domain ID Registry](https://confluence.ihmc.us/display/HOWTO/DDS+Domain+ID+Registry) and find your Domain ID. If not listed, choose a new one and add it. Make sure different than others or you will break stuff.
5. Run `NetworkParametersCreator`. Set most of the things to localhost (127.0.0.1) as in the picture, with ROS master URL http://127.0.0.1:11311. Set the RTPSDomainID on the bottom to be the one assigned to you (replace -1). 

![image2019-7-13_22-49-47](https://user-images.githubusercontent.com/44913703/83189509-c2462f80-a0f6-11ea-8e33-ed362e474f81.png)

6. Click _Save_.
7. Run `AtlasObstacleCourseDemo`. This will bring up a _Launch_ window. Drop down _DEFAULT_ on the location. Make sure the following check boxes are checked: _Simulation, SensorModule, NetworkProcessor_. Click _OK_.
8. This will bring up an SCS simulation with Atlas. Make sure it seems to be running ok, by plotting t.
9. Run `AtlasOperatorUserInterface`. Wait for it to come up and make sure you can see the camera view on the left side.
10. Play around with the interface. 

    *   Click the third button on the LIDAR Control buttons to show LIDAR. 
    *   Once LIDAR shows up some, right click on the ground in the right viewport to have some footsteps show up. Click space to take the footsteps.
    *   Play around by clicking things and figuring it out. You can't break things. That's the beauty of simulation.
11. Run `LidarBasedREAStandaloneLauncher`. This will run REA and bring up a GUI. Use the middle mouse wheel to zoom out. 
12. Watch and be amazed as Planar Regions appear. Click on the _Octree_ tab and the clear button to erase them and watch them form again.
13. In `AtlasOperatorUserInerface` click the third LIDAR button again to hide LIDAR points and click the fifth button to show the planar regions. Be amazed as they show up in the UI!
14. Click on the _SNAP_ button on Footstep Controls. Now when you right click on a planar region, the footsteps should snap to the planar region.
15. `AtlasOperatorUserInterface` is the interface we used for the DRC and still use a lot for many things. You can keep it running as you try the things below, but if you're computer lags, you also can kill it but keep REA running.
16. Run `AtlasFootstepPlannerUI`. Another GUI will pop up. Make sure _Accept New Planar Regions_ check box is clicked in the _Main_ tab. Zoom out and center on the robot and planar regions. Use Shift-Click to center and ASDW to navigate.
17. Click on _Place Goal_. Place the Goal and the heading direction in the UI somewhere. Click _Compute Path_. Be amazed as footstep path is generated. Click on send plan to send it.
18. Play around more. Once you are comfortable, find when someone is running a robot next and ask them to give you a lesson on how to operate it. Practice in sim first.
19. If your sims are sluggish and you are going to be doing a lot of development, probably should get a faster computer. To speed some things up, do the following:

    *   In `AtlasObstacleCourseDemo`, set `recordFrequencySpeedup = 10` (or even 100 if you wish) and `AtlasRobotVersion version = AtlasRobotVersion.ATLAS_UNPLUGGED_V5_NO_HANDS;`
    *   *** Do not check those changes in to the repository. Only change them locally. ***
    *   If you want to walk on stairs or partial contacts, set `addExtraContactPoints = true;` Otherwise, keep it `false`.
    *   Set `SwingTime` lower (say 0.6) and `TransferTime` (say 0.1) in the GUIs.
21. Run `AtlasBehaviorUIAndModule`. Play around with the behaviors.
