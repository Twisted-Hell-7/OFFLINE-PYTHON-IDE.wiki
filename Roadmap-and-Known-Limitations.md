# Roadmap & Known Limitations

This page is an honest inventory of what the app does **not** do, plus the areas where the current implementation has deliberate trade-offs. It is not a promise list; it reflects the code as it stands.

---

## Product limitations

### Projects

| Limitation | Impact | Workaround |
| --- | --- | --- |
| One active project at a time | Cannot have two projects open side by side | Switch projects; Python state is preserved per project |
| No project rename | Must recreate the project to change its name | Create a new project and re-import files |
| No project delete | Old projects accumulate | Delete files individually or clear app storage |
| No project export/share | Code cannot leave the app through the UI | Copy text; on debug builds use `adb run-as` |
| No folder import | Import is file-by-file | Create folders and import into them |
| Imported files land in the project root | No destination picker | Rename/move is manual (no moves) |
| No move/cut operation | Only rename within the same folder | Rename cannot change directories |
| No trash/undo | Deletes are permanent | Keep copies outside the app |

### Editor

| Limitation | Impact |
| --- | --- |
| No debugger, breakpoints, or stepping | Debug with prints |
| No language server or type checking | Completion is a static word list |
| Completion popup is not wired to the UI | `EditorEngine.completions()` exists but is unused by screens |
| No error underlining or squiggles | Errors appear only after a run |
| No bracket matching, folding, or indent guides | Visual scanning only |
| No custom undo/redo UI | Platform text-field undo only |
| Find/replace is literal, whole-file only | No regex, no replace-one, no selection scope |
| No go-to-definition / symbol search | — |
| No file encoding selection | UTF-8 only |
| No line-ending control | Whatever the text field produces |
| 10 MB file cap | Very large files cannot be opened |
| Tokenisation is lexical and approximate | F-strings/raw strings/decorators are not semantic |

### Execution

| Limitation | Impact |
| --- | --- |
| Cooperative stop/timeout only | Blocking C calls, background threads, and imported modules are not interrupted |
| One interpreter, one run at a time | Installs and runs serialise |
| No REPL | Whole-file execution only |
| Globals persist across runs | Stale state after edits; **Restart** required |
| `__file__`/traceback filenames always `main.py` | Line numbers refer to the buffer, not the tab's real name |
| `sys.modules` survives Restart | Edited imported modules are not reloaded |
| Project root is not on `sys.path` | Sibling imports may fail |
| Output is buffered until the run finishes | No streaming console |
| 512 KiB output cap per stream | Large outputs are truncated |
| No stdin during execution | Answers must be queued first; blank lines are impossible |
| No foreground service | Background execution may be killed by Android |
| Process-level crash kills everything | No crash isolation |

### Packages

| Limitation | Impact |
| --- | --- |
| Pure-Python wheels only | NumPy, pandas, Pillow, cryptography, etc. are unavailable |
| No source builds | sdists are rejected |
| No hash/signature verification | Supply-chain trust is TLS + user judgment |
| Packages are app-global | No per-project environments |
| Local archives cannot upgrade | Uninstall first |
| Local archives do not resolve dependencies | Install dependencies manually |
| Local wheel validation is filename-based | Contents are not inspected |
| 250 MB cap | Large dependency trees fail |
| Fixed index | No private indexes or mirrors |
| No package search/metadata UI | You must know the requirement string |
| No automatic cleanup of `__pycache__` | Some disk may linger |

### Distribution and quality

| Limitation | Impact |
| --- | --- |
| Debug-signed releases | Update friction; no Play Store |
| No release signing in CI | Not production-ready for public distribution |
| No auto-update | Manual downloads |
| No telemetry/crash reporting | Bugs are invisible unless reported |
| No backup/export | Data loss on uninstall; no migration |
| Instrumentation tests are not executed in CI | Runtime regressions can slip through |
| Sparse repository tests | File/package code is largely untested |
| Actions pinned to major tags, not SHAs | Reproducibility/security trade-off |
| Gradle 8.13 is past its support window | Warning on every CI run |

---

## Where the current design strains

These are not bugs; they are areas where the implementation is simpler than it could be.

1. **Global session map** — `_cue_sessions` grows with each project ever run. There is no eviction besides restarting the app.
2. **One flat PyPI site directory** — simple `sys.path`, but uninstall depends entirely on correct `RECORD` data.
3. **String-based bootstrap** — easy to embed, awkward to unit test or lint as Python.
4. **Compose-local editor state** — the buffer lives in `EditorScreen` and mirrors `IdeUiState.code`; a crash within the 650 ms debounce loses keystrokes.
5. **UI-only state** — wrap toggle, dialog state, and scroll positions are not modelled in `IdeUiState`.
6. **No file watcher** — external or concurrent modifications are not detected.
7. **No pagination/virtualisation for huge trees** — the explorer flattens the whole project on each refresh.
8. **Case-insensitive search by lowercasing** — offsets can drift for length-changing case mappings.
9. **Decorator detection by substring** — potential quadratic behaviour on pathological files.

---

## Candidate improvements

Grouped roughly by value/effort. None of these are scheduled.

### High value, low risk

- Wire `EditorEngine.completions()` into a basic inline popup.
- Add project rename/delete and a confirm dialog.
- Add "Share/Export file" via `ACTION_SEND` / `CreateDocument`.
- Delete cached import copies after a successful import.
- Show the Python `errorType` and a short message in the console header.
- Add a "copy file path" action.
- Add UI tests for dialogs and tab behaviour.

### Medium

- Make run filename = active file path and set `__file__` accordingly.
- Reload modules on **Restart** (`importlib.invalidate_caches()` + clearing session modules).
- Add `--require-hashes`-style verification for local wheels (at least size/type checks beyond the name).
- Add repository tests with Robolectric/temp dirs (path traversal, zip slip, RECORD).
- Run instrumentation tests on a scheduled/manual emulator job.
- Bump Gradle and verify AGP compatibility.
- Persist the wrap toggle and per-file cursor positions.
- Streaming console output (chunked capture).

### Larger

- Per-project package environments.
- Release signing with protected secrets + reproducible builds.
- Proper diff-based autosave and crash recovery.
- Python-level sandboxing or a separate process.
- Search with regex and replace-one.
- Project templates and a file tree with collapse/expand.
- Offline package catalog/import UI.

---

## Non-goals

These are unlikely to change:

- Running native Android ABIs for third-party packages (ABI build matrix, licensing, size).
- A full IDE experience (debugger, LSP, Git) on device.
- A Play Store production release without a signing and privacy review.
- Multi-user or cloud sync.
- Arbitrary pip indexes.

---

## How to propose something

Open an issue describing:

1. the user problem,
2. the smallest useful behaviour,
3. which layer would change,
4. how it could be tested.

See [Contributing](Contributing) for the code-level checklist.

---

## Related pages

- [Security & Privacy](Security-and-Privacy) — hardening gaps.
- [Testing](Testing) — coverage gaps.
- [CI & Releases](CI-and-Releases) — release limitations.
- [Home](Home) — feature snapshot.
