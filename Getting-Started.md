New to this? Do these in order, skipping any you already have.

## What you need

1. Python 3.9 or later with Pillow and NumPy. Skip if `python --version` prints 3.9 or later and `python -c "import numpy, PIL"` prints nothing; otherwise see [Install Python](Install-Python). These pages were run on Python 3.14.6, Pillow 12.3.0 and NumPy 2.5.2.
2. Optional, used when present and reported when absent: OpenCV, SciPy, scikit-image, VTracer, Inkscape, GIMP and more. See [Optional tools](Optional-Tools).
3. Optional: a local ComfyUI server for the model routes ([Install ComfyUI](Install-ComfyUI)).
4. The plugin, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install the plugin

```sh
claude plugin marketplace add m4bwav/photowright
claude plugin install photowright@photowright
```
<!-- outputs: skip (plugin install was not run for this wiki; the CLI was run from the v0.25.0 tag) -->

The skill then runs `phw.py` from the plugin's own folder (`<plugin root>/scripts/phw.py`). You can also clone the repository and run `python scripts/phw.py` from the clone; that is how the examples on these pages were run.

## Check what is installed

```sh
python scripts/phw.py --version
```

```text
0.25.0
```

`doctor` lists the Python modules, the programs it found on PATH, and which rung each feature group will use on this machine:

```sh
python scripts/phw.py doctor
```
<!-- outputs: skip (machine-specific; the start of the run is shown below) -->

```text
command: doctor
version: 0.25.0
rung_max: 9
modules:
  python: 3.14.6
  Pillow: 12.3.0
  numpy: 2.5.2
```
<!-- outputs: skip (first lines of a machine-specific report) -->

## Look at an image

```sh
python scripts/phw.py inspect dark-photo.jpg
```

```text
command: inspect
file: dark-photo.jpg
bytes: 3186
rung: 1
tool: ['Pillow']
format: JPEG
mode: RGB
stored_size: [320, 240]
exif_orientation: 1
size: [320, 240]
bit_depth: 8
alpha: False
icc_profile: None
icc_note: none embedded: treated as sRGB
metadata_keys: ['jfif', 'jfif_density', 'jfif_unit', 'jfif_version']
exif_tags: []
gps: False
xmp: False
layers: None
c2pa:
  present: False
```

Add `--json` before the command name (`phw.py --json inspect ...`) for machine-readable output.

## First edit, and output names

```sh
python scripts/phw.py adjust dark-photo.jpg --exposure 1 -o bright.jpg
```

Run it a second time and the existing `bright.jpg` is left alone; the new file gets a number:

```text
command: adjust
input: dark-photo.jpg
output: bright-001.jpg
rung: 1
tool: ['NumPy linear light', 'Pillow']
used: [{'op': 'load', 'rung': 1, 'tool': 'Pillow'}, {'op': 'adjust.exposure', 'rung': 1, 'tool': 'NumPy linear light'}, {'op': 'save', 'rung': 1, 'tool': 'Pillow'}]
steps: [{'op': 'adjust.exposure', 'params': {'stops': 1.0}}]
notes: ['no ICC profile: treated as sRGB (R2)']
```

No command overwrites a file. Next: [Commands](Commands).
