As mentioned in the [README](https://github.com/numixproject/numix-core/blob/master/README.md), Numix Core depends on Python 3.x, either [Cairo](https://cairographics.org/) or [Inkscape](https://inkscape.org/) for PNG exports, and [libicns](http://icns.sourceforge.net/) (specifically `png2icns`) for macOS packaging. This page details how to get those installed on various platforms.

## Ubuntu

```sh
# Designing icons and Converting SVGs to PNGs using Inkscape
apt install inkscape
# Converting SVGs to PNGs using Cairo
pip3 install cairosvg pygobject
# Testing dependencies
pip3 install flake8 jsonschema
# macOS packaging dependencies
apt install libicns1 icnsutils
```

## macOS

While building themes using Core is only officially supported on Linux, [@BKrajancic](https://github.com/BKrajancic) has kindly done some testing around running it on macOS too. The dependencies can be installed using [Homebrew
](https://brew.sh/) and [pip](https://github.com/pypa/pip) as follows.

```bash
brew install librsvg
brew install pkg-config
pip3 install pygobject
brew install inkscape
```