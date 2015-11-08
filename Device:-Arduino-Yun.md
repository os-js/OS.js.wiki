https://github.com/andersevenrud/OS.js-v2/wiki/Device:-Embedded-Development-Environment

# Installing on the Arduino

This is a Wiki page dedicated to get OS.js running on the [Arduino Yun](http://www.arduino.org/products/boards/4-arduino-boards/arduino-yun).

*This is a work in progress and experimental. The installation procedure will change upon release*

**You can get a prebuilt versions here:** https://www.dropbox.com/sh/sydlllnedxrcg45/AADhQznNo9aXnxrWNQ0dzO76a?dl=0

## Dependencies

You need to have the default WebUI installed (comes with device), and these packages:

- https://www.dropbox.com/s/lyf711xm3511zlx/lua-base64_1.0.0_ar71xx.ipk?dl=0
- https://www.dropbox.com/s/hop0nsqzx64ycml/wsapi_1.6.1_ar71xx.ipk?dl=0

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

## Adding ApplicationArduinoLuci support

```shell

mkdir /www/luci
ln -sf /opt/www-backup/index.html /www/luci/index.html
ln -sf /opt/www-backup/luci-static /www/luci-static
ln -sf /opt/www-backup/cgi-bin/luci /www/cgi-bin/luci

```