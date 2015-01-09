
**Requires HTTPS**

Dropbox support requires you to install an external repository:

- Set correct settings in `src/build.json`
  - Enable and set ClientKey
  - Add `{"type": "javascript", "src": "/vendor/dropbox.js"}` to Preloads
- Set up [dropboxjs](https://github.com/dropbox/dropbox-js) into `vendor/`
- Then make correct symlinks
  - `ln -sf vendor/dropbox-js/lib/dropbox.js dist/vendor/dropbox.js`
  - `ln -sf vendor/dropbox-js/lib/dropbox.min.map dist/vendor/dropbox.min.map`
  - `ln -sf vendor/dropbox-js/lib/dropbox.js dist-dev/vendor/dropbox.js`
  - `ln -sf vendor/dropbox-js/lib/dropbox.min.map dist-dev/vendor/dropbox.min.map`
- Run `make config`
