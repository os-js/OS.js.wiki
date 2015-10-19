This is a Wiki page dedicated to get OS.js running on the [Arduino Yun](http://www.arduino.org/products/boards/4-arduino-boards/arduino-yun).

**THIS IS A WORK IN PROGRESS**

*Current image is 2M -- but still looking into shrinking it even further!*

https://github.com/andersevenrud/OS.js-v2/tree/arduino-build


## Build

Do a fresh clone of OS.js using the branch **arduino-build** (outside of your development repo)

* Run `ln -sf src/templates/500-arduino.json src/conf/500-arduino.json`
* Run `./bin/arduino-build.sh`

## Transfer

Copy to your arduino: `scp -r .arduino/build root@arduino-device:/opt/osjs`

## Setting up

Start the server with `./bin/start-arduino.sh` (on the arduino) and navigate to http://arduino-device:8000/