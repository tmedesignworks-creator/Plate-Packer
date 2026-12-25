# Plate Packer

**One click fills your build plate.** Drop in an STL, pick your printer, press **Fill Plate**, and export a ready-to-slice 3MF.

Slicer auto-arrange packs by bounding box. Plate Packer packs the way a person does: it finds a repeating, nested pattern, tiles it across the plate, then tucks extra parts into the leftover space.

- **Keeps your orientation.** Parts only turn flat on the plate, so the face on the bed and the layer direction stay exactly as you set them in your slicer.
- **Quarter turns plus optional 45° corner fillers.**
- **Support-aware.** It finds overhangs that will get supports and keeps clear space around them. Choose Standard, Tree (much more room, because branches anchor farther out), or None for support-free parts.
- **Kits.** Drop in several parts, set a ratio (e.g. 1:1:1), and it packs complete sets.
- **Private.** Everything runs in your browser. Your files never leave your computer.

Example: a hook bracket on a Bambu H2S plate. Hand-packed: 33. Plate Packer: 35, with clearance kept around the supported hole.

## How to use it

1. In your slicer, lay the part the way you'll print it, then export it as an STL.
2. Open `plate-packer.html` in any modern browser. No install, and it works offline.
3. Drop the STL in, pick your printer (or type a plate size), and press **Fill Plate**.
4. Press **Export 3MF** and open the file in Bambu Studio or OrcaSlicer. If it asks whether to load the file as one object with multiple parts, choose **No**, so every copy stays its own object.

**Advanced** settings: gap between parts, edge margin, support type and clearance, 45° fillers, and complete-kits-only.

## Put it online (free, with GitHub Pages)

1. Create a GitHub account if you don't have one, then make a new **public** repository, e.g. `plate-packer`.
2. Upload `index.html`, `README.md` and `LICENSE` (**Add file → Upload files**, then **Commit**).
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and press **Save**.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/plate-packer/`.

`index.html` and `plate-packer.html` are the same file: one for the website, one to share as a download.

## Known limits (v1.0)

- Kits (mixed parts) pack one part at a time, so they are looser than single-part plates.
- Vertical stacking is not built yet.
- Tested in Chrome. Firefox and Safari should work; if a browser blocks the background worker, packing runs on the page instead and may pause briefly.
- Printer presets are a starting point. Check the plate size for your machine and edit it in the box beside the printer menu.

## Contributing

Bug reports, parts that pack badly, and new printer presets are all welcome: open an issue or a pull request.

MIT licensed. Made by TME Design Works.
