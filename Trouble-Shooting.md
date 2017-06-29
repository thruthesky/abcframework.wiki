# Trouble Shooting


## If you get 'is not a Cordova-based project'

If you see an error like below,

````
$ cordova platform add browser
Error: Current working directory is not a Cordova-based project.
````

then, create 'www' folder.

````
$ mkdir www
````

And try agian.



## Error: Uncaught (in promise): Error: Cannot match any routes. URL Segment: 'index.html'

If you see this error, add the following code on route.

````
  { path: '', component: HomePage, pathMatch: 'full' },
  { path: '**', component: HomePage }
````