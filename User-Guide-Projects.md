# Projects Guide

Everything you edit lives inside a **project**. A project is a directory in app-private storage containing Python files and folders. The app keeps exactly **one project active** at a time, and the active project is remembered across launches.

---

## The project model

| Concept | Implementation |
| --- | --- |
| Workspace root | `filesDir/workspace/projects/` |
| Project | A direct child directory with a name matching `[A-Za-z0-9_-]{1,48}` |
| Active project | `SharedPreferences("ide_state") → active_project` |
| Default | `FirstProject`, created on first launch |
| Starter file | `main.py` |
| Console state | Cleared when you switch projects |
| Python state | Kept per **project name** until you restart the interpreter |

Only one project is mounted at a time: file operations always resolve inside the active project's root. There is no notion of nested projects, workspaces, or multiple roots.

---

## Creating a project

1. Open **Projects** → **New project**.
2. Enter a name.

### Name rules

| Step | Rule |
| --- | --- |
| Input | Trimmed |
| Sanitisation | Every character outside `A-Za-z0-9_-` becomes `_` |
| Length | Truncated to 48 characters |
| Empty result | Rejected: *"Enter a project name using letters, numbers, spaces, _ or -."* |
| Collision | `mkdirs()` fails → *"A project named <name> already exists."* |

So `My Project` becomes `My_Project`, `notes/2026` becomes `notes_2026`, and `café` becomes `caf_`. Names are ASCII-only by design, which keeps paths and Python sessions predictable.

### What is created

```python
print('Hello from <name>!')
```

…is written to `<project>/main.py`, and the new project becomes active. The editor switches to it with `main.py` open, clears the console, and shows *"Project created."*

> There is **no project rename or delete** action. To start over you can create a new project; to remove files, delete them individually inside the project.

---

## Switching projects

The current project card at the top of **Projects** has a **Switch** dropdown listing all projects.

On switch:

1. The active file is saved.
2. The preference `active_project` is updated.
3. The file list is reloaded.
4. The first `.py` file (alphabetically first in the flattened list, directories first) is opened, falling back to `main.py`.
5. Open tabs are reset to that single file.
6. Console output, stderr, and the last error type are cleared.
7. A snackbar reads *"Opened <name>."*

Two consequences worth knowing:

- Re-opening the project you are already in also resets your tabs to the first `.py` file.
- Python globals are **not** cleared by switching; each project has its own namespace keyed by name, so returning to a project restores its variables (until you restart the interpreter).

Projects are listed newest-modified first (`lastModified` of the project directory), not alphabetically.

---

## The file explorer

The **Projects** screen flattens the project tree depth-first:

- Folders are listed before files at each level.
- Within each group, names are sorted case-insensitively.
- The `.packages` folder is hidden.
- Indentation is `10 dp + 13 dp × number of '/' in the relative path`.
- Each row shows the name plus size and modification timestamp (files) or `Folder` (directories).
- Tapping a folder does nothing; tapping a file opens it and switches to the Editor tab.

The header shows the number of files, and the empty state reads *"No files yet — Add a Python file or import one from storage."*

---

## Creating files and folders

### New file

- Dialog asks for a name, e.g. `helper.py`.
- Empty names are disabled at the dialog level; the field is trimmed.
- Slashes are allowed, so `utils/text.py` creates the `utils` directory implicitly (`parentFile.mkdirs()`).
- Existing files cause *"That file already exists."*
- On success the file is created and immediately opened.

### New folder

- Same dialog, `isDirectory = true`.
- Uses `mkdirs()`, so nested paths work.
- Existing paths produce *"Could not create folder; it may already exist."*

Neither dialog enforces the `.py` extension; any file name is allowed and any file can be opened as text.

---

## Importing a file

The upload icon on **Projects** opens Android's document picker (`OpenDocument`, MIME `*/*`).

The flow:

