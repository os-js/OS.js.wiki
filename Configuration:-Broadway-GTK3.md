With *Broadway* you can run native GTK+ 3.x Linux applications in OS.js via WebSockets. 

This is not yet ready for production: [Github issue](https://github.com/andersevenrud/OS.js-v2/issues/29)

## Installation

- Add repository
  - `./obt repository clone https://github.com/andersevenrud/OS.js-v2-expermiments`
- Developers (dist-dev):
  - `make config manifest`
- Production (dist):
  - `make config core packages manifest`


On the server run this: `Broadway/vendor/broadway-server.sh` (make sure you have set permission via `xhost +<host>`. Run `xhost +` to allow all connections)

To use in OS.js just click the notification icon in panel and connect.