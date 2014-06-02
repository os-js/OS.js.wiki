A brief tutorial on how to add your own themes. This all takes place in the `src/themes` folder

## Create CSS file

OS.js uses LESS for creating stylesheets. Look at the default themes to get the idea. Then run

```
make themes
```

## Create Icon and Sound paths
If you want to use the default sounds and icons, just symlink the folder `default` to `mythemename`.

If you have a set of custom resources, just follow the structure of the directory `default`.

## Make available in WM

In `build.json` `settings -> frontend` (Example): 
```
"WM" : {
  "exec" : "CoreWM",
  "args" : {
    "themes" : [
      {"name": "default", "title": "Default"}, {"name": "mythemename", "title": "My Theme"}
    ],
    "defaults" : {
      "theme": "mythemename"
    }
  }
}
```

Remember to run `make config`