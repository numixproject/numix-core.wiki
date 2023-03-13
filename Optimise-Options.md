These are the Inkscape settings to use when saving a file as an optimised SVG, reducing filesize and making it consistent with other icons in repo. These settings have been carefully selected so as not to mess with [librsvg](https://gitlab.gnome.org/GNOME/librsvg) (used by GNOME) and [SVG Tiny](https://dev.w3.org/SVG/profiles/1.2T/publish/index.html) (used by KDE). Pull requests which don't use these settings will not be accepted.

## Options

Number of significant digits for coordinates: **3**

- [x] Shorten colour values
- [ ] Convert CSS attributes to XML attributes
<!-- -->
- [x] Collapse groups
- [ ] Create groups of similar attributes
<!-- -->
- [ ] Keep editor data
- [ ] Keep unreferenced definitions
<!-- -->
- [x] Work around renderer bugs

## SVG Output

### Document Options

- [x] Remove the XML declaration
- [x] Remove metadata
- [x] Remove comments
- [ ] Embed raster images
- [ ] Enable viewboxing

### Pretty-printing

- [x] Format output with line-breaks and indentation

Indentation characters: **space**

Depth of indentation: `1`

- [x] Strip the "xml:space" attribute from the root SVG element

## IDs

- [x] Remove unused IDs
- [ ] Shorten IDs

Prefix shortened IDs with:

- [x] Preserve manually created IDs not ending with digits

Preserve the following IDs:

Preserve IDs starting with: