This is a small overview of all the API functions and classes in the public namespace.

## Utils
Namespace: **OSjs.Utils**

### Function: mergeObject()
Merge two objects together

### Function: inArray()
Check if given value is in array

### Function: getCompability()
Get a tuple with supported features in browser.

### Function: dirname()
Return the directory name of given path

### Function: filename()
Return the filename of given path

### Function: HEXtoRGB()
Convert a HEX color string to a RGB tuple

### Function: RGBtoHEX()
Convert a RGB (tuple) to HEX color string

### Function: $()
Get DOM element by Id

### Function: $empty()
Empty the DOM element

### Function: $position()
Return the DOM element position in layout

### Function: $index()
Return the DOM childNode index

### Function: AjaxUpload()
Upload a file with HTTP XHR (Ajax)

### Function: Ajax()
Send a HTTP XHR Request (AJAX)

## Core
Namespace: **OSjs.Core**

### Class: Process
The base class for any Application or Service

### Class: Application
The base class for any Application

### Class: Service
The base class for any Service

### Class: Window
The base class for any Window

### Class: DialogWindow
The base class for any Dialog Window

### Class: WindowManager
The base class for Window Managment. *CoreWM* is the default implementation

## Core Helpers
Namespace: **OSjs.API**

### Function: getHandlerInstance()
Gets the current running Core Handler

### Function: getWMInstance()
Gets the current running Window Manager instance (Default: *CoreWM*)

### Function: getCoreInstance()
Gets the current running Main instance

### Function: getDefaultPath()
Gets the default filesystem path

### Function: getThemeCSS()
Gets the URL to a theme css file

### Function: getResourceURL()
Gets the URL to a resource file

### Function: getThemeResource()
Get a resource that belongs to a theme. Images, Sounds etc.


### Function: getApplicationResource()
Same as ThemeResource only get from an Application package

### Function: call()
Do API call

### Function: error()
Display the default error dialog

### Function: launch()
Launch Application by name and arguments

### Function: open()
Open a file and automatically launch in correct Application. Determined by MIME type.
If more than one application is available a chooser will be displayed.

### Function: playSound()
Plays a sound by name.

## Dialogs

Namespace: **OSjs.Dialogs**

### Class: _StandardDialog
The base class for most of the Dialogs

### Class: File
A file Open/Save dialog.

### Class: FileProgress
A dialog for showing file process (upload, copy, move etc.)

### Class: FileUpload
A dialog for uploading files via HTTP

### Class: FileInfo
A dialog for showing file information and metadata

### Class: ErrorMessage
The default Error Message dialog

### Class: Alert
The default Alert Message dialog (Replaces browser alert())

### Class: Confirm
The default Confirm dialog (Replaces browser confirm())

### Class: Input
The default Input dialog (Replaces browser prompt())

### Class: Color
Color chooser dialog

### Class: Font
Font type and size chooser

### Class: ApplicationChooser
Application launcher dialog

## GUI

Namespace: **OSjs.GUI**

### Function: createDraggable()
Makes a DOM element draggable

### Function: createDroppable()
Makes a DOM element droppable

### Function: getFileIcon()
Get path to a file-icon with path+mime

### Class: GUIElement
The base class for all GUI Classes

### Class:Menu
A context menu implementation

### Class: MenuBar
Menu Bar used in Windows. Makes use of *Menu* Class

### Class: ListView
A list view (tables)

### Class: FileView
Browse files using *ListView* and *IconView* (Using FS API).

### Class: Textarea
Textarea implementation.

### Class: ColorSwatch
Color Picker/Swatch implementation.

### Class: StatusBar
A Status Bar for displaying info.

### Class: Slider
Slider for adjusting a value

### Class: ToolBar
A Tool Bar for adding buttons etc.

### Class: Canvas
Canvas wrapper Class.

### Class: ProgressBar
Display progress in percentage with ProgressBar

### Class: IconView
Icon View

### Class: RichText
A RichText editor style element using iframe

### Class: Tabs
Contains multiple views. Switch with tab-selection

### Class: Select
A normal dropdown box

### Class: Text
A normal text-area

### Class: Checkbox
A normal check-box with label

### Class: Radio
A normal radio-button with label

### Class: Button
A normal button