## Folder Structure references

>> `%FRONT_END_FOLDER% = Project-Saral/v1.0/frontend`

>> `%BACK_END_FOLDER% = Project-Saral/v1.0/backend`

## Saral v1.0 Android App bundling

1. Open Terminal in `%FRONT_END_FOLDER%/SaralApp/android` folder

>>  `gradlew clean`

2. Open Terminal in `%FRONT_END_FOLDER%/SaralApp/android` folder

>> `gradlew assembleDebug`

 (OR)

>> `gradlew assembleRelease`


3. `gradlew assembleRelease -x bundleReleaseJsAndAssets`

4. You can find release apk file in `Project-Saral/v1.0/frontend/SaralApp/android/app/build/outputs/apk/release` folder.

## Generate Saral backend docker image release archive.

>> Open Terminal from `%BACK_END_FOLDER%` folder.

>> `docker build . -t saral-backend:<<release tag>>`

>> `docker save saral-backend:<<release tag>> | gzip > saral-backend-<<release tag>>.tar.gz`

Example for `<<release tag>>`  is `1.0.0-beta1`