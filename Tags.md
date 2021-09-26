Icon tags are a property located in [data.json](https://github.com/numixproject/numix-core/blob/master/data.json) used to relate similar icons together. This could be for related apps' icons (e.g. those in the Microsoft Office suite) or icons which use the same design element (e.g. `world-baseplate`). The idea is to make it less likely that related icons won't become out of sync design wise.

## Usage

Numix Core comes with a [script](https://github.com/numixproject/numix-core/blob/master/icons/tags.py) for collecting all the icons that use the same tag together. To use simply run


```sh
tags.py --tag $TAG
```

will copy all the icons tagged `$TAG` into a directory called `tag.$TAG` where they can be modified and copied back into there associated theme folders. Running with 

```sh
tags.py --clean
```

## Available Tags

When adding a new tag make sure to name it using underscores for spaces and to add it to the table below of all available tags.

`$TAG`             | Example           | Description
:----------------: | :---------------: | :----------
`world_baseplate` | [world-baseplate] | A detailed world map often used by browsers and map software. This design is being [phased out](https://github.com/numixproject/numix-core/issues/5153) due to its complexity.

[world-baseplate]: https://github.com/numixproject/numix-core/blob/master/icons/circle/48/web-browser.svg