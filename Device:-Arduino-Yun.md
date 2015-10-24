This is a Wiki page dedicated to get OS.js running on the [Arduino Yun](http://www.arduino.org/products/boards/4-arduino-boards/arduino-yun).

**THIS IS A WORK IN PROGRESS**: *Current image is 2M -- but still looking into shrinking it even further!*

## Dependencies

- https://github.com/keplerproject/wsapi
- https://github.com/toastdriven/lua-base64
- ~~https://github.com/keplerproject/cgilua~~
- ~~https://github.com/keplerproject/luafilesystem~~
- ~~https://github.com/keplerproject/coxpcall~~

## Build

Do a fresh clone of OS.js using the branch [arduino-build](https://github.com/andersevenrud/OS.js-v2/tree/arduino-build) (outside of your development repo)

* Run `ln -sf src/templates/500-arduino.json src/conf/500-arduino.json`
* Run `./bin/arduino-build.sh`

## Prepare device

```

mkdir -p /opt/osjs
mv /www /opt/www-backup
ln -sf /opt/osjs/dist /www


```

## Transfer

Copy to your arduino: `scp -r .arduino/build/* root@arduino-device:/opt/osjs/`


## Done

You're now ready to go!