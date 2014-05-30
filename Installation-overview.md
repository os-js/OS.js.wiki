A very simple overview on how to install OS.js

More information can be found in the article [Installation and Configuration](Installation and Configuration)

# Requirements

* **lessc**
* **java** if you want to build compressed dists
* **npm install node-fs-extra** if you want filesystem support on Node server


# Clone OS.js
```
git clone --recursive https://github.com/andersevenrud/OS.js-v2.git
```

*If you cloned without --recursive you can just do this inside OS.js directory:*
```
git submodule init
git submodule update
```

This makes sure you get all the correct theme files etc.

## I do not have Git

See the article [Installation and Configuration - without git](https://github.com/andersevenrud/OS.js-v2/wiki/Installation%20and%20Configuration#installation-without-git)

# Build OS.js

Simply run:
```
make
```

# Set up VFS

Make sure the Filesystem API works correctly.

*This is not required to make OS.js run*

```
sudo chown -R www-data:www-data vfs/*
# www-data is Apache user on Ubuntu, _www on OSX
```

Or create your own paths:
* [Installation and Configuration - filesystem paths](https://github.com/andersevenrud/OS.js-v2/wiki/Installation%20and%20Configuration#setting-filesystem-paths)
* [Installation and Configuration - Configuration](https://github.com/andersevenrud/OS.js-v2/wiki/Installation%20and%20Configuration) 

# Set up web-server

See `INSTALL.md`

See the article [Installation and Configuration](https://github.com/andersevenrud/OS.js-v2/wiki/Installation-and-Configuration) for even more information

## Node.js
Run with:
```
make node-webserver
#or:
node src/server-node/server.js
```

## PHP w/PHP 5.4+ Internal Web Server
Run with:
```
make php-webserver
(cd dist; php -S localhost:8000 ../src/server-php/webserver.php)
#or:
php -S localhost:8000 bin/php-webserver.php
```

## PHP w/Lighttpd
See `doc/lighttpd.conf` for example

## PHP w/Apache
See `doc/apache.conf` for example

Remember to enable *mod_rewrite*:
```
sudo a2enmod rewrite
sudo /etc/init.d/apache2 restart
```