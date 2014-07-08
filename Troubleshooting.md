Basic troubleshooting guide. OS.js runs without much interaction with a backend -- so if you're experiencing errors in the frontend JavaScript code; submit a bug-report and it will be fixed in the next release.

## Themes seems to be missing

_Symptoms include transparent windows and panel elements or missing icons_

Did you install *lessc* ? If not, do that and run `make` again

## HTTP 500 when loading page
There is something wrong with your web-server. See your error logs.

## HTTP 404 on resources (images, sounds, theme files)
Did you clone OS.js using the *--recursive* option? You are probably missing the external modules in `src/themes/*`.

`git submodule init && git submodule update`

## HTTP 500 on API calls
There is something wrong with your PHP setup. See your error logs.

## Cannot use the File System
Check your configured path permissions. It is very important that the web-server has write access!

## No Applications in frontend?
Make sure you have the `dist/packages.json` file and that it contains data.

If not just run `make manifest`.

**Make sure this file is served with the MIME type application/json or else parsing will fail and applications will not be loaded correctly. Use the debug tools in the browser to look up the response Content-Type or simply use curl: `curl -i -X HEAD http://osjsv2.0o.no/packages.json`**