First you need to enter the OS.js directory using a shell. Then run `./src/tools/ojt create-application ProjectName`.

Now you have an application template ready for use in `src/packages/default/ProjectName/`.

Below are some snipplets to show you how to do the most common tasks.

## Package metadata file
This is a JSON-encoded file with some basic info about a package:

```javascript
{
  "ApplicationApplicationName":  {               // Class Name set in OSjs.Applications
    "enabled":    true,                          // If 'false' application will not be loaded or launchable (Optional)
    "description":"Application Long Description",// Application description (optional)
    "name":       "Application Name",            // Application name
    "category":   "unknown",                     // Application category (optional)
    "mime":       null,                          // Or an array of regext match MIME strings (Optional)
    "icon":       "apps/file-manager.png",       // Application icon (use ./my-icon.png for icon inside app folder)
    "singular":   false,                         // Allow only one instance ? (Optional)
    "splash":     false,                         // Show a splash screen when loading application (Optional)
    "compability":[],                            // Array of features to check for (Optional, uses Utils.getCompability())
    "preload":    [                              // A list of files to preload in order to run app
      {"src": "main.js", "type": "javascript"},
      {"src": "main.css", "type": "stylesheet"},
      {"src": "foo.js", "type": "javascript", combine: false} // Do not combine this script in 'dist'
    ]
  }
}

// For translations use
{
  "names" : {
    "no_NO" : "Norwegian name"
  }
  "descriptions" : {
    "no_NO" : "Norwegian description"
  }
}
```

To add the application to the global list you have to run `make manifest` (you also need to run this after making changes to a metadata-file)

## Adding a Window
First you need to create a Window implementation.

```javascript
  var ApplicationProjectNameWindow = function(app) {
    Window.apply(this, ['ApplicationProjectNameWindow', {width: 400, height: 200}, app]);
    // Set window properties here
  };

  ApplicationProjectNameWindow.prototype = Object.create(Window.prototype);

  ApplicationProjectNameWindow.prototype.init = function(wmRef, app) {
    var root = Window.prototype.init.apply(this, arguments);
    var self = this;
    // Create window contents here
    return root;
  };

  ApplicationProjectNameWindow.prototype.destroy = function() {
    // Destroy custom objects etc. here
    Window.prototype.destroy.apply(this, arguments);
  };

```

Then add your Window in *Application::init()*
```javascript
  ApplicationProjectName.prototype.init = function(core, session) {
    Application.prototype.init.apply(this, arguments);
    var self = this;

    var win = this._addWindow(new ApplicationProjectNameWindow(this));
  };
```

To retrieve the Window later you can simply use:
```javascript

var win = this._getWindow('ApplicationProjectNameWindow');

```

## Showing a Dialog

A basic example.
```javascript
    var app = this; // or 'this._appRef' inside a window
    var par = null; // or refer to a parent window
    app._createDialog('File', [{type: 'open', path: '/'}, function(btn, fname, fmime) {
      if ( btn != 'ok' ) return;
      alert("You selected the file: " + fname + ", " + fmime);
    }], par);

```

## Adding a GUI Element

Inside *Window::init()* example
```javascript
    var root = null; // Some DOM element to add to
    var listView = this._addGUIElement(new OSjs.GUI.ListView('MyListView'), root);
    listView.setColumns([
      {key: 'col1',    title: 'Foo', domProperties: {width: "50"}},
      {key: 'col2',   title: 'Bar'},
      {key: 'col3',  title: 'Baz', domProperties: {width: "100"}}
    ]);

```

To retrieve the GUIElement later you can simply use:
```javascript

var gel = this._getGUIElement('MyListView');

```

## Handling Launch/Restore arguments

```javascript

    ApplicationProjectName.prototype.init = function(core, session) {
      Application.prototype.init.apply(this, arguments);

      // Get an argument, ex. the filename and mime
      var fname = this._getArgument('path');
      var fmime = this._getArgument('mime');
      if ( fname ) {
        this.openFile(fname, fmime);
      }
    };

    ApplicationProjectName.prototype.openFile = function(fname, fmime) {
      if ( fmime && !fmime.match(/^image/) ) {
        throw "Unsupported MIME";
      }
      this.currentFilename = fname;
      this.currentFileMime = fmime;

      // Setting values
      this._setArgument('path', fname);
      this._setArgument('mime', fmime);
    };

```

```javascript
OSjs.Core.launch('MyApplicationName', {path: '/some/file.png', mime: 'image/png'});
```

## Adding DnD Support

Uses 'openFile' from above example

```javascript
  var MyApplicationNameWindow = function(app, opts) {
    Window.apply(this, ['MyApplicationNameWindow', opts, app]);
    this._icon = "apps/accessories-text-editor.png";
    this._title = "DnD Support";
    this._properties.allow_drop = true;
  };


  MyApplicationNameWindow.prototype._onDndEvent = function(ev, type, item, args) {
    Window.prototype._onDndEvent.apply(this, arguments);
    if ( type === 'itemDrop' && item ) {
      var data = item.data;
      if ( data && data.type === 'file' && data.mime ) {
        this.openFile(data.path, data.mime);
      }
    }
  };

```

## Reserved method names

All base classes have their methods and variables prefixed with an underscore, with exception of these:
* **init()** Initializer
* **destroy()** Destructor