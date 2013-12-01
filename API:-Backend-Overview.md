The backend serves static files and gives access to the Filesystem. It also handles Application APIs, file uploads and raw data reading.

## HTTP Methods used

Static resources are always fetched with a GET request.

File uploads are done with a POST request.

### Functions
Application API request

```javascript
// Request: {method: 'application', arguments: {application: 'SomeName', method: 'MethodName', arguments: [arg1, arg2,...]}}
// Will call SomeName::MethodName(arguments, ...) in 'apps/SomeName/api.php'

SomeName.prototype.myFunction = function() { // Application method
  this._call('MethodName', [arg1, arg2, ...], function(result) {
  });
};

```

Filesystem API access
```javascript
// Request: {method: 'fs', arguments: {method: 'fs_function', arguments: [arg1, ...]}}
// Will call FS::fs_function() on 'backend/vfs.php'
OSjs.API.call('fs', {method: 'fs_function', arguments: [arg1, ...]}, function(result) {

});
```
## XHR
By default OS.js uses Ajax

A normal request looks like this:
```
{"method": "SomeFunctionName", "arguments": []}
```

A normal response looks like this:
```
{"error": "Unknown Error - end reached", "result": null}
```
