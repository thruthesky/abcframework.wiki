# For core developers

Anyone who you want to edit core code of abc cli, please don't hesitate and please report if there is any improvement.

## Development Environment


### Installation

You can install abc like below

````
git clone https://github.com/thruthesky/abcframework
cd abcframework
npm install
````

Or, you can fork into your account and clone it from your account.



### Work and test locally with soft linke ( or npm link )

To work and test with abc framework, simply remove globally installed abcframework and link abcframework/bin/abc.js to /usr/local/bin/abc or any place of your environmental path.

* You may do `npm link` instead of `*nix soft link`.

Link)
````
$ sudo npm uninstall -g abcframework
$ sudo ln -s /Users/thruthesky/node/abcframework/bin/abc.js /usr/local/bin/abc
````

Start a project after link)
````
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



## Providing a template

When a developer creates a new project using `abc new ...`, the abc cli will download and extract a git repository into the project.

By default, the git repository is "https://github.com/thruthesky/default".

The git repository must be a complete Angular 2+ project which means it should run by `npm install; ng serve`.

You can make your own template and share it with others using `--template` option.


````
$ abc new project --template=owner/name
````

In the above, `owner` is your github username and `name` is github project name.

The repository parameter defaults to the master branch, but you can specify a branch or tag as a URL fragment like owner/name#my-branch.

````
$ abc new project --template=thruthesky/basic
````
will install a new project with "https://github.com/thruthesky/basic".



### Examples of creating your own template


#### First, create an Angular project.

````
$ ng new template-name
$ cd template-name
... work ...
$ ng serve
````

Tip: you can do `abc new ...` instead of `ng new ...` to get the base code of abc. There are few things to consider to make it work on Device. Abc has what it takes and you can simply edit other parts.



#### Second, push it to github.

* You may need to create a git repository without README.md

````
$ git init
$ git add --all
$ git remote add origin https://github.com/thruthesky/default
$ git push -u origin master
````

As long as you push it to your github repsository, it will be fine.




#### That's it.

You can install your template like below.

````
$ abc new project --template=your-github-username/template-name
````

Please share us your template.



### Example of Copying and Editing from default template.


First, create a project named `simple` with default template.

````
$ abc new simple
````

And then, edit the project as you like.

````
$ cd simple
$ ng server

  // ... work ...

````

Then, create a git repository. Let's say you just created a git repository without README.md at "https://github.com/thruthesky/simple".


````
$ git init
$ git remote add origin https://github.com/thruthesky/simple
$ git add --all
$ git commit -a -m "first import"
$ git push --set-upstream origin master
````

That's it.

If you are going to use it,

````
$ abc new new-project-name --template=thruthesky/simple
$ cd new-project-name
$ ng serve
$ cordova platform add browser
$ abc run browser
````




