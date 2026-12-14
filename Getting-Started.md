# Getting Started

This page takes you from zero to a running Python script on a device in a few minutes.

---

## 1. Check your device

| Requirement | Detail |
| --- | --- |
| Android version | 8.0 (API 26) or newer |
| CPU architecture | `arm64-v8a` (most modern phones/tablets) or `x86_64` (many emulators, some tablets, ChromeOS) |
| Free storage | Roughly 40 MB for the app, plus room for your projects and packages |
| Network | Only needed if you want to install packages from PyPI or download the APK |

32-bit-only devices (`armeabi-v7a`, `x86`) are **not** supported: the APK only packages the `arm64-v8a` and `x86_64` native libraries.

> **Emulator tip:** use a 64-bit system image. An `x86_64` AVD works because that ABI is packaged.

---

## 2. Install the app

### Option A — download a release APK

1. Open the project's [Releases page](https://github.com/Twisted-Hell-7/OFFLINE-PYTHON-IDE/releases).
2. Open the newest release (for example `build-3`) and download `offline-python-ide-<version>-<sha>-debug.apk` from the direct link at the top of the notes or from the **Assets** section. GitHub's release *list* only shows tags, not files.
3. Open the file on the device and allow "install from unknown sources" for your browser/file manager when prompted.

### Option B — build it yourself

See [Building from Source](Building-from-Source), then either open the APK on the device or install over USB:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

> **About signing:** releases are Gradle **debug** builds. If you install a build signed with a different debug key, Android refuses an in-place update and you must uninstall the old copy first — which also deletes its app-private projects and packages. This is explained in [Security & Privacy](Security-and-Privacy) and [Troubleshooting & FAQ](Troubleshooting-and-FAQ).

---

## 3. First launch

On first start the app creates a starter workspace:

- Project name: **`FirstProject`**
- File: **`main.py`**, containing:

```python
# Welcome to your offline Python workspace
print('Hello from Python!')
```

If you ever rename or delete that file, the repository recreates `main.py` the next time the workspace is opened and no `main.py` exists.

The app opens on the **Editor** tab. The bottom navigation has four destinations:

| Tab | Purpose |
| --- | --- |
| **Editor** | Write and run code; console, tabs, find/replace |
| **Projects** | Switch/create projects; create/import/rename/delete files and folders |
| **Packages** | Install from PyPI or a local archive; uninstall |
| **Settings** | Theme, dynamic colours, font size, execution timeout |

---

## 4. Run your first script

1. Tap **Run** (the green button in the editor toolbar).
2. The console pane opens automatically and shows:

```
Hello from Python!
```

3. The console header shows the duration in milliseconds; the status strip under the editor shows `Python 3.11 · Ln x, Col y`.

### Try console input

Replace the sample with:

```python
name = input("Your name: ")
print(f"Hello, {name}!")
```

1. In the console's stdin field, type your answer, one answer per line.
2. Tap **Run**.
3. The prompt and your answer appear in the output; the input queue is consumed once and cleared after the run.

If you call `input()` more times than you queued answers, Python raises `EOFError` with the message *"No queued input is available; add input lines before running."*

> Empty lines are **dropped** from the queue, so you cannot currently send a blank line as an input value. See [Running Code](User-Guide-Running-Code) for details.

---

## 5. Create your own project

1. Open **Projects**.
2. Tap **New project**.
3. Enter a name using letters, numbers, `_` and `-` (spaces are converted to `_`, other characters to `_`, and the result is truncated to 48 characters).
4. A `main.py` with `print('Hello from <Name>!')` is created and made active.

The **Projects** screen also lets you:

- **New file** — create a file at the project root (for example `helper.py`).
- **Create folder** — the folder icon in the *Project Explorer* header.
- **Import** — copy a file from device storage into the project (10 MB limit; the name is sanitised and de-duplicated as `name-1.ext`, `name-2.ext`, …).
- **Rename/Delete** — from the ⋮ menu on each row. The project root and its `.packages` folder cannot be deleted.

Only one project is active at a time. Switching projects saves the current file first and resets the editor's open tabs to a single file.

---

## 6. Install your first package

Packages are optional. Two routes:

### From PyPI (needs a connection)

1. Open **Packages**.
2. Enter a requirement such as `requests` or `requests==2.32.4`.
3. Tap **Install online**.
4. Wait for dependency resolution and installation; then import it from Python:

```python
import requests
print(requests.__version__)
```

Only **pure-Python** wheels compatible with Python 3.11 (`py3-none-any`) are accepted. Packages with native code are rejected by pip.

### From a local archive (fully offline)

1. Obtain a universal wheel (for example `six-1.17.0-py2.py3-none-any.whl`) or a `.zip` source archive.
2. Tap **Install from device** and pick the file.
3. The archive is extracted into app-private storage and can be imported immediately.

Local archives do **not** resolve dependencies and do **not** build anything. A `.zip` is unpacked as-is.

Full details, limits, and the exact pip flags are in [Packages Guide](User-Guide-Packages).

---

## 7. Where your work lives

Everything is in the app's private storage:

```
/data/data/dev.cue.offlinepythonide/files/
├── workspace/projects/<ProjectName>/...
└── python-packages/
    ├── installed/<package>/...
    └── pypi/...            # PyPI-installed distributions
```

There is no file-manager access to these directories on a non-rooted device, and the app disables Android backup. Uninstalling the app deletes your projects and packages. Use **Import** to bring files in; there is currently no export/share feature.

See [Storage & Data Layout](Storage-and-Data-Layout) for the complete tree and limits.

---

## 8. Next steps

- [Editor Guide](User-Guide-Editor) — find/replace, go-to-line, smart indentation, wrap.
- [Running Code](User-Guide-Running-Code) — sessions, stdin, stop, timeouts, output caps.
- [Packages Guide](User-Guide-Packages) — how installation works under the hood.
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — when something looks wrong.
