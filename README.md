# dwm

dwm is a dynamic window manager for X. It manages windows in tiled, monocle, and floating layouts. This repository is a patched fork, including enhancements for spacing, layout management, and usability.

## Status

Functional, actively developed custom fork.

## Requirements

- GCC
- GNU Make
- libX11
- libXft
- libXinerama

## Build

To build dwm, run:

```sh
make
```

To install dwm to the system, run:

```sh
make install
```

## Run

dwm can be started by adding `exec dwm` to your `.xinitrc`.

```sh
dwm
```

## Layout

- config.h: settings, keybindings, and rules
- Makefile: build rules
- config.mk: build configuration
- dwm.c: main source code
- drw.c: drawing routines
- util.c: utility functions
- *.diff: applied patches for additional functionality

## Patches

- activetagindicatorbar
- actualfullscreen
- adjacenttag-skipvacant
- alwayscenter
- backlight
- cyclelayouts
- movestack
- pertag
- resizehere
- setborderpx
- tiledmove
- unfloatvisible
- vanitygaps

## License

MIT/X Consortium License.
