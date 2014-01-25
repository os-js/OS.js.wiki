A *Core Handler* does the basic startup, logins, package loading, resource fetching and settings management.

By default no logins are handled and all data is stored using *localStorage* (in browser).

## Adding

Just create a script and extend the `DefaultHandler` class (see `handler.js`).

Then change the handler name in the configuration (There is a Wiki page for this)

## Detailed

**I NEED TO WRITE SOMETHING HERE**

```javascript
/**
 * Using WebSocket as communication
 * Please note that this is _NOT_ intended for usage, just as an example
 */
(function() {

  window.OSjs   = window.OSjs   || {};
  OSjs.Handlers = OSjs.Handlers || {};

  var DefaultHandler = OSjs.Handlers.DefaultHandler;
  var _CID = 0;

  function MyHandler() {
    DefaultHandler.apply(this, arguments);

    this.callbacks = {};
    this.socket = new WebSocket("ws://127.0.0.1:8080", "MyHandler");
    this.socket.onmessage = function(ev) {
      var data = JSON.parse(ev.data);
      if ( this.callbacks[data.id] ) {
        this.callbacks[data.id](data.message);
        delete this.callbacks[data.id];
      }
    };
  }

  MyHandler.prototype = Object.create(DefaultHandler.prototype);

  MyHandler.prototype.logout = function() {
    DefaultHandler.prototype.logout.apply(this, arguments);
    if ( this.socket ) {
      this.socket.close();
      this.socket = null;
    }
  };

  MyHandler.prototype.call = function(opts, cok, cerror) {
    var data = {
      id      : "message-" + _CID,
      message : opts
    };

    this.callbacks[_CID] = cok;
    this.socket.send(JSON.stringify(data));

    _CID++;
  };

  OSjs.Handlers.MyHandler = MyHandler;
})();


```