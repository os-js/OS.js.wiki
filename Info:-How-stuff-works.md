OS.js runs on JavaScript and CSS using a simple backend for handling filesystem and Application APIs.

## Initialization

This is a brief description of how initialization works:

1. `index.html` is loaded with static resources
2. `main.js` will start up OS.js when page is fully loaded
3. User: Login occurs
4. Client: starts up `Main` process
5. Client: loads the `packages.json` file via GET
6. Client: launches the Window Manager
7. Client: Reloads the user session and settings (if any)

## Communication

Communication with the backend occurs when requesting a filesystem or Application API.

Default method is using HTTP POST over Ajax. There is a Page explaining this.