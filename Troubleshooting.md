Basic troubleshooting guide. OS.js runs without much interaction with a backend -- so if you're experiencing errors in the frontend JavaScript code; submit a bug-report and it will be fixed in the next release.

## Themes seems to be missing

_Symptoms include transparent windows and panel elements or missing colors_

Something went wrong while building themes. Run `grunt themes`. If you get any errors, report back to me (create issue).

## Errors on Startup
Probably something wrong with your configuration if the Window Manager will not load.

Anything else is probably a server configuration error.

## HTTP 500 errors
There is something wrong with your web-server. See your error logs.

## Cannot use the File System
Check your configured path permissions. It is very important that the web-server has write access!