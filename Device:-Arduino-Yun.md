# Installing on the Arduino

This is a Wiki page dedicated to get OS.js running on the [Arduino Yun](http://www.arduino.org/products/boards/4-arduino-boards/arduino-yun).

If you want to set up a development environment, [look here](https://github.com/andersevenrud/OS.js-v2/wiki/Device:-Embedded-Development-Environment)

## Packages

You need to have the default WebUI installed (comes with device), and these packages:

- Dependency: [lua-base64.ipk](https://www.dropbox.com/s/lyf711xm3511zlx/lua-base64_1.0.0_ar71xx.ipk?dl=0)
- Dependency: [lua-filesystem.ipk](https://www.dropbox.com/s/7calqr3nby0q86o/lua-filesystem_1.6.3-1_ar71xx.ipk?dl=0)
- Dependency: [wsapi.ipk](https://www.dropbox.com/s/hop0nsqzx64ycml/wsapi_1.6.1_ar71xx.ipk?dl=0)
- Dependency: [coxpcall.ipk](https://www.dropbox.com/s/kvvbj5z4256gjpj/coxpcall_1.15.0_ar71xx.ipk?dl=0)
- Latest build: [listings here](https://www.dropbox.com/sh/sydlllnedxrcg45/AADhQznNo9aXnxrWNQ0dzO76a?dl=0)

## Building

If you want to create your own build:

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

# Set up ArduinoLuci support (iframe application) -- OPTIONAL
mkdir /www/luci
ln -sf /opt/www-backup/index.html /www/luci/index.html
ln -sf /opt/www-backup/luci-static /www/luci-static
ln -sf /opt/www-backup/cgi-bin/luci /www/cgi-bin/luci
```

**You're now ready to go!**

## Skipping login for testing purposes

Set `{debugmode:true}` in `/opt/osjs/settings.json`

Just use `http://ip-address/?DEBUGMODE`. Please note that this feature will be removed in production release.