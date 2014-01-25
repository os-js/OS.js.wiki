A brief tutorial on how to add your own themes. This all takes place in the `themes` folder

## Create CSS file
Copy `default.css` to `mythemename.css` or use CSS importing:

```css

@import url('default.css');

/* Override styles from default.css here */

```

## Create Icon and Sound paths
If you want to use the default sounds and icons, just symlink the folder `default` to `mythemename`.

If you have a set of custom resources, just follow the structure of the directory `default`.

## Make available in WM
Now you need to edit or create a settings file (there is a Wiki Page on this) and add this:
```javascript
var themes = [{name: 'default', title: 'Default'}, {name: 'mythemename', title: 'My Theme'}];
var defaults = null;
//defaults = {theme: 'mythemename'}; // If you want this as default (for new users)
// In the settings object:
// ...
          WM : {
            exec: 'CoreWM',
            args: {themes: themes, defaults: defaults}
          }
// ...

```