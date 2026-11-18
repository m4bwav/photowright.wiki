`trace` turns a raster into SVG, `vcheck` measures an SVG against its source, `simplify` refits paths, and `export` writes SVG, PDF, EPS or DXF.

## Trace a logo

```sh
python scripts/phw.py trace logo.png --kind logo -o logo.svg
```

```text
command: trace
input: logo.png
output: logo.svg
kind: logo
rung: 2
tool: ['VTracer (MIT) in a subprocess']
used: [{'op': 'trace', 'rung': 2, 'tool': 'VTracer (MIT) in a subprocess'}]
info:
seconds: 0.064
overlap: 0.9978
counts:
  paths: 3
  subpaths: 3
  nodes: 18
  colours: 3
structure:
  open_paths: 0
  stray_points: 0
  self_intersections: 0
  first_crossings: []
bar: 0.97
budget:
  nodes: 112
  paths: 12
  colours: 12
fails: []
pass: True
notes: []
```

Every trace is rendered back and compared with the source: `overlap` is the share of pixels that match, `bar` is the pass mark for the kind, and `budget` caps nodes, paths and colours. `--no-check` skips it.

Kinds: `logo`, `icon`, `line`, `photo`, `pixel`, `centreline`. Backends: `auto` runs VTracer in its own process when the `vtracer` pip module is installed and otherwise the own region tracer; `own`, `potrace`, `inkscape` and `vtracer1` (the VTracer 1.x command line) can be named. The own tracer takes `--speckle A` (drop loops under A px squared), `--blur R` (for halftone prints), `--stack`, `--no-background` and `--scans N` (exactly N brightness steps); these flags force the own tracer.

## Check an SVG

```sh
python scripts/phw.py vcheck logo.svg --source logo.png --kind logo
```

```text
counts:
  paths: 3
  subpaths: 3
  nodes: 18
  colours: 3
structure:
  open_paths: 0
  stray_points: 0
  self_intersections: 0
  first_crossings: []
notes: ['aliased source (3 colours): overlap measured on the render snapped to those colours']
overlap: 0.9978
supersampling: 16
overlap_antialiased: 0.9934
overlap_bar: 0.97
budget:
  nodes: 112
  paths: 12
  colours: 12
fails: []
pass: True
seconds: 0.658
command: vcheck
input: logo.svg
source: logo.png
kind: logo
rung: 1
tool: ['own render-back (winding fill, 16x supersampling)']
```

`vcheck` renders with its own code (rung 1), so it works on any SVG, not only ones `trace` made.

## Export for a laser or vinyl cutter

```sh
python scripts/phw.py export logo.svg --format dxf --units mm --drop ffffff -o logo.dxf
```

```text
command: export
input: logo.svg
output: logo.dxf
format: dxf
counts:
  paths: 2
  subpaths: 2
  nodes: 13
  colours: 2
rung: 1
tool: ['own DXF writer']
notes: ['DXF R12: closed POLYLINE entities only, curves flattened to 0.1 px; stacked colours overlap, so a cutter cuts every layer in full']
dropped_shapes: 1
entities: ['EOF', 'POLYLINE', 'SEQEND', 'VERTEX']
```

`--drop ffffff` left out the white background shape (a white background is not a cut). The DXF is R12 with closed polylines only. Stacked colours overlap, so a cutter cuts each colour's shape in full. `--units mm` on an SVG export writes a viewBox in millimetres. `--check` opens SVG and PDF exports in Inkscape and compares, when Inkscape is installed.

## Not built

Clip paths are reported in the notes, not applied as a boolean, and text is not converted to outlines before DXF (there is no polygon boolean or font outliner in own code).
