# Packages Guide

The app can install **pure-Python** packages so that scripts can import them offline. There are two installation paths:

| Path | Network | Dependency resolution | Accepted input |
| --- | --- | --- | --- |
| **PyPI (online)** | Yes, during install only | Yes, by pip | Name / requirement string |
| **Local archive (offline)** | No | No | `.whl` or `.zip` file |

Installed packages are app-global: every project sees the same package set. They live in app-private storage and survive restarts (but not uninstalling the app).

---

## The Packages screen

```
┌───────────────────────────────────────────────┐
│ Python packages                 [icon]        │
│ Download once, then use offline               │
├───────────────────────────────────────────────┤
│ Install from PyPI                             │
│ [ Package: e.g. requests or requests==2.32.4 ]│
│ [ Install online ]                            │
│ Connects only when you tap install…           │
│ ─────────────────────────────────────────────  │
│ Or install an archive without internet        │
│ [ Install from device ]                       │
│ …progress indicator while busy…               │
├───────────────────────────────────────────────┤
│ INSTALLED                                  N  │
│ [R] requests   v2.32.4 · PyPI            [🗑] │
│ [S] six        v1.17.0 · Local archive   [🗑] │
└───────────────────────────────────────────────┘
```

- The install controls are disabled while an install is in progress.
- A progress row shows the current busy message (e.g. *"Connecting to PyPI and resolving dependencies…"*).
- Each row shows the package name, version, and source (`PyPI` when the stored location is a `.dist-info` directory, otherwise `Local archive`).
- Uninstalling asks for confirmation and deletes files immediately.

---

## Installing from PyPI

### 1. Requirement validation

Before touching Python, the Kotlin layer validates the input:

- trimmed, at most **240 characters**;
- must match this grammar:

```
name[extras] [ (===|==|~=|!=|<=|>=|<|>) version ] *
```

Allowed requirement examples:

```
requests
requests==2.32.4
"requests[security]>=2.31,<3"
six~=1.16
urllib3!=2.0.0
```

Rejected examples:

```
git+https://…           # URLs are not allowed
./local/path            # paths are not allowed
requests; python_version>'3.8'   # environment markers are not allowed
```

The error message is: *"Enter a package name or a simple version constraint, such as requests or requests==2.32.4."*

> Quoting extras in the shell is unnecessary — this is an app text field, not a shell. The grammar is evaluated as-is.

### 2. Bundled pip

The app ships **pip 25.2** as an APK asset:

```
app/src/main/assets/pip-25.2-py3-none-any.whl
```

On first use it is copied to `files/python-packages/pip-25.2-py3-none-any.whl` and validated to be larger than 1 MB. The wheel is inserted into `sys.path` for the duration of the install, then removed.

### 3. The pip invocation (actual)

```python
args = [
    'install', '--disable-pip-version-check', '--no-input', '--no-cache-dir', '--no-compile',
    '--upgrade', '--use-deprecated=legacy-certs', '--index-url', 'https://pypi.org/simple',
    '--only-binary=:all:', '--platform', 'any', '--implementation', 'py',
    '--python-version', '3.11', '--abi', 'none', '--timeout', '20', '--retries', '2',
    '--target', target, requirement,
]
```

What each part means:

| Flag | Effect |
| --- | --- |
| `--only-binary=:all:` | Never download source distributions; reject packages that need a build |
| `--platform any` / `--implementation py` / `--abi none` / `--python-version 3.11` | Only accept **universal** wheels compatible with CPython 3.11 |
| `--target <staging>` | Install into the app's staging directory, not the interpreter's site-packages |
| `--upgrade` | Replace an older installed version |
| `--no-cache-dir`, `--no-compile` | No pip cache; do not write `.pyc` files |
| `--index-url https://pypi.org/simple` | Fixed official index — no `--extra-index-url`, no custom index |
| `--use-deprecated=legacy-certs` | Compatibility with the embedded certificate environment |
| `--timeout 20 --retries 2` | Fail reasonably fast on poor networks |

