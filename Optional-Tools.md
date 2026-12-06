photowright works with Python, Pillow and NumPy alone. Every other tool below is picked up when it is installed and reported by `doctor` when it is not; the [Tool rungs](Tool-Rungs) page says which commands use which. Install only what you need. The Python packages go into the same Python that runs `phw.py`; the programs must be on your PATH (open a new terminal after installing).

## Python packages

One line adds the ones most commands reach for:

```sh
python -m pip install opencv-python scipy scikit-image
```

| Package | Adds | Without it |
|---|---|---|
| `opencv-python` | GrabCut cutout, denoise, heal, warp, stitch, 16-bit TIFF | own code where there is one; `stitch` refuses |
| `scipy` | faster blur and flood fill | own NumPy code |
| `scikit-image` | `trace centreline` | that trace mode refuses |
| `vtracer` | `trace` for logos, icons, line art and photos | `trace pixel` and Inkscape tracing still work |
| `psd-tools` | reading PSD files (writing needs nothing) | PSD read refuses |
| `rawpy` | camera raw files | raw read refuses |
| `pillow-heif` | HEIC and HEIF photos (iPhone) | those files refuse to open |
| `pillow-jxl-plugin` | JPEG XL | those files refuse to open |

Install any of them the same way, for example `python -m pip install vtracer psd-tools`.

## Programs

All optional and free. Links go to each project's own download page, read 2026-12-06; the winget lines are for Windows.

| Program | Adds | Get it |
|---|---|---|
| Inkscape | `export --check`, `trace --backend inkscape` | <https://inkscape.org/release/> or `winget install --id Inkscape.Inkscape --exact` |
| GIMP | `bridge gimp`, the GIMP check | <https://www.gimp.org/downloads/> or `winget install --id GIMP.GIMP.3 --exact` |
| Krita | `bridge krita` runs instead of only writing the script | <https://krita.org/en/download/> |
| ffmpeg | video frames | see musicwright's or artwright's Install-Ffmpeg page, or <https://ffmpeg.org/download.html> |
| Ghostscript | opening EPS and PS files | <https://ghostscript.com/releases/gsdnld.html> |
| Poppler (`pdftoppm`) | opening PDF files | your package manager (`brew install poppler`, `sudo apt install poppler-utils`) |
| Potrace | `trace --backend potrace` | <https://potrace.sourceforge.net/> |
| ExifTool | metadata beyond Pillow's EXIF | <https://exiftool.org/> |
| c2patool | verifying C2PA content credentials | <https://github.com/contentauth/c2pa-rs/releases> |

GIMP, Inkscape and Potrace are GPL programs; photowright calls them as separate programs and never bundles them. Only Inkscape and GIMP 3 were installed on the PC that ran these pages; the other rows are from the official pages and not tested here. GIMP installed per user is found even when it is not on the PATH (`doctor` lists it as `gimp-console (installed)`).

## Check

```sh
python scripts/phw.py doctor
```

Each group shows the rung and tool it will use; tools it could not find are listed under `missing`. On the PC that ran these pages, on 2026-12-06:

```text
missing: ['potrace', 'gimp', 'magick', 'exiftool']
```
