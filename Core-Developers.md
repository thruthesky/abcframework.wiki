# For core developers

Anyone who you want to edit core code of abc cli, please don't hesitate and please report if there is any improvement.

## Setting up for testing abc cli.

### Installation

You can install abc like below

````
git clone https://github.com/thruthesky/abcframework
cd abcframework
npm install
````

Or, you can fork into your account and clone it from your account.



### Working and Test with ABC

To work and test with abc framework, simply remove globally installed abcframework and link abcframework/bin/abc.js to /usr/local/bin/abc or any place of your environmental path.

````
$ sudo npm uninstall -g abcframework
$ sudo ln -s /Users/thruthesky/node/abcframework/bin/abc.js /usr/local/bin/abc
$ abc new project-name
$ cd project-anme
$ ng serve
````

You can edit abc.js and index.js under "abcframework/bin/" folder and test it.



### Test without downloading/installing npm_modules

````
$ abc new a4 --skip-npm-install
$ cd a4
$ abc copy-node-modules
$ ng serve
$ cordova platform add browser
$ cordova platform add android
$ cordova platform add ios
$ abc run browser
$ abc run android
$ abc run ios
````


### Debug with VSCode

You can debug with vscode.

Sample of launch.json

````
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Program",
            "program": "${workspaceRoot}/bin/abc.js",
            "args": [ "new", "/Users/thruthesky/tmp/abc2", "--skip-npm-install"]
        }
    ]
}
````


### Reporting issues and enhancement.

You can create an issue on [abcframework git issue](https://github.com/thruthesky/abcframework/issues) or feel free to fork and pull request.




## Publish

Only core developers can publish to npmjs.org

````
git commit
npm version patch
npm publish
sudo npm uninstall -g abcframework
sudo npm install -g abcframework --verbose
abc version
abc new project-name
cd project-name
ng serve
cordova platform add browser
abc run browser
````