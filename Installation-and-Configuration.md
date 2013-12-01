No configuration is required to make OS.js run by default. Installation instructions is found in `INSTALL.md`

## Frontend

You have to create your own file called `frontend/settings.js`.

Include this file in `index.html` **before** `core.js` in scripts section.

Make it something like this:
```
(function() {
  window.OSjs   = window.OSjs   || {};
  OSjs.Settings = OSjs.Settings || {};

  OSjs.Settings.DefaultConfig = function() {
    return {
      // See 'frontend/main.js' for the default list of settings
    };
  };
})();
```

## Backend

Follow the example in `backend/config.example.php`