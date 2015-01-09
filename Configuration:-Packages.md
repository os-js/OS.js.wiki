You can use the built-in tools to add and remove custom packages

```
# Clone and add to list
./obt repositry clone foobar https://github.com/username/package-repository

# Or if you want to add a custom folder of packages
cp /path/to/packages src/packages/my-repo-name
./obt repositry add my-repo-name

# Then remove with
./obt repository remove foobar

# Or delete entirely with
./obt repository delete foobar

```

Remember to update manifest with `make manifest`. And if you are planning on deploying or creating a dist build: `make packages`

Full list of packages can be found on [this Wiki article](https://github.com/andersevenrud/OS.js-v2/wiki/Package-Repositories)
