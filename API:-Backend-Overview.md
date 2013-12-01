The backend serves static files and gives access to the Filesystem. It also handles Application APIs, file uploads and raw data reading.

## HTTP Methods used

Static resources are always fetched with a GET request.

File uploads are done with a POST request.

## XHR
By default OS.js uses Ajax

A normal response looks like this:
```
{"method": "SomeFunctionName", "arguments": []}
```

A normal response looks like this:
```
{"error": "Unknown Error - end reached", "result": null}
```
