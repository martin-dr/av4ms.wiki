# Developing on Windows

Follow these steps to build the Android App (APK file) from Github sources.

## Prerequisites

* Install Android Studio from https://developer.android.com/studio/index.html
* Install Android SDK (the Android Studio installer should also start the Android SDK installer)
    + Remember Android SDK installation dir `ANDROID_SDK`, for later use 
    + Verify `%ANDROID_SDK%\platform-tools` to be in your path by running `adb version`
    + If not, modify your path by (for example): `set PATH=c:\android-sdk\platform-tools;%PATH%`, or by changing the advanced system settings.
* Install Oracle Java SDK 8 from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
    + Add JDK\bin directory to your path (as shown above)
    + Verify by executing `javac -version` 
* Install Tortoise-Git from https://tortoisegit.org
    + Verify that git is in your path by executing `git --version` 

## Clone repository via https
* `git clone https://github.com/martin-dr/av4ms.git`
* `cd av4ms`
* Using the Android SDK dir from above, execute (for example) `echo sdk.dir=c:\\android-sdk> local.properties`
    + Mind the double backslashes and that there is no space before '>'   

## Clone repository via SSH and build
* Retrieve your github developer private SSH key and save it somewhere, for example to `c:\github.id`
* Using the git installation directory from above: `set GIT_SSH_COMMAND="c:\program files\git\usr\bin\ssh" -i c:/github.id`
* `git clone git@github.com:martin-dr/av4ms.git`
* `cd av4ms`
* Using the Android SDK dir from above, execute (for example) `echo sdk.dir=c:\\android-sdk> local.properties`
    + Mind the double backslashes and that there is no space before '>'   

## Build from command line 
* Change to the directory you have cloned the repository to:
* `cd av4ms`
* `gradlew.bat assembleDebug` will create the APK in `app\build\outputs\apk\debug\app-debug.apk`
* If the build process complains about missing SDK components, then run Android SDK manager to install these dependencies.
* Install on your device via `adb install app\build\outputs\apk\debug\app-debug.apk`