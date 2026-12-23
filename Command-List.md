<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `phw.py` 0.34.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`doctor`](#doctor) | what is installed and which rung each feature uses |
| [`explain`](#explain) | explain a term, blend mode or tool |
| [`inspect`](#inspect) | size, mode, profile, bit depth, alpha, orientation, metadata, layers |
| [`convert`](#convert) | format, bit depth, profile and metadata |
| [`adjust`](#adjust) | levels, curves, exposure, white balance, hue/sat, LUT, b&w |
| [`crop`](#crop) | crop by box, rect or aspect |
| [`resize`](#resize) | resize in linear light (Lanczos) |
| [`rotate`](#rotate) | rotate (degrees counter-clockwise), straighten, flip |
| [`sharpen`](#sharpen) | unsharp mask |
| [`denoise`](#denoise) | denoise: OpenCV NL-means (rung 2), Lab bilateral or median (rung 1) |
| [`select`](#select) | make an 8-bit mask from an image: text (rung 3), colour, luma, edge, flood, shapes |
| [`mask`](#mask) | edit a mask: grow, shrink, feather, invert, add/subtract/intersect, shapes |
| [`cutout`](#cutout) | remove the background: GrabCut (rung 2) or colour key (rung 1) |
| [`layers`](#layers) | composite a layer recipe (blend modes, masks, clipping, groups, text, shapes, drop shadow, stroke) to an image, .psd or .ora |
| [`decompose`](#decompose) | split an image into RGBA layers: Qwen-Image-Layered via ComfyUI (rung 3), own k-means colour split (rung 1); writes .psd, .ora or PNG layers |
| [`open`](#open) | read a layered file (.psd, .ora, layered .tif, layers recipe): tree, extract, GIMP check |
| [`save`](#save) | write a layered file: .psd/.ora/.tif/.json recipe in, .psd/.ora/.tif (layered)/.png out |
| [`heal`](#heal) | spot heal: texture from nearby, colour from the border (Poisson) |
| [`clone`](#clone) | clone stamp: copy from an offset into the region, optional Poisson blend |
| [`fill`](#fill) | content-aware fill of a region |
| [`remove`](#remove) | remove an object: region grown 2 px, then content-aware fill |
| [`restore`](#restore) | red eye, dust and scratches, old-photo pass |
| [`warp`](#warp) | mesh warp: move control points of a grid |
| [`perspective`](#perspective) | 4-point perspective (homography) or keystone correction |
| [`upscale`](#upscale) | upscale: Lanczos in linear light (rung 1); SeedVR2 via ComfyUI (rung 3, falls back to Lanczos) |
| [`relight`](#relight) | relight by prompt and light direction: IC-Light + Depth Anything V2 Small via ComfyUI (rung 3); falls back to an own directional ramp (rung 1) |
| [`stack`](#stack) | exposure fusion (Mertens) or focus stack of aligned images |
| [`stitch`](#stitch) | panorama stitch (OpenCV, rung 2; rung 1 refuses) |
| [`vcheck`](#vcheck) | vector bars: render-back overlap, node/path/colour budgets, structure |
| [`simplify`](#simplify) | path simplification: refit curves (default) or RDP polylines |
| [`export`](#export) | SVG (plain subset), PDF, EPS or DXF R12 from an SVG |
| [`trace`](#trace) | raster to vector SVG: --kind logo\|icon\|line\|photo\|pixel\|centreline |
| [`batch`](#batch) | a recipe over a folder: dry run unless --apply; never overwrites |
| [`sheet`](#sheet) | images side by side with labels (before/after, variations) |
| [`diff`](#diff) | what changed between two images and where: heatmap + stats |
| [`drift`](#drift) | score an edit chain against round 0: move, colour, sharpness, PSNR, SSIM, restart flag |
| [`bridge`](#bridge) | hand a file to GIMP or Krita (run and compare) or Photopea/Photoshop (script only) |
| [`filter`](#filter) | blur (gaussian, box, motion), high pass, maximum/minimum, offset (rung 1) |
| [`color`](#color) | invert, posterize, threshold, solarize, channel mixer, gradient map (rung 1) |
| [`tone`](#tone) | auto tone/contrast/color, vibrance, shadows/highlights, match color (rung 1) |
| [`effect`](#effect) | add noise, emboss, find edges (rung 1) |
| [`canvas`](#canvas) | canvas size around an anchor, trim borders (rung 1) |
| [`grade`](#grade) | brightness/contrast, color balance, photo filter, selective color, desaturate (rung 1) |
| [`detail`](#detail) | dehaze, clarity, smart sharpen, frequency separation (rung 1) |
| [`distort`](#distort) | pinch, twirl, polar coordinates, skew (rung 1) |
| [`pixelate`](#pixelate) | mosaic (rung 1) |
| [`warpfx`](#warpfx) | wave/ripple, spherize, zigzag, lens correction (rung 1) |
| [`stylize`](#stylize) | crystallize, color halftone, trace contour, diffuse, wind, oil paint, clouds (rung 1) |
| [`blurfx`](#blurfx) | radial (spin, zoom) and surface blur (rung 1) |
| [`tonebrush`](#tonebrush) | dodge, burn, sponge over a mask (rung 1) |
| [`apply-image`](#apply-image) | Apply Image / Calculations: blend a source channel (rung 1) |
| [`fx`](#fx) | texture, pointillize, extrude, tiles, lens flare, lighting effects (rung 1) |
| [`lensblur`](#lensblur) | lens blur (disc/hexagon bokeh, highlight boost), shape blur (rung 1) |
| [`liquify`](#liquify) | forward-warp push along a stroke (rung 1) |
| [`blurgallery`](#blurgallery) | Blur Gallery: tilt-shift, iris, path, field blur (rung 1) |
| [`fibers`](#fibers) | Render Fibers: seeded vertical fibres between --fg and --bg (rung 1) |
| [`deinterlace`](#deinterlace) | De-Interlace: drop a field, refill by dup or interp (rung 1) |
| [`ntsc`](#ntsc) | NTSC Colors: limit YIQ chroma to broadcast composite range (rung 1) |
| [`variables`](#variables) | data-driven graphics: a layers recipe once per CSV row (text, image and colour layers replaced by column) |
| [`filtergallery`](#filtergallery) | Filter Gallery: chain phw edit commands, preview sheet (rung 1) |
| [`paint`](#paint) | Blur, Sharpen, Smudge brushes along a stroke (rung 1) |
| [`camove`](#camove) | Content-Aware Move: move a rect, fill where it was (rung 1) |
| [`export-layers`](#export-layers) | Export Layers / Artboards to Files: one PNG per layer or top group |
| [`cropstraighten`](#cropstraighten) | Crop and Straighten Photos: each photo on a scan, upright |
| [`gradient`](#gradient) | Gradient tool: linear/radial/angle/reflected/diamond (rung 1) |
| [`pattern`](#pattern) | Pattern fill: repeat a tile over the image (rung 1) |
| [`layerstyle`](#layerstyle) | Layer styles: overlays, inner shadow/glow, outer glow, bevel (rung 1) |
| [`blendif`](#blendif) | Blend If: top layer over the image by tone ranges (rung 1) |
| [`replacecolor`](#replacecolor) | Replace Color: select by colour, shift hue/sat/lightness (rung 1) |
| [`erase`](#erase) | Eraser along a stroke or Magic Eraser by tolerance (rung 1) |
| [`bucket`](#bucket) | Paint Bucket: flood fill by tolerance (rung 1) |
| [`focusarea`](#focusarea) | Focus Area select: mask of the in-focus parts (rung 1) |
| [`caextend`](#caextend) | Content-Aware Extend: copy a rect, blend it in at an offset (rung 1) |
| [`shake`](#shake) | Shake Reduction: undo a straight camera-shake blur (rung 1) |
| [`indexed`](#indexed) | Indexed Color: palette PNG/GIF with a dither choice (rung 1) |
| [`hdrtone`](#hdrtone) | HDR Toning: Reinhard tone map with optional local detail (rung 1) |
| [`vpclone`](#vpclone) | Vanishing Point: clone a quad onto another quad of the same plane (rung 1) |
| [`widefix`](#widefix) | Adaptive Wide Angle: fisheye to rectilinear, straight lines straight (rung 1) |
| [`hdrmerge`](#hdrmerge) | Merge to HDR: Debevec radiance from brackets, tone mapped (rung 1) |
| [`autoalign`](#autoalign) | Auto-Align Layers: translate each image onto the first (rung 1) |
| [`lasso`](#lasso) | Magnetic Lasso: edge-snapping path through anchors to a mask (rung 1) |
| [`comps`](#comps) | Layer Comps: one flattened PNG per named set of layer overrides (rung 1) |
| [`assets`](#assets) | Generator image assets: export layers named like files (rung 1) |
| [`lensprofile`](#lensprofile) | Lens profile correction from a lensfun database you have (distortion, vignetting; rung 1 code) |
| [`camraw`](#camraw) | Camera Raw Basic panel in one step: temp, tint, exposure, contrast, highlights, shadows, whites, blacks, texture, clarity, dehaze, vibrance, saturation |
| [`frames`](#frames) | video to numbered PNG frames (video layers as a folder), via ffmpeg |
| [`facade`](#facade) | metric fronto-parallel wall texture from equirectangular panoramas (rung 1) |
| [`pixelart`](#pixelart) | detect pixel art (upscaled or 1x, still or animated); optionally move hits to a folder |
| [`photo`](#photo) | find real photographs (vs art, renders, graphics); optionally move them |
| [`run`](#run) | replay a recipe.json (image, mask or layers kind) |

## Options for every command

```text
usage: phw.py [-h] [--json] [--rung-max RUNG_MAX] [--version]
              {doctor,explain,inspect,convert,adjust,crop,resize,rotate,sharpen,denoise,select,mask,cutout,layers,decompose,open,save,heal,clone,fill,remove,restore,warp,perspective,upscale,relight,stack,stitch,vcheck,simplify,export,trace,batch,sheet,diff,drift,bridge,filter,color,tone,effect,canvas,grade,detail,distort,pixelate,warpfx,stylize,blurfx,tonebrush,apply-image,fx,lensblur,liquify,blurgallery,fibers,deinterlace,ntsc,variables,filtergallery,paint,camove,export-layers,cropstraighten,gradient,pattern,layerstyle,blendif,replacecolor,erase,bucket,focusarea,caextend,shake,indexed,hdrtone,vpclone,widefix,hdrmerge,autoalign,lasso,comps,assets,lensprofile,camraw,frames,facade,pixelart,photo,run} ...

photowright: image edits as replayable steps

positional arguments:
  {doctor,explain,inspect,convert,adjust,crop,resize,rotate,sharpen,denoise,select,mask,cutout,layers,decompose,open,save,heal,clone,fill,remove,restore,warp,perspective,upscale,relight,stack,stitch,vcheck,simplify,export,trace,batch,sheet,diff,drift,bridge,filter,color,tone,effect,canvas,grade,detail,distort,pixelate,warpfx,stylize,blurfx,tonebrush,apply-image,fx,lensblur,liquify,blurgallery,fibers,deinterlace,ntsc,variables,filtergallery,paint,camove,export-layers,cropstraighten,gradient,pattern,layerstyle,blendif,replacecolor,erase,bucket,focusarea,caextend,shake,indexed,hdrtone,vpclone,widefix,hdrmerge,autoalign,lasso,comps,assets,lensprofile,camraw,frames,facade,pixelart,photo,run}
    doctor              what is installed and which rung each feature uses
    explain             explain a term, blend mode or tool
    inspect             size, mode, profile, bit depth, alpha, orientation, metadata, layers
    convert             format, bit depth, profile and metadata
    adjust              levels, curves, exposure, white balance, hue/sat, LUT, b&w
    crop                crop by box, rect or aspect
    resize              resize in linear light (Lanczos)
    rotate              rotate (degrees counter-clockwise), straighten, flip
    sharpen             unsharp mask
    denoise             denoise: OpenCV NL-means (rung 2), Lab bilateral or median (rung 1)
    select              make an 8-bit mask from an image: text (rung 3), colour, luma, edge,
                        flood, shapes
    mask                edit a mask: grow, shrink, feather, invert, add/subtract/intersect, shapes
    cutout              remove the background: GrabCut (rung 2) or colour key (rung 1)
    layers              composite a layer recipe (blend modes, masks, clipping, groups, text,
                        shapes, drop shadow, stroke) to an image, .psd or .ora
    decompose           split an image into RGBA layers: Qwen-Image-Layered via ComfyUI (rung 3),
                        own k-means colour split (rung 1); writes .psd, .ora or PNG layers
    open                read a layered file (.psd, .ora, layered .tif, layers recipe): tree,
                        extract, GIMP check
    save                write a layered file: .psd/.ora/.tif/.json recipe in, .psd/.ora/.tif
                        (layered)/.png out
    heal                spot heal: texture from nearby, colour from the border (Poisson)
    clone               clone stamp: copy from an offset into the region, optional Poisson blend
    fill                content-aware fill of a region
    remove              remove an object: region grown 2 px, then content-aware fill
    restore             red eye, dust and scratches, old-photo pass
    warp                mesh warp: move control points of a grid
    perspective         4-point perspective (homography) or keystone correction
    upscale             upscale: Lanczos in linear light (rung 1); SeedVR2 via ComfyUI (rung 3,
                        falls back to Lanczos)
    relight             relight by prompt and light direction: IC-Light + Depth Anything V2 Small
                        via ComfyUI (rung 3); falls back to an own directional ramp (rung 1)
    stack               exposure fusion (Mertens) or focus stack of aligned images
    stitch              panorama stitch (OpenCV, rung 2; rung 1 refuses)
    vcheck              vector bars: render-back overlap, node/path/colour budgets, structure
    simplify            path simplification: refit curves (default) or RDP polylines
    export              SVG (plain subset), PDF, EPS or DXF R12 from an SVG
    trace               raster to vector SVG: --kind logo|icon|line|photo|pixel|centreline
    batch               a recipe over a folder: dry run unless --apply; never overwrites
    sheet               images side by side with labels (before/after, variations)
    diff                what changed between two images and where: heatmap + stats
    drift               score an edit chain against round 0: move, colour, sharpness, PSNR, SSIM,
                        restart flag
    bridge              hand a file to GIMP or Krita (run and compare) or Photopea/Photoshop
                        (script only)
    filter              blur (gaussian, box, motion), high pass, maximum/minimum, offset (rung 1)
    color               invert, posterize, threshold, solarize, channel mixer, gradient map (rung
                        1)
    tone                auto tone/contrast/color, vibrance, shadows/highlights, match color (rung
                        1)
    effect              add noise, emboss, find edges (rung 1)
    canvas              canvas size around an anchor, trim borders (rung 1)
    grade               brightness/contrast, color balance, photo filter, selective color,
                        desaturate (rung 1)
    detail              dehaze, clarity, smart sharpen, frequency separation (rung 1)
    distort             pinch, twirl, polar coordinates, skew (rung 1)
    pixelate            mosaic (rung 1)
    warpfx              wave/ripple, spherize, zigzag, lens correction (rung 1)
    stylize             crystallize, color halftone, trace contour, diffuse, wind, oil paint,
                        clouds (rung 1)
    blurfx              radial (spin, zoom) and surface blur (rung 1)
    tonebrush           dodge, burn, sponge over a mask (rung 1)
    apply-image         Apply Image / Calculations: blend a source channel (rung 1)
    fx                  texture, pointillize, extrude, tiles, lens flare, lighting effects (rung
                        1)
    lensblur            lens blur (disc/hexagon bokeh, highlight boost), shape blur (rung 1)
    liquify             forward-warp push along a stroke (rung 1)
    blurgallery         Blur Gallery: tilt-shift, iris, path, field blur (rung 1)
    fibers              Render Fibers: seeded vertical fibres between --fg and --bg (rung 1)
    deinterlace         De-Interlace: drop a field, refill by dup or interp (rung 1)
    ntsc                NTSC Colors: limit YIQ chroma to broadcast composite range (rung 1)
    variables           data-driven graphics: a layers recipe once per CSV row (text, image and
                        colour layers replaced by column)
    filtergallery       Filter Gallery: chain phw edit commands, preview sheet (rung 1)
    paint               Blur, Sharpen, Smudge brushes along a stroke (rung 1)
    camove              Content-Aware Move: move a rect, fill where it was (rung 1)
    export-layers       Export Layers / Artboards to Files: one PNG per layer or top group
    cropstraighten      Crop and Straighten Photos: each photo on a scan, upright
    gradient            Gradient tool: linear/radial/angle/reflected/diamond (rung 1)
    pattern             Pattern fill: repeat a tile over the image (rung 1)
    layerstyle          Layer styles: overlays, inner shadow/glow, outer glow, bevel (rung 1)
    blendif             Blend If: top layer over the image by tone ranges (rung 1)
    replacecolor        Replace Color: select by colour, shift hue/sat/lightness (rung 1)
    erase               Eraser along a stroke or Magic Eraser by tolerance (rung 1)
    bucket              Paint Bucket: flood fill by tolerance (rung 1)
    focusarea           Focus Area select: mask of the in-focus parts (rung 1)
    caextend            Content-Aware Extend: copy a rect, blend it in at an offset (rung 1)
    shake               Shake Reduction: undo a straight camera-shake blur (rung 1)
    indexed             Indexed Color: palette PNG/GIF with a dither choice (rung 1)
    hdrtone             HDR Toning: Reinhard tone map with optional local detail (rung 1)
    vpclone             Vanishing Point: clone a quad onto another quad of the same plane (rung 1)
    widefix             Adaptive Wide Angle: fisheye to rectilinear, straight lines straight (rung
                        1)
    hdrmerge            Merge to HDR: Debevec radiance from brackets, tone mapped (rung 1)
    autoalign           Auto-Align Layers: translate each image onto the first (rung 1)
    lasso               Magnetic Lasso: edge-snapping path through anchors to a mask (rung 1)
    comps               Layer Comps: one flattened PNG per named set of layer overrides (rung 1)
    assets              Generator image assets: export layers named like files (rung 1)
    lensprofile         Lens profile correction from a lensfun database you have (distortion,
                        vignetting; rung 1 code)
    camraw              Camera Raw Basic panel in one step: temp, tint, exposure, contrast,
                        highlights, shadows, whites, blacks, texture, clarity, dehaze, vibrance,
                        saturation
    frames              video to numbered PNG frames (video layers as a folder), via ffmpeg
    facade              metric fronto-parallel wall texture from equirectangular panoramas (rung
                        1)
    pixelart            detect pixel art (upscaled or 1x, still or animated); optionally move hits
                        to a folder
    photo               find real photographs (vs art, renders, graphics); optionally move them
    run                 replay a recipe.json (image, mask or layers kind)

options:
  -h, --help            show this help message and exit
  --json                print JSON
  --rung-max RUNG_MAX   hide tools above this rung (same as PHW_RUNG_MAX)
  --version             show program's version number and exit
```

## doctor

What is installed and which rung each feature uses

<details><summary>Usage and options</summary>

```text
usage: phw.py doctor [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## explain

Explain a term, blend mode or tool

<details><summary>Usage and options</summary>

```text
usage: phw.py explain [-h] term [term ...]

positional arguments:
  term

options:
  -h, --help  show this help message and exit
```

</details>

## inspect

Size, mode, profile, bit depth, alpha, orientation, metadata, layers

<details><summary>Usage and options</summary>

```text
usage: phw.py inspect [-h] [--c2pa-verify] input

positional arguments:
  input

options:
  -h, --help     show this help message and exit
  --c2pa-verify  also validate Content Credentials with c2patool (rung 2)
```

</details>

## convert

Format, bit depth, profile and metadata

<details><summary>Usage and options</summary>

```text
usage: phw.py convert [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--format FORMAT]
                      [--profile {keep,strip,srgb}] [--intent INTENT] [--metadata {keep,strip}]
                      [--strip-gps] [--quality QUALITY]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --format FORMAT       png, jpg, webp, tif ... (default: from -o or source)
  --profile {keep,strip,srgb}
  --intent INTENT       rendering intent 0-3 (default perceptual)
  --metadata {keep,strip}
  --strip-gps
  --quality QUALITY
```

</details>

## adjust

Levels, curves, exposure, white balance, hue/sat, LUT, b&w

<details><summary>Usage and options</summary>

```text
usage: phw.py adjust [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--exposure EXPOSURE]
                     [--levels LEVELS] [--curves CURVES] [--channel {rgb,r,g,b}]
                     [--on {luminance,channels}] [--equalize [EQUALIZE]] [--tiles TILES] [--wb WB]
                     [--wb-gray WB_GRAY] [--hue HUE] [--saturation SATURATION]
                     [--lightness LIGHTNESS] [--lut LUT] [--bw [BW]] [--mask MASK]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --exposure EXPOSURE   stops, in linear light
  --levels LEVELS       in_black,in_white[,gamma[,out_black,out_white]] (0..1)
  --curves CURVES       points 'x,y x,y ...' in 0..1
  --channel {rgb,r,g,b}
  --on {luminance,channels}
                        levels, curves and equalize act on luma (keeps colour, default) or on each
                        channel
  --equalize [EQUALIZE]
                        histogram equalisation, strength 0..1 (default 1)
  --tiles TILES         equalize per tile on an N x N grid, curves interpolated (0 = global)
  --wb WB               linear gains r,g,b
  --wb-gray WB_GRAY     x,y of a pixel that should be neutral
  --hue HUE             degrees
  --saturation SATURATION
                        factor (1 = unchanged)
  --lightness LIGHTNESS
                        -1..1
  --lut LUT             .cube file
  --bw [BW]             black and white channel mix r,g,b (default luminance)
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## crop

Crop by box, rect or aspect

<details><summary>Usage and options</summary>

```text
usage: phw.py crop [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--box BOX] [--rect RECT]
                   [--aspect ASPECT]
                   input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --box BOX            left,top,right,bottom
  --rect RECT          x,y,width,height
  --aspect ASPECT      W:H, centred, largest
```

</details>

## resize

Resize in linear light (Lanczos)

<details><summary>Usage and options</summary>

```text
usage: phw.py resize [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--width WIDTH]
                     [--height HEIGHT] [--scale SCALE]
                     [--filter {lanczos,bicubic,bilinear,box,nearest}] [--no-draft]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --width WIDTH
  --height HEIGHT
  --scale SCALE
  --filter {lanczos,bicubic,bilinear,box,nearest}
  --no-draft            decode JPEGs at full size even when the output is half the source or
                        smaller
```

</details>

## rotate

Rotate (degrees counter-clockwise), straighten, flip

<details><summary>Usage and options</summary>

```text
usage: phw.py rotate [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--angle ANGLE]
                     [--straighten] [--no-expand] [--flip {h,v}] [--fill FILL]
                     input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --angle ANGLE
  --straighten         crop to the largest rectangle with no empty corners
  --no-expand
  --flip {h,v}
  --fill FILL          corner fill r,g,b 0..1 for images without alpha
```

</details>

## sharpen

Unsharp mask

<details><summary>Usage and options</summary>

```text
usage: phw.py sharpen [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--amount AMOUNT]
                      [--radius RADIUS] [--threshold THRESHOLD] [--space {linear,encoded}]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --amount AMOUNT
  --radius RADIUS       Gaussian sigma in pixels
  --threshold THRESHOLD
  --space {linear,encoded}
```

</details>

## denoise

Denoise: OpenCV NL-means (rung 2), Lab bilateral or median (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py denoise [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                      [--method {auto,nlmeans,bilateral,median}] [--sigma-space SIGMA_SPACE]
                      [--sigma-color SIGMA_COLOR] [--strength STRENGTH] [--radius RADIUS]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --method {auto,nlmeans,bilateral,median}
  --sigma-space SIGMA_SPACE
                        bilateral spatial sigma in px
  --sigma-color SIGMA_COLOR
                        bilateral colour sigma in Lab Delta E
  --strength STRENGTH   NL-means h
  --radius RADIUS       median radius
```

</details>

## select

Make an 8-bit mask from an image: text (rung 3), colour, luma, edge, flood, shapes

<details><summary>Usage and options</summary>

```text
usage: phw.py select [-h] [--text TEXT] [--seed SEED] [--color COLOR] [--pick PICK] [--luma LUMA]
                     [--edge EDGE] [--flood FLOOD] [--tol TOL] [--soft SOFT] [--rect RECT]
                     [--ellipse ELLIPSE] [--polygon POLYGON] [--antialias ANTIALIAS]
                     [--combine {add,subtract,intersect}] [--add ADD] [--subtract SUBTRACT]
                     [--intersect INTERSECT] [--grow GROW] [--shrink SHRINK] [--feather FEATHER]
                     [--invert] [-o OUTPUT] [--recipe RECIPE]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  --text TEXT           select what this phrase names (rung 3: Florence-2 boxes into SAM 2.1 via
                        ComfyUI)
  --seed SEED           seed for --text (recorded in the recipe)
  --color COLOR         r,g,b 0..1: colour range (Lab distance)
  --pick PICK           x,y: colour range around this pixel's colour
  --luma LUMA           lo,hi 0..1: luminance range
  --edge EDGE           Sobel edge threshold (1 = full black-white step)
  --flood FLOOD         x,y: magic wand from this seed (4-connected)
  --tol TOL             colour tolerance in Lab Delta E (default 10)
  --soft SOFT           soft ramp width past the tolerance
  --rect RECT           x,y,w,h
  --ellipse ELLIPSE     x,y,w,h bounding box
  --polygon POLYGON     'x,y x,y x,y ...'
  --antialias ANTIALIAS
                        supersampling for shapes (1 = hard edge)
  --combine {add,subtract,intersect}
                        how later selections combine with the first (default add)
  --add ADD             union with this mask PNG
  --subtract SUBTRACT   remove this mask PNG
  --intersect INTERSECT
                        keep only the overlap with this mask PNG
  --grow GROW           dilate by N px (disc)
  --shrink SHRINK       erode by N px (disc)
  --feather FEATHER     Gaussian sigma in px
  --invert
  -o, --output OUTPUT   mask PNG (never overwritten)
  --recipe RECIPE       append the steps to this mask recipe.json
```

</details>

## mask

Edit a mask: grow, shrink, feather, invert, add/subtract/intersect, shapes

<details><summary>Usage and options</summary>

```text
usage: phw.py mask [-h] [--size SIZE] [--rect RECT] [--ellipse ELLIPSE] [--polygon POLYGON]
                   [--antialias ANTIALIAS] [--combine {add,subtract,intersect}] [--add ADD]
                   [--subtract SUBTRACT] [--intersect INTERSECT] [--grow GROW] [--shrink SHRINK]
                   [--feather FEATHER] [--invert] [-o OUTPUT] [--recipe RECIPE]
                   [input]

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  --size SIZE           W,H for a new empty mask
  --rect RECT           x,y,w,h
  --ellipse ELLIPSE     x,y,w,h bounding box
  --polygon POLYGON     'x,y x,y x,y ...'
  --antialias ANTIALIAS
                        supersampling for shapes (1 = hard edge)
  --combine {add,subtract,intersect}
                        how later selections combine with the first (default add)
  --add ADD             union with this mask PNG
  --subtract SUBTRACT   remove this mask PNG
  --intersect INTERSECT
                        keep only the overlap with this mask PNG
  --grow GROW           dilate by N px (disc)
  --shrink SHRINK       erode by N px (disc)
  --feather FEATHER     Gaussian sigma in px
  --invert
  -o, --output OUTPUT   mask PNG (never overwritten)
  --recipe RECIPE       append the steps to this mask recipe.json
```

</details>

## cutout

Remove the background: GrabCut (rung 2) or colour key (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py cutout [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                     [--method {auto,grabcut,key,birefnet}] [--rect RECT] [--key KEY] [--tol TOL]
                     [--iterations ITERATIONS] [--shrink SHRINK] [--feather FEATHER]
                     [--mask-out MASK_OUT]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --method, --model {auto,grabcut,key,birefnet}
                        birefnet: rung 3 via the local ComfyUI, falls back to auto when it cannot
                        run
  --rect RECT           x,y,w,h around the subject (GrabCut; default 4% inset)
  --key KEY             r,g,b background colour for --method key (default: border median)
  --tol TOL             key tolerance, Lab Delta E (default 12)
  --iterations ITERATIONS
                        GrabCut iterations (default 5)
  --shrink SHRINK       erode the subject mask by N px
  --feather FEATHER     Gaussian sigma for the edge
  --mask-out MASK_OUT   also write the subject mask PNG here
```

</details>

## layers

Composite a layer recipe (blend modes, masks, clipping, groups, text, shapes, drop shadow, stroke) to an image, .psd or .ora

<details><summary>Usage and options</summary>

```text
usage: phw.py layers [-h] [-o OUTPUT] [--ext EXT] [--bits {8,16}] recipe_file

positional arguments:
  recipe_file

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output .png/.jpg/.tif/.psd/.ora (never overwritten)
  --ext EXT            output extension when -o is not given (default .png)
  --bits {8,16}
```

</details>

## decompose

Split an image into RGBA layers: Qwen-Image-Layered via ComfyUI (rung 3), own k-means colour split (rung 1); writes .psd, .ora or PNG layers

<details><summary>Usage and options</summary>

```text
usage: phw.py decompose [-h] -o OUTPUT [--layers LAYERS] [--method {qwen-layered,colour}]
                        [--model {qwen-layered}] [--prompt PROMPT] [--steps STEPS] [--seed SEED]
                        [--keep-source [GROW]] [--png PNG]
                        input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output .psd or .ora (never overwritten), or a folder for PNG layers
  --layers LAYERS       number of layers (default 4)
  --method {qwen-layered,colour}
  --model {qwen-layered}
                        same as --method qwen-layered
  --prompt PROMPT       optional caption of the image for Qwen-Image-Layered
  --steps STEPS
  --seed SEED
  --keep-source [GROW]  keep the source's own pixels in the background layer, and the model's only
                        within GROW px of the lifted subjects and their shadows (no number: sized
                        from the image)
  --png PNG             also write each layer as PNG plus layers.json into this folder
```

</details>

## open

Read a layered file (.psd, .ora, layered .tif, layers recipe): tree, extract, GIMP check

<details><summary>Usage and options</summary>

```text
usage: phw.py open [-h] [--extract EXTRACT] [--gimp] input

positional arguments:
  input

options:
  -h, --help         show this help message and exit
  --extract EXTRACT  folder: write each layer and mask as PNG plus layers.json
  --gimp             also open it in GIMP 3 (batch) and list what GIMP sees
```

</details>

## save

Write a layered file: .psd/.ora/.tif/.json recipe in, .psd/.ora/.tif (layered)/.png out

<details><summary>Usage and options</summary>

```text
usage: phw.py save [-h] -o OUTPUT [--psd-compression {rle,raw}] [--flat] [--log] input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output .psd, .ora or flat image (never overwritten)
  --psd-compression {rle,raw}
  --flat                for .tif: write the flat composite only, no layers
  --log                 append a line to log.jsonl next to the output
```

</details>

## heal

Spot heal: texture from nearby, colour from the border (Poisson)

<details><summary>Usage and options</summary>

```text
usage: phw.py heal [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--mask MASK] [--rect RECT]
                   [--ellipse ELLIPSE] [--polygon POLYGON] [--grow GROW] [--offset OFFSET]
                   [--method {auto,poisson,opencv}] [--mixed]
                   input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --mask MASK           region mask PNG (white = region)
  --rect RECT           x,y,w,h region
  --ellipse ELLIPSE     x,y,w,h region bounding box
  --polygon POLYGON     'x,y x,y x,y ...' region
  --grow GROW           grow the region by N px first
  --offset OFFSET       dx,dy of the source area (default: best matching nearby area)
  --method {auto,poisson,opencv}
                        auto: OpenCV seamlessClone (rung 2) else own Poisson (rung 1)
  --mixed               mixed gradients: keep the stronger edge
```

</details>

## clone

Clone stamp: copy from an offset into the region, optional Poisson blend

<details><summary>Usage and options</summary>

```text
usage: phw.py clone [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--mask MASK] [--rect RECT]
                    [--ellipse ELLIPSE] [--polygon POLYGON] [--grow GROW] --offset OFFSET
                    [--poisson] [--mixed]
                    input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --mask MASK          region mask PNG (white = region)
  --rect RECT          x,y,w,h region
  --ellipse ELLIPSE    x,y,w,h region bounding box
  --polygon POLYGON    'x,y x,y x,y ...' region
  --grow GROW          grow the region by N px first
  --offset OFFSET      dx,dy of the source relative to the region
  --poisson            blend the copy in the gradient domain
  --mixed
```

</details>

## fill

Content-aware fill of a region

<details><summary>Usage and options</summary>

```text
usage: phw.py fill [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--mask MASK] [--rect RECT]
                   [--ellipse ELLIPSE] [--polygon POLYGON] [--grow GROW]
                   [--method {auto,patch,membrane,telea,ns,lama,qwen-edit}] [--prompt PROMPT]
                   [--patch PATCH] [--seed SEED] [--radius RADIUS]
                   input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --mask MASK           region mask PNG (white = region)
  --rect RECT           x,y,w,h region
  --ellipse ELLIPSE     x,y,w,h region bounding box
  --polygon POLYGON     'x,y x,y x,y ...' region
  --grow GROW           grow the region by N px first
  --method, --model {auto,patch,membrane,telea,ns,lama,qwen-edit}
                        lama / qwen-edit: rung 3 via the local ComfyUI (fall back to auto); auto:
                        thin regions telea (rung 2) or membrane, else patch (own PatchMatch, rung
                        1)
  --prompt PROMPT       instruction for --model qwen-edit (what to put in the region)
  --patch PATCH         patch size for --method patch (odd)
  --seed SEED
  --radius RADIUS       inpaint radius for telea/ns
```

</details>

## remove

Remove an object: region grown 2 px, then content-aware fill

<details><summary>Usage and options</summary>

```text
usage: phw.py remove [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--mask MASK]
                     [--rect RECT] [--ellipse ELLIPSE] [--polygon POLYGON] [--grow GROW]
                     [--method {auto,patch,membrane,telea,ns,lama,qwen-edit}] [--prompt PROMPT]
                     [--patch PATCH] [--seed SEED] [--radius RADIUS]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --mask MASK           region mask PNG (white = region)
  --rect RECT           x,y,w,h region
  --ellipse ELLIPSE     x,y,w,h region bounding box
  --polygon POLYGON     'x,y x,y x,y ...' region
  --grow GROW           grow the region by N px first
  --method, --model {auto,patch,membrane,telea,ns,lama,qwen-edit}
                        lama / qwen-edit: rung 3 via the local ComfyUI (fall back to auto); auto:
                        thin regions telea (rung 2) or membrane, else patch (own PatchMatch, rung
                        1)
  --prompt PROMPT       instruction for --model qwen-edit (what to put in the region)
  --patch PATCH         patch size for --method patch (odd)
  --seed SEED
  --radius RADIUS       inpaint radius for telea/ns
```

</details>

## restore

Red eye, dust and scratches, old-photo pass

<details><summary>Usage and options</summary>

```text
usage: phw.py restore [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--mask MASK]
                      [--rect RECT] [--ellipse ELLIPSE] [--polygon POLYGON] [--grow GROW]
                      [--redeye REDEYE] [--dust] [--old-photo] [--radius RADIUS]
                      [--threshold THRESHOLD] [--denoise DENOISE]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --mask MASK           region mask PNG (white = region)
  --rect RECT           x,y,w,h region
  --ellipse ELLIPSE     x,y,w,h region bounding box
  --polygon POLYGON     'x,y x,y x,y ...' region
  --grow GROW           grow the region by N px first
  --redeye REDEYE       x,y,w,h box around an eye (repeat)
  --dust                median-threshold dust and scratches filter
  --old-photo           scratch detection + fill, then denoise
  --radius RADIUS       median radius (dust 2, old-photo 3)
  --threshold THRESHOLD
                        luminance difference that counts as a defect (0..1)
  --denoise DENOISE     old-photo denoise strength (0 = off)
```

</details>

## warp

Mesh warp: move control points of a grid

<details><summary>Usage and options</summary>

```text
usage: phw.py warp [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--grid GRID] [--move MOVE]
                   [--fill FILL] [--no-prefilter]
                   input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --grid GRID          cols,rows cells (control points are (cols+1)x(rows+1))
  --move MOVE          'i,j,dx,dy; ...' move control point (column i, row j) by dx,dy px
  --fill FILL          r,g,b 0..1 for uncovered areas (images without alpha)
  --no-prefilter       plain inverse mapping even where the image shrinks >2x
```

</details>

## perspective

4-point perspective (homography) or keystone correction

<details><summary>Usage and options</summary>

```text
usage: phw.py perspective [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--src SRC]
                          [--dst DST] [--keystone KEYSTONE] [--size SIZE] [--fill FILL]
                          [--no-prefilter]
                          input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --src SRC            'x,y x,y x,y x,y' corners in the photo (TL TR BR BL)
  --dst DST            where they go (default: the image frame)
  --keystone KEYSTONE  v[,h]: v>0 = top edge narrower by v x width (camera tilted up)
  --size SIZE          W,H of the output (default: the input size)
  --fill FILL          r,g,b 0..1 for uncovered areas (images without alpha)
  --no-prefilter       plain inverse mapping even where the image shrinks >2x
```

</details>

## upscale

Upscale: Lanczos in linear light (rung 1); SeedVR2 via ComfyUI (rung 3, falls back to Lanczos)

<details><summary>Usage and options</summary>

```text
usage: phw.py upscale [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--scale SCALE]
                      [--width WIDTH] [--height HEIGHT] [--method {lanczos,seedvr2,realesrgan}]
                      [--model {seedvr2}] [--size {3b,7b}] [--seed SEED]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --scale SCALE
  --width WIDTH
  --height HEIGHT
  --method {lanczos,seedvr2,realesrgan}
  --model {seedvr2}     same as --method seedvr2
  --size {3b,7b}        SeedVR2 weights (7b: slower, ~16 GB VRAM)
  --seed SEED
```

</details>

## relight

Relight by prompt and light direction: IC-Light + Depth Anything V2 Small via ComfyUI (rung 3); falls back to an own directional ramp (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py relight [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--prompt PROMPT]
                      [--light {left,right,top,bottom,none}] [--method {iclight,own}]
                      [--model {iclight}] [--strength STRENGTH] [--keep-detail SIGMA]
                      [--seed SEED]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --prompt PROMPT       the lighting to paint, e.g. 'warm sunset light, soft shadows'
  --light {left,right,top,bottom,none}
                        side the light comes from (none: prompt only)
  --method {iclight,own}
  --model {iclight}     same as --method iclight
  --strength STRENGTH   rung 1 ramp strength 0..1
  --keep-detail SIGMA   keep the source's detail finer than SIGMA px over IC-Light's lighting (0:
                        off; try 4)
  --seed SEED
```

</details>

## stack

Exposure fusion (Mertens) or focus stack of aligned images

<details><summary>Usage and options</summary>

```text
usage: phw.py stack [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                    [--mode {exposure,focus,median}] [--method {own,opencv}]
                    inputs [inputs ...]

positional arguments:
  inputs

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step to this recipe.json and log the run
  --bits {8,16}
  --mode {exposure,focus,median}
  --method {own,opencv}
```

</details>

## stitch

Panorama stitch (OpenCV, rung 2; rung 1 refuses)

<details><summary>Usage and options</summary>

```text
usage: phw.py stitch [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--mode {panorama,scans}]
                     inputs [inputs ...]

positional arguments:
  inputs

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step to this recipe.json and log the run
  --bits {8,16}
  --mode {panorama,scans}
```

</details>

## vcheck

Vector bars: render-back overlap, node/path/colour budgets, structure

<details><summary>Usage and options</summary>

```text
usage: phw.py vcheck [-h] [--source SOURCE] [--kind {centreline,icon,line,logo,photo,pixel}]
                     [--cells CELLS]
                     input

positional arguments:
  input                 SVG

options:
  -h, --help            show this help message and exit
  --source SOURCE       the raster it was traced from (for overlap)
  --kind {centreline,icon,line,logo,photo,pixel}
                        bars and budgets for this kind
  --cells CELLS         pixel kind: number of pixel-art cells (default: image area)
```

</details>

## simplify

Path simplification: refit curves (default) or RDP polylines

<details><summary>Usage and options</summary>

```text
usage: phw.py simplify [-h] [-o OUTPUT] [--tolerance TOLERANCE] [--method {fit,rdp}]
                       [--corner CORNER]
                       input

positional arguments:
  input                 SVG

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT
  --tolerance TOLERANCE
                        max deviation in px
  --method {fit,rdp}
  --corner CORNER       turning angle (deg) that makes a corner
```

</details>

## export

SVG (plain subset), PDF, EPS or DXF R12 from an SVG

<details><summary>Usage and options</summary>

```text
usage: phw.py export [-h] [-o OUTPUT] [--format {dxf,eps,pdf,svg}] [--units {px,mm,in}]
                     [--dpi DPI] [--check] [--drop DROP]
                     input

positional arguments:
  input                 SVG

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT
  --format {dxf,eps,pdf,svg}
  --units {px,mm,in}    svg size units; dxf units (default px; mm for cutters)
  --dpi DPI
  --check               open the export in Inkscape (svg, pdf) and compare
  --drop DROP           leave out shapes of these colours, e.g. ffffff (a white background is not
                        a cut)
```

</details>

## trace

Raster to vector SVG: --kind logo\|icon\|line\|photo\|pixel\|centreline

<details><summary>Usage and options</summary>

```text
usage: phw.py trace [-h] [-o OUTPUT] [--kind {logo,icon,line,photo,pixel,centreline}]
                    [--backend {auto,vtracer,vtracer1,own,potrace,inkscape}]
                    [--tolerance TOLERANCE] [--vt-opts VT_OPTS] [--speckle SPECKLE] [--blur BLUR]
                    [--stack] [--no-background] [--scans SCANS] [--no-check]
                    input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   SVG path (never overwritten: name-NNN)
  --kind {logo,icon,line,photo,pixel,centreline}
  --backend {auto,vtracer,vtracer1,own,potrace,inkscape}
                        logo/icon/line/photo: auto = VTracer in a subprocess, else the own region
                        tracer
  --tolerance TOLERANCE
                        curve fit tolerance in px (own tracers)
  --vt-opts VT_OPTS     JSON options passed to vtracer (run in its own process)
  --speckle SPECKLE     own tracer: drop closed loops under this area in px^2 (default 4, photo 2)
  --blur BLUR           Gaussian pre-blur radius in px (halftone or screened prints)
  --stack               own tracer: each colour also covers the ones above it
  --no-background       own tracer: leave out the bottom (page) layer
  --scans SCANS         own tracer: exactly N brightness steps (grey levels) instead of colours
  --no-check            skip the render-back check
```

</details>

## batch

A recipe over a folder: dry run unless --apply; never overwrites

<details><summary>Usage and options</summary>

```text
usage: phw.py batch [-h] [--out OUT] [--apply] [--glob GLOB] [--recursive] [--ext EXT]
                    recipe_file folder

positional arguments:
  recipe_file
  folder

options:
  -h, --help   show this help message and exit
  --out OUT    output folder (default: <folder>-<recipe name> beside the folder)
  --apply      write the outputs (default: dry run)
  --glob GLOB  file pattern (default *)
  --recursive
  --ext EXT    output extension, e.g. .png (default: as the source)
```

</details>

## sheet

Images side by side with labels (before/after, variations)

<details><summary>Usage and options</summary>

```text
usage: phw.py sheet [-h] [-o OUTPUT] [--labels LABELS] [--cols COLS] [--cell CELL]
                    inputs [inputs ...]

positional arguments:
  inputs

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT
  --labels LABELS      comma-separated labels (default: file names)
  --cols COLS
  --cell CELL          cell size in px
```

</details>

## diff

What changed between two images and where: heatmap + stats

<details><summary>Usage and options</summary>

```text
usage: phw.py diff [-h] [-o OUTPUT] [--threshold THRESHOLD] [--gain GAIN] [--ink] [--shift SHIFT]
                   [--align N] [--tolerance PX] [--min-region PX] [--changes-only]
                   a b

positional arguments:
  a
  b

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   heatmap PNG
  --threshold THRESHOLD
                        change counted above this (0-255 scale; default 2, 24 with --ink)
  --gain GAIN           heatmap gain (default: largest change = white)
  --ink                 revision compare for drawings, scans and documents: red = removed (ink
                        only in A), blue = added (ink only in B), with pixel counts and boxes
  --shift SHIFT         --ink: move B by DX,DY whole pixels (+x right, +y down) before comparing;
                        write a negative first value as --shift=-3,2
  --align N             --ink: find the best whole-pixel shift of B within +-N px (scans fed
                        twice)
  --tolerance PX        --ink: ink counts as kept if the other side has ink within PX px (default
                        1; 0 = exact)
  --min-region PX       --ink: drop added or removed specks smaller than this (default 4 px)
  --changes-only        --ink: fade unchanged ink to faint grey
```

</details>

## drift

Score an edit chain against round 0: move, colour, sharpness, PSNR, SSIM, restart flag

<details><summary>Usage and options</summary>

```text
usage: phw.py drift [-h] [--prev] [--mask MASK] [--global GLOBAL_ROUNDS] [--limit-de LIMIT_DE]
                    [--size SIZE] [--move-px MOVE_PX] [--no-geometry] [--json]
                    rounds [rounds ...]

positional arguments:
  rounds                ROUND0 ROUND1 ... in order

options:
  -h, --help            show this help message and exit
  --prev                score each round against the previous one instead
  --mask MASK           edit mask (white = intended change), scored outside only; repeatable
  --global GLOBAL_ROUNDS
                        round(s) with an intended global change (relight, outpaint), e.g. 3 or
                        3,5: later rounds are scored against the latest of them
  --limit-de LIMIT_DE   median CIE76 dE outside the edits that trips the restart flag (default 4)
  --size SIZE           compare at this long edge in px (0 = full size)
  --move-px MOVE_PX     worst-corner shift in round 0's px past which a round counts as moved
                        (default 2): its colour is judged after lining up, and no paste-back
  --no-geometry         skip the line-up check (colour only, faster)
  --json                print JSON
```

</details>

## bridge

Hand a file to GIMP or Krita (run and compare) or Photopea/Photoshop (script only)

<details><summary>Usage and options</summary>

```text
usage: phw.py bridge [-h] --to {gimp,krita,photopea,photoshop} [-o OUTPUT] [--emit EMIT] [--run]
                     [--space {gamma,linear}] [--timeout TIMEOUT]
                     input

positional arguments:
  input                 image, .psd, .ora or layers recipe

options:
  -h, --help            show this help message and exit
  --to {gimp,krita,photopea,photoshop}
  -o, --output OUTPUT   the PNG the editor writes (never overwritten)
  --emit EMIT           folder for the script and command (default: <input>-bridge-<to> next to
                        it)
  --run                 run it here when the editor is installed (gimp, krita)
  --space {gamma,linear}
                        blend space GIMP must use (default: the recipe's, else gamma)
  --timeout TIMEOUT
```

</details>

## filter

Blur (gaussian, box, motion), high pass, maximum/minimum, offset (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py filter [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                     [--blur {gaussian,box,motion}] [--radius RADIUS] [--angle ANGLE]
                     [--high-pass HIGH_PASS] [--maximum MAXIMUM] [--minimum MINIMUM]
                     [--offset OFFSET] [--kernel KERNEL] [--kernel-scale KERNEL_SCALE]
                     [--kernel-offset KERNEL_OFFSET] [--mask MASK]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --blur {gaussian,box,motion}
  --radius RADIUS       Gaussian sigma, box radius, or motion length in px
  --angle ANGLE         motion blur angle, degrees counter-clockwise
  --high-pass HIGH_PASS
                        Gaussian sigma: x - blur(x) + 0.5
  --maximum MAXIMUM     grey dilation radius (square)
  --minimum MINIMUM     grey erosion radius (square)
  --offset OFFSET       dx,dy wrap-around shift in px
  --kernel KERNEL       custom kernel: odd square count of numbers row by row, e.g.
                        '0,-1,0;-1,5,-1;0,-1,0'
  --kernel-scale KERNEL_SCALE
                        divide by this (default: kernel sum, or 1 when 0)
  --kernel-offset KERNEL_OFFSET
                        add this in 0..255 levels
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## color

Invert, posterize, threshold, solarize, channel mixer, gradient map (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py color [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--invert]
                    [--posterize POSTERIZE] [--threshold THRESHOLD] [--solarize] [--mixer MIXER]
                    [--gradient-map GRADIENT_MAP] [--mask MASK]
                    input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --invert
  --posterize POSTERIZE
                        levels per channel (2..255)
  --threshold THRESHOLD
                        0..255 on Rec. 601 luma: >= level becomes white
  --solarize            invert values above mid-grey
  --mixer MIXER         3x3 matrix row-major (out r,g,b from in r,g,b), optional 3 offsets
  --gradient-map GRADIENT_MAP
                        colours from shadows to highlights, '#000000 #ff8800 #ffffff'
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## tone

Auto tone/contrast/color, vibrance, shadows/highlights, match color (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py tone [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                   [--auto {tone,contrast,color}] [--clip CLIP] [--vibrance VIBRANCE]
                   [--shadows SHADOWS] [--highlights HIGHLIGHTS] [--sh-radius SH_RADIUS]
                   [--match MATCH] [--amount AMOUNT] [--mask MASK]
                   input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --auto {tone,contrast,color}
  --clip CLIP           percent clipped at each end for --auto
  --vibrance VIBRANCE   -1..1: chroma gain weighted toward dull colours
  --shadows SHADOWS     0..1 lift of dark surroundings
  --highlights HIGHLIGHTS
                        0..1 pull-down of bright surroundings
  --sh-radius SH_RADIUS
                        surround blur sigma in px
  --match MATCH         reference image: transfer its Lab mean and spread (Reinhard)
  --amount AMOUNT       0..1 strength of --match
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## effect

Add noise, emboss, find edges (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py effect [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--noise NOISE]
                     [--dist {gaussian,uniform}] [--mono] [--seed SEED] [--emboss EMBOSS]
                     [--height HEIGHT] [--find-edges] [--mask MASK]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --noise NOISE         standard deviation in 0..255 units
  --dist {gaussian,uniform}
  --mono                same noise on every channel
  --seed SEED
  --emboss EMBOSS       light angle in degrees counter-clockwise (135 = top left)
  --height HEIGHT       emboss relief gain
  --find-edges
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## canvas

Canvas size around an anchor, trim borders (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py canvas [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--size SIZE] [--relative]
                     [--reveal-all] [--anchor {tl,t,tr,l,c,r,bl,b,br}] [--fill FILL] [--trim]
                     [--by {auto,alpha,corner}] [--tolerance TOLERANCE]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --size SIZE           W,H in px (or dW,dH with --relative); smaller crops
  --relative
  --reveal-all          layered doc (.psd/.ora/layers .json): grow the canvas to every layer's
                        bounds
  --anchor {tl,t,tr,l,c,r,bl,b,br}
  --fill FILL           '#rrggbb'; default transparent
  --trim                cut transparent or corner-coloured border (before --size)
  --by {auto,alpha,corner}
  --tolerance TOLERANCE
                        0..255 for --trim
```

</details>

## grade

Brightness/contrast, color balance, photo filter, selective color, desaturate (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py grade [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--brightness BRIGHTNESS]
                    [--contrast CONTRAST] [--balance-shadows BALANCE_SHADOWS]
                    [--balance-midtones BALANCE_MIDTONES]
                    [--balance-highlights BALANCE_HIGHLIGHTS] [--photo-filter PHOTO_FILTER]
                    [--density DENSITY] [--no-preserve] [--selective SELECTIVE] [--desaturate]
                    [--mask MASK]
                    input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --brightness BRIGHTNESS
                        -1..1 (endpoints fixed)
  --contrast CONTRAST   -1..1 S-curve (endpoints fixed)
  --balance-shadows BALANCE_SHADOWS
                        cyan-red,magenta-green,yellow-blue in -1..1
  --balance-midtones BALANCE_MIDTONES
  --balance-highlights BALANCE_HIGHLIGHTS
  --photo-filter PHOTO_FILTER
                        warming, cooling, sepia or '#rrggbb'
  --density DENSITY
  --no-preserve         do not keep luminosity (balance, photo filter)
  --selective SELECTIVE
                        range=c,m,y,k (-1..1); ranges: reds yellows greens cyans blues magentas
                        whites neutrals blacks; repeatable
  --desaturate          (max+min)/2 as Photoshop's Desaturate
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## detail

Dehaze, clarity, smart sharpen, frequency separation (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py detail [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--dehaze DEHAZE]
                     [--dark-radius DARK_RADIUS] [--clarity CLARITY]
                     [--clarity-radius CLARITY_RADIUS] [--smart-sharpen SMART_SHARPEN]
                     [--noise NOISE] [--amount AMOUNT] [--freq-sep FREQ_SEP] [--part {low,high}]
                     [--mask MASK]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --dehaze DEHAZE       0..1 haze removed (omega of the dark channel prior)
  --dark-radius DARK_RADIUS
  --clarity CLARITY     -2..2 midtone local contrast
  --clarity-radius CLARITY_RADIUS
  --smart-sharpen SMART_SHARPEN
                        sigma of the Gaussian blur to remove
  --noise NOISE         Wiener regulariser (more = less ringing)
  --amount AMOUNT
  --freq-sep FREQ_SEP   blur sigma that splits low and high frequencies
  --part {low,high}
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## distort

Pinch, twirl, polar coordinates, skew (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py distort [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--pinch PINCH]
                      [--twirl TWIRL] [--polar {to,from}] [--skew SKEW] [--mask MASK]
                      input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --pinch PINCH        -1..1 (positive pulls in)
  --twirl TWIRL        degrees at the centre, counter-clockwise
  --polar {to,from}
  --skew SKEW          X,Y shear angles in degrees
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## pixelate

Mosaic (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py pixelate [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --cell CELL
                       [--mask MASK]
                       input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --cell CELL          cell size in px
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## warpfx

Wave/ripple, spherize, zigzag, lens correction (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py warpfx [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--wave WAVE]
                     [--wave-type {sine,triangle,square}] [--axis {both,x,y}]
                     [--spherize SPHERIZE] [--zigzag ZIGZAG] [--ridges RIDGES] [--lens LENS]
                     [--mask MASK]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --wave WAVE           AMP,WAVELENGTH in px (Ripple = small amp, sine)
  --wave-type {sine,triangle,square}
  --axis {both,x,y}
  --spherize SPHERIZE   -1..1 (positive bulges out)
  --zigzag ZIGZAG       degrees of pond-ripple rotation
  --ridges RIDGES
  --lens LENS           k1[,k2] radial terms (k1 > 0 removes barrel)
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## stylize

Crystallize, color halftone, trace contour, diffuse, wind, oil paint, clouds (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py stylize [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                      [--crystallize CRYSTALLIZE] [--halftone HALFTONE]
                      [--trace-contour TRACE_CONTOUR] [--edge {upper,lower}] [--diffuse DIFFUSE]
                      [--wind WIND] [--direction {right,left}] [--oil-paint OIL_PAINT]
                      [--clouds CLOUDS] [--fg FG] [--bg BG] [--seed SEED] [--mask MASK]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --crystallize CRYSTALLIZE
                        cell size in px
  --halftone HALFTONE   dot cell size in px
  --trace-contour TRACE_CONTOUR
                        level 0..255
  --edge {upper,lower}
  --diffuse DIFFUSE     radius in px
  --wind WIND           streak length in px
  --direction {right,left}
  --oil-paint OIL_PAINT
                        Kuwahara radius in px
  --clouds CLOUDS       largest cloud size in px (replaces the colour)
  --fg FG
  --bg BG
  --seed SEED
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## blurfx

Radial (spin, zoom) and surface blur (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py blurfx [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--spin SPIN]
                     [--zoom ZOOM] [--samples SAMPLES] [--surface SURFACE] [--mask MASK]
                     input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --spin SPIN          arc in degrees
  --zoom ZOOM          0..1 ray length fraction
  --samples SAMPLES
  --surface SURFACE    RADIUS,THRESHOLD (threshold in 0..255 levels)
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## tonebrush

Dodge, burn, sponge over a mask (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py tonebrush [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                        --mode {dodge,burn,sponge} [--range {shadows,midtones,highlights}]
                        [--exposure EXPOSURE] [--sponge {saturate,desaturate}] [--mask MASK]
                        input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --mode {dodge,burn,sponge}
  --range {shadows,midtones,highlights}
  --exposure EXPOSURE   0..1 (sponge: flow)
  --sponge {saturate,desaturate}
  --mask MASK           8-bit mask PNG: edit applies where white (the brush stroke)
```

</details>

## apply-image

Apply Image / Calculations: blend a source channel (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py apply-image [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --source SOURCE
                          [--channel {rgb,r,g,b,luma}] [--blend BLEND] [--opacity OPACITY]
                          [--invert] [--calc] [--base-channel {r,g,b,luma}] [--mask MASK]
                          input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --source SOURCE       same-size image to take the channel from
  --channel {rgb,r,g,b,luma}
  --blend BLEND         blend mode (phw explain blend)
  --opacity OPACITY
  --invert              invert the source channel
  --calc                Calculations: reduce the input to --base-channel too (grey out)
  --base-channel {r,g,b,luma}
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## fx

Texture, pointillize, extrude, tiles, lens flare, lighting effects (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py fx [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--texture TEXTURE]
                 [--texture-radius TEXTURE_RADIUS] [--pointillize POINTILLIZE] [--extrude EXTRUDE]
                 [--tiles TILES] [--tile-offset TILE_OFFSET] [--bg BG] [--flare FLARE]
                 [--brightness BRIGHTNESS] [--light LIGHT] [--light-kind {point,spot}]
                 [--target TARGET] [--cone CONE] [--ambient AMBIENT] [--intensity INTENSITY]
                 [--bump BUMP] [--seed SEED] [--mask MASK]
                 input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --texture TEXTURE     -1..1 fine-scale clarity
  --texture-radius TEXTURE_RADIUS
  --pointillize POINTILLIZE
                        cell size in px
  --extrude EXTRUDE     SIZE,DEPTH (block px, depth 0..1)
  --tiles TILES         tiles across
  --tile-offset TILE_OFFSET
                        max shift, fraction of a tile
  --bg BG               background for pointillize and tiles
  --flare FLARE         X,Y flare centre in px
  --brightness BRIGHTNESS
  --light LIGHT         X,Y[,Z] light position in px
  --light-kind {point,spot}
  --target TARGET       TX,TY spot aim on the image (default: centre)
  --cone CONE           spot half-angle in degrees
  --ambient AMBIENT
  --intensity INTENSITY
  --bump BUMP           luma bump height (0 = flat)
  --seed SEED
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## lensblur

Lens blur (disc/hexagon bokeh, highlight boost), shape blur (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py lensblur [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--lens LENS]
                       [--iris {disc,hexagon}] [--boost BOOST] [--threshold THRESHOLD]
                       [--shape-blur SHAPE_BLUR] [--shape {star,ring,square,disc,hexagon}]
                       [--mask MASK]
                       input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --lens LENS           bokeh radius in px
  --iris {disc,hexagon}
  --boost BOOST         specular highlight gain (linear light)
  --threshold THRESHOLD
                        linear level where the boost starts
  --shape-blur SHAPE_BLUR
                        shape radius in px
  --shape {star,ring,square,disc,hexagon}
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## liquify

Forward-warp push along a stroke (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py liquify [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --stroke STROKE
                      [--mode {push,twirl,pucker,bloat}] [--radius RADIUS] [--strength STRENGTH]
                      [--mask MASK]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --stroke STROKE       'x,y x,y ...' brush path (push) or brush centres (twirl, pucker, bloat)
  --mode {push,twirl,pucker,bloat}
  --radius RADIUS
  --strength STRENGTH   0..1 of each step carried
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## blurgallery

Blur Gallery: tilt-shift, iris, path, field blur (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py blurgallery [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--tilt TILT]
                          [--ramp RAMP] [--sigma SIGMA] [--angle ANGLE] [--field FIELD]
                          [--iris IRIS] [--path PATH] [--length LENGTH] [--mask MASK]
                          input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --tilt TILT          Y0,Y1 sharp band (rows through the centre line)
  --ramp RAMP          px from the band edge to full blur
  --sigma SIGMA        full blur sigma
  --angle ANGLE        band angle in degrees
  --field FIELD        'x,y,sigma x,y,sigma ...' pins
  --iris IRIS          CX,CY,RX,RY sharp ellipse (rotated by --angle); --ramp, --sigma as tilt
  --path PATH          'x,y x,y ...' path: motion blur along its nearest segment
  --length LENGTH      path blur length in px
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## fibers

Render Fibers: seeded vertical fibres between --fg and --bg (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py fibers [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--variance VARIANCE]
                     [--strength STRENGTH] [--fg FG] [--bg BG] [--seed SEED] [--mask MASK]
                     input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --variance VARIANCE  contrast (16 = full range)
  --strength STRENGTH  fibre length (vertical sigma, px)
  --fg FG
  --bg BG
  --seed SEED
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## deinterlace

De-Interlace: drop a field, refill by dup or interp (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py deinterlace [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--field {odd,even}]
                          [--fill {dup,interp}] [--mask MASK]
                          input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --field {odd,even}   field to eliminate
  --fill {dup,interp}
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## ntsc

NTSC Colors: limit YIQ chroma to broadcast composite range (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py ntsc [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--hi HI] [--lo LO]
                   [--mask MASK]
                   input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --hi HI              max Y + C (about 120 IRE)
  --lo LO              min Y - C (about -20 IRE)
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## variables

Data-driven graphics: a layers recipe once per CSV row (text, image and colour layers replaced by column)

<details><summary>Usage and options</summary>

```text
usage: phw.py variables [-h] [--name NAME] [--ext EXT] template data out_dir

positional arguments:
  template     phw layers recipe .json
  data         CSV; columns named like layers replace them
  out_dir

options:
  -h, --help   show this help message and exit
  --name NAME  column the output is named from (default: the first)
  --ext EXT    output extension (.png, .jpg, .psd, .ora ...)
```

</details>

## filtergallery

Filter Gallery: chain phw edit commands, preview sheet (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py filtergallery [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--step STEP]
                            [--sheet SHEET] [--thumb THUMB] [--mask MASK]
                            input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --step STEP          one phw edit command without the input, e.g. "filter --blur gaussian";
                       repeat
  --sheet SHEET        preview sheet PNG (default: OUTPUT-sheet.png)
  --thumb THUMB        sheet tile size in px
  --mask MASK          8-bit mask PNG: the whole chain applies where white
```

</details>

## paint

Blur, Sharpen, Smudge brushes along a stroke (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py paint [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                    --tool {blur,sharpen,smudge} --stroke STROKE [--radius RADIUS]
                    [--strength STRENGTH] [--hardness HARDNESS] [--sigma SIGMA] [--mask MASK]
                    input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --tool {blur,sharpen,smudge}
  --stroke STROKE       'x,y x,y ...' brush path
  --radius RADIUS       brush radius in px
  --strength STRENGTH   0..1
  --hardness HARDNESS   0 soft .. 1 hard edge
  --sigma SIGMA         blur/sharpen Gaussian sigma (default radius / 4)
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## camove

Content-Aware Move: move a rect, fill where it was (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py camove [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --rect RECT --to TO
                     [--method {auto,patch,membrane,thin}] [--seed SEED] [--mask MASK]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --rect RECT           x,y,width,height to move
  --to TO               dx,dy offset
  --method {auto,patch,membrane,thin}
                        fill method
  --seed SEED
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## export-layers

Export Layers / Artboards to Files: one PNG per layer or top group

<details><summary>Usage and options</summary>

```text
usage: phw.py export-layers [-h] [--trim] [--artboards] [--hidden] input out_dir

positional arguments:
  input        .psd, .ora or layers recipe .json
  out_dir

options:
  -h, --help   show this help message and exit
  --trim       crop each to its visible pixels (offset in the manifest)
  --artboards  one PNG per top-level group, trimmed
  --hidden     also export hidden layers
```

</details>

## cropstraighten

Crop and Straighten Photos: each photo on a scan, upright

<details><summary>Usage and options</summary>

```text
usage: phw.py cropstraighten [-h] [--threshold THRESHOLD] [--min-area MIN_AREA] input out_dir

positional arguments:
  input
  out_dir

options:
  -h, --help            show this help message and exit
  --threshold THRESHOLD
                        max channel distance from the background colour
  --min-area MIN_AREA   smallest photo as a fraction of the scan
```

</details>

## gradient

Gradient tool: linear/radial/angle/reflected/diamond (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py gradient [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                       [--kind {linear,radial,angle,reflected,diamond}] --start START --end END
                       [--colors COLORS] [--positions POSITIONS] [--reverse] [--opacity OPACITY]
                       [--blend BLEND] [--mask MASK]
                       input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --kind {linear,radial,angle,reflected,diamond}
  --start START         x,y where the first colour sits
  --end END             x,y where the last colour sits
  --colors COLORS       '#rrggbb[aa] ...' stops, first to last
  --positions POSITIONS
                        stop positions 0..1, e.g. 0,0.3,1 (default even)
  --reverse
  --opacity OPACITY
  --blend BLEND         blend mode (phw explain blend modes)
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## pattern

Pattern fill: repeat a tile over the image (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py pattern [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --tile TILE
                      [--scale SCALE] [--offset OFFSET] [--opacity OPACITY] [--blend BLEND]
                      [--mask MASK]
                      input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --tile TILE          tile image
  --scale SCALE
  --offset OFFSET      dx,dy of the tile origin
  --opacity OPACITY
  --blend BLEND        blend mode (phw explain blend modes)
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## layerstyle

Layer styles: overlays, inner shadow/glow, outer glow, bevel (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py layerstyle [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                         [--color-overlay [COLOR_OVERLAY]] [--gradient-overlay [GRADIENT_OVERLAY]]
                         [--inner-shadow [INNER_SHADOW]] [--inner-glow [INNER_GLOW]]
                         [--outer-glow [OUTER_GLOW]] [--bevel [BEVEL]] [--satin [SATIN]]
                         [--mask MASK]
                         input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --color-overlay [COLOR_OVERLAY]
                        'color=#rrggbb,opacity=1' ('' for defaults)
  --gradient-overlay [GRADIENT_OVERLAY]
                        'colors=#000 #fff,start=x:y,end=x:y,kind=linear,opacity=1' ('' for
                        defaults)
  --inner-shadow [INNER_SHADOW]
                        'color,opacity=0.75,angle=120,distance=4,size=4' ('' for defaults)
  --inner-glow [INNER_GLOW]
                        'color=#ffffbe,opacity=0.75,size=5' ('' for defaults)
  --outer-glow [OUTER_GLOW]
                        'color=#ffffbe,opacity=0.75,size=5,spread=0' ('' for defaults)
  --bevel [BEVEL]       'size=5,depth=1,angle=120,altitude=30,highlight=0.75,shadow=0.75' ('' for
                        defaults)
  --satin [SATIN]       'color=#000000,opacity=0.5,angle=19,distance=11,size=14,invert=0' ('' for
                        defaults)
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## blendif

Blend If: top layer over the image by tone ranges (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py blendif [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --layer LAYER
                      [--channel {gray,r,g,b}] [--this THIS] [--under UNDER] [--opacity OPACITY]
                      [--blend BLEND] [--mask MASK]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --layer LAYER         the top layer image (same size)
  --channel {gray,r,g,b}
  --this THIS           This Layer sliders b0,b1,w0,w1 (split = ramp)
  --under UNDER         Underlying Layer sliders b0,b1,w0,w1
  --opacity OPACITY
  --blend BLEND         blend mode (phw explain blend modes)
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## replacecolor

Replace Color: select by colour, shift hue/sat/lightness (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py replacecolor [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--pick PICK]
                           [--color COLOR] [--fuzziness FUZZINESS] [--hue HUE]
                           [--saturation SATURATION] [--lightness LIGHTNESS] [--mask MASK]
                           input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --pick PICK           x,y to sample the colour
  --color COLOR         #rrggbb target
  --fuzziness FUZZINESS
                        Lab distance where selection reaches 0 (0 = exact)
  --hue HUE             degrees
  --saturation SATURATION
                        -100..100
  --lightness LIGHTNESS
                        -100..100
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## erase

Eraser along a stroke or Magic Eraser by tolerance (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py erase [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--stroke STROKE]
                    [--radius RADIUS] [--hardness HARDNESS] [--strength STRENGTH] [--magic MAGIC]
                    [--tolerance TOLERANCE] [--all] [--mask MASK]
                    input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --stroke STROKE       'x,y x,y ...' eraser path
  --radius RADIUS
  --hardness HARDNESS
  --strength STRENGTH   0..1 (eraser opacity)
  --magic MAGIC         x,y: Magic Eraser seed
  --tolerance TOLERANCE
                        0..255 max channel distance
  --all                 not contiguous: every matching pixel
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## bucket

Paint Bucket: flood fill by tolerance (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py bucket [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --at AT --color COLOR
                     [--tolerance TOLERANCE] [--all] [--opacity OPACITY] [--blend BLEND]
                     [--mask MASK]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --at AT               x,y seed
  --color COLOR         #rrggbb[aa]
  --tolerance TOLERANCE
                        0..255 max channel distance
  --all                 not contiguous: every matching pixel
  --opacity OPACITY
  --blend BLEND         blend mode (phw explain blend modes)
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## focusarea

Focus Area select: mask of the in-focus parts (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py focusarea [-h] [-o OUTPUT] [--radius RADIUS] [--threshold THRESHOLD] [--soft SOFT]
                        input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   mask PNG (never overwritten)
  --radius RADIUS       energy window sigma in px
  --threshold THRESHOLD
                        energy threshold (default Otsu)
  --soft SOFT           soft edge width in log energy (0 = hard)
```

</details>

## caextend

Content-Aware Extend: copy a rect, blend it in at an offset (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py caextend [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --rect RECT --to TO
                       [--blend {poisson,none}] [--mask MASK]
                       input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --rect RECT           x,y,width,height to copy
  --to TO               dx,dy offset
  --blend {poisson,none}
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## shake

Shake Reduction: undo a straight camera-shake blur (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py shake [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --length LENGTH
                    [--angle ANGLE] [--iterations ITERATIONS] [--mask MASK]
                    input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --length LENGTH       blur trace length in px
  --angle ANGLE         trace angle in degrees
  --iterations ITERATIONS
  --mask MASK           8-bit mask PNG: edit applies where white
```

</details>

## indexed

Indexed Color: palette PNG/GIF with a dither choice (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py indexed [-h] [-o OUTPUT] [--palette PALETTE] [--colors COLORS]
                      [--dither {none,floyd,ordered,noise}] [--size {2,4,8}] [--strength STRENGTH]
                      [--seed SEED] [--gif]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT
  --palette PALETTE     auto (median cut), web, gray, a .hex/.gpl file, or '#rrggbb ...'
  --colors COLORS       palette size for auto and gray
  --dither {none,floyd,ordered,noise}
  --size {2,4,8}        Bayer matrix size for ordered
  --strength STRENGTH   ordered/noise amplitude, x palette spacing
  --seed SEED           noise dither seed
  --gif                 write .gif instead of .png
```

</details>

## hdrtone

HDR Toning: Reinhard tone map with optional local detail (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py hdrtone [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] [--key KEY]
                      [--white WHITE] [--detail DETAIL] [--sigma SIGMA] [--mask MASK]
                      input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --key KEY            target mean (log) luminance
  --white WHITE        scaled luminance that maps to white (default: none, L/(1+L))
  --detail DETAIL      local detail boost, 0 = global
  --sigma SIGMA        detail base blur in px
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## vpclone

Vanishing Point: clone a quad onto another quad of the same plane (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py vpclone [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --src SRC --dst DST
                      [--mask MASK]
                      input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --src SRC            'x,y x,y x,y x,y' source quad (TL TR BR BL)
  --dst DST            destination quad, same corner order
  --mask MASK          8-bit mask PNG: edit applies where white
```

</details>

## widefix

Adaptive Wide Angle: fisheye to rectilinear, straight lines straight (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py widefix [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --fov FOV
                      [--out-fov OUT_FOV]
                      [--model {equidistant,equisolid,stereographic,orthographic}]
                      input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -o, --output OUTPUT   output path (never overwritten: name-NNN)
  --recipe RECIPE       append the step(s) to this recipe.json and log the run
  --bits {8,16}         output bit depth (default: as source)
  --fov FOV             diagonal field of view of the fisheye, degrees
  --out-fov OUT_FOV     diagonal field of view of the result (default min(fov, 120))
  --model {equidistant,equisolid,stereographic,orthographic}
```

</details>

## hdrmerge

Merge to HDR: Debevec radiance from brackets, tone mapped (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py hdrmerge [-h] --exposures EXPOSURES [--tonemap {reinhard,none}] [--key KEY]
                       [--white WHITE] [--detail DETAIL] [--radiance RADIANCE]
                       [--response RESPONSE] [--smooth SMOOTH] [--response-out RESPONSE_OUT]
                       [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                       inputs [inputs ...]

positional arguments:
  inputs

options:
  -h, --help            show this help message and exit
  --exposures EXPOSURES
                        exposure times, one per image, e.g. 0.25,1,4
  --tonemap {reinhard,none}
  --key KEY
  --white WHITE
  --detail DETAIL
  --radiance RADIANCE   also save the float32 radiance map as .npy
  --response RESPONSE   camera response: srgb (assume the sRGB curve), recover (Debevec gsolve
                        from the brackets) or a JSON file saved by --response-out
  --smooth SMOOTH       gsolve smoothness lambda
  --response-out RESPONSE_OUT
                        with --response recover: save the curves as JSON for reuse
  -o, --output OUTPUT
  --recipe RECIPE
  --bits {8,16}
```

</details>

## autoalign

Auto-Align Layers: translate each image onto the first (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py autoalign [-h] --outdir OUTDIR [--model {translation,rigid,similarity,homography}]
                        inputs [inputs ...]

positional arguments:
  inputs

options:
  -h, --help            show this help message and exit
  --outdir OUTDIR
  --model {translation,rigid,similarity,homography}
                        translation = integer FFT shift (bit-exact); the others add rotation,
                        scale, perspective
```

</details>

## lasso

Magnetic Lasso: edge-snapping path through anchors to a mask (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py lasso [-h] --points POINTS [--polygon] [--margin MARGIN] [--path-json PATH_JSON]
                    [-o OUTPUT]
                    input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  --points POINTS       'x,y x,y x,y ...' anchors around the object
  --polygon             straight polygon lasso instead of magnetic
  --margin MARGIN       search margin around each segment, px
  --path-json PATH_JSON
                        also write the path points as JSON
  -o, --output OUTPUT
```

</details>

## comps

Layer Comps: one flattened PNG per named set of layer overrides (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py comps [-h] [--space {gamma,linear}] input comps outdir

positional arguments:
  input                 layered file: .psd, .ora or a layers .json
  comps                 JSON {"comp": {"layer": {"visible": false, "opacity": 0.5, "x": 3, "y":
                        4}}}
  outdir

options:
  -h, --help            show this help message and exit
  --space {gamma,linear}
```

</details>

## assets

Generator image assets: export layers named like files (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py assets [-h] [--space {gamma,linear}] input outdir

positional arguments:
  input                 layered file: .psd, .ora or a layers .json
  outdir

options:
  -h, --help            show this help message and exit
  --space {gamma,linear}
```

</details>

## lensprofile

Lens profile correction from a lensfun database you have (distortion, vignetting; rung 1 code)

<details><summary>Usage and options</summary>

```text
usage: phw.py lensprofile [-h] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}] --db DB --lens LENS
                          --focal FOCAL [--aperture APERTURE] [--no-vignetting]
                          input

positional arguments:
  input

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  output path (never overwritten: name-NNN)
  --recipe RECIPE      append the step(s) to this recipe.json and log the run
  --bits {8,16}        output bit depth (default: as source)
  --db DB              lensfun data/db folder or one .xml (CC-BY-SA data, never bundled)
  --lens LENS          words that all appear in the lens model, e.g. 'EF 24-105'
  --focal FOCAL        focal length in mm
  --aperture APERTURE  f-number; enables vignetting correction
  --no-vignetting
```

</details>

## camraw

Camera Raw Basic panel in one step: temp, tint, exposure, contrast, highlights, shadows, whites, blacks, texture, clarity, dehaze, vibrance, saturation

<details><summary>Usage and options</summary>

```text
usage: phw.py camraw [-h] [--temp TEMP] [--tint TINT] [--contrast CONTRAST]
                     [--highlights HIGHLIGHTS] [--shadows SHADOWS] [--whites WHITES]
                     [--blacks BLACKS] [--texture TEXTURE] [--clarity CLARITY] [--dehaze DEHAZE]
                     [--vibrance VIBRANCE] [--saturation SATURATION] [--exposure EXPOSURE]
                     [--match MATCH] [--amount AMOUNT] [--sliders SLIDERS] [--fit-size FIT_SIZE]
                     [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                     input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  --temp TEMP           -100 to 100
  --tint TINT           -100 to 100
  --contrast CONTRAST   -100 to 100
  --highlights HIGHLIGHTS
                        -100 to 100
  --shadows SHADOWS     -100 to 100
  --whites WHITES       -100 to 100
  --blacks BLACKS       -100 to 100
  --texture TEXTURE     -100 to 100
  --clarity CLARITY     -100 to 100
  --dehaze DEHAZE       -100 to 100
  --vibrance VIBRANCE   -100 to 100
  --saturation SATURATION
                        -100 to 100
  --exposure EXPOSURE   stops, -5 to 5
  --match MATCH         reference image: fit the sliders so the result takes on its look (after
                        PREEN, arXiv:2610.36896); the fitted values are printed and recorded
  --amount AMOUNT       with --match: scales temp, tint, vibrance, saturation (0..2, default 1)
  --sliders SLIDERS     with --match: which sliders to fit, comma separated (default
                        temp,tint,exposure,contrast,whites,blacks,vibrance,saturation; highlights
                        and shadows also allowed)
  --fit-size FIT_SIZE   with --match: long side of the copies fitted on
  -o, --output OUTPUT
  --recipe RECIPE
  --bits {8,16}
```

</details>

## frames

Video to numbered PNG frames (video layers as a folder), via ffmpeg

<details><summary>Usage and options</summary>

```text
usage: phw.py frames [-h] [--every EVERY] [--max MAX] [--width WIDTH] input outdir

positional arguments:
  input
  outdir

options:
  -h, --help     show this help message and exit
  --every EVERY  keep every Nth frame
  --max MAX      stop after this many frames (0 = all)
  --width WIDTH  scale to this width, keeping aspect
```

</details>

## facade

Metric fronto-parallel wall texture from equirectangular panoramas (rung 1)

<details><summary>Usage and options</summary>

```text
usage: phw.py facade [-h] --wall WALL [--base BASE] --height HEIGHT [--ppm PPM] --cam CAM
                     [--mask-green] [-o OUTPUT] [--recipe RECIPE] [--bits {8,16}]
                     inputs [inputs ...]

positional arguments:
  inputs               one or more 2:1 equirectangular panoramas of the same wall

options:
  -h, --help           show this help message and exit
  --wall WALL          'x1,y1 x2,y2' wall foot in metres (east,north); cameras stand to the right
                       of the line from the first point to the second
  --base BASE          z of the wall foot, metres
  --height HEIGHT      wall height, metres
  --ppm PPM            output pixels per metre
  --cam CAM            x,y,z,yaw,pitch,roll per panorama, in input order (yaw = heading of the
                       centre column)
  --mask-green         drop vegetation texels before the median
  -o, --output OUTPUT  output PNG (never overwritten: name-NNN)
  --recipe RECIPE      append the step to this recipe.json and log the run
  --bits {8,16}
```

</details>

## pixelart

Detect pixel art (upscaled or 1x, still or animated); optionally move hits to a folder

<details><summary>Usage and options</summary>

```text
usage: phw.py pixelart [-h] [--threshold THRESHOLD] [--move-to MOVE_TO] [--apply]
                       [--undo MANIFEST] [--report REPORT] [--no-recursive] [--json]
                       paths [paths ...]

positional arguments:
  paths                 files or folders (folders are walked recursively)

options:
  -h, --help            show this help message and exit
  --threshold THRESHOLD
                        score counted as pixel art (0-1, default 0.75)
  --move-to MOVE_TO     folder for the hits, subfolders kept; dry run unless --apply
  --apply               really move the files
  --undo MANIFEST       move files listed in a pixelart-moves.json back
  --report REPORT       write every file's score and signals to this JSON file
  --no-recursive
  --json                print JSON
```

</details>

## photo

Find real photographs (vs art, renders, graphics); optionally move them

<details><summary>Usage and options</summary>

```text
usage: phw.py photo [-h] [--threshold THRESHOLD] [--move-to MOVE_TO] [--apply] [--exclude EXCLUDE]
                    [--undo MANIFEST] [--report REPORT] [--no-recursive] [--json]
                    paths [paths ...]

positional arguments:
  paths                 files or folders (folders are walked recursively)

options:
  -h, --help            show this help message and exit
  --threshold THRESHOLD
                        score counted as a photo (0-1, default 0.38)
  --move-to MOVE_TO     folder for the hits, subfolders kept; dry run unless --apply
  --apply               really move the files
  --exclude EXCLUDE     folder to skip (repeatable)
  --undo MANIFEST       move files listed in a photo-moves.json back
  --report REPORT       write every file's score and signals to this JSON file
  --no-recursive
  --json                print JSON
```

</details>

## run

Replay a recipe.json (image, mask or layers kind)

<details><summary>Usage and options</summary>

```text
usage: phw.py run [-h] [-o OUTPUT] [--ext EXT] [--bits {8,16}] [--upto UPTO] recipe_file

positional arguments:
  recipe_file

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT
  --ext EXT            output extension when -o is not given
  --bits {8,16}
  --upto UPTO          History snapshot: replay only the first N steps (0 = source)
```

</details>
