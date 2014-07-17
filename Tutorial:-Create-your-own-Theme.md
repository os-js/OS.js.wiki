A brief tutorial on how to add your own themes. This all takes place in the `src/themes` folder

## Create Manifest file

Contains a brief description of the theme etc.

## Create CSS file

OS.js uses LESS for creating stylesheets. Look at the default themes to get the idea. Then run

## Create Icon and Sound paths
If you want to use the default sounds and icons, just symlink the folder `default` to `mythemename`.

If you have a set of custom resources, just follow the structure of the directory `default`.

## Building

Just run

```
make themes manifest
```
