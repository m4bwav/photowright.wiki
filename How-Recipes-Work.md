Every edit is a step. `--recipe FILE` appends the step to a JSON file and logs the run; `run` replays the file; `batch` replays it over a folder.

## A recipe file

After the two commands on [Commands](Commands#brighten-and-crop) (`adjust dark-photo.jpg --exposure 1 -o bright.jpg --recipe edit.json`, then `crop bright.jpg --aspect 1:1 -o square.jpg --recipe edit.json`), `edit.json` holds:

```json
{
 "version": 1,
 "source": {
  "file": "dark-photo.jpg",
  "sha256": "bca5787a8276203a7f90239c1d059830acd6973fa18c61bb0a5c33e14a4970a4"
 },
 "steps": [
  {
   "op": "adjust.exposure",
   "params": {
    "stops": 1.0
   },
   "mask": null,
   "layer": null,
   "seed": null
  },
  {
   "op": "crop",
   "params": {
    "box": [
     40,
     0,
     280,
     240
    ]
   },
   "mask": null,
   "layer": null,
   "seed": null
  }
 ]
}
```
<!-- outputs: skip (file contents, printed with cat after the verification run) -->

The source stays the first file (`dark-photo.jpg`) even though the crop was run on `bright.jpg`: the steps chain. The source is identified by its SHA-256, and each step has slots for a mask, a layer and a seed. A `log.jsonl` file appears beside the recipe. Recipes come in three kinds: image, mask and layers.

## Replay

```sh
python scripts/phw.py run edit.json -o replay.jpg
```

```text
command: run
recipe: edit.json
output: replay.jpg
steps: 2
replay: first run
rung: 1
tool: ['NumPy linear light', 'NumPy slice', 'Pillow']
notes: ['no ICC profile: treated as sRGB (R2)']
```

`--upto N` replays only the first N steps (0 gives the source back), like a History snapshot. `--ext` picks the output type when `-o` is not given.

## Replay is not always byte-identical to the step-by-step run

The step-by-step run saved a JPEG after the exposure step and cropped that; the replay runs both steps in memory and saves once. `diff` shows the difference:

```sh
python scripts/phw.py diff square.jpg replay.jpg
```

```text
command: diff
a: square.jpg
b: replay.jpg
heatmap: square-diff.png
identical: False
max: 0.0078
mean: 1e-05
psnr_db: 75.04
changed_share: 5e-05
changed_pixels: 3
threshold: 0.0078
bbox: [144, 59, 150, 63]
regions: 3
mean_per_channel:
  R: 1e-05
  G: 1e-05
  B: 1e-05
  A: 0.0
rung: 1
tool: ['NumPy']
heatmap_key: dim grey = unchanged; black-red-yellow-white = larger change (scaled so the largest change is white unless --gain)
```

Three pixels differ by at most 2 of 255. With PNG between steps there is no extra lossy save to account for.

## Batch over a folder

`batch` is a dry run until `--apply`:

```sh
python scripts/phw.py batch edit.json photos
```

```text
command: batch
recipe: edit.json
folder: photos
output_folder: photos-edit
mode: dry run
files: 2
steps: ['adjust.exposure', 'crop']
skipped: []
failed: []
would_write: [{'source': 'a.jpg', 'output': 'a.jpg'}, {'source': 'b.jpg', 'output': 'b.jpg'}]
hint: dry run: nothing written; add --apply to run
```

```sh
python scripts/phw.py batch edit.json photos --apply
```

```text
command: batch
recipe: edit.json
folder: photos
output_folder: photos-edit
mode: apply
files: 2
steps: ['adjust.exposure', 'crop']
skipped: []
failed: []
written: [{'source': 'a.jpg', 'output': 'a.jpg', 'rung': 1, 'tool': ['NumPy linear light', 'NumPy slice', 'Pillow'], 'seconds': 0.041}, {'source': 'b.jpg', 'output': 'b.jpg', 'rung': 1, 'tool': ['NumPy linear light', 'NumPy slice', 'Pillow'], 'seconds': 0.005}]
rung: 1
```

The outputs go to a new folder, `<folder>-<recipe name>` beside the source folder unless `--out` says otherwise; the sources are not touched. `--glob`, `--recursive` and `--ext` narrow the files and change the output type. A fixed crop box applies to every file, so a recipe with a crop suits a folder of images the same size.
