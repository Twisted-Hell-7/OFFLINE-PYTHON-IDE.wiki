# Storage & Data Layout

Everything the app owns lives under its private data directory. This page lists every location, what writes it, and every size limit enforced in code.

---

## Directory tree

```
/data/data/dev.cue.offlinepythonide/
├── files/
│   ├── workspace/
│   │   └── projects/
│   │       ├── FirstProject/
│   │       │   ├── main.py
│   │       │   └── .packages/            # reserved name; not created by the app
│   │       └── My_Project/
│   │           ├── main.py
│   │           └── utils/
│   │               └── helpers.py
│   └── python-packages/
│       ├── pip-25.2-py3-none-any.whl     # extracted from assets on first install
│       ├── installed/                    # local .whl/.zip installs
│       │   └── <canonical-name>/
│       │       ├── cue-package.properties
│       │       └── … archive contents …
│       ├── pypi/                         # PyPI site directory
│       │   ├── <module or package files>
│       │   └── <name>-<version>.dist-info/
│       ├── pypi-staging/                 # transient during installs
│       └── pypi-backup/                  # transient during swaps
├── cache/
│   ├── import-<timestamp>-<name>         # temporary copies for project import
│   └── package-<timestamp>-<name>        # temporary copies for package install
└── shared_prefs/
    ├── ide_preferences.xml
    └── ide_state.xml
```

Directories marked transient normally do not exist between operations.

---

## What writes what

| Path | Written by | Read by |
| --- | --- | --- |
| `files/workspace/projects/<p>/…` | `FileProjectRepository` | Explorer, editor, runtime (`chdir`, `__file__`) |
| `files/python-packages/installed/…` | `OfflinePackageRepository` | Runtime (`sys.path`), Packages screen |
| `files/python-packages/pypi/…` | pip via `ChaquopyPythonRuntime` | Runtime (`sys.path`), Packages screen |
| `files/python-packages/pip-25.2-*.whl` | `ChaquopyPythonRuntime` (from assets) | pip bootstrap |
| `cache/import-*` | `PythonIdeApp` picker callback | `FileProjectRepository.importFile` |
| `cache/package-*` | `PythonIdeApp` picker callback | `OfflinePackageRepository.installOfflineArchive` |
| `shared_prefs/ide_state.xml` | `FileProjectRepository` | Repository startup |
| `shared_prefs/ide_preferences.xml` | `IdeViewModel` setters | `IdeViewModel` init |

The app creates no databases, no log files, and no analytics stores.

---

## SharedPreferences

### `ide_state`

| Key | Type | Meaning | Default when absent |
| --- | --- | --- | --- |
| `active_project` | String | Name of the last active project | falls back to `FirstProject` |

If the stored name is invalid or the directory no longer exists, `ensureWorkspace()` silently falls back to `FirstProject` and rewrites the preference.

### `ide_preferences`

| Key | Type | Range | Default |
| --- | --- | --- | --- |
| `dark_theme` | Boolean | — | `true` |
| `dynamic_colors` | Boolean | — | `false` |
| `font_size` | Int | 11–28 | `15` |
| `timeout_seconds` | Int | 1–120 | `10` |

Out-of-range integers are clamped when loaded, not when written (setters also clamp).

---

## Project files

- Text is stored as **UTF-8**.
- Reads and writes are limited to **10 MB** per file (UTF-8 byte length on write).
- Saving writes `.<name>.saving` first, then deletes and renames into place; if rename fails it copies and deletes.
- Modification timestamps are refreshed on save (`setLastModified(now)`).
- The explorer hides any entry named `.packages` at any depth. The app never creates it; the name is reserved (and protected from deletion) for future per-project package metadata.
- File listings are computed on demand — there is no index or cache to keep in sync.

### Project name constraints

| Constraint | Value |
| --- | --- |
| Allowed on open/validation | `[A-Za-z0-9_-]{1,48}` |
| Sanitisation on create | other characters → `_`, truncate to 48 |
| Uniqueness | enforced by `mkdirs()` |

### File/folder names

| Operation | Rule |
| --- | --- |
| Create | any non-blank name; slashes create nested paths |
| Rename | `[A-Za-z0-9_. -]{1,100}`, not `.`/`..`, must not exist |
| Import | sanitised to `[A-Za-z0-9_. -]`, truncated to 100, de-duplicated with `-N` |

