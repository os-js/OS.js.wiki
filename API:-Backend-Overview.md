OS.js uses JSON via XHR (Ajax) to communicate with a backend (filesystem or applications using custom API).

A normal response looks like this:
```
{"method": "SomeFunctionName", "arguments": []}
```

A normal response looks like this:
```
{"error": "Unknown Error - end reached", "result": null}
```
# HTTP POST

## Uploads
File-uploads are handled with a direct POST.

## Functions

### application
Call Application API file. Arguments used: *application*, *method*, *arguments*

### fs
Do a filesystem operation. Arguments used: *method*, *arguments*

# HTTP GET
Normal resources are fetched via GET (Applications and Themes).
Applications reading raw data uses the **fs** API call.