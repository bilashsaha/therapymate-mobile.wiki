## Environment

`ionic info`
```
Your system information:

Cordova CLI: 6.5.0
Ionic CLI Version: 1.4.0
Ionic App Lib Version: 0.0.16
OS: Distributor ID:	Ubuntu Description:	Ubuntu 16.04.4 LTS 
OS: Distributor ID:	Ubuntu Description:	Ubuntu 18.04.2 LTS 
Node Version: v0.12.7
```

`npm -v`
```
2.11.3
```

How to setup old nodejs:
```
wget https://nodejs.org/dist/v0.12.7/node-v0.12.7-linux-x64.tar.gz
cd /usr/local/bin && sudo tar --strip-components 1 -xzf ~/node-v0.12.7-linux-x64.tar.gz
```

OR use `nvm` to install node `0.12.7` with other nodes

Java: 1.8.0 (open jdk)

### In case cordova/node/build related error, Download Sdk and cordova zip files and follow the steps bellow:
https://www.dropbox.com/s/lecle9om6bm8upw/Andoid%20SDk.zip?dl=0
https://www.dropbox.com/s/jirai06xzv50q39/cordova.zip?dl=0

1. Unzip the downloaded zips
2. Place the Sdk folder into `/home/$USER/Android`
3. `echo "export ANDROID_HOME=/home/$USER/Android/Sdk" >> ~/.bash_profile`
4. Place the cordova folder into `/home/$USER/.nvm/versions/node/v0.12.7/lib/node_modules`

### Build APK
1. `ionic platform remove android`
2. `ionic platform add android`
3. `ionic build android`

### Build release
1. `cordova build --release android`
2. `cp /home/$USER/projects/mobile/therapymate/platforms/android/build/outputs/apk/android-release-unsigned.apk /home/$USER/projects/mobile/therapymate`
3. `jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore android-release-key.keystore android-release-unsigned.apk tm`
4. `/home/$USER/Android/Sdk/build-tools/.0.2/zipalign -v 4 android-release-unsigned.apk therapymate.apk`

### Related links for error
1. https://github.com/sass/node-sass/issues/2100

### Icon 1024x1024 issue
1. After building ios platform, revert AppIcon.appiconset directory to preserve the old generated icons which will not generate properly for old version issue.
2. Make sure the icon of 1024x1024 does not contain Alpha channel and not background transparent