Dependencies **are** resolved, but every resolved distribution must be a universal wheel. A single sdist or native wheel in the dependency graph fails the whole install.

### 4. Transactional install

The installer never writes directly into the live package directory:

```
python-packages/
├── pypi/            # live site directory
├── pypi-staging/    # working copy during install
└── pypi-backup/     # rollback copy during swap
```

Sequence:

1. If `pypi/` is missing but `pypi-backup/` exists, restore the backup first.
2. Delete any leftover staging directory.
3. Copy the current live set into staging.
4. Run pip with `--target` pointing at staging.
5. If pip returns non-zero, surface its transcript and abort.
6. Remove superseded distributions (same canonical package name, older/newer copies).
7. Enforce the **250 MB** installed-size cap.
8. Rename `pypi/` → `pypi-backup/`, then `pypi-staging/` → `pypi/`.
9. Delete the backup; on any failure, restore the backup and remove staging.

This gives you an all-or-nothing update: a failed install leaves the previous package set intact.

### 5. Pruning duplicate versions

When `--upgrade` installs a new version of a package, the old `*.dist-info` and files can remain. The installer:

- groups newly-added `.dist-info` directories by canonical name,
- keeps the newest by `lastModified`,
- deletes the obsolete distribution's `RECORD` files, while preserving any file still referenced by another installed distribution,
- removes empty parent directories.

### 6. Result

On success the snackbar says:

> *"Installed `<requirement>` and its pure-Python dependencies. They are saved for offline use."*

On failure, pip's combined stdout/stderr is shown in the snackbar (or *"pip could not install a compatible package."* if it was empty).

### 7. Using the package

At the start of every run, the runtime inserts the PyPI directory into `sys.path`:

```python
if online_root and os.path.isdir(online_root):
    sys.path.insert(0, online_root)
```

So after a successful install:

```python
import requests
print(requests.__version__)
```

works with no network. After the run, these entries are removed from `sys.path` again.

---

## Installing from a local archive (offline)

Tap **Install from device**. Android's document picker opens; the file is copied to `cacheDir`, then handed to `OfflinePackageRepository.installOfflineArchive`.

### Accepted formats

**Wheels (`.whl`)** must be pure-Python universal wheels:

- the filename must split into at least 5 hyphen-separated parts;
- the last three parts must be `py*`, `none`, `any`.

Examples that pass:

```
six-1.17.0-py2.py3-none-any.whl
requests-2.32.4-py3-none-any.whl
```

Examples that fail:

```
numpy-2.2.0-cp311-cp311-android_arm64_v8a.whl   # native ABI
foo-1.0-py3-none-any.whl                        # only 4 parts → rejected
```

The check is **filename-based**; the archive contents are not inspected for native `.so` files or compiled extensions.

**ZIP archives (`.zip`)** are accepted for pure-Python source archives. The archive is simply extracted — no `setup.py`, `pyproject.toml`, or build step is executed. A zip only helps if it already contains importable modules/packages laid out usefully.

### Name and version detection

| Archive | Name | Version |
| --- | --- | --- |
| `six-1.17.0-py2.py3-none-any.whl` | `six` | `1.17.0` |
| `my_pkg-0.9-py3-none-any.whl` | `my-pkg` (underscores canonicalised) | `0.9` |
| `toolkit-2.1.zip` | `toolkit` | `local` |

The derived name must match `[A-Za-z0-9_.-]{1,100}`.

### Safety and limits

| Guard | Limit |
| --- | --- |
| Archive file size | 100 MB |
| Total unpacked size | 250 MB |
| Path traversal | Rejected (`..`, absolute paths, backslashes normalised) |
| Canonical path escape | Rejected after resolution |
| Existing package | Refused: *"Package `<name>` is already installed; uninstall it first to replace it."* |

Installation extracts into a temporary directory named `.pkg-<nanotime>.tmp`, writes a metadata file, and renames the staging directory into place only after everything succeeds.

