This documentation is not finished yet, but should contain all methods. You can use your browser inspector to browse namespaces by simply typing `OSjs` into the JavaScript console.

* OSjs
  * API
  * *Applications*
  * *Compability*
  * Core
    * Application
    * Window
  * Dialogs
    * *Alert*
    * *ApplicationChooser*
    * *Color*
    * *Confirm*
    * *ErrorMessage*
    * *File*
    * *FileInfo*
    * *FileProgress*
    * *FileUpload*
    * *Font*
    * *Input*
  * GUI
  * *Handlers*
  * Helpers
    * *GoogleAPI*
    * *IndexedDB*
    * *DefaultApplication*
    * *DefaultApplicationWindow*
    * *WindowsLiveAPI*
  * *Locales*
  * Utils
  * VFS
    * *Public*
    * *OSjs*
    * *User*
    * *Dropbox*
    * *GoogleDrive*
    * *OneDrive*

# Core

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


## Core::Window
```
init(wmRef)
destroy()

_inited()
_addEventListener(domElement, eventName, callbackRef)
_addHook(name, callbackRef)
_fireHook(name, args)
_removeGUIElement(guielement) => boolean
_addGUIElement(guielement) => GUIElement (ref)
_addChild(window) => boolean
_removeChild(window) => boolean
_getChild(id, key) => Window
_getChildById(id) => Window
_getChildByName(name) => Window
_getChildrenByTag(tag) => Array
_getChildren() => Array
_removeChildren()
_close()
_minimize()
_maximize()
_restore()
_focus()
_blur()
_resizeTo(w, h, limit, move, container)
_resize(w, h, force)
_moveTo(pos)
_move(x, y)
_error(title, description, message, exception, bugreport) -- Same as API error call
_toggleDisabled(toggle) -- Toggle Disabled Overlay
_toggleLoading(toggle) -- Toggle Loading Overlay
_toggleAttentionBlink(toggle) -- Toggle Attention
_onDndEvent(ev, type)
_onKeyEvent(ev)
_onWindowIconClick(ev, el)
_onWindowButtonClick(ev)
_onChange()
_getMaximizedSize => object
_getViewRect() => object
_getRoot() => DOMElement
_getGUIElement(name) => GUIElement
_setTitle(title)
_setIcon(icon)
```

## Core::Application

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

# Utils
Namespace: **OSjs.Utils**

```
[Tuple] Keys

$(id) => DOMElement
$addClass(element, string)
$createCSS(src)
$createJS(src, onreadystatechange, onload, onerror)
$empty(element)
$getStyle(element, rule)
$index(element, parentElement)
$position(element, parentElement)
$removeClass(element, string)
$safeName(string)
$selectRange(element, start, stop)
ajax(options)
convertToRGB(hex) => Object
convertToHEX(r, g, b) => String
Preload(list, callback, callbackProgress)
checkAcceptMime(mime, list) => boolean
cloneObject(obj) => Object
dirname(string) => String
escapeFilename(string) => String
filename(string) => String
filext(string) => String
format(string, ...) => String
getCompability() => Object
getFilenameRange(string) => Object
humanFileSize(int) => String
inArray(array, value) => boolean
isFormElement(element, types) => boolean
isIE() => boolean
isInputElement() -- alias of isFormElement()
invertHEX(hex) => String
mergeObject(obj1, obj2) => Object
mouseButton(event) => String
replaceFileExtension(filename, replaceWith) => String
replaceFilename(path, replaceWith) => String
btoaUrlsafe(str) => String
atobUrlsafe(str) => String
btoaUtf(str) => String
atobUtf(str) => String
```

# API
Namespace: **OSjs.API**

```javascript
_(fmt, ...) => String -- Translates a string by format
__(list, fmt, ...) => String -- Same as _() but first argument is a list of translations
setLocale(string) => boolean
getLocale() => String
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
curl(options)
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

# GUI

Namespace: **OSjs.GUI**

```
[Class] GUIElement(name, opts)
[Class] _Input(name, opts)
[Class] _DataView(name, opts)

[Class] Canvas(name, opts)
[Class] Label(name, opts)
[Class] Checkbox(name, opts)
[Class] Radio(name, opts)
[Class] Select(name, opts)
[Class] SelectList(name, opts)
[Class] Slider(name, opts)
[Class] Text(name, opts)
[Class] Textarea(name, opts)
[Class] Richtext(name, opts)
[Class] ColorSwatch(name, opts)
[Class] FileView(name, opts)
[Class] IconView(name, opts)
[Class] TreeView(name, opts)
[Class] ToolBar(name, opts)
[Class] MenuBar(name, opts)
[Class] StatusBar(name, opts)
[Class] ProgressBar(name, opts)
[Class] PanedView(name, opts)
[Class] ScrollView(name, opts)
[Class] Tabs(name, opts)

createMenu(items, pos)
blurMenu()
createDraggable(el, args)
createDroppable(el, args)
getFileIcon(filename, mime, type, icon, size) => String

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

Supplied src/dest arguments are always an instance of **OSjs.VFS.File**

Path prefixes:
```
Module       Path                Description
--------------------------------------------------------------
Public       /                   OS.js Public Storage
User         home:///            OS.js User Storage
OS.js        osjs:///            OS.js Dist (Read-only)
GoogleDrive  google-drive:///    Google Drive Storage
OneDrive     onedrive:///        Microsoft OneDrive (SkyDrive)
```

```
[Class] File(path, mime) - OS.js File Metadata
[Class] File(parameters) - OS.js File Metadata
[class] FileDataURL(string) - Base64 encoded DataURL wrapper

getModules(cb) - Returns a list for VFS modules
getModuleFromPath()
getRelativeURL()
isInternalModule()
internalCall()
filterScandir()

abToBinaryString() -- Convert ArrayBuffer to binarystring
abToDataSource() -- Convert ArrayBuffer to datasource
abToText() -- Convert ArrayBuffer to plaintext
dataSourceToAb() -- Convert datasource to ArrayBuffer
textToAb() -- Convert plaintext to ArrayBuffer

scandir(dir, cb, options) - Return a list of directory contents
write(file, contents, cb, options) - Write to a file
read(file, cb, options) - Get file contents
unlink(file, cb) - Delete a file
copy(src, dest, cb) - Copy a file
move(src, dest, cb) - Move a file
mkdir(dir, cb) - Create a new directory
exists(file, cb) - Check if file exists
fileinfo(file, cb) - Get file information
download(file, cb) - Downloads file
upload(args, cb, options) - Uploads file
trash(item, cb) - Trash a file
untrash(item, cb) - Untrash a file
emptyTrash(cb) - Empty the trash
readRemote(options, cb) - Read file via CORS

```