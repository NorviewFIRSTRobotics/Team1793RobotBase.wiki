

# Setting up a Development Environment
 1. Install [Java JDK 8 x64](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) for your system.
 2. Install [Intellij IDEA **Community Edition**](https://www.jetbrains.com/idea/download/)
    - Just stick with all the default preference (I suggest picking the Darcula dark mode ;) )
 3. Install [Git for Windows](https://git-scm.com/download/win)
 4. Setup IDEA Java SDK:
    - Open Configure -> Project Defaults -> Project Structure
    ![Image](https://i.imgur.com/xCo4e6C.png)
    - Select an SDK - Choose the first value in the dropdown menu (if none exist create one to a valid java path.)
    ![Image](https://i.imgur.com/POOkYir.png)
 5. Import the Robot Base Project:
    - Go to Check out from Version Control  
    ![Image]( https://i.imgur.com/lv82Flh.png)  
    - Click Github and login into your account  
    ![Image](https://i.imgur.com/44MjPlK.png)  
    - Set the Git Repository URL to `https://github.com/NorviewFIRSTRobotics/Team1793RobotBase/` and choose your preferred directory.  
    ![Image](https://i.mgur.com/8RRdtRt.png)  
    - Make sure to import the project as a **Gradle** module, confirm any other dialogs.
    ![Image](https://i.imgur.com/rH20vIB.png)
    - Open the settings.gradle file and change `rootProject.name = 'RobotBase'` to `rootProject.name = 'a different name'`
 6. Ready for [Development](development). 


