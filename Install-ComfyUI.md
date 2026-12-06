**ComfyUI is optional.** photowright uses it only for its model routes (rung 3 on [Tool rungs](Tool-Rungs)): `cutout --model birefnet`, `fill --model lama` or `qwen-edit`, `select --text`, `upscale --method seedvr2` or `realesrgan`, `relight --model iclight` and `decompose --model qwen-layered`. ComfyUI is a free program that runs AI image models on your own graphics card. Every other command works without it, and most model routes fall back to their own code when the server is down.

## Hardware

These models want an NVIDIA graphics card. The routes were run on a 16 GB RTX 5060 Ti; `decompose` took 177 s for three layers there. The Qwen-Image models are about 20 GB each on disk and the most demanding; BiRefNet and LaMa are under 1 GB and the lightest. Smaller cards: not tested here.

## Do you already have it?

If ComfyUI is running, open its address in a browser (often <http://127.0.0.1:8188>, or <http://127.0.0.1:8000> for the desktop app) and you should see its node editor. From a terminal:

```sh
curl http://127.0.0.1:8188/system_stats
```

If it prints a JSON reply with `"comfyui_version"`, skip to [Point photowright at it](#point-photowright-at-it).

## Windows

The official desktop app is the simplest route.

1. Go to <https://www.comfy.org/download> and click the Windows download (it needs an NVIDIA card).
2. Run the installer. It asks where to keep models and files; pick a drive with room.
3. When the window opens, ComfyUI is running.

Or with winget:

```sh
winget install --id Comfy.ComfyUI-Desktop --exact
```

The portable build from <https://github.com/Comfy-Org/ComfyUI/releases> works as well: unpack it and run `run_nvidia_gpu.bat`.

## macOS

Not tested on macOS; written from <https://docs.comfy.org/installation/desktop/overview>, read 2026-12-06. The desktop app needs an Apple Silicon Mac. The photowright model routes were only run on an NVIDIA card.

## Linux

Not tested on Linux; follow the manual install at <https://docs.comfy.org/installation/manual_install>, read 2026-12-06 (a git clone, then `pip install -r requirements.txt` in a virtual environment).

## Get the models

Each route needs its own model files and, for some, a node pack, installed through ComfyUI's Manager or template browser. The list, with licences and exact file names, is in the skill's [ComfyUI nodes reference](https://github.com/m4bwav/photowright/blob/main/references/comfyui-nodes.md). Start with the one you need:

| Route | Needs |
|---|---|
| `cutout --model birefnet` | `birefnet.safetensors` in `models/background_removal` (core nodes) |
| `fill --model lama` | the comfyui-inpaint-nodes pack and `big-lama.pt` |
| `select --text` | the ComfyUI-Florence2 and segment-anything-2 packs, Florence-2-large and SAM 2.1 base_plus |
| `fill --model qwen-edit`, `decompose` | Qwen-Image-Edit-2511 or Qwen-Image-Layered (core nodes; open their templates to download) |
| `upscale --method seedvr2` | SeedVR2 3B or 7B int8 (core nodes) |
| `relight --model iclight` | the IC-Light and controlnet_aux packs, IC-Light fc and Depth Anything V2 Small |

## Point photowright at it

`phw.py` uses `http://127.0.0.1:8199` unless you set `PHW_COMFY_URL`. ComfyUI's own default port is 8188 (8000 for the desktop app), so most people set it:

```sh
# Windows (PowerShell), for this terminal only
$env:PHW_COMFY_URL = "http://127.0.0.1:8188"
# macOS and Linux
export PHW_COMFY_URL=http://127.0.0.1:8188
```

## Check the install

```sh
curl http://127.0.0.1:8188/system_stats
```

The start of the reply, from Windows 11 on 2026-12-06:

```text
{"system": {"os": "win32", "ram_total": 65939009536, "ram_free": 12087214080, "comfyui_version": "0.44.2", ...
```

## If something goes wrong

- A model route's notes say `fell back:` and a reason: the server did not answer at `PHW_COMFY_URL`, was busy, or lacked a model. Check the address, or wait for other jobs (`PHW_COMFY_MAX_AHEAD` lets a route queue behind them).
- `select --text` refuses: it has no fallback; it needs the server and both models.
- More in [Troubleshooting](Troubleshooting).
