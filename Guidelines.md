When [adding a new icon](https://github.com/numixproject/numix-core/blob/master/.github/CONTRIBUTING.md#icons) to a Numix theme you must meet the following design guidelines. You may be asked to make further changes if your design doesn't fit well with the rest of the theme or otherwise if we think it's possible to improve on the design.

## Vibrant Themes

_**Themes:** Circle, Square, Hexagon_

<!-- TODO: Picture examples alongside the text -->
<!-- TODO: GitHub markdown colour previews work -->
<!-- TODO: Write paragraph of use of isometric camera -->

### Basic Anatomy

Each icon is split into four basic components, layered as follows from bottom to top:

* **Base shadow** - the drop shadow of the baseplate which shouldn't be changed.
* **Baseplate** - the main shape on which the symbol is placed.
* **Symbol shadow** - a shadow of the symbol layered below it.
* **Symbol** - the key part of the icon which identifies which app it is for.

#### Circle Anatomy

The circle baseplate is a 46px diameter circle located at pixel coordinate (1, 1). The symbol sits central within the circle and the symbol shadow located 1px to the right and 1px down from there.

#### Square Anatomy

The square baseplate is a 46px diameter square with 4px rounded corners, located at pixel coordinate (1, 1). The symbol sits 1px higher than central within the square and the symbol shadow located 1px down from there.

#### Hexagon Anatomy

Hexagon is currently unmaintained. If you wish to begin maintaining this themes and want a copy of the guidelines then [let us know](mailto:numixproject@gmail.com).

### Baseplate

The shape or positioning of the baseplate should be not changed as part of the design process. However you do have to choose a colour which compliments those used in your symbol. This is applied as a linear gradient to the baseplate, varying from the top of the baseplate to the bottom. The top and bottom stop colours can differ only in lightness, with the top being 10L lighter (4L lighter from Inkscape version 1.0 on) than the bottom colour (achieve this using [HSL](https://en.wikipedia.org/wiki/HSL_and_HSV#Basic_principle) as the colour mode).

### Symbol

This is the main part of the icon which identifies the app.

### Anatomy

If the symbol is a perfect square (or close to) it should have a 24px diameter. If the symbol is a perfect circle (or close to) it should have a 30px diameter. Other symbols should aim to fall between 26px and 28px in diameter. Some existing icons don't use symbols and instead fill the baseplate; these are discouraged with rare exceptions granted on a case by case basis.

Always check how the icon looks when viewed at 48px & 96px to assess for optical illusions. Often symbols of unusual shape (e.g. triangles) will look off centre and may need adjusted positioning. This also can differ between circle and square so be sure to check both.

All straight lines and preferably most other shapes should be aligned to the pixel grid, ensuring they're not blurry when viewed at 48px and 96px. You may want to check if they're still aligned when viewed at other sizes but this is not a requirement.

### Design

Try and adapt the original icon of the app to the Numix style, rather than coming up with one from scratch. This means the icon stays recognisable but also alleviates the need for too much creative thinking. We make exceptions for this in cases where the original icon is unsuited for adaption and instead ask for an original (but still descriptive of the apps use) design.

Avoid using a symbols that are a single solid shape, instead using multiple shapes of different colours to construct your design. These shapes should form a symbol that's quasi flat when possible. At the same time, avoid making the symbol too complicated; Numix icons aren't designed with detail in mind. We do sometimes make an exception, [particularly for game icons](https://github.com/numixproject/numix-core/pull/5145), but you shouldn't be using hundreds upon hundreds of nodes to create the design.

Using an existing Numix icon as a building block to make yours is perfectly acceptable and encouraged for new contributors.

### Shadows

This is then coloured `#000000` and with opacity set to 10%. Don't use the alpha value to achieve opacity. To create the symbol shadow duplicate the entire symbol and then path union to merge these together.

For other shadows within the symbol position them such that the light source would be to the top left for circle and directly above for square. Retain the same 1px move

### Colouring

Numix is known for its use of bright colours. They should be vivid without being harsh, and shouldn't contrast badly. Don't use `#ffffff` if you want white, try `#f9f9f9` which is softer. Similarly don't use `#000000` for black, try `#2d2d2d` instead.

Avoid having a symbol which is simply a plain white shape. If you really have to, tint it with the same colour as the background.

### Big No-Nos

Don't use [strokes](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Fills_and_Strokes) anywhere in your final design. This SVG property is not universally implemented across Linux distributions and in particular can break the appearance of the theme with Qt based applications. Designs which looks like strokes are fine, provided they're implemented as paths.

Don't use [clipping or masking](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Clipping_and_masking) to create any shapes you use. While it might seem an easier way to make shadows (that could be automated even) they're non-standard SVG features. Use will cause breakages across a wide variety of desktops and applications.

## Pastel Themes

_**Themes:** Fold_

Fold is currently unmaintained. If you wish to begin maintaining this themes and want a copy of the guidelines then [let us know](mailto:numixproject@gmail.com).

## Mono Styles

_**Themes:** uTouch, Shine_

Earlier Numix style; its themes are no longer actively supported. If you're submitting a contribution then you do not have to submit icons for these themes. These icons have square baseplates with a coloured background, overlayed with a white transparent effect (diamond lattice for uTouch, cut-through for Shine), and finally an all-white symbol. If you wish to begin maintaining one of those themes and want a copy of the full guidelines then [let us know](mailto:numixproject@gmail.com).