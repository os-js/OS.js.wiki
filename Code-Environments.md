An article describing how code environment works.

# Source

All the source code is located in the `src/` directory. The subdirectory names should be self-explanatory.

# Packages

A simple repository system is included. You can add/remove repositores as you like by using `./obt repository <cmd> <args>`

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