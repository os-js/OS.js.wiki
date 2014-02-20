A *Core Handler* does the basic startup, logins, package loading, resource fetching and settings management.

By default no logins are handled and all data is stored using *localStorage* (in browser) via the **demo handler**.

## Adding

**No Nodejs support yet**

You can only have one running handler. It's easy to swap out

* Create a new JavaScript handler in `frontend/handlers/myname.js`
* Create a new PHP handler in `backend/handlers/myname.php`
* Swap out the loaded handler in `index.html` (look for comment)
* Create `backend/config.php` (see Wiki article) and add `define("HANDLER", "myname");`

*You'll only need the PHP stuff if you are planning on calling backend*

## How to implement

You can look at how the Handler basics work in `frontend/handler.js`.

See examples below

## Examples

You can have a look at the demo implementation in `frontend/handlers/demo.js`

There is also an example handler that does logins and sessions via database in `frontend/handlers/example.js`