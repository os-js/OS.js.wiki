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
./src/tools/ojbt repositry clone foobar https://github.com/username/package-repository

# Or if you want to add a custom folder of packages
cp /path/to/packages src/packages/my-repo-name
./src/tools/ojbt add my-repo-name

# Then remove with
./src/tools/ojbt repository remove foobar

# Or delete entirely with
./src/tools/ojbt repository delete foobar

```

Remember to update manifest with `make manifest`. And if you are planning on deploying or creating a dist build: `make packages`

### Repositories
* https://github.com/andersevenrud/OS.js-v2-extras
* https://github.com/andersevenrud/OS.js-v2-expermiments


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

**Caching is disabled in this build**

You only need to run `make config` every time you change settings in `build.json`