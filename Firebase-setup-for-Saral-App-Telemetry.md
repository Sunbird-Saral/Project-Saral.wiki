# Firebase setup for Saral App Telemetry

# setup react native side 

some libraries have to be installed to add firebase Google Analytics and firebase Google Crashlytics in react native 
* npm i @react-native-firebase/app
* npm i @react-native-firebase/analytics
* npm i @react-native-firebase/crashlytics
# add In your module (app-level) Gradle file under dependencies

    implementation "com.google.firebase:firebase-iid:21.1.0"
    implementation "com.google.firebase:firebase-bom:31.2.2"
    implementation 'com.google.firebase:firebase-analytics'
    implementation ('com.google.firebase:firebase-iid:21.1.0'){
    transitive = true}

  # on the top of (app-level) Gradle file add this line 
    apply plugin: 'com.google.gms.google-services'
    apply plugin: 'com.google.firebase.analytics'
    apply plugin: 'com.google.firebase.crashlytics'

# add In your root-level (project-level) Gradle file under dependencies
   
    classpath("com.google.gms:google-services:4.3.3")
    classpath "com.google.firebase:firebase-iid:19.0.0"
    classpath 'com.google.firebase:firebase-crashlytics-gradle:2.7.1'

  To link the app to firebase, go to the firebae console and make project 
  [firebase console](https://firebase.google.com/)
   
  To link the app after the project is created add **google-service.json**  under android/app
  
 **after adding all dependencie rebuild the app using npx react-native run-android**

    