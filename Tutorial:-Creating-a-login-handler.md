**THIS ARTICLE IS NOW OUTDATED AND OS.js WILL SHIP WITH AN EXAMPLE IN THE COMING WEEK**


This article will take you through the steps required for making a login handler.

You can read more about handlers in the article [Tutorial: Write your own Core Handler](Tutorial: Write your own Core Handler)

### index.html
```html
    <style type="text/css">

/**
 * Login
 */
#Login {
  background : #fff;
  width : 400px;
  height : 120px;
  position : absolute;
  left : 50%;
  top : 50%;
  margin-left : -200px;
  margin-top : -60px;
  box-shadow : 0px 0px 5px 5px rgba(255, 255, 255, .9);
  display : none;
}
#Login label {
  font-weight : bold;
}
#Login label,
#Login input[type=text],
#Login input[type=password] {
  display : block;
  width : 380px;
  margin : 5px;
}
#Login input[type=submit] {
  margin : 5px;
}
#Login .Submit {
  text-align : right;
}
    </style>
    <div id="Login">
      <form method="post" id="LoginForm">
        <div>
          <label for="LoginUsername">Username</label>
          <input type="text" name="LoginUsername" id="LoginUsername" value="" placeholder="Username" />
        </div>
        <div>
          <label for="LoginPassword">Password</label>
          <input type="text" name="LoginPassword" id="LoginPassword" value="" placeholder="Password" />
        </div>
        <div class="Submit">
          <input type="submit" name="LoginSubmit" id="LoginSubmit" value="Login" />
        </div>
      </form>
    </div>


```


### frontend/myhandler.js
```javascript

  MyHandler.prototype.init = function(callback) {
    DefaultHandler.prototype.init.apply(this, arguments);

    var self      = this;

    var container = document.getElementById('Login');
    var login     = document.getElementById('LoginForm');
    var u         = document.getElementById('LoginUsername');
    var p         = document.getElementById('LoginPassword');
    var s         = document.getElementById('LoginSubmit');

    var _restore = function() {
      s.removeAttribute("disabled");
      u.removeAttribute("disabled");
      p.removeAttribute("disabled");
    };

    var _lock = function() {
      s.setAttribute("disabled", "disabled");
      u.setAttribute("disabled", "disabled");
      p.setAttribute("disabled", "disabled");
    };

    var _login = function(username, password) {
      self.login(username, password, function(result, error) {
        if ( error ) {
          alert(error);
          _restore();
          return;
        }
        self.userData = result;
        OSjs.Locale.setLocale((result.settings && result.settings.Core ? result.settings.Core.Locale : null) || self.config.Core.Locale);

        container.parentNode.removeChild(container);
        callback();
      });
    };

    login.onsubmit = function(ev) {
      _lock();
      if ( ev ) ev.preventDefault();
      _login(u.value, p.value);
    };

    container.style.display = 'block';
  };

  MyHandler.prototype.login = function(username, password, callback) {
    this.call({action: 'login', username: username, password: password}, function(response) {
      if ( response.result ) { // This contains an object with user data
        callback(response.result);
      } else {
        callback(false, response.error ? ("Error while logging in: " + response.error) : "Invalid login");
      }

    }, function(error) {
      callback(false, "Login error: " + error);
    });
  };

  MyHandler.prototype.logout = function(session, callback) {
    var self = this;
    if ( session !== null ) {
      var _finished = function() {
        self.setUserSession(session, function() {
          callback(true);
        });
      };

      this.call({action: 'logout'}, function(response) {
        if ( response.result ) {
          _finished();
        } else {
          callback(false, "An error occured: " + (response.error || 'Unknown error'));
        }
      }, function(error) {
        callback(false, "Logout error: " + error);
      });
      return;
    }
    callback(true);
  };


```

### backend/api.php (can also be applied to backend/server.js)

```php

    switch ( $method ) {

      // ...

      case 'login' :
        // Database call or whatever here
        $result = Array(
          "id"        => 1,
          "username"  => 'demo',
          "name"      => 'Demo User',
          "groups"    => Array('demo')
        );
      break;

      case 'logout' :
        // Do whatever required to log out of session here
        $result = true;
      break;

      // ...
    }

```