Metadata file `<install>/cue-package.properties`:

```properties
name=<name>
version=<version>
```

This is how the Packages screen lists local archives. It is not a wheel `METADATA` file and is not used by pip.

### What local install does **not** do

- no dependency resolution;
- no version checking;
- no signature or hash verification;
- no build step;
- no upgrade: remove the old copy first;
- no per-project scoping.

---

## Uninstalling

### PyPI packages

1. Locate the package's `.dist-info` directory in `python-packages/pypi/`.
2. Read `METADATA` and verify `Name` matches the selected package.
3. Require a `RECORD` file — without it the app refuses: *"Package has no wheel RECORD; refusing an unsafe removal."*
4. Compute files recorded by **other** distributions and leave those alone (shared files survive).
5. Delete recorded files inside the site directory only (canonical path check), then prune empty folders.
6. Delete the `.dist-info` directory.

Because `RECORD` drives removal, the package's files are cleaned up even though everything is flat in one directory.

### Local archives

The package directory in `python-packages/installed/` is deleted recursively, including `cue-package.properties`.

### What uninstall does not do

- It does not remove `__pycache__` files created by your own runs (the installer disables bytecode writing, but Python may still create some).
- It does not restart or re-execute running scripts.
- It cannot remove a package whose location is not inside the two managed roots.

---

## Storage limits and layout

```
filesDir/python-packages/
├── pip-25.2-py3-none-any.whl      # extracted from assets on first install
├── installed/
│   └── <canonical-name>/
│       ├── cue-package.properties
│       └── … archive contents …
└── pypi/
    ├── <package files…>
    └── <name>-<version>.dist-info/
```

| Limit | Value |
| --- | --- |
| Installed + PyPI set | 250 MB each (checked during install) |
| Local archive file | 100 MB |
| Local unpacked content | 250 MB |
| Requirement text | 240 characters |

The 250 MB checks run at install time; the app does not continuously enforce the cap afterwards.

---

## Practical recipes

### Install `requests` from PyPI

```
Requirement: requests
Tap: Install online
```

Then:

```python
import requests
print(requests.get("https://example.com").status_code)
```

### Install a wheel you copied to the device

1. Download `six-1.17.0-py2.py3-none-any.whl` on a computer.
2. Transfer it to the phone.
3. **Packages → Install from device** → choose the file.
4. `import six` in any project.

### Pin a version

```
requests==2.32.4
```

### Avoid accidentally upgrading everything

pip is invoked with `--upgrade`, so installing `requests` can update its dependencies if newer universal versions exist. If you need exact versions, specify them explicitly in one requirement list:

```
requests==2.32.4, urllib3==2.2.3
```

(Commas and multiple constraints are supported by the requirement grammar.)

---

## Troubleshooting packages

| Symptom | Likely cause |
| --- | --- |
| *"Could not find a version that satisfies the requirement"* | Package/version does not exist as a universal wheel for Python 3.11 |
| *"No matching distribution found"* | Only source or native wheels are published |
| Install fails offline | PyPI installs require a connection at install time |
| `ModuleNotFoundError` after install | Installed for a different interpreter, failed silently, or the module name differs from the package name |
| *"Package is already installed"* | Local archives cannot overwrite; uninstall first |
| Uninstall says *"no wheel RECORD"* | The distribution was installed without a proper wheel RECORD; remove it manually is not supported by the UI |
| Install blocks a running script | Python is single-locked; finish/stop the run first |

More in [Troubleshooting & FAQ](Troubleshooting-and-FAQ).

---

## Related pages

- [Python Runtime Internals](Python-Runtime-Internals) — the pip helper and `sys.path` handling.
- [Storage & Data Layout](Storage-and-Data-Layout) — exact directories.
- [Security & Privacy](Security-and-Privacy) — trust model for packages.
- [Roadmap & Known Limitations](Roadmap-and-Known-Limitations) — what package features are intentionally absent.
