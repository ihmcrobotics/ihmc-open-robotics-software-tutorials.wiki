This guide is Jerry's preferred software setup guide. It is what I use whenever I set up a new computer. I make updates each time I set things up again. If you are using it and anything is out of date, let me know and I'll work with you to update it. The intent is to document in a detailed manner every single step required. This should allow new folks to be up and running from a fresh computer in about 2 hours. This guide assumes you have a new 64 bit computer with Windows installed, but nothing else.

## Step 0: Get Set Up on Accounts
Make sure you have accounts on Confluence, Stash, Jira, Slack, and an email account that you will use for any software related emails. Get set up on all of those before going forward.
## Step 1: Start from a Fresh 64 bit Windows Computer
If you already have things installed on your computer, first uninstall Eclipse, Java JDK, any Git or Gradle you might have installed. This guide might work if you have those things installed but probably better chance and better setup if you uninstall old versions first.
## Step 2: Use Windows 10 Operating System
This guide assumes you use the Windows 10 operating system. There are a few things that are specific to Windows in the setup. If you are using a different operating system, then one of the other setup guides will be a better place to start.
## Step 3: Install Java JDK
Find the download link [here](https://www.azul.com/downloads/zulu-community/?architecture=x86-64-bit&package=jdk). Use the filter options to input the following parameters.

![image (2) 1](https://user-images.githubusercontent.com/44913703/83160929-6a470300-a0cd-11ea-966f-53e695d78767.png)

Create a folder called `Java` in Program Files, so the path should be `C:Program Files/Java/`.

![java folder](https://user-images.githubusercontent.com/44913703/83162911-01ad5580-a0d0-11ea-9f50-cc1edc2a0319.jpg)

Now, right click on the Java JDK download and choose "Extract All".

![extract all ](https://user-images.githubusercontent.com/44913703/83162904-ff4afb80-a0cf-11ea-84ca-b88e7664c722.jpg)

Choose the directory just created to unzip into. 

Last thing we need to do to correctly install Java JDK is to ensure we set `JAVA_HOME`. Right click on "This PC" and select "Properties". Then choose "Advanced system settings" in the left sidebar. Under "System variables" click the "New…" button and enter `JAVA_HOME` as "Variable name" and the path to your Java JDK directory under "Variable value".

![{F0E08F54-8441-4760-BD98-AB2E3399F4EA} png](https://user-images.githubusercontent.com/44913703/83164403-cca20280-a0d1-11ea-8711-e7b7d9249024.jpg)

Now we need to update our system PATH. In “Environment Variables” window under “System variables” select Path and click on “Edit…”. In “Edit environment variable” window click “New...” and type in  `%JAVA_HOME%\bin`.

Source: https://javatutorial.net/set-java-home-windows-10 use this.

## Step 4: Install Eclipse
Eclipse is an IDE (Integrated Development Environment). It is where you write and launch Java code. It has some nice plugins that allow you to do just about everything you need from Eclipse itself and rarely need to do anything from outside of Eclipse. This guide tries to do everything it can from inside Eclipse when possible.

- Go to the Eclipse [Download page](https://www.eclipse.org/downloads/)
- Find the Download 64 bit button for the most recent version. As of May 2020 it was Eclipse IDE 2020-03. Whatever the most recent is will likely work for the following instructions. 
- Click on the "Download 64 bit" button. 
- Click on "Download". `eclipse-inst-win64.exe` should download to your computer and show up in the bottom of your browser, or the downloads directory for your browser.
- Run eclipse-inst-win64.exe. It will start the Eclipse installer, with lots of possible options. Choose the first one (Eclipse IDE for Java Developers)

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


