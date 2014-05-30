No configuration is required to make OS.js run by default. Installation instructions is found in `INSTALL.md`

For a simplified step-by-step procedure on how to install OS.js see the article [Installation Overview](Installation Overview)

## Frontend

You have to create your own file called `dist/settings.js`.

Include this file in `index.html` **before** `osjs.js` in scripts section.

Make it something like this:
```javascript
(function() {
  window.OSjs   = window.OSjs   || {};
  OSjs.Settings = OSjs.Settings || {};

  OSjs.Settings.DefaultConfig = function() {
    return {
      // See 'src/javascript/main.js' for the default list of settings
    };
  };
})();
```

## Backend

### PHP
Follow the example in `src/server-php/config.example.php`

### Nodejs
Follow the example in `src/server-node/settings.example.json`

## Applications

You can add multiple application repositories by cloning into OS.js base directory and adding it to the application path in backend. Example:

```shell
# Add repository
cd /var/www/OSjs
git clone http://some-repositry.git src/packages/apps-repository
```

### Nodejs
```javascript
{
  "appdirs": ["/var/www/OSjs/src/packages/default", "/var/www/OSjs/src/packages/apps-repository"]
}
```

```shell
# Update package manifest
./bin/create-manifest
```

### PHP
```php
<?php
// In config.php -- you can use absolute directories if you want
$dirs = Array(
  realpath(__DIR__. "/../packages/default"),
  realpath(__DIR__ . "/../packages/apps-repository")
);
define("APPDIR", implode(":", $dirs));
?>
```

```shell
# Update package manifest
make manifest
```

### Repositories
* https://github.com/andersevenrud/OS.js-v2-extras

## lighttpd setup

See `doc/lighttpd.conf` for an example configuration with PHP

## Apache setup

### On a default Ubuntu installation (example)

In **/etc/apache2/sites-enabled/100-osjs**
```
<VirtualHost *:80>
        ServerName osj.domain.no
        DocumentRoot /home/user/OS.js-v2/dist
        <Directory />
                Options FollowSymLinks
                AllowOverride All
        </Directory>
</VirtualHost>
```

## Installation without Git

* First download the main OS.js package from Github and unpack
* Download and unpack icon theme into `src/themes/default/icons`
  * https://github.com/andersevenrud/osjs-icon-theme
* Download and unpack sound theme into `src/themes/default/sounds`
  * https://github.com/andersevenrud/osjs-sound-theme

## Setting Filesystem paths

*It is highly recommended to keep this path outside of your OS.js installation directory for security reasons.*

*These paths are configurable via the settings files*

# Using jQuery (or any other web framework/library)

Simply modify `index.html`, but remember to **add this to the top of script list** to ensure loading order is correct

## Using official CDN

```
    <script type="text/javascript" charset="utf-8" src="http://code.jquery.com/jquery-2.1.0.min.js"></script>
```

## Using locally

You can also download jQuery to `dist/jquery.js` and do this:

```
    <script type="text/javascript" charset="utf-8" src="/dist/jquery.js"></script>
```

# Minimizing and Compressing

Simply:
```
make compressed
```