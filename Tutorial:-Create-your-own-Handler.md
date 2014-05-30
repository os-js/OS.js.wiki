A *Core Handler* does the basic startup, logins, package loading, resource fetching and settings management.

By default no logins are handled and all data is stored using *localStorage* (in browser) via the **demo handler**.

## Adding

**No Nodejs support yet**

You can only have one running handler. It's easy to swap out

* Create a new JavaScript handler in `src/javascript/handlers/myname.js`
* Create a new PHP handler in `src/server-php/handlers/myname.php`
* Edit the Makefile and replace demo.js with yours (I will create a config or something for this later)
* Create `src/server-php/config.php` (see Wiki article) and add `define("HANDLER", "myname");`
* Run `make core`

*You'll only need the PHP stuff if you are planning on calling backend*

## How to implement

You can look at how the Handler basics work in `src/javascript/handler.js`.

See examples below

## Examples

You can have a look at the demo implementation in `src/javascript/handlers/demo.js`

There is also an example handler that does logins and sessions via database in `src/javascript/handlers/example.js`