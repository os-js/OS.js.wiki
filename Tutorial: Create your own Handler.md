A *Core Handler* does the basic startup, logins, package loading, resource fetching and settings management.

By default no logins are handled and all data is stored using *localStorage* (in browser) via the **demo handler**.

## Adding

**No Nodejs support yet**

You can only have one running handler. It's easy to swap out

* Create a new JavaScript handler in `src/javascript/handlers/myname/handler.js`
* Create a new Server handler in `src/server-php/handlers/myname/handler.php`
* Update `src/build.json`
* Run `make config core dist-dev-index`

*You'll only need the PHP stuff if you are planning on calling backend*

## How to implement

You can look at how the Handler basics work in `src/javascript/handler.js`.

See examples below

## Examples

See `doc/example-handler.txt` and in `src/javascript/handlers/`
