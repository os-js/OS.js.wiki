## HTTP 500 when loading page
There is something wrong with your web-server.

## HTTP 404 on resources (images, sounds, theme files)
Did you clone OS.js using the *--recursive* option? You are probably missing the external modules in `themes/default/`.

## HTTP 500 on API calls
There is something wrong with your PHP setup. See your error logs.

## Cannot use the File System
Check your configured path permissions. It is very important that the web-server has write access!

## No Applications in frontend?
Make sure you have the `packages.json` file and that it contains data.

If not just run `bin/create-manifest`