This is a Wiki page dedicated to get OS.js running on the [Arduino Yun](http://www.arduino.org/products/boards/4-arduino-boards/arduino-yun).

**THIS IS A WORK IN PROGRESS**: *Current image is 2M -- but still looking into shrinking it even further!*

## Dependencies

- https://github.com/keplerproject/wsapi
- https://github.com/toastdriven/lua-base64
- https://github.com/arduino/YunWebUI (comes with the device)

## Build

Do a fresh clone of OS.js using the branch [arduino-build](https://github.com/andersevenrud/OS.js-v2/tree/arduino-build) (outside of your development repo)

* Run `ln -sf src/templates/500-arduino.json src/conf/500-arduino.json`
* Run `./bin/arduino-build.sh`

## Prepare device

```

# We store OS.js here
mkdir -p /opt/osjs

# Move the old web application into a backup location
mv /www /opt/www-backup

# Make OS.js the new web application
ln -sf /opt/osjs/dist /www

# These is the base OS.js Core API
ln -sf /opt/osjs/lib/osjs.lua /usr/lib/lua/osjs.lua

# These are the application APIs
ln -sf /opt/osjs/lib/osjs /usr/lib/lua/osjs

```

## Transfer

Copy to your arduino: `scp -r .arduino/build/* root@arduino-device:/opt/osjs/`


## Done

You're now ready to go!