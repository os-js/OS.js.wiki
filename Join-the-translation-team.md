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
* Add to `src/conf/111-languages.json`
* Add to `src/conf/200-compile.json`
* Run `grunt jshint jscs` to check your code
* Run `grunt config core dist-files`
* Test changes and Commit :)

## Application Instructions

*Not all applications have completed native translations yet*

**Make sure you have the latest sources**

* Add new translation entries to `src/packages/<repo>/<app>/locales.js`
* Add new translation entries to `src/packages/<repo>/<app>/metadata.json`
* Run `grunt jshint jscs` to check your code
* Run `grunt manifest packages`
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

# Simply add new entries (see 'About/metadata.json' for example)
src/packages/default/About/metadata.json
src/packages/default/BugReport/metadata.json
src/packages/default/Calculator/metadata.json
src/packages/default/CoreWM/metadata.json
src/packages/default/Draw/metadata.json
src/packages/default/FileManager/metadata.json
src/packages/default/FirefoxMarketplace/metadata.json
src/packages/default/MusicPlayer/metadata.json
src/packages/default/Preview/metadata.json
src/packages/default/ProcessViewer/metadata.json
src/packages/default/Textpad/metadata.json
src/packages/default/Writer/metadata.json
src/packages/default/Settings/metadata.json
```