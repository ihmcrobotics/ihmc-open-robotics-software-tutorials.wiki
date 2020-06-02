## Introduction 
Welcome! The purpose of this page is to offer additional set up shortcuts and applications for those interested. Let's get started!

## F11 Key Shortcut to Run a Java Application 
Open _Preferences_ in Eclipse and under _General→Keys_, click on _Binding_ to sort on order of binding. Find F11, which by default is set to _Debug_. Change that one to CTRL-F11 by clicking in the binding box and hitting those keys. This will show that there is a conflict with _Run_. Select _Run_ and change it from CTRL-F11 to F11. This will make it easy to run things repeatedly by just hitting F11. Select _Apply and Close_.

![pre key change ](https://user-images.githubusercontent.com/44913703/83172304-0298b400-a0dd-11ea-9b92-b959b13742a8.jpg)

## Launching Application Preferences
Open _Preferences_ in Eclipse again and select _Run/Debug→Launching_. Select _Always on Save required dirty editors before launching_; Select _Always launch the previously launched application_. It should look like this. Select _Apply and Close_.

![final preferences change ](https://user-images.githubusercontent.com/44913703/83172652-8652a080-a0dd-11ea-968c-df338248c30e.jpg)

## Setting Up SceneBuilder Application using JavaFX
If you are going to do any GUI layout, it is best to use good tools. SceneBuilder is one of these. You'll need to incorporate JavaFX into Eclipse.

1. Read over the instructions [here](https://www.eclipse.org/efxclipse/install.html)
2. Install e(fx)clipse by running Eclipse and going to _Help→Eclipse Marketplace_ and searching for JavaFX.

![image2019-7-10_10-13-35](https://user-images.githubusercontent.com/44913703/83186925-e99afd80-a0f2-11ea-8c05-deeed729d93c.png)

3. Click on _Install_. Accept licenses. Etc. Restart Eclipse.

The following is to configure Eclipse for using SceneBuilder that is GUI design tool. If you think you will not be designing GUIs, then you can skip the following and jump to Step 17.

1. Download and install SceneBuilder for Java 8 Windows 64 bit install from Gluon [here](https://gluonhq.com//products/scene-builder/).
2. It'll automatically run. Kill it.
3. In Eclipse, go to _Window->Preferences→JavaFX_ and enter where the SceneBuilder executable got installed. 

![image2019-7-10_10-21-37](https://user-images.githubusercontent.com/44913703/83187504-e0f6f700-a0f3-11ea-8ab2-2ff0f5674e92.png)

4. _Apply and Close_. 
5. Now you should be able to find a fxml file in the _Package Explorer_ and right click on it and say _Open with Scene Builder_.

![image2019-7-10_10-23-57](https://user-images.githubusercontent.com/44913703/83187509-e2282400-a0f3-11ea-8152-c37064b6e55a.png)

6. When you get to the point where you might want to do some GUI layout, find a good tutorial and go through it. [Here](https://code.makery.ch/library/javafx-tutorial/) is a good looking one.
7. There are also lots of video tutorials for SceneBuilder. [Here](https://www.youtube.com/watch?v=FLkOX4Eez6o&feature=emb_logo) is a good playlist of JavaFX in general, with Scene Builder about 34 into the list. 
8. To see some good examples of JavaFX in action, install and Run Ensemble8. You can run it from a WebStart application by clicking on the link on [here](https://www.oracle.com/technetwork/java/javase/overview/javafx-samples-2158687.html). You can also get an executable jar file from there. 

## Setup for Multiple Screen Operation
You'll want to use 2-3 monitors for Eclipse. If you only use 1 monitor for your computer, get a second monitor or more. If you don't think it is important, consider a different line of work. 

1. If you don't have two monitors or more monitors, get them and get them set up. Four is preferable if your computer can handle them.
2. If you don't have a good keyboard and mouse, get them and get them set up. 
3. If you don't have a good desk and ergonomic setup that you like, get it and get it set up.
4. Start Eclipse. 
5. Click on the _Java Perspective_ button in the upper right (or do _Window->Perspective→Open Perspective→Other_ and Select the _Java(default)_ perspective).
6. There should be a bunch of views and such showing up. Click and drag on the bar containing the _Problems, Javadoc_, and _Declaration View_ tabs and drag it to another monitor. A new window will show up with just those tabs in it. 

![image2019-3-27_13-48-43](https://user-images.githubusercontent.com/44913703/83186501-38946300-a0f2-11ea-996c-4b15b4431c7c.png)

7. Drag the other bars into the new window; all except for the cod bar. Leave that in the original window. Maximize the new window and rearrange the bars nicely and sizing the various sections the way you like them. Below is how Jerry sets it up:

![image2019-3-27_13-52-14](https://user-images.githubusercontent.com/44913703/83186528-434ef800-a0f2-11ea-9f12-1cbd65888d06.png)

8.  If you don't have the following views, they might be helpful: _Package Explorer, Problems, Console, Progress, Tasks, Breakpoints, JUnit, Debug_. Play around and look through the other potential views and see if they would be good to put in the second window.
9. Only the _Code_ Tabs should be in the first window. Anything else move out to the second window.
10. On the _Perspective_ Button in the upper right, right click and select _Save As_...  Give it a good name, like JerryJava.
11. Close the original _Java Perspective_ button by right clicking on it and select close.
12. Close Eclipse and Restart it and make sure that it defaults to your new perspective.
13. Repeat the process above with the _Git Perspective_. For this one I like to do 3 windows. One with C_ode, Search Console_, Etc. and the _Git Repositories_. One with only the history view tab. And one with _Git Staging_ tab. 

![image2019-3-27_13-58-9](https://user-images.githubusercontent.com/44913703/83186547-4ba73300-a0f2-11ea-80ef-33f39ad55cdb.png)

14. Save that perspective with a good name and close the original _Git perspective_. Restart eclipse and make sure that the perspectives are set up correctly.
15. If you ever accidentally mess up a window, you can right click on the perspective and Select _Reset_. That will bring it back to the state in which you last saved it. 
16. IF you make more changes later, remember to right click and _Save As..._ to save your perspective.