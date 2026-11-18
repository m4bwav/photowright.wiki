`phw.py` has 86 commands in 0.25.0. `python scripts/phw.py -h` lists them all with one line each, and `python scripts/phw.py COMMAND -h` gives a command's flags. This page groups them and shows the common ones run for real.

## Global options

| Option | Effect |
|---|---|
| `--json` | print JSON instead of the indented text form |
| `--rung-max N` | hide tools above rung N (same as `PHW_RUNG_MAX`); see [Tool rungs](Tool-Rungs) |
| `--version` | print the version |

They go before the command name: `phw.py --rung-max 1 cutout logo.png`.

## Flags most edit commands share

| Flag | Effect |
|---|---|
| `-o, --output PATH` | output path; never overwritten, a taken name becomes `name-NNN` |
| `--recipe FILE` | append the step to this recipe JSON and log the run ([How recipes work](How-Recipes-Work)) |
| `--bits 8\|16` | output bit depth (default: as the source) |
| `--mask MASK.png` | on `adjust` and others: the edit applies where the mask is white |

## Command groups

| Group | Commands |
|---|---|
| Look and explain | `doctor`, `inspect`, `explain`, `diff`, `sheet` |
| Adjust and convert | `adjust`, `convert`, `crop`, `resize`, `rotate`, `sharpen`, `denoise`, `tone`, `grade`, `color`, `detail`, `camraw`, `indexed`, `hdrtone`, `hdrmerge` |
| Select and mask | `select`, `mask`, `cutout`, `lasso`, `focusarea`, `replacecolor` |
| Retouch | `heal`, `clone`, `fill`, `remove`, `restore`, `camove`, `caextend`, `vpclone`, `shake`, `erase`, `bucket`, `tonebrush`, `paint` |
| Transform and merge | `warp`, `perspective`, `upscale`, `relight`, `stack`, `stitch`, `autoalign`, `widefix`, `lensprofile`, `liquify`, `distort`, `warpfx`, `canvas`, `cropstraighten` |
| Filters | `filter`, `effect`, `pixelate`, `stylize`, `blurfx`, `blurgallery`, `lensblur`, `fx`, `fibers`, `deinterlace`, `ntsc`, `filtergallery`, `gradient`, `pattern`, `apply-image` |
| Layers and files | `layers`, `decompose`, `open`, `save`, `layerstyle`, `blendif`, `export-layers`, `comps`, `assets`, `variables`, `frames`, `bridge` |
| Vectors | `trace`, `vcheck`, `simplify`, `export` ([Tracing to vectors](Tracing-to-Vectors)) |
| Recipes | `run`, `batch` ([How recipes work](How-Recipes-Work)) |

Inputs can also be `doc.pdf[2]` (a PDF page), `art.eps`, `clip.mp4[48]` (a video frame), HEIC, JXL and camera raw files, when the matching program or module is installed; otherwise the command refuses and prints what to install.

## Brighten and crop

```sh
python scripts/phw.py crop bright.jpg --aspect 1:1 -o square.jpg --recipe edit.json
```

```text
command: crop
input: bright.jpg
output: square.jpg
rung: 1
tool: ['NumPy slice', 'Pillow']
used: [{'op': 'load', 'rung': 1, 'tool': 'Pillow'}, {'op': 'crop', 'rung': 1, 'tool': 'NumPy slice'}, {'op': 'save', 'rung': 1, 'tool': 'Pillow'}]
steps: [{'op': 'crop', 'params': {'box': [40, 0, 280, 240]}}]
notes: ['no ICC profile: treated as sRGB (R2)']
```

`--aspect W:H` takes the largest centred box; the recipe stores the box it chose.

## Remove a flat background

```sh
python scripts/phw.py cutout logo.png --method key -o logo-cut.png
```

```text
command: cutout
input: logo.png
output: logo-cut.png
rung: 2
tool: ['Pillow', 'colour key + border flood', 'scipy.ndimage.label']
used: [{'op': 'load', 'rung': 1, 'tool': 'Pillow'}, {'op': 'flood', 'rung': 2, 'tool': 'scipy.ndimage.label'}, {'op': 'cutout', 'rung': 1, 'tool': 'colour key + border flood'}, {'op': 'save', 'rung': 1, 'tool': 'Pillow'}]
steps: [{'op': 'cutout', 'params': {'method': 'key'}}]
notes: ['no ICC profile: treated as sRGB (R2)', 'cutout method: key; colour channels unchanged, only alpha set']
```

The key colour defaults to the median of the border. `--method grabcut` (OpenCV) suits photos; `--method birefnet` uses a local ComfyUI model and falls back when it cannot run.

## Open a PSD

```sh
python scripts/phw.py open poster.psd
```

```text
command: open
input: poster.psd
size: [256, 256]
layers: [{'name': 'photo', 'kind': 'pixel', 'blend': 'normal', 'opacity': 1.0, 'visible': True, 'clip': False, 'mask': None, 'rect': [0, 0, 320, 240]}, {'name': 'logo', 'kind': 'pixel', 'blend': 'multiply', 'opacity': 0.8, 'visible': True, 'clip': False, 'mask': None, 'rect': [0, 0, 256, 256]}]
count: 2
rung: 2
tool: ['psd-tools']
used: [{'op': 'open psd', 'rung': 2, 'tool': 'psd-tools'}]
notes: []
```

## Before and after

```sh
python scripts/phw.py sheet dark-photo.jpg bright.jpg --labels before,after -o sheet.png
```

```text
command: sheet
inputs: ['dark-photo.jpg', 'bright.jpg']
output: sheet.png
size: [676, 294]
labels: ['before', 'after']
rung: 1
tool: ['Pillow']
```

`diff A B` writes a heatmap and reports how much changed and where; an example is on [How recipes work](How-Recipes-Work).

## Look up a term

```sh
python scripts/phw.py explain screen
```

```text
command: explain
term: screen
rung: 1
tool: ['built-in glossary']
kind: blend mode
formula: B = cb + cs - cb x cs (always lighter)
text: W3C Compositing Level 1 formula on encoded straight colour (R7, R14); cb backdrop, cs source.
source: https://www.w3.org/TR/compositing-1/
```

## Exit codes

Every example on this wiki exited 0. Commands that cannot run a requested tool either fall back and say so in `notes` (`fell back: <reason>`), or refuse with the install hint; `select --text` has no fallback.
