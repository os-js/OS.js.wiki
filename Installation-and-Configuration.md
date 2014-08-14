# Installation

For a simplified step-by-step procedure on how to install OS.js see the article [Installation Overview](Installation Overview)

# Configuration

_OS.js requires no configuration to run by default._

Just edit `src/build.json` to modify settings (both backend and frontend).

Run `make config` when done to generate files.


### VFS Paths

*It is highly recommended to keep this path outside of your OS.js installation directory for security reasons.*


## Packages

You can add multiple application repositories by cloning into OS.js base directory and adding it to the application path in backend. Example:

* Clone repo `git clone http://some-repositry.git src/packages/some-repository`
* Add the directory name to `src/packages/repositories.json`
* Build dist packages to with `make packages`
* Update manifest with `make manifest`

### Repositories
* https://github.com/andersevenrud/OS.js-v2-extras
* https://github.com/andersevenrud/OS.js-v2-expermiments

## Installation without Git

Just download the latest release and unpack it. Works exactly like a git clone