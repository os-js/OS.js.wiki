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

**Caching is disabled in this build**

You only need to run `make config` every time you change settings in `build.json`

# Broadway

With *Broadway* you can run native GTK+ 3.x Linux applications in OS.js via WebSockets. 

This is not yet ready for production: [Github issue](https://github.com/andersevenrud/OS.js-v2/issues/29)

## Installation

- Add repository
  - `./obt repository clone https://github.com/andersevenrud/OS.js-v2-expermiments`
  - In `src/packages/experiments/Broadway/package.json` make sure enabled is set and correct server settting
- Developers:
  - `./obt dist-dev-index`
  - `make config manifest`
- Production:
  - `make config core packages manifest`

The only way to start it up is to do this on the server:
```
broadwayd --address 0.0.0.0 :5
BROADWAY_DISPLAY=:5 GDK_BACKEND=broadway UBUNTU_MENUPROXY= LIBOVERLAY_SCROLLBAR=0 gtk3-demo
```

Then just start the `Broadway Client` application in frontend

## Preview

I have a [video demonstration](https://www.youtube.com/watch?v=Hd73b-Twf4I) on YouTube

# Dropbox

Dropbox support requires you to install an external repository:

- Add repository
  - `./obt repository clone https://github.com/andersevenrud/OS.js-v2-expermiments`
  - In `src/packages/experiments/DropboxVFS/package.json`
    - Make sure `enabled` is *true*
    - Make sure `clientKey` is set
- Developers:
  - `./obt dist-dev-index`
  - `make config manifest`
- Production:
  - `make config core packages manifest`
