**This is just an initial draft of some documentation I'm putting together for v3**

## Sources

Modules:

* https://github.com/os-js/osjs-core
* https://github.com/os-js/osjs-gui
* https://github.com/os-js/osjs-dialogs
* https://github.com/os-js/osjs-server
* https://github.com/os-js/osjs-cli
* https://github.com/os-js/osjs-panels
* https://github.com/os-js/osjs-standard-theme

Providers:

* https://github.com/os-js/osjs-example-provider

Packages:

* https://github.com/os-js/osjs-example-package
* https://github.com/os-js/osjs-xterm-package
* https://github.com/os-js/osjs-textpad-package
* https://github.com/os-js/osjs-filemanager-package
* https://github.com/os-js/osjs-preview-package
* https://github.com/os-js/osjs-musicplayer-package
* https://github.com/os-js/osjs-htmlviewer-package
* https://github.com/os-js/osjs-pdfreader-package

## Installation

Since v3 has been split up into separate modules, the repository now only contains a boilerplate to make an OS.js distribution. ~~You can safely remove the `.git` directory after cloning and follow upgrade instructions as releases are published.~~ (because it's under heavy development, you should track your stuff in git as of now)

```
git clone -b v3 --single-branch https://github.com/os-js/OS.js.git
cd OS.js
npm install
```

## Building

You can build the entire codebase with `npm run build:dist`. Use the `NODE_ENV=` environmental variable to control the behavior of the compiler (where `production` will minimize and perform other optimizations).

OS.js uses Webpack with Babel and Sass for its entire build process (and some loaders, including `file-loader`). It's prety much all vanilla, so you can make your own distributions easily.

## Development

Use the built in task `npm run watch:dist` to watch the entire source-tree for changes and automatically rebuild.

*The server currently does not have an option to reload upon change, so you have to do this manually. This is a feature coming.*

*The client currently does not automatically reload applications upon changes, but this is a feature in development. By default the package dependency loader does not cache the files, so re-opening the application inside the client should load your changes (Make sure to disable cache in developer tools in your browser).*

## Configuring

All configurations are located in `src/conf/`. They are separated into `webpack`, `client` and `server`.

*A separate page documenting the options are coming. For now see:*

* https://github.com/os-js/osjs-core/blob/master/src/core.js#L65
* https://github.com/os-js/osjs-server/blob/master/src/server.js#L41

## Running

To start the server, run `npm run serve`.

## Upgrade

Run `npm update` (see outdated packages with `npm outdated`), then rebuild with `npm run build:dist`.

If you have packages installed via git, you'll have to run `git pull` and `npm update` inside their directories before rebuilding.

## Installing Packages

Note that the actual directory name inside `src/packages` does not matter. All applications are resolved by their `name` attribute which is defined in the sources.

### Using git

You can simply run `node node_modules/.bin/osjs-install-package http://github.com/username/osjs-something-package.git` to automatically install and build a package (NOTE: `.git` suffix is required. I'll make a `npm run` script for this later).

If you want to manually install a package, follow these steps:

```
# Install the package
cd src/packages
git clone http://github.com/username/osjs-something-package
cd osjs-something-package
npm install
cd ../../

# Build manifest
npm run build:manifest

# Rebuild
npm run build:dist
```

### Using npm

```
# Install the package
npm install osjs-something-package
cd src/packages
ln -sf ../../node_modules/osjs-something-package osjs-something-package
cd ../../

# Build manifest
npm run build:manifest

# Rebuild
npm run build:dist
```

*I'm thinking about making npm packages auto-discoverable*

## Creating a Package

To create a package you just have to register a callback method that creates an instance of an `Application` (usually combined with `Window`s). It is mostly un-opinionated and you can use whatever libraries and UI frameworks etc. fits you best. By default OS.js provides UIs via Hyperapp.

For a bare-bones example, see: https://github.com/os-js/osjs-example-package

*More documentation on this coming.*

## Installing Service Providers

Install with `npm install some-provider` and then in your `src/client/index.js` file, `import` and `.register()` it. Documentation should be provided in the service provider documentation (or readme file).

## Creating a Service Provider

To create a service provider you have to use a very simple interface with three methods: `async init()`, `start()` and `destroy()`. Via a provider you can register a `.singleton()` or `.instance()` global instances and references.

Service providers have the same interface on both the Server and Client.

For a bare-bones example, see: https://github.com/os-js/osjs-example-provider


*More documentation on this coming.*