The backend serves static files and gives access to the Filesystem. It also handles Application APIs, file uploads and raw data reading.

## HTTP Methods used

Static resources are always fetched with a GET request.

File uploads are done with a POST request.

### Functions

```javascript
// Request: {method: 'application', arguments: {application: 'SomeName', method: 'MethodName', arguments: [arg1, arg2,...]}}


SomeName.prototype.myFunction = function() { // Application method
  this._call('MethodName', [arg1, arg2, ...], function(result) {
  });
};

```

```javascript
// Request: {method: 'fs', arguments: {method: 'fs_function', arguments: [arg1, ...]}}

OSjs.API.call('SomeName', [arg1, ...], function(result) {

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