---

## Package storage

### Local archives

```
installed/<canonical-name>/
├── cue-package.properties   # name=<name>\nversion=<version>
└── …extracted files…
```

- One directory per package.
- Canonical names lowercase and collapse `-`, `_`, `.` runs into `-`.
- The directory name is derived from the archive, not from metadata inside it.

### PyPI installations

pip installs with `--target …/pypi`, producing a flat site directory:

```
pypi/
├── requests/
├── urllib3/
├── certifi/
├── six.py
├── requests-2.32.4.dist-info/
└── …
```

- Packages can be modules (`.py`) or packages (directories).
- Uninstall is driven by each distribution's `RECORD`.
- Files shared between distributions are preserved when one is removed.

### The bundled pip

- Source: `app/src/main/assets/pip-25.2-py3-none-any.whl` (APK asset).
- Destination: `files/python-packages/pip-25.2-py3-none-any.whl`.
- Validation: must be > 1,000,000 bytes.
- Temporary file during extraction: `pip-wheel.tmp`.

---

## Cache usage

Both document pickers copy the selected content into `cacheDir` before handing it to a repository:

```kotlin
File(context.cacheDir, "import-${System.currentTimeMillis()}-${…}")
```

- Imported project files are copied again into the project; the cache copy is **left behind**.
- Package archives are read from the cache copy; the cache copy is also **left behind**.
- Android may delete cache files under storage pressure; the app also never reads them again.
- There is no explicit cache-size management in the app.

---

## Limits, all in one place

| Limit | Value | Enforced in |
| --- | --- | --- |
| Editable/importable file | 10 MB | `FileProjectRepository` |
| Local package archive | 100 MB | `OfflinePackageRepository` |
| Unpacked local package | 250 MB | `OfflinePackageRepository` (running total) |
| PyPI site directory | 250 MB | `ChaquopyPythonRuntime.installPackage` |
| Captured stdout | 512 Ki characters | Python bootstrap |
| Captured stderr | 512 Ki characters | Python bootstrap |
| Traceback frames | 30 | Python bootstrap |
| Requirement text | 240 characters | `ChaquopyPythonRuntime.installPackage` |
| Project name | 48 characters | `FileProjectRepository` |
| File/folder rename | 100 characters | `FileProjectRepository` |
| Imported file name | 100 characters | `FileProjectRepository` |
| Package name (derived) | 100 characters | `OfflinePackageRepository` |
| Execution timeout | 1–120 s (UI), 250 ms–120 s (runtime) | ViewModel / runtime |

`Ki` here means 1024; the limits are `512 * 1024` characters.

---

## Deletion and lifetime

| Event | Effect on data |
| --- | --- |
| Delete file/folder | Permanent; recursive for folders |
| Uninstall package | Files removed (RECORD-aware for PyPI) |
| Uninstall app | **All** projects, packages, and preferences are removed |
| Clear app storage | Same as uninstall |
| App update (same signing key) | Data preserved |
| App update (different key) | Must uninstall first → data lost |
| Device backup | Disabled (`allowBackup=false`, `fullBackupContent=false`) |
| Device-to-device migration | Not supported by the app |

There is currently **no export, share, or backup** feature. To preserve code, copy it out manually (for example by sharing the text or retyping it) — the app has no "share file" action.

---

## Inspecting storage on a debug build

With USB debugging enabled and a debuggable APK:

```bash
adb shell run-as dev.cue.offlinepythonide ls -R files
adb shell run-as dev.cue.offlinepythonide cat files/workspace/projects/FirstProject/main.py
adb shell run-as dev.cue.offlinepythonide cat shared_prefs/ide_preferences.xml
```

To pull a project:

```bash
adb exec-out run-as dev.cue.offlinepythonide \
  tar -cf - files/workspace/projects/FirstProject > FirstProject.tar
```

This only works for debug-signed builds with `android:debuggable="true"`; a release build would need root or a backup path that the app deliberately disables.

---

## Related pages

- [Projects Guide](User-Guide-Projects) — file operations.
- [Packages Guide](User-Guide-Packages) — package rules.
- [Security & Privacy](Security-and-Privacy) — data protection model.
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — storage errors.
