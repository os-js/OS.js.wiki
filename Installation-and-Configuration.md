No configuration is required to make OS.js run by default. Installation instructions is found in `INSTALL.md`

## Frontend

You have to create your own file called `frontend/settings.js`.

Include this file in `index.html` **before** `core.js` in scripts section.

Make it something like this:
```javascript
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

## Misc

You can add multiple application repositories by cloning into OS.js base directory and adding it to the application path in backend. Example:

```shell
# Add repository
cd /var/www/OSjs
git clone http://some-repositry.git apps-repository
```

```php
<?php
// In config.php -- you can use absolute directories if you want
$dirs = Array(
  realpath(dirname(__FILE__) . "/../apps"),
  realpath(dirname(__FILE__) . "/../apps-repository")
);
define("APPDIR", implode(":", $dirs));
?>
```

```shell
# Update package manifest
./bin/create-manifest
```

### Repositories
* https://github.com/andersevenrud/OS.js-v2-extras

## Examples

### On ubuntu running Apache

In **/etc/apache2/sites-enabled/100-osjs**
```
<VirtualHost *:80>
        ServerName osj.domain.no
        DocumentRoot /home/user/OS.js-v2
        <Directory />
                Options FollowSymLinks
                AllowOverride All
        </Directory>
</VirtualHost>
```
