## Do I need Photoshop?

No. Everything runs on Python with Pillow and NumPy, plus free tools when they are installed. `bridge` can write a script for Photopea or Photoshop, but runs nothing there. See [Tool rungs](Tool-Rungs).

## Will it overwrite my files?

No. A taken output name gets a number (`bright.jpg` becomes `bright-001.jpg`, shown on [Getting started](Getting-Started#first-edit-and-output-names)), and `batch` writes to a new folder and only with `--apply` ([How recipes work](How-Recipes-Work#batch-over-a-folder)).

## How do I know which tool did the work?

Each result has `rung`, `tool` and a `used` list with one entry per step. `--rung-max 1` proves a job runs on own code alone.

## Why does the replay differ slightly from my step-by-step result?

Each step-by-step command saves its output, and a JPEG save is lossy; `run` keeps the steps in memory and saves once. The example on [How recipes work](How-Recipes-Work#replay-is-not-always-byte-identical-to-the-step-by-step-run) differs in three pixels by 2 of 255.

## My image has no colour profile. Is that a problem?

No. It is treated as sRGB, and the result notes say so (`no ICC profile: treated as sRGB`).

## Can it make a new image from a prompt?

No. photowright edits images you already have. Generating images is comfyui-gen's job. The model routes (rung 3) work inside an existing image: fill a masked area, relight it, split it into layers.

## Does it do seam carving (content-aware scale)?

No, on purpose: a patent flag, recorded in the repository's `references/transform-merge.md`.

## Can it cut text in a DXF?

Not as text: there is no font outliner in own code. Convert text to paths in an editor first. See [Tracing to vectors](Tracing-to-Vectors#not-built).

## Where do I report a problem?

In the [issues](https://github.com/m4bwav/photowright/issues). There were none when this page was written.
