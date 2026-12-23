photowright is a Claude Code plugin for Photoshop-like work on images you already have, and for tracing them to vectors. It is one skill plus a command-line tool, `phw.py`, that needs Python with Pillow and NumPy. Free tools come first and its own code before those. Photoshop is never required.

This wiki describes version 0.34.0. Every command output on these pages was printed by the v0.25.0 tag and came out the same from v0.34.0 on 2026-12-22 (the version number and the seconds aside), run on the test images in `tests/fixtures/` (`dark-photo.jpg`, 320 x 240; `logo.png`, 256 x 256; `poster.psd`, two layers).

## The smallest example

```sh
python scripts/phw.py adjust dark-photo.jpg --exposure 1 -o bright.jpg --recipe edit.json
```

```text
command: adjust
input: dark-photo.jpg
output: bright.jpg
rung: 1
tool: ['NumPy linear light', 'Pillow']
used: [{'op': 'load', 'rung': 1, 'tool': 'Pillow'}, {'op': 'adjust.exposure', 'rung': 1, 'tool': 'NumPy linear light'}, {'op': 'save', 'rung': 1, 'tool': 'Pillow'}]
steps: [{'op': 'adjust.exposure', 'params': {'stops': 1.0}}]
notes: ['no ICC profile: treated as sRGB (R2)']
```

Each result names the tool and the rung that did each step, and `--recipe` adds the step to a JSON file that [`run`](How-Recipes-Work) replays.

## What it is not

Not for critiquing or ranking images (artwright), pixel art and sprites (pixelwright), brand marks made from nothing (brandwright), or generating new images (comfyui-gen). Seam carving is left out on purpose.

## Pages

- [Getting started](Getting-Started): install, the doctor check, the first edit.
- [Commands](Commands): the command groups, common flags, worked transcripts.
- [Command list](Command-List): every command of `phw.py` 0.34.1 with its options, from the tool's own help.
- [How recipes work](How-Recipes-Work): recipe files, replay, history snapshots, batch over a folder.
- [Tracing to vectors](Tracing-to-Vectors): `trace`, `vcheck`, `simplify`, `export` for SVG, PDF, EPS and DXF.
- [Tool rungs](Tool-Rungs): own code, free tools, local models; `--rung-max`; the environment variables.
- [FAQ](FAQ)
- [Versions and upgrading](Versions-and-Upgrading)
- [Development](Development): tests, evals, how the code is laid out.
