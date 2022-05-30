## Installation
### NODE
Install Node v16
 
not the latest version Node v17 as that is not compatible as of now with WebdriverIO & Appium.

### JAVA
Install Java and set environmental path (JAVA_HOME) in system

### ANDROID STUDIO
Download Android Studio and set sdk environmental path (Android_Home) in system

[Android Studio](https://developer.android.com/studio?gclid=Cj0KCQjw1tGUBhDXARIsAIJx01k1SwKk4eZMrougAzm54UrdXzHS0x291s0WfN8HrGJQPdx5SMq_C5AaAgAGEALw_wcB&gclsrc=aw.ds)

### ANDROID EMULATOR
The Android Emulator simulates Android devices on your computer so that you can test your application on a variety of devices and Android API levels without needing to have each physical device.
[Android emulator](https://developer.android.com/studio/run/emulator)

### APPIUM INSPECTOR setup 
![Appium Inspector icon](./docs/icon.png)

A GUI inspector for mobile apps and more, powered by a (separately installed) Appium server. When you're using it to inspect a mobile app, it looks like this:

![Appium Inspector screenshot](./docs/inspector-window.png)

Appium Inspector is basically just an Appium client (like WebdriverIO, Appium's Java client, Appium's Python client, etc...) with a user interface. There's an interface for specifying which Appium server to use, which capabilities to set, and then interacting with elements and other Appium commands once you've started a session.

### APPIUM SETUP
install version 2.0 and above run command

npm install -g appium@next

Now to verify if its dependencies installed, you can run => npm install -g appium-doctor & appium-doctor

### APPIUM DRIVER
appium driver install uiautomator2

Now to verify if its been installed, you can run => appium driver list

### WebdriverIO Setup
go to project directory and run commands 
1. initialize directory
   command --> npm init 

2. install webdriverIO CLI
   command -->npm install @wdio/cli

3. setup config
   command --> npx wdio config

   if getting version issue update by below command

   npm i appium@2.0.0-beta.19 &&
   npm i @wdio/appium-service@7.13.2