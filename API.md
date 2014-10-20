This documentation is not finished yet, but should contain all methods. You can use your browser inspector to browse namespaces by simply typing `OSjs` into the JavaScript console.


# API
Namespace: **OSjs.API**

```javascript
getDefaultPath(fallback) => string
getThemeCSS(name) => string
getThemeResource(name, type, args) => string
getDefaultSettings() => object
getApplicationResource(app, name) => string
getProcess(name, first) => Process
getProcesses() => Array
getHandlerInstance() => Handler
getWMInstance() => WindowManager
getWindowSpace() => object
getAnimDuration() => integer
getIcon(name, app) => string
call(method, args, cbSucess, cbError)
error(title, message, error, exception, bugreport)
open(path, args)
launch(name, args, onFinished, onError, onConstructed)
launchList(list, onSuccess, onError, onFinished)
kill(pid) => boolean
playSound(name, volume)
message(msg, opts)
createLoading(name, opts, panelId)
destroyLoading(name, panelId)
_isMouseLock() => boolean
_onMouseDown()
```

Namespace: **OSjs.Core**
```
[Class] Process(name)
[Class] Application(name, args, metadata, settings)
[Class] Service(name, args)
[Class] DialogWindow() -- Same as Window
[Class] WindowManager(name, ref, args, metadata)
[Class] Window(name, args)

initialize()
shutdown(save)
signOut()
```

# Dialogs
Namespace: **OSjs.Dialogs**

```
[Class] Alert(msg, onClose, args)
[Class] ApplicationChooser(file, list, onClose)
[Class] Color(opts, onClose)
[Class] Confirm(msg, onClose, args)
[Class] ErrorMessage()
[Class] File(args, onClose)
[Class] FileInfo(file, onClose)
[Class] FileProgress(title)
[Class] FileUpload(dest, file, onClose)
[Class] Font(args, onClose)
[Class] Input(msg, val, onClose, onCreated)
[Class] StandardDialog(className, args, opts, onClose)
```

# VFS
Namespace: **OSjs.VFS**

Callbacks are always: ```function(error, result) {}```

Path prefixes:
```
Module       Path                Description
--------------------------------------------------------------
Public       /                   OS.js Public Storage
User         home:///            OS.js User Storage
OS.js        osjs:///            OS.js Dist (Read-only)
GoogleDrive  google-drive:///    Google Drive Storage
```

```
[Class] File(path, mime)
[Class] File(parameters)

getModules(cb) - Returns a list for VFS modules
getModuleFromPath()
getRelativeURL()
isInternalModule()
internalCall()
filterScandir()


scandir(dir, cb) - Return a list of directory contents
write(file, contents, cb) - Write to a file
read(file, cb) - Get file contents
unlink(file, cb) - Delete a file
copy(src, dest, cb) - Copy a file
move(src, dest, cb) - Move a file
mkdir(dir, cb) - Create a new directory
exists(file, cb) - Check if file exists
fileinfo(file, cb) - Get file information
download(file, cb) - Downloads file
upload(args, cb) - Uploads file

```

# Window
```
init
_inited
destroy
_addEventListener
_addHook
_fireHook
_removeGUIElement
_addGUIElement
_addChild
_removeChild
_getChild
_getChildById
_getChildByName
_getChildrenByTag
_getChildren
_removeChildren
_close
_minimize
_maximize
_restore
_focus
_blur
_resizeTo
_resize
_moveTo
_move
_error
_toggleDisabled
_toggleLoading
_toggleAttentionBlink
_onDndEvent
_onKeyEvent
_onWindowIconClick
_onWindowButtonClick
_onChange
_getMaximizedSize
_getViewRect
_getRoot
_getGUIElement
_setTitle
_setIcon 
```

# Application

```javascript
init(settings, metadata)
destroy()
_onMessage(obj, msg, args)
_call(method, args, onSuccess, onError) -- Call ApplicationAPI (backend)
_createDialog(className, args, parentClass)
_addWindow(window)
_removeWindow(window)
_getWindow(value, key) => Window
_getWindowByName(name) => Window
_getWindowsByTag(tag) => Array
_getWindows() => Array
_getSetting(key) => mixed
_setSetting(key, value) => boolean
_getArgument(key) => mixed
_setArgument(key, value) => boolean
```
