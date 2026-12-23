photowright has no 1.0 yet; every release so far added commands or flags. The full record is the [CHANGELOG](https://github.com/m4bwav/photowright/blob/main/CHANGELOG.md). Tagged GitHub releases start at 0.21.0; earlier versions are changelog entries only.

| Version | Date | What came in |
|---|---|---|
| 0.34.0 | 2026-12-22 | `decompose --keep-source`: the source's own pixels in the background layer; option values that start with a minus work on Python 3.13 and older |
| 0.33.3 | 2026-12-21 | A crash of VTracer 0.6 names the upgrade to 1.x |
| 0.33.2 | 2026-12-21 | A note on darktable-mcp; no change to the tool |
| 0.33.1 | 2026-12-21 | `trace` works with VTracer 1.x from pip; `drift` lines the rounds up before it measures |
| 0.33.0 | 2026-12-18 | `pixelart` reads videos |
| 0.32.0 | 2026-12-17 | `photo`: find real photographs in a folder of pictures and move them aside |
| 0.31.1 | 2026-12-17 | `pixelart` takes fewer drawings for pixel art; its `--report` file is valid JSON |
| 0.31.0 | 2026-12-17 | `pixelart`: find pixel art in a folder; `diff --ink`: a revision compare for drawings, scans and documents |
| 0.30.0 | 2026-12-04 | `resize` reads large JPEGs at a reduced size (less memory and time); `--no-draft` turns that off |
| 0.29.0 | 2026-12-03 | `upscale --method realesrgan` through ComfyUI |
| 0.28.0 | 2026-11-29 | `facade`: wall textures in metres from 360 degree panoramas |
| 0.27.0 | 2026-11-20 | `camraw --match`: fit the sliders to a reference picture |
| 0.26.0 | 2026-11-20 | `drift`: how far a chain of edits has moved from the first picture |
| 0.25.2 | 2026-11-18 | The SVG reader accepts percent lengths on `rect` (`width="100%"`), so `vcheck` reads SVGs from lineart-trace and other tracers that write a full-size background |
| 0.25.1 | 2026-11-18 | `decompose` adds a note naming layers hidden under an opaque layer and empty layers |
| 0.25.0 | 2026-11-18 | `decompose`: split an image into RGBA layers (Qwen-Image-Layered, rung 3; own k-means colour split, rung 1) |
| 0.24.0 | 2026-11-18 | `relight --keep-detail SIGMA`: keep the source's detail, take only the lighting |
| 0.23.0 | 2026-11-18 | `relight` by prompt and light direction (IC-Light and Depth Anything V2 Small, rung 3) |
| 0.22.0 | 2026-11-18 | `trace --speckle --blur --stack --no-background --scans`; `export --units mm\|in` with a matching viewBox; SVG arcs read exactly |
| 0.21.0 | 2026-11-18 | PDF, EPS and video frame inputs (`doc.pdf[2]`, `clip.mp4[48]`); `frames` |
| 0.20.0 | 2026-11-18 | `camraw`; HEIC, JXL and camera raw input; `inspect --c2pa-verify` |
| 0.19.0 | 2026-11-18 | `autoalign --model`; `hdrmerge --response recover`; layered TIFF; Content Credentials detection; `lensprofile` |
| 0.18.0 | 2026-11-18 | `hdrmerge`, `hdrtone`, `autoalign`, `lasso`, `vpclone`, `widefix`, `comps`, `assets` |
| 0.17.0 | 2026-11-18 | `caextend`, `shake`, `indexed`, `layerstyle --satin`, `run --upto` |
| 0.16.0 | 2026-11-18 | `gradient`, `pattern`, `layerstyle`, `blendif`, `replacecolor`, `focusarea`, `erase`, `bucket` |
| 0.15.0 | 2026-11-18 | `blurgallery --iris/--path`, `filtergallery`, `paint`, `camove`, `export-layers`, `cropstraighten` |
| 0.14.0 | 2026-11-18 | `variables`, `blurgallery`, `fibers`, `deinterlace`, `ntsc`, more `liquify` modes |
| 0.13.0 | 2026-11-18 | `apply-image`, `fx`, `lensblur`, `liquify`, `filter --kernel`, `canvas --reveal-all` |
| 0.12.0 | 2026-11-18 | `warpfx`, `stylize`, `blurfx`, `tonebrush` |
| 0.11.0 | 2026-11-18 | `grade`, `detail`, `distort`, `pixelate` |
| 0.10.0 | 2026-11-18 | `tone`, `effect`, `canvas` |
| 0.9.0 | 2026-11-18 | `filter`, `color` |
| 0.8.0 | 2026-11-17 | `bridge` to GIMP, Krita, Photopea and Photoshop |
| 0.7.x | 2026-11-17 and 18 | Szeliski proposals; `fill --model qwen-edit`; stack and stitch recipes replay after the job folder moves |
| 0.6.0 | 2026-11-17 | rung 3 routes through a local ComfyUI |
| 0.5.0 | 2026-11-17 | the plugin, its skill and evals |

## Upgrading

Update the plugin with Claude Code's plugin commands, or pull the clone. Recipe files carry `"version": 1` and no release has changed that format. Older versions were not run for this page; upgrades between them were not tested.
