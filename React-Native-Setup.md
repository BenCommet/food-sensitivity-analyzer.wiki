# Getting Started

## Setting up Android
#### Android Studio
React native requires the android 6.0.0 sdk and the 23.0.1 build tools (They change this from time to time, to be safe just install all android build tools after 23.0.0. The easiest way to get the necessary tools is by downloading [Android Studio](https://developer.android.com/studio/index.html) and using it's built in sdk manager.

#### Sdk Manager
After installing Android Studio click configure and select sdk manager from the drop down. Check the box for Android 6.0 and click apply. Both of these operations will take quite a while. The progress bars are notoriously inaccurate so don't worry if it feels like it's taking too long.
![android sdk installer ui](https://github.com/BenCommet/food-sensitivity-analyzer/blob/master/documentation_images/6.0_sdk.PNG)

Next click on the tools tab, click the show package details box, check all the build tools after 23.0.1 and click apply.
![android build tools installer ui](https://github.com/BenCommet/food-sensitivity-analyzer/blob/master/documentation_images/build_tools.PNG)

#### Java
Grab jdk 8 from the oracle [downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) page and run the file.
## Environment Variables
#### Windows
Open the start menu and type environment variables, click on the "Edit the system environment variables" popup and select the environment variable popup. Click new and enter JAVA_HOME as the Variable name, followed by the path to the jdk you installed (probably something like `C:\Program Files\jdk1.8.0_xxx`

![Adding environment Variable Screenshot](https://github.com/BenCommet/food-sensitivity-analyzer/blob/master/documentation_images/edit_environment_variable.PNG)

After you add the JAVA_HOME variable, next add the ANDROID_HOME variable the same way. This environment variable points to the location of your sdk. You can see where the sdk is installed by looking at the android SDK manager.

![android sdk install location](https://github.com/BenCommet/food-sensitivity-analyzer/blob/master/documentation_images/android_sdk_location.PNG)

The last change we will make will be adding the android tools and platform tools to your path, This is done by clicking on the path variable and then adding ANDROID_HOME + the locations in the screenshot as path variables.

![editing path variable screenshot](https://github.com/BenCommet/food-sensitivity-analyzer/blob/master/documentation_images/edit_path_variable.PNG)
#### Mac/Linux
For mac or linux this [Stack Overflow's](http://stackoverflow.com/questions/19986214/setting-android-home-enviromental-variable-on-mac-os-x) first response should be all you need to get your environment variables set up.

## Installing NPM
#### Windows
There are multiple ways of installing NPM on Windows machines. I would recommend using the [Chocolatey](https://chocolatey.org/) package manager. After installing chocolatey enter the following commands in CMD or powershell:
`choco install nodejs.install`
`choco install python2`

#### Mac and Linux
Setting up npm on Mac and Linux is similar to Windows. Use your package manager of choice ([Brew](https://www.howtogeek.com/211541/homebrew-for-os-x-easily-installs-desktop-apps-and-terminal-utilities/) is an excellent option for mac, Linux will probably have something suitable built in.) and install nodejs in the same way.

## Installing React Native and Dependencies
#### React Native command line interface 
`npm install -g react-native-cli`
#### Installing third party dependencies
All the third party dependencies are stored in the package.json file located at the root of the food_sense folder. Npm will handle installing these and all of their dependencies with the simple command `npm install `



