# Installation

Clone or download the latest zip file from Github and view `INSTALL.md` for instructions.

# Configuration

_OS.js requires no configuration to run by default._

Just edit `src/build.json` to modify settings (both backend and frontend). Or better yet, copy it to `src/build.custom.json` to avoid git conflicts (if you are a developer).

Run `make config` when done to generate files.


### VFS Paths

*It is highly recommended to keep this path outside of your OS.js installation directory for security reasons.*


## Packages

You can use the built-in tools to add and remove custom packages

```
# Clone and add to list
./obt repositry clone foobar https://github.com/username/package-repository

# Or if you want to add a custom folder of packages
cp /path/to/packages src/packages/my-repo-name
./obt repositry add my-repo-name

# Then remove with
./obt repository remove foobar

# Or delete entirely with
./obt repository delete foobar

```

Remember to update manifest with `make manifest`. And if you are planning on deploying or creating a dist build: `make packages`

Full list of packages can be found on [this Wiki article](https://github.com/andersevenrud/OS.js-v2/wiki/Package-Repositories)


# Building and Distributions

OS.js has two sets of builds: **dist** and **dist-dev**

## dist

This dist contains a production build of OS.js. It is creating using `make packages manifest`.

All Core and Package stylesheet- and javascript-files are combined to speed up load-times for end-users (`make compress` for a minimized build).

**Caching depends on your web-server configs in this buid**

You can run `make` to build and apply code-changes.

## dist-dev

This is the developer dist. You should use this while making and testing changes because it uses raw sources from the `src/` directory. Any exceptions or errors will point to the correct file and line-number in the developer console.

You're only required to run `make manifest` to create a package manifest.

If you're adding new source files to `build.json` make sure to run `make dist-dev-index` to update `index.html` with correct includes.

**Caching is disabled in this build**

You only need to run `make config` every time you change settings in `build.json`

# Dropbox

**Requires HTTPS**

Dropbox support requires you to install an external repository:

- Set correct settings in `src/build.json`
  - Enable and set ClientKey
  - Add `{"type": "javascript", "src": "/vendor/dropbox.js"}` to Preloads
- Set up [dropboxjs](https://github.com/dropbox/dropbox-js) into `vendor/`
- Then make correct symlinks
  - `ln -sf vendor/dropbox-js/lib/dropbox.js dist/vendor/dropbox.js`
  - `ln -sf vendor/dropbox-js/lib/dropbox.min.map dist/vendor/dropbox.min.map`
  - `ln -sf vendor/dropbox-js/lib/dropbox.js dist-dev/vendor/dropbox.js`
  - `ln -sf vendor/dropbox-js/lib/dropbox.min.map dist-dev/vendor/dropbox.min.map`
- Run `make config`




# Broadway

With *Broadway* you can run native GTK+ 3.x Linux applications in OS.js via WebSockets. 

This is not yet ready for production: [Github issue](https://github.com/andersevenrud/OS.js-v2/issues/29)

## Installation

- Add repository
  - `./obt repository clone https://github.com/andersevenrud/OS.js-v2-expermiments`
- Developers (dist-dev):
  - `make config manifest`
- Production (dist):
  - `make config core packages manifest`


On the server run this: `Broadway/vendor/broadway-server.sh` (make sure you have set permission via `xhost +<host>`. Run `xhost +` to allow all connections)

To use in OS.js just click the notification icon in panel and connect.