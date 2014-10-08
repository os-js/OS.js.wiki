TODO. I suggest you use developer tools (inspector) in your browser too look at the API for now. The list below is complete, but does not contain any descriptions of any kind yet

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
```

scandir(dir) - Return a list of directory contents
write(file, contents) - Write to a file
read(file) - Get file contents
unlink(file) - Delete a file
copy(src, dest) - Copy a file
move(src, dest) - Move a file
mkdir(dir) - Create a new directory
exists(file) - Check if file exists
fileinfo(file) - Get file information
download(file) - Downloads file
upload(args) - Uploads file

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
