# Known Problems

Help is needed to solve these problems.


## Uncaught TypeError: Cannot read property 'apply' of undefined

I met this error on May 21, 2017 when I do `abc run anroid` with android AVD of "Nexus 4, Android 6.0, API level 23".

I couldn't solve this problem. I searched internet and saw many developers are being sufferred too.

See: https://github.com/angular/angular-cli/issues/6036

I tried some time installing different verions of npm modules and I had no luck.


I ran `abc run android` with diffent androi AVD and there was no problem.

I tested with

* AVD Nexus 7, Android 7.0, API level 24
* AVD Galaxy Nexus, Android 7.1.1, API level 25

and all were successful.

So, please avoid using API level 23 until it will be solved.

## Not supporting lazy load.

Lazy load loads *.chunk.js files. but abc does not handle this yet.