1. The picker returns a content URI.
2. The app copies it to `cacheDir/import-<timestamp>-<tail-of-name>`.
3. `FileProjectRepository.importFile` validates and sanitises the name:
   - any character outside `A-Za-z0-9_. -` becomes `_`,
   - truncated to 100 characters,
   - blank results become `import.py`.
4. A unique name is chosen by appending `-1`, `-2`, … before the extension.
5. The file is copied into the active project and opened.

Limits and caveats:

- Files over **10 MB** are rejected.
- The temporary copy in `cacheDir` is **not deleted** by the app; Android may reclaim it later.
- Only one file at a time; no folder import.
- The file lands in the project root (not in a selected folder).

---

## Renaming

Use the ⋮ menu → **Rename**.

| Rule | Value |
| --- | --- |
| Allowed characters | `A-Za-z0-9_. -` |
| Length | 1–100 |
| Forbidden | `.` and `..` |
| Destination | Same parent directory, new base name only |
| Collision | *"A file with that name already exists."* |
| Failure | *"Rename failed."* |

Renaming works for files and folders. If you rename the **active** file, the editor reopens the new path. Open tabs for *other* files that were renamed are not updated — clicking such a tab reports *"File not found."* until you close it.

Renaming a folder does not rewrite open tab paths inside it either; the same dangling-tab behaviour applies.

---

## Deleting

Use ⋮ → **Delete** and confirm.

- Deletion is recursive.
- The project root itself and any `.packages` entry are protected: *"This folder cannot be deleted."*
- If the active file is deleted (or sits inside a deleted folder), the app falls back to the first `.py` file, or `main.py`, and resets the open tabs to it.
- If you delete a *different* open file, its tab remains and fails when selected.

There is no trash, undo, or recycle bin. Deletion is permanent.

---

## Path safety

Every operation resolves a relative path against the active project root using canonical paths:

```kotlin
require(relativePath.isNotBlank() && !relativePath.startsWith('/') && '\\' !in relativePath) { "Invalid relative path." }
val result = File(root, relativePath).canonicalFile
require(result.path.startsWith(root.path + File.separator)) { "Path escapes the project folder." }
```

This blocks:

- absolute paths (`/etc/passwd`),
- Windows-style separators (`..\\..\\x`),
- `..` traversal after canonicalisation,
- symlink escapes (canonicalisation resolves symlinks).

Names are additionally sanitised at creation time, but the canonical check is the real security boundary.

---

## Where the files are

```
/data/data/dev.cue.offlinepythonide/files/workspace/projects/
├── FirstProject/
│   ├── main.py
│   └── .packages/          # reserved; normally absent
└── My_Project/
    ├── main.py
    └── utils/
        └── helpers.py
```

Files are stored as UTF-8. Saving is atomic-ish:

1. Write to `.<name>.saving` in the same directory.
2. Delete the original.
3. Rename the temp file into place, falling back to copy + delete if the rename fails.

This avoids truncated files on most failures, but the delete/rename sequence is not a journaled filesystem transaction.

---

## Behaviour summary

| Action | Immediate effect | Persisted? |
| --- | --- | --- |
| Typing | Buffer updates, autosave in 650 ms | Yes, after debounce |
| Save | Writes active file | Yes |
| Open file | Saves current, loads target | Yes |
| Switch project | Saves current, resets tabs/console | Yes |
| Create file | Creates on disk, opens it | Yes |
| Create folder | Creates on disk | Yes |
| Import | Copies into project, opens it | Yes |
| Rename | Renames on disk, reopens if active | Yes |
| Delete | Removes recursively, falls back if active | Yes |
| Close tab | Editor-only | n/a |

---

## Related pages

- [Editor Guide](User-Guide-Editor) — the editing surface itself.
- [Storage & Data Layout](Storage-and-Data-Layout) — exact directories and limits.
- [Running Code](User-Guide-Running-Code) — per-project Python sessions.
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — import/rename problems.
