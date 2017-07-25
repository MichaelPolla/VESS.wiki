Welcome to the VESS wiki!

## Documentation

### Angular

[Angular official documentation](https://angular.io/docs/ts/latest/api/)\
[Angular 4.0.0 release notes](http://angularjs.blogspot.ch/2017/03/angular-400-now-available.html)
___

### Ionic

[Ionic documentation](http://ionicframework.com/docs/)\
[Ionic 3 release notes](http://blog.ionic.io/ionic-3-0-has-arrived/)\
[Guide : How to update to Ionic 3](https://forum.ionicframework.com/t/guide-how-to-update-to-ionic-3-x/87516)

#### Install a Native plugin

1. Read the installation instructions in the [Native docs](http://ionicframework.com/docs/native)
2. Add the plugin to app.module.ts ([Instructions](https://ionicframework.com/docs/native/#Add_Plugins_to_Your_App_Module))

#### Books

* [Mobile App Development with Ionic 2: Cross-Platform Apps with Ionic 2, Angular 2, and Cordova](https://www.amazon.com/Mobile-App-Development-Ionic-Cross-Platform/dp/1491937785/ref=sr_1_1?s=books&ie=UTF8&qid=1480323403&sr=1-1&keywords=Building+Mobile+Apps+with+Ionic+2) (release date jan. 2017)

* [Building Mobile Apps with Ionic 2](http://www.goodreads.com/book/show/30438033-building-mobile-apps-with-ionic-2) (Un bon livre à mon avis) 

* [Lien qui mène vers les livres Ionic 2](https://ionicframework.com/docs/v2/resources/books-and-courses) -> voir livre qui sort en octobre

#### Resources
[Ion-icons list](https://ionicframework.com/docs/ionicons/)

#### Various documentation
[Introduction to lists](https://www.joshmorony.com/an-introduction-to-lists-in-ionic-2/)\
[Simple guide to navigation](https://www.joshmorony.com/a-simple-guide-to-navigation-in-ionic-2/)\
[Splash screen & Icon](http://ionicframework.com/docs/v1/cli/icon-splashscreen.html)  
> The source image’s minimum dimensions should be 2208x2208 px, and its artwork should be centered within the square, knowing that each generated image will be center cropped into landscape and portrait images. The splash screen’s artwork should roughly fit within a center square (1200x1200 px).

#### Camera
[Ionic2 Native Camera](https://ionicframework.com/docs/v2/native/camera)  
See also : [cordova-plugin-camera](https://github.com/apache/cordova-plugin-camera) for more details   
[Tutorial : 10 minutes with ionic 2 using the camera with ionic-native](http://blog.ionic.io/10-minutes-with-ionic-2-using-the-camera-with-ionic-native)  
["The Complete Ionic 2 Images Guide (Capture, Store & Upload)"](https://devdactic.com/ionic-2-images)

#### File
[Native File documentation](https://ionicframework.com/docs/v2/native/file) (eg. for saving taken pictures)\

##### File locations
[Where to store files](https://github.com/apache/cordova-plugin-file#where-to-store-files)\
**Android**\
`Cordova.file.externalDataDirectory` : file:///storage/emulated/0/Android/data/com.ionicframework.vessXXXXXX/files ; visible by file managers. \
`cordova.file.externalRootDirectory` : store to the root of the internal memory (=! SD card); visible by file managers.



#### Internationalization (i18n) and Localization (l10n)
[Ngx-translate](http://www.ngx-translate.com)\
[Ngx-translate (GitHub)](https://github.com/ngx-translate/core)\
[Ngx-translate (Ionic docs)](https://ionicframework.com/docs/developer-resources/ng2-translate)\
[A tutorial](https://ionicthemes.com/tutorials/about/internationalize-and-localize-your-ionic2-app-with-ngtranslate)\
[Difference between translate.get and translate.instant](https://github.com/ngx-translate/core/issues/505#issuecomment-294913354)\
[Angular-translate, another Angular translation module](https://angular-translate.github.io/)\
[Variable replacement](https://angular-translate.github.io/docs/#/guide/06_variable-replacement)

#### Modals
[Ionic2 docs - Modals](https://ionicframework.com/docs/v2/2.0.0-beta.10/api/components/modal/Modal/)\
[Alex Disler - Modals in Ionic2](https://alexdisler.com/2016/03/27/modals-in-ionic-framework-2/)

#### Storage
[Ionic Storage documentation on GitHub](https://github.com/driftyco/ionic-storage/blob/master/README.md) (more complete that the 'official doc' below)  
[Storage (Ionic docs)](https://ionicframework.com/docs/v2/storage/)  
[no more 'query' in Storage - reply from devs](https://github.com/driftyco/ionic/issues/8269#issuecomment-250590367)

[Saving data in Ionic2 (Josh Morony)](https://www.joshmorony.com/a-simple-guide-to-saving-data-in-ionic-2/)  
[How to use PouchDB + SQLite in Ionic2](http://gonehybrid.com/how-to-use-pouchdb-sqlite-for-local-storage-in-ionic-2/)  
[Use SQLite in Ionic2](https://www.thepolyglotdeveloper.com/2015/12/use-sqlite-in-ionic-2-instead-of-local-storage/)

#### Email composer
[Email composer](http://ionicframework.com/docs/native/email-composer/)\
[Email composer official project page](https://github.com/hypery2k/cordova-email-plugin)

#### Commands
`ionic serve -c` : launch in browser, `-c` (--consolelogs) to show logs also in console.\
`ionic emulate android|ios`\
`ionic cordova run android|ios`
___ 
### Cordova
#### Updating plugins  
There's apparently no automatic way to update plugins, nor a command to update all at once.

First, to show the current versions of the installed plugins : `cordova plugin`

Remove the plugin we want to update : `cordova plugin rm __cordova-plugin-name__`  
Install the latest version : `cordova plugin add __cordova-plugin-name__`

___
### TypeScript
[Coding guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines)  
[FAQ](https://github.com/Microsoft/TypeScript/wiki/FAQ)  
[Do's and Dont's](https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html)
___
### Git
Rename a folder : `git mv <oldname> <new name>`  
Cleanup unnecessary files and optimize the local repository : `git gc`  
[Resetting, Checking-out and Reverting](https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting)  

___
### Markdown
Markdown Cheat Sheet : https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
___
### Other tools

#### MP4 to Gif conversion
[EZ Gif](https://ezgif.com/)\
Settings used : 320 x AUTO, 10 FPS