I need people to translate OS.js.

Current translation maintainers:
* Norwegian (no_NO) - Anders Evenrud - andersevenrud@gmail.com
* German (de_DE) - Daniel Lang

If you want to join the team make sure to send me a message if you want to be on the credits list :)

You can reach me at: andersevenrud@gmail.com


## Instructions

In `src/build.json` add the new language to `Languages` tuple, then add the file to `javascript=>files` array.

Developers: Run `./obt dist-dev-index` to update the index file (so it is loaded)

Production: Just run `make core`