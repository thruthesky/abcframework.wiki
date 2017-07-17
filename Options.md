# ABC CLI and options

## Commands


* `new` creates an Angular project with Cordova evnvironment enabled. This will provide base code for handling Debugging, Cordova plugins and more.


* `run` runs Angular app into Cordova device.

* `init` initialize Cordova environment in Angular project.
What it does is to copy `config.xml` form abcframework and create `www` folder.
If you create Angular project with `abc new`, abc will create all the files and folder that are needed to run Corodva.
But if you just have an Angular project already, you can use `abc init` or `abc reset` and try to run your Angular app into Cordova by `abc run`.

* `reset` resets Corodova environment on an Angular project.
Use this command when you fail to run `abc run`.
This recreates files and folders that are needed by Cordova.
This has merely same functonality of `abc init` except it will overwrite config.xml of cordova while `abc init` don't.




Note: If an Angular project was not created by `abc new`, then you need to provide some code for handling Cordova plugins, debuggings and others. And this may not be an easy work. So, it is recommended to use `abc new` to create a new project.









## Options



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

This gets a template ( Angular project ) without installing npm node modules. Meaning you can save installation time.

After this, you may copy npm node_modules folder from somewhere else.

````
$ abc new project-name --skip-npm-install
$ cp -r other-project/node_modules project-name/node_modules
$ cd project-name
$ ng serve
````




* `--force` do something forcely.
--force option can be used with `abc init`.

````
$ abc init --force
````


* `-t, --template` downloads template.

See [Available Templates](https://github.com/thruthesky/abcframework/wiki/Templates).


See [Core Developers](https://github.com/thruthesky/abcframework/wiki/Core-Developers) page for detail.

Default template is "thruthesky/default-template".





## Examples of Usage


For Android)
````
$ abc run android --address=10.0.2.2:3000 -d
````
From the view of android device, you need to connect to 10.0.2.2:3000 to get to the local desktop server. -d is for debug message.

For Browser)
````
$ abc run browser --address=localhost:3000
````
From the view of browser, you need to connect to localhost:3000 to get to the local desktop server.

For iOS)
````
$ abc run ios --address=localhost:3000
````
From the view of iOS emulator, you need to connect to localhost:3000 to get to the local desktop server.


For GenyMotion)
````
$ abc run android --address=192.168.56.1
````



* Before you do `abc run android ...`, you need to run Android emulator or connect a Android device.
* If you do `abc run ios ...`, iOS emulatory may run automatically on MacOS.


