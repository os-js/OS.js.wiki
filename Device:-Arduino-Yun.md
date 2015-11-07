# Installing on the Arduino

This is a Wiki page dedicated to get OS.js running on the [Arduino Yun](http://www.arduino.org/products/boards/4-arduino-boards/arduino-yun).

*This is a work in progress and experimental. The installation procedure will change upon release*

**You can get a prebuilt versions here:** https://www.dropbox.com/sh/sydlllnedxrcg45/AADhQznNo9aXnxrWNQ0dzO76a?dl=0

## Dependencies

You need to have the default WebUI installed (comes with device), and these packages:

```
https://www.dropbox.com/s/lyf711xm3511zlx/lua-base64_1.0.0_ar71xx.ipk?dl=0
https://www.dropbox.com/s/hop0nsqzx64ycml/wsapi_1.6.1_ar71xx.ipk?dl=0
```

## Build and Transfer files

Do a fresh clone of OS.js using the branch [arduino](https://github.com/andersevenrud/OS.js-v2/tree/arduino) (outside of your development repo)

```shell
git clone https://github.com/andersevenrud/OS.js-v2.git --branch arduino
cd OS.js-v2
npm install
(cd src/conf/; ln -sf ../templates/conf/500-arduino.json 500-arduino.json)
./bin/arduino-build.sh
./bin/arduino-mkipkg.sh

# Replace the XXXX-es
scp .arduino/osjs_2.0.0-buildXXXX_ar71xx.ipk root@device:/root
```

*You don't have to make a ipkg. You can transfer all the files in .arduino manually*

## Install on device

```shell
# Move our old luci installation
mkdir -p /opt/backup
mv /www /opt/backup/
ln -sf /opt/osjs/dist /www

# Install
opkg install lua-base64_1.0.0_ar71xx.ipk
opkg install wsapi_1.6.1_ar71xx.ipk
opkg install osjs_2.0.0-buildXXXX_ar71xx.ipk
```

**You're now ready to go!**

## Skipping login for testing purposes

Set `{debugmode:true}` in `/opt/osjs/settings.json`

Just use `http://ip-address/?DEBUGMODE`. Please note that this feature will be removed in production release.

# Development Environment

**THIS IS A WRITING IN PROGRESS. THIS HAS NOT BEEN TESTED. I AM JUST PLANNING**

To set up a development environment you need a SD-card on your device and `sshfs` installed on your computer.

Requires NPM, Node, running on a NIX-like OS.

*If you want to run a production environment in combination with this, you'll have to rename the Lua lib files and the files that require()s them*

## Setup

### Your Device

```shell

# Make sure Lua library is linked
ln -sf /opt/osjs-dev/src/serer/lua/osjs.lua /usr/lib/lua/osjs.lua

# Prepare a folder for the application APIs to be stored
mkdir -p /usr/lib/lua/osjs/app

# Now, this is a bit hack-ish, but works just fine
# The downside is that you manually have to link all the apps you want to develop
ln -sf /opt/osjs-dev/src/packages/myrepo/myapp/server.lua /usr/lib/lua/osjs/app/myapp.lua

# Make OS.js the new www root (you have to remove the old one first)
ln -sf /opt/osjs-dev/dist-dev /www
```

### Your Computer

```shell
# Install dependencies
sudo npm install -g grunt-cli

# Set up Remote
cd ~/Projects
mkdir osjs-arduino
sshfs root@arduino-device:/opt osjs-arduino

# Build
cd osjs-arduino
git clone https://github.com/andersevenrud/OS.js-v2.git osjs-dev
cd osjs-dev
git checkout arduino-build
npm install
grunt

# Set up required Lua server stuff
(cd dist-dev; ln -sf ../src/server/lua cgi-bin)
(cd src/conf; ln -sf ../templates/conf/500-arduino.json 500-arduino.json)

edit src/server/lua/osjs.lua # Change paths

```

## How to develop

Just edit files like normal. You don't need to run `grunt` except for when you change config and theme files, just reload the browser :)