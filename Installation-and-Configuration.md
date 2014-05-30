
# Installation

For a simplified step-by-step procedure on how to install OS.js see the article [Installation Overview](Installation Overview)

# Configuration

OS.js requires no configuration to run by default.

## Frontend configuration

Edit the file `src/build.json` to override settings from `src/javascript/main.js`. Use the `settings.frontend` object.

Run `make config` when you are finished

## Backend configuration

Edit the file `src/build.json` to override settings from  `src/server-php/api.php` and `src/server-node/server.js`

Run `make config` when you are finished

## Packages

You can add multiple application repositories by cloning into OS.js base directory and adding it to the application path in backend. Example:

* Clone repo `git clone http://some-repositry.git src/packages/apps-repository`
* Add the directory name to `src/packages/repositories.json`
* Update manifest with `make manifest`

### Repositories
* https://github.com/andersevenrud/OS.js-v2-extras

## Installation without Git

* First download the main OS.js package from Github and unpack
* Download and unpack icon theme into `src/themes/default/icons`
  * https://github.com/andersevenrud/osjs-icon-theme
* Download and unpack sound theme into `src/themes/default/sounds`
  * https://github.com/andersevenrud/osjs-sound-theme

## Setting Filesystem paths

*It is highly recommended to keep this path outside of your OS.js installation directory for security reasons.*

*These paths are configurable via the settings files*