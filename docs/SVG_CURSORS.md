# SVG cursors

KDE Plasma 6.2+ and GNOME 51+ render cursor *SVGs* instead of bitmaps:
they expect a `cursors_scalable/<shape>/metadata.json` tree, where each
shape folder holds SVG frames plus a tiny JSON file listing them with
their hotspot. GNOME's compositor only scans XDG icon dirs
(`~/.local/share/icons`, `/usr/local/share/icons`, `/usr/share/icons`) —
`~/.icons` is never scanned, which is why the SVGs land in the XDG tree
instead of next to the Xcursor pack.

`generate_svg_cursors.py` builds that tree straight from Bibata's SVG
sources:

- one real directory per cursor shape, named by its X11 name, and
- symlinked directories for the CSS cursor names GNOME/Mutter looks up,
  mapped onto the same shapes the Xcursor bitmap theme uses.

The animated `wait`/`left_ptr_watch` cursors keep their 54 frames with a
40ms delay. `nominal_size` is 256 to match Bibata's SVG canvas, so
hotspots and scaling are identical to the bitmap theme's.

If you installed themes before SVG export existed, there's nothing to
undo: `just svg` regenerates the scalable tree without recompiling
anything.

The Xcursor bitmap ladder is:
**16, 20, 24, 28, 32, 40, 48, 56, 64, 72, and 96px**. CI validates that
every generated Xcursor file contains this complete size set. The ladder
extends the pinned Bibata default with 40 and 56px (common intermediate
settings) in place of 22 and 84px (rarely requested), keeping the same
number of sizes and therefore the same build cost and release size.
libXcursor does not interpolate: it picks the closest available image, so
a request for an unshipped size gets the nearest step. Wayland
compositors may scale it instead, which can look slightly soft at some
fractional scaling factors. Windows `.cur` files use a separate 16, 24,
32, 48, 64, and 128px ladder; scalable SVG cursors retain a 256-unit
source canvas.

## Build flow

The Python Linux builder uses the vendored `scripts/bibata_cursor/`
source (no network clone), patches its render config with each theme's
colors, then compiles
and installs to `~/.icons` (Xcursor `cursors/` + Hyprland `hyprcursors/`).
To keep animation-heavy builds fast, the patched renderer rasterizes each
unique source once at 96px with librsvg and produces the smaller Xcursor
sizes by in-process downscaling with Pillow.
`index.theme` is written immediately after each theme installs. The same
SVG sources are recolored into a `cursors_scalable/` tree under
`$XDG_DATA_HOME/icons`.

## Authoring

See [Cursor authoring](AUTHORING.md) for the 256-unit canvas, recolor
slots, hotspot conventions, animation frames, and alias rules.
