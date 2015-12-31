I need people to translate OS.js.

If you want to join the team make sure to send me a message if you want to be on the credits list :)

You can reach me at: andersevenrud@gmail.com

## Maintainers

Issue - Translations [#18](https://github.com/andersevenrud/OS.js-v2/issues/18)

The list of people who has joined the team and maintain locales

See the [Hall of Fame](https://github.com/andersevenrud/OS.js-v2/wiki/Hall-of-Fame) to see the full list of contributors
## Core Instructions

**Make sure you have the latest sources**

* Copy `src/client/javascript/locales/en_EN.js` to `src/client/javascript/locales/my_LOCALE.js`
* In the copied file make sure to replace `en_EN` with your locale
* In `src/conf/111-languages.json`
  * Add the new language to `Languages` tuple
* In `src/conf/200-compile.json`
  * Add the file to `javascript => files` array.
* Run `grunt config` to update config files
* Developers: Run `grunt dist-dev-index` to update the index file (so it is loaded)
* Production: Just run `grunt core`
* Test changes and Commit :)

## Application Instructions

*Not all applications have completed native translations yet*

**Make sure you have the latest sources**

You can use `File Manager` as an example.

* Locate the translations in top of the files for `src/packages/<repo>/<app>/locales.js`
  * Add a new tuple and copy the `en_EN`
* Add new translation entries to `src/pacakages/<repo>/<app>/package.json`
  * Add a new tuple and copy the `en_EN`
* Developers: *Nothing needs to be done if using dist-dev*
* Production: Just run `grunt packages`
* Test changes and Commit :)


File list:

```
# Simply fill out the objects in top of file
src/packages/default/CoreWM/locales.js
src/packages/default/Draw/locales.js
src/packages/default/FileManager/locales.js
src/packages/default/MusicPlayer/locales.js
src/packages/default/Writer/locales.js
src/packages/default/Settings/locales.js

# Simply add new entries (see 'About/package.json' for example)
src/packages/default/About/package.json
src/packages/default/BugReport/package.json
src/packages/default/Calculator/package.json
src/packages/default/CoreWM/package.json
src/packages/default/Draw/package.json
src/packages/default/FileManager/package.json
src/packages/default/FirefoxMarketplace/package.json
src/packages/default/MusicPlayer/package.json
src/packages/default/Preview/package.json
src/packages/default/ProcessViewer/package.json
src/packages/default/Textpad/package.json
src/packages/default/Writer/package.json
src/packages/default/Settings/package.json
```
