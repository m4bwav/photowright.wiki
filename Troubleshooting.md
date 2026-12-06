Errors a missing or wrong prerequisite gives, and their fixes. Run `python scripts/phw.py doctor` first: it shows what was found.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`ModuleNotFoundError: No module named 'numpy'`** (or `'PIL'`). Run `python -m pip install numpy pillow` with the same Python that runs `phw.py`.
- **`error: externally-managed-environment`** from pip on Linux. Use `sudo apt install python3-numpy python3-pil`, or a virtual environment.

## Optional tools

- **A command refuses and names a missing tool** (`stitch` without OpenCV, HEIC without pillow-heif, EPS without Ghostscript). Install it from [Optional tools](Optional-Tools), open a new terminal, and run `doctor` again.
- **A program is installed but `doctor` shows `None` for it.** It is not on the PATH. Open a new terminal or restart the agent; on Windows, reinstall with the "add to PATH" option if the installer has one.

## ComfyUI

- **A model route's notes say `fell back:`.** No server answered at `PHW_COMFY_URL` (default `http://127.0.0.1:8199`), it was busy, or it lacks the model. See [Install ComfyUI](Install-ComfyUI#point-photowright-at-it).
