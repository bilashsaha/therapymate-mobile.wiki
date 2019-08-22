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

Java: 1.8.0 (open jdk)



### In case cordova/node/build related error, follow this:
1. Place Sdk folder into `/home/USER/Android`
2. `export ANDROID_HOME=/home/USER/Android/Sdk` 
3. Place cordova folder into `/home/USER/.nvm/versions/node/v0.12.7/lib/node_modules`

### Build APK
1. `ionic platform remove android`
2. `ionic platform add android`
3. `ionic build android`