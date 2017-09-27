

# Setting up a Development Environment
 1. Install [Java JDK 8 x64](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) for your system.
 2. Install [Intellij IDEA **Community Edition**](https://www.jetbrains.com/idea/download/)
    - Just stick with all the default preference (I suggest picking the Darcula dark mode ;) )
 3. Setup IDEA Java SDK:
    - Open Configure -> Project Defaults -> Project Structure
    ![](https://imgur.com/xCo4e6C)
    - Select an SDK - Choose the first value in the dropdown menu (if none exist create one to a valid java path.)
    ![](https://imgur.com/POOkYir)
 4. Import the Robot Base Project:
    - Go to Check out from Version Control  
    ![]( https://imgur.com/lv82Flh)  
    - Click Github and login into your account  
    ![](https://imgur.com/44MjPlK)  
    - Set the Git Repository URL to `https://github.com/NorviewFIRSTRobotics/Team1793RobotBase/` and choose your preferred directory.  
    ![](https://imgur.com/8RRdtRt)  
    - Make sure to import the project as a **Gradle** module, confirm any other dialogs.
    ![](https://imgur.com/rH20vIB)
    - Open the settings.gradle file and change `rootProject.name = 'RobotBase'` to `rootProject.name = 'a different name'`
 4. Ready for Development. 


