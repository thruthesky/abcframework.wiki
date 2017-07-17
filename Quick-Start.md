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



### For other emulator/devices, you can add '--address' option


For instance, to run it in GenyMotion, simply put the ip address of the gateway(desktop) ip address.
To find out desktop ip address, `$ adb shell` and then `$ ip addr`
````
$ abc run android --address=192.168.56.1
````




## Desktop Server Connection

* If you have any (web) server on your desktop and you want to access it from device(Android emualtor), you can just access through "http://10.0.2.2/..." or whatever IP. You may need to set web server configuration to accept the ip from the device.

on Angular code, simple connect like below.
````
http.get("http://10.0.2.2/...");
````



## Enabling ABC Framework on existing Angular project.

If you have an Angular project already, please follow the steps below.


### Intitialize

````
$ abc init
$ cordova platform add browser
````

### Add default routes

````
const appRoutes: Routes = [
  { path: '', component: HomePage, pathMatch: 'full' },
  { path: '**', component: HomePage }
];
````


### Test run

````
$ abc run browser
````

### Access "http://localhost:8000/"

See if it does live-reload


### Attach error handler

* Download https://raw.githubusercontent.com/thruthesky/default/master/src/app/app.error-handler.ts and save it into angular project under src/app folder.

* Add the following code to app.module.ts

````
import { ErrorHandler } from '@angular/core';
// global custom error handler. need help here.
import { CustomErrorHandler } from './app.error-handler';
@NgModule({
  providers: [
    { provide: ErrorHandler, useClass: CustomErrorHandler }
  ]
})
````

* And test if error message is shown on the page.

Add the follow code on template to test if error is shown on the page.

````
{{ a.b.c }}
````


## To do cordova plugin things

Install plugin

````
$ cordova plugin add cordova-plugin-device
````


Add the follow code on top of component class

````
import { } from 'cordova-plugin-device';
````

Add the following code on the constructor
````
document.addEventListener('deviceready', () => this.onDeviceReady(), false);
````

Add the following code on the component
````
  onDeviceReady() {
    console.log("Cordova is ready.");
    console.log(device.cordova);
    console.log(device.version);
    console.log(device.model);
  }
`````
