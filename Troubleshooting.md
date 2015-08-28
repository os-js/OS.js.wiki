OS.js runs almost purely in your web-browser. If you get any errors while starting up the cause is most likely an error in configuration files and/or the web-server.


**Before troubleshooting, make sure OS.js has been built, with the command:** `grunt`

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