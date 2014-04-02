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

### PHP
Follow the example in `backend/config.example.php`

### Nodejs
Follow the example in `backend/settings.example.json`

## lighttpd

*This is just an example. I have yet to finish supported configuration. Stay tuned!**

```

# Test with: lighttpd -t -f lighttpd.conf
# Run with: lighttpd -D -f lighttpd.conf

server.modules += ("mod_fastcgi")
server.modules += ("mod_rewrite")

index-file.names += ("index.html")
fastcgi.server = (
    ".php" => (
        "localhost" => (
            "socket" => "/tmp/php-fastcgi.socket",
            "bin-path" => "/opt/local/bin/php-cgi",
            "broken-scriptfilename" => "enable",
            "max-procs" => 4,
            "bin-environment" => (
                "PHP_FCGI_CHILDREN" => "1"
            )
        )
    )
)

server.document-root = "/Users/anders/Projects/OSjsNew"

server.port = 3000

mimetype.assign = (
  ".html" => "text/html",
  ".txt" => "text/plain",
  ".jpg" => "image/jpeg",
  ".png" => "image/png",
  ".js"  => "application/javascript",
  ".css" => "text/css",
  ".xml" => "text/xml",
  ".py" => "application/x-python",
  ".json" => "application/json",

  ".odoc" => "osjs/document"
)

url.rewrite-once = (
  "API$"      => "backend/api\.php",
  "FS/(.*)"   => "backend/api\.php?file=/$1",
  "FS$"       => "backend/api\.php?upload"
)


```

## Applications

You can add multiple application repositories by cloning into OS.js base directory and adding it to the application path in backend. Example:

```shell
# Add repository
cd /var/www/OSjs
git clone http://some-repositry.git apps-repository
```

### Nodejs
```javascript
{
  "appdirs": ["/var/www/OSjs/apps", "/var/www/OSjs/apps-repository"]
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

## Apache setup

### On a default Ubuntu installation (example)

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

## Workarounds

If you do not have access to a shell/terminal (ex. if using FTP only server) you have to manually make some changes to be able to run files in 'bin'.

* Rename 'bin/create-manifest' to 'bin/create-manifest.php' (ex)
* In '.htaccess' comment out the line restricting outside access to 'bin/' folder (see comments in file)
* Make sure the root directory of OS.js is writable by web-server

Now you can run the scripts with http://myhosting.net/bin/create-manifest.php

**Please note that after making these changes EVERYONE can run this file. Use htpasswd or similar to restrict access if using in a production environment**

## Installation without Git

* First download the main OS.js package from Github and unpack
* Download and unpack icon theme into `themes/default/icons`
  * https://github.com/andersevenrud/osjs-icon-theme
* Download and unpack sound theme into `themes/default/sounds`
  * https://github.com/andersevenrud/osjs-sound-theme

## Setting Filesystem paths


*It is highly recommended to keep this path outside of your OS.js installation directory for security reasons.*

*You can make changes directly to `api.php` (or `server.js`) but this is not recommended if you use Git -- See how to configure OS.js in the top of this page*

### Example

OS.js is installed in `/home/someuser/OS.js`, create directories `/home/someuser/OS.js-FS/home` and `/home/someuser/OS.js-FS/tmp`.

#### In backend for PHP (see api.php):
```php
define("HOMEDIR", "/home/someuser/OS.js-FS/home");
define("TMPDIR", "/home/someuser/OS.js-FS/tmp");
```

#### In backend for Nodejs (see server.js):
```javascript
{
  "vfsdir": "/home/someuser/OS.js-FS/home",
  "tmpdir": "/home/someuser/OS.js-FS/tmp"
}
```

# Using jQuery (or any other web framework/library)

Simply modify `index.html`, but remember to **add this to the top of script list** to ensure loading order is correct

## Using official CDN

```
    <script type="text/javascript" charset="utf-8" src="http://code.jquery.com/jquery-2.1.0.min.js"></script>
```

## Using locally

You can also download jQuery to `frontend/jquery.js` and do this:

```
    <script type="text/javascript" charset="utf-8" src="/frontend/jquery.js"></script>
```

# Minimizing and Compressing

You can minimize/compress the sources by running `./bin/minimize`.

See `doc/index.min.html` on how to implement.