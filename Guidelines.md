<!-- TODO: add picture examples alongside the text -->

When [adding a new icon](https://github.com/numixproject/numix-core/wiki/Contributing#making-icons) to our Circle & Square themes you must meet the following design guidelines. You may be asked to make further changes if your design doesn't fit well with the rest of the theme or otherwise if we think it's possible to improve on the design.

These guidelines do not cover the Shine, uTouch, Hexagon, and Fold themes which are all currently unmaintained. If you wish to begin maintaining one of those themes and want a copy of the guidelines then [let me know](mailto:joshua.h.fogg@gmail.com).


## Basic Anatomy
Each icon is split into four basic components, layered as follows from bottom to top:
* **Base shadow** - the drop shadow of the baseplate which shouldn't be changed.
* **Baseplate** - the main shape on which the symbol is placed.
* **Symbol shadow** - a shadow of the symbol layered below it.
* **Symbol** - the key part of the icon which identifies which app it is for.

### Circle Anatomy
The circle baseplate is a 46px diameter circle located at pixel coordinate (1, 1). The symbol sits central within the circle and the symbol shadow located 1px to the right and 1px down from there.

### Square Anatomy
The square baseplate is a 46px diameter square with 4px rounded corners, located at pixel coordinate (1, 1). The symbol sits 1px higher than central within the square and the symbol shadow located 1px down from there.


## Baseplate
The shape or positioning of the baseplate should be not changed as part of the design process. However you do have to choose a colour which compliments those used in your symbol. This is applied as a linear gradient to the baseplate, varying from the top of the baseplate to the bottom. The top and bottom stop colours can differ only in lightness, with the top being 10L lighter than the bottom colour (this is done by using HSL as the colour mode).


## Symbol
This is the main part of the icon which identifies the app.

### Anatomy
If the symbol is a perfect square (or close to) it should have a 24px diameter. If the symbol is a perfect circle (or close to) it should have a 30px diameter. Other symbols should aim to fall between 26px and 28px in diameter. Some existing icons don't use symbols and instead fill the baseplate; these are discouraged with rare exceptions granted on a case by case basis.

Always check how the icon looks when viewed at 48px & 96px to assess for optical illusions. Often symbols of unusual shape (e.g. triangles) will look off centre and may need adjusted positioning. This also can differ between circle and square so be sure to check both.

### Design
Try and adapt the original icon of the app to the Numix style, rather than coming up with one from scratch. This means the icon stays recognisable but also alleviates the need for too much creative thinking. We make exceptions for this in cases where the original icon is unsuited for adaption and instead ask for an original (but still descriptive of the apps use) design.

Avoid using a symbols that are a single solid shape, instead using multiple shapes of different colours to construct your design. These shapes should form a symbol that's quasi flat when possible. Using an existing Numix icon as a building block to make yours is perfectly acceptable and encouraged for new contributors.

* Don't use strokes. You can use objects that look like strokes, that's OK, but make sure they are paths.
* Align to grid.


## Symbol Shadow
If you're going to use faux shadows in the symbol makes sure the "light source" is on the top left. The shadow should point to the bottom right just like the drop and inset shadow of the base-plate.

The symbol shadow is a duplicate of the symbol background coloured black, made 10% opaque and moved 1px to the right and bottom and of course moved below the symbols. If the symbol shadow consists of more then one object, merge them into one single path.


## Colouring
The Numix theme is known for its use of bright colours 

* Avoid white symbols. Use light (eeeeee for example is a good colour) and if you really have to use plain white symbol tint it with the same colour as the background.
* Colour the symbols in vivid, but not eye jarring colours when they are quasi flat styled.
* Colour the background (base layer) with subtle gradient (top is lighter, bottom is darker) with a colour in the same spectrum of the RGB wheel. Use nice and vivid colours, but don't use eye jarring ones.