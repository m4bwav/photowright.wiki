## Layout

- `scripts/phw.py`: the command-line entry.
- `scripts/phw/`: the package. `core.py` holds the batch 1 edits, recipes and the command table; `masks.py` select, mask and cutout; `compose.py` blend modes and layers; `layered.py` PSD, ORA and layered TIFF; `retouch.py` heal, clone, fill, remove, restore; `transform.py` warp, perspective, upscale, stitch, stack, relight; `batchops.py` batch, sheet, diff; `vector.py` the SVG model, render-back, curve fit, vcheck, simplify and export; `vtrace.py` the trace kinds; `comfy.py` the ComfyUI routes; the other modules hold the filter and tool groups added from 0.9.0 on.
- `skills/photowright/SKILL.md`: the one hub skill; `.claude-plugin/`: the plugin manifest.
- `references/`: research, one file per topic; `kb/tools.json`: each tool with its licence.
- `tests/`: unittest suites; `tests/fixtures/`: the images these wiki pages use.
- `evals/`: skill evals.

## Tests

```sh
python -m unittest discover -s tests
PHW_RUNG_MAX=1 python -m unittest discover -s tests
```
<!-- outputs: skip (counts quoted below) -->

`PHW_SKIP_GIMP=1` skips the GIMP check. On the v0.25.0 tag with `PHW_SKIP_GIMP=1` the suite ran 292 tests in 79 seconds: OK, 3 skipped. The live ComfyUI tests skip when the server is busy or slow to answer.

## Skill evals

```sh
python evals/run.py
python evals/run.py --baseline
```
<!-- outputs: skip (not run for this wiki) -->

The first runs with the plugin, the second without; results are in [TESTS.md](https://github.com/m4bwav/photowright/blob/main/TESTS.md). Not run for this wiki.

## Agent docs

`AGENTS.md` is the source of rules for any agent working in the repository; `ai-docs/` holds the handoff, the log and plans.

## Licence

MIT.
