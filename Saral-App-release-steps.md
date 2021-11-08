## Folder Structure references

>> `%FRONT_END_FOLDER% = Project-Saral/v1.0/frontend`

>> `%BACK_END_FOLDER% = Project-Saral/v1.0/backend`

## Saral v1.0 Android App bundling

1. Open Terminal in `%FRONT_END_FOLDER%/SaralApp/android` folder

>>  `gradlew clean`

2. Open Terminal in `%FRONT_END_FOLDER%/SaralApp` folder

>>  `npx react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res`

3. Open Terminal in `%FRONT_END_FOLDER%/SaralApp/android` folder

>> `gradlew assembleDebug`

 (OR)

>> `gradlew assembleRelease`


4. `gradlew assembleRelease -x bundleReleaseJsAndAssets`

5. You can find release apk file in `Project-Saral/v1.0/frontend/SaralApp/android/app/build/outputs/apk/release` folder.

## Generate Saral backend docker image release archive.

>> Open Terminal from `%BACK_END_FOLDER%` folder.

>> `docker build . -t saral-backend:<<release tag>>`

>> `docker save saral-backend:<<release tag>> | gzip > saral-backend-<<release tag>>.tar.gz`

Example for `<<release tag>>`  is `1.0.0-beta1`