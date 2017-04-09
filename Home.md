Welcome to the VESS wiki!

## Documentation

### Angular 2

[Angular 2 official documentation](https://angular.io/docs/ts/latest/api/)  

Books :

* [Deviens un ninja avec Angular 2](https://books.ninja-squad.com/angular2) (à commander)

### Ionic 2

[Ionic 2 official documentation](http://ionicframework.com/docs/v2/)

#### Books

* [Mobile App Development with Ionic 2: Cross-Platform Apps with Ionic 2, Angular 2, and Cordova](https://www.amazon.com/Mobile-App-Development-Ionic-Cross-Platform/dp/1491937785/ref=sr_1_1?s=books&ie=UTF8&qid=1480323403&sr=1-1&keywords=Building+Mobile+Apps+with+Ionic+2) (release date jan. 2017)

* [Building Mobile Apps with Ionic 2](http://www.goodreads.com/book/show/30438033-building-mobile-apps-with-ionic-2) (Un bon livre à mon avis) 

* [Lien qui mène vers les livres Ionic 2](https://ionicframework.com/docs/v2/resources/books-and-courses) -> voir livre qui sort en octobre

#### Resources
[Ion-icons list](https://ionicframework.com/docs/ionicons/)

#### Various documentation
[Introduction to lists](https://www.joshmorony.com/an-introduction-to-lists-in-ionic-2/)  
[Simple guide to navigation](https://www.joshmorony.com/a-simple-guide-to-navigation-in-ionic-2/)  

#### Camera
[Ionic2 Native Camera](https://ionicframework.com/docs/v2/native/camera)  
See also : [cordova-plugin-camera](https://github.com/apache/cordova-plugin-camera) for more details  
[Ionic2 Camera Demo](https://github.com/marcusasplund/ionic2-camera-demo)  
[Tutorial : 10 minutes with ionic 2 using the camera with ionic-native](http://blog.ionic.io/10-minutes-with-ionic-2-using-the-camera-with-ionic-native)  
["The Complete Ionic 2 Images Guide (Capture, Store & Upload)"](https://devdactic.com/ionic-2-images)

#### File
[Native File documentation](https://ionicframework.com/docs/v2/native/file) (eg. for saving taken pictures)


#### Storage
[Ionic Storage documentation on GitHub](https://github.com/driftyco/ionic-storage/blob/master/README.md) (more complete that the 'official doc' below)  
[Storage (Ionic docs)](https://ionicframework.com/docs/v2/storage/)  
[no more 'query' in Storage - reply from devs](https://github.com/driftyco/ionic/issues/8269#issuecomment-250590367)

[Saving data in Ionic2 (Josh Morony)](https://www.joshmorony.com/a-simple-guide-to-saving-data-in-ionic-2/)  
[How to use PouchDB + SQLite in Ionic2](http://gonehybrid.com/how-to-use-pouchdb-sqlite-for-local-storage-in-ionic-2/)  
[Use SQLite in Ionic2](https://www.thepolyglotdeveloper.com/2015/12/use-sqlite-in-ionic-2-instead-of-local-storage/)

#### Commands
`ionic serve -c` : launch in browser, `-c` (--consolelogs) to show logs also in console.
`ionic emulate android|ios` 

### Cordova
#### Updating plugins  
There's apparently no automatic way to update plugins, nor a command to update all at once.

First, to show the current versions of the installed plugins : `cordova plugin`

Remove the plugin we want to update : `cordova plugin rm __cordova-plugin-name__`
Install the latest version : `cordova plugin add __cordova-plugin-name__`


### TypeScript
[Coding guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines)  
[FAQ](https://github.com/Microsoft/TypeScript/wiki/FAQ)  
[Do's and Dont's](https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html)

### Git
Rename a folder : `git mv <oldname> <new name>`  
Cleanup unnecessary files and optimize the local repository : `git gc`  
[Resetting, Checking-out and Reverting](https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting)  


### Markdown
Markdown Cheat Sheet : https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet