TODO. I suggest you use developer tools (inspector) in your browser too look at the API for now. The list below is complete, but does not contain any descriptions of any kind yet.... and may be "slightly" out of date.

I will create full documentation for the beta release

# API
Namespace: **OSjs.API**

```javascript
getDefaultPath
getThemeCSS
getThemeResource
getApplicationResource
getIcon
call
error
open
launch
launchList
kill
playSound
message
getProcess
createLoading
destroyLoading
getProcesses
getHandlerInstance
getWMInstance
isMouseLock
_onMouseDown
getWindowSpace
getAnimDuration 
```

Namespace: **OSjs.Core**
```
[Class]Process
[Class]Application
[Class]Service
[Class]Window
[Class]DialogWindow
[Class]WindowManager 
```

# VFS
Namespace: **OSjs.VFS**

Path: */* OS.js public dir

Path: *osjs:///* OS.js dist dir

Path: *home:///* OS.js user dir

Path: *google-drive:///* Google Drive

```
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
init
destroy
_onMessage
_call
_createDialog
_addWindow
_removeWindow
_getWindow
_getWindowByName
_getWindowsByTag
_getWindows
_getSetting
_setSetting
_getArgument
_setArgument 
```
