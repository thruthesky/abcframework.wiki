# ABC Options


* `-h, --help` shows help message.
* `-d, --debug` shows debug message.
* `--bash-href` Base url for the application being built.
````
$ abc run browser --base-href ./
````


* `--address` is the address where local desktop test webserver is running. Cordova app will connect to this address.
    * default address is
        * 'localhost' for browser and ios
        * '10.0.2.2' for andriod
    
* `--port` is the port of the local desktop server port.



* `--aot` Build using Ahead of Time compilation.

````
$ abc run browser --aot --base-href ./
````


* `--skip-npm-install` skips npm install

This is good for just getting source code without installing npm node modules since `npm install` takes internet bandwidth.
This is especially useful when you are using limited bandwidth internet.

````
$ abc new project-name --skip-npm-install
````

* `-t, --template` downloads template.

Default template is `abcframework/default-template`.

````
$ abc new project
````
will install a new project with `abcframework/default-template`

You can provide your own template. See [Core Develpers] wiki page.






* `copy-node-modules` copies node_modules from `abcframework` work folder.
You may use it command to copy node_modules folder from `abcframework` work folder to your project that was installed with `--skip-npm-install` option.
Doing this, npm will not install its dependencies instead, it copies from abc work folder benefitting not consuming internet bandwidth.

This is only available when you are working on abcframework.


## Examples of Usage

````
$ abc run android --address=10.0.2.2:3000 -d
````
From the view of android device, you need to connect to 10.0.2.2:3000 to get to the local desktop server. -d is for debug message.


````
$ abc run browser --address=localhost:3000
````
From the view of browser, you need to connect to localhost:3000 to get to the local desktop server.

````
$ abc run ios --address=localhost:3000
````
From the view of iOS emulator, you need to connect to localhost:3000 to get to the local desktop server.


* Before you do `abc run android ...`, you need to run Android emulator or connect a Android device.
* If you do `abc run ios ...`, iOS emulatory may run automatically on MacOS.


