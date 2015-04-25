I need people to translate OS.js.

If you want to join the team make sure to send me a message if you want to be on the credits list :)

You can reach me at: andersevenrud@gmail.com

## Maintainers

List of translators is maintaned here: [Core Translations #14](https://github.com/andersevenrud/OS.js-v2/issues/14)

The list of people who has joined the team and maintain locales

See the [Hall of Fame](https://github.com/andersevenrud/OS.js-v2/wiki/Hall-of-Fame) to see the full list of contributors
## Core Instructions

**Make sure you have the latest sources**

* Copy `src/javascript/locales/en_EN.js` to `src/javascript/locales/my_LOCALE.js`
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

* Locate the translations in top of the files for `src/packages/<repo>/<app>/locale.js`
  * Add a new tuple and copy the `en_EN`
* Add new translation entries to `src/pacakages/<repo>/<app>/package.json`
  * Add a new tuple and copy the `en_EN`
* Developers: *Nothing needs to be done if using dist-dev*
* Production: Just run `grunt packages`
* Test changes and Commit :)