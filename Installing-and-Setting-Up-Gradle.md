## Introduction 
Welcome! The purpose of this page is to give a step-by-step guide to set up Gradle with a Windows 10, Ubuntu 16.04, or Ubuntu 18.04+ operating system. 

## Setting Up Gradle on Windows 10

1. Go to [this link](https://gradle.org/releases/) to download the Gradle version. Choose _v7.4.2 binary-only_ (images are outdated). 

![gradle binary only](https://user-images.githubusercontent.com/44913703/83296545-95595180-a1b6-11ea-89cf-69d179590a90.jpg)

2. Unzip them by right clicking and choose _Extract All_. 

![rsz_extract_all_1](https://user-images.githubusercontent.com/44913703/83296702-d0f41b80-a1b6-11ea-8360-d565ebce6cae.jpg)

3. Place them in your Windows machine at any specific location, for example, `C:\Program Files\`. Allow any access necessary.

![extract files](https://user-images.githubusercontent.com/44913703/83296534-91c5ca80-a1b6-11ea-82df-ff3c158380b6.jpg)

3. Right click on _This PC_ and click _Properties_. In the left sidebar, click _Advanced system settings_. Choose the _Advanced_ tab. Then, click on _Environmental Variables..._. 

![environment variables](https://user-images.githubusercontent.com/44913703/83296551-968a7e80-a1b6-11ea-9f5b-b28b78ec630b.jpg)

4. Under the _System Variables_ section, click _New..._. Set _Variable name_ to `GRADLE_HOME` and set _Variable value_ to the path to the unzipped Gradle folder. Click _OK_.

![a whole lot](https://user-images.githubusercontent.com/44913703/83297811-d81c2900-a1b8-11ea-8628-bbf55788e704.jpg)

5. Under the _System variables_ section, select `Path` and click _Edit_. Choose _New_ and add `%GRADLE_HOME%\bin`. 

![gradle home](https://user-images.githubusercontent.com/44913703/83297816-da7e8300-a1b8-11ea-97f9-110aff4d4723.jpg)

6. To check that configuration was done properly, open up a _Command Prompt_ and type the command `gradle -v`. If it shows this message, it means that Gradle is not configured on the Windows machine. 

![term incorrect](https://user-images.githubusercontent.com/44913703/83297817-dbafb000-a1b8-11ea-8eb0-506e29c1c857.jpg)

Ensure you did all the steps correctly. If you are still have issues and you are an IHMC employee, post on _#help-desk_ Slack channel for help. For the general public, we invite you to email us at robotsupport@ihmc.us with your issue and we will try to help you. If it shows this message (the version of the Gradle), then it was configured correctly. Congrats! You are all set.

![term correct](https://user-images.githubusercontent.com/44913703/83297821-df433700-a1b8-11ea-95f4-b8756a3fb809.jpg)

## Setting Up Gradle on Ubuntu 16.04/18.04+

1. SDKMAN! is a tool for managing parallel versions of multiple software development kits on most Unix-based systems. Install SDKMAN! using the following commands in a terminal:

'''sh 
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
'''

Run the following command in a terminal to ensure installation succeeded. 

'''sh
sdk version
'''

If all went well, the version should be displayed like so.

![sdkman](https://user-images.githubusercontent.com/44913703/83425371-359bba00-a3f3-11ea-984c-78c273bbe637.png)

2. To install Gradle, run the following command in a terminal:

'''sh
sdk install gradle 7.4.2
'''

Run the following command in a terminal to ensure installation succeeded. 

'''sh
gradle version
'''

If all went well, the version should be displayed like so.

![gradle](https://user-images.githubusercontent.com/44913703/83425555-7f84a000-a3f3-11ea-8be5-bcbe4802e54a.png)

If you don't have this view, you are an IHMC employee, post on _#help-desk_ Slack channel for help. For the general public, we invite you to email us at robotsupport@ihmc.us with your issue and we will try to help you. 