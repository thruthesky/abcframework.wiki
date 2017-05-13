# Quick Start


Developers simply use Angular cli and Cordva cli while abc cli works in-between them giving you a handly tooling to build Angular app into Cordova app.



* [Installation &amp; Update](https://github.com/thruthesky/abcframework/wiki/Installation)





## Create a new project

````
$ abc new project-name
````


## Serving it to browser

Simply use Angular CLI for whatever you want.

````
$ ng serve
````


## Serving it to device

By default, abc works with live reloading.

````
$ cordova platform add browser
$ cordova platform add android
$ cordova platform add ios

$ abc run browser
$ abc run android
$ abc run ios
````




## Desktop Server Connection

* If you have any (web) server on your desktop and you want to access it from device(Android emualtor), you can just access through "http://10.0.2.2/..." or whatever IP. You may need to set web server configuration to accept the ip from the device.

on Angular code, simple connect like below.
````
http.get("http://10.0.2.2/...");
````

