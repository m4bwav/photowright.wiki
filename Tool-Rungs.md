photowright picks a tool for each step from a ladder, and every result says which rung ran.

| Rung | What | Examples |
|---|---|---|
| 1 | own code: standard library, Pillow, NumPy | levels, curves, crop, resize in linear light, colour-key cutout, own region tracer, render-back check, DXF writer |
| 2 | free tools, as modules or separate programs | OpenCV (GrabCut, NL-means, stitch), SciPy, scikit-image, psd-tools, VTracer, Inkscape, GIMP, Krita, ffmpeg, Ghostscript, rawpy |
| 3 | open-weight models on a local ComfyUI server | `cutout --model birefnet`, `fill --model lama` or `qwen-edit`, `select --text`, `upscale --method seedvr2`, `relight`, `decompose` |

Photoshop is never required. `bridge FILE --to photopea|photoshop` writes a script only; nothing is run or uploaded. Copyleft tools (GIMP, Inkscape, Potrace) are called as separate programs, never bundled.

## Limit the rung

`--rung-max 1` (or `PHW_RUNG_MAX=1`) hides everything above own code. The same cutout as on [Commands](Commands#remove-a-flat-background), at rung 1, swaps SciPy's flood fill for its own:

```sh
python scripts/phw.py --rung-max 1 cutout logo.png -o rung1.png
```

```text
command: cutout
input: logo.png
output: rung1.png
rung: 1
tool: ['NumPy iterative 4-neighbour fill', 'Pillow', 'colour key + border flood']
used: [{'op': 'load', 'rung': 1, 'tool': 'Pillow'}, {'op': 'flood', 'rung': 1, 'tool': 'NumPy iterative 4-neighbour fill'}, {'op': 'cutout', 'rung': 1, 'tool': 'colour key + border flood'}, {'op': 'save', 'rung': 1, 'tool': 'Pillow'}]
steps: [{'op': 'cutout', 'params': {'method': 'auto'}}]
notes: ['no ICC profile: treated as sRGB (R2)', 'cutout method: key; colour channels unchanged, only alpha set']
```

Some commands have no rung 1 route and refuse: `stitch` needs OpenCV. `select --text` needs the model and has no fallback.

## Falling back

Model routes fall back when the server is down or busy and say so in the notes (`fell back: <reason>`): cutout and fill fall back to rung 1 or 2, `relight` to an own directional light ramp, `decompose` to an own k-means colour split, `upscale` to Lanczos. Qwen-Image-Edit, relight and decompose refuse to queue behind other jobs on a busy server.

The rung 3 routes were not run for this wiki.

## Environment variables

| Variable | Default | Effect |
|---|---|---|
| `PHW_RUNG_MAX` | no limit | same as `--rung-max` |
| `PHW_COMFY_URL` | `http://127.0.0.1:8199` | the ComfyUI server for rung 3 |
| `PHW_COMFY_WAIT` | 1800 | seconds to wait for a ComfyUI job |
| `PHW_COMFY_MAX_AHEAD` | 0 | how many queued jobs a model route will wait behind |
| `PHW_VTRACER` | `vtracer` on PATH | path to the VTracer 1.x program (`trace --backend vtracer1`) |
| `PHW_DOC_DPI` | 150 | render resolution for PDF and EPS inputs (10 to 1200) |
| `PHW_SKIP_GIMP` | unset | tests only: skip the GIMP check |
