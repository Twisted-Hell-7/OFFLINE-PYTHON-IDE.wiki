# Troubleshooting & FAQ

Symptom-first troubleshooting, followed by frequently asked questions. Exact messages from the code are quoted so you can match them.

---

## Install and update

| Symptom | Cause | Fix |
| --- | --- | --- |
| *"App not installed"* / `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | The new APK is signed with a different debug key, or was built with a different machine | Uninstall the old app, then install the new one. This deletes local projects/packages you have not copied out |
| `INSTALL_FAILED_NO_MATCHING_ABIS` | Device is 32-bit-only or an unsupported ABI | Use an `arm64-v8a` or `x86_64` device/emulator |
| *"There was a problem parsing the package"* | Corrupt/partial download | Re-download the release asset |
| Play Protect warns about an unknown app | Sideloaded debug build | Expected; allow only if you trust the source |
| App opens then closes immediately | Native library/ABI or storage problem | Check logcat; try a clean install |
| Releases page shows a tag but no APK | Assets are only visible inside a release, and the list shows tags; all builds are pre-releases so `/releases/latest` redirects to the list | Open the newest release and use the download link at the top or the file under **Assets** |

There is no auto-update mechanism. Updates are manual downloads from [Releases](https://github.com/Twisted-Hell-7/OFFLINE-PYTHON-IDE/releases).

---

## Editor

| Symptom | Cause | Fix |
| --- | --- | --- |
| Typing feels laggy | Very large file, re-colouring debounce, low-end device | Split the file; the editor caps at 10 MB but performance degrades earlier |
| Colours disappear / whole file is one colour | Unterminated string swallows the rest of the file | Close the quote; re-open the file if needed |
| `#` inside a string is not a comment | Correct behaviour | — |
| f-string braces are not coloured | No f-string parsing | Expected limitation |
| `def`/`class`/`for` completion inserts nothing special | Duplicate-label deduplication keeps keyword entries | Expected; there is no completion popup in the UI anyway |
| Pressing `(` before `)` produces `(()` | Closer already present, so only the opener is inserted | Type the closer manually or delete the duplicate |
| Enter inserts four spaces after `else:` | Only `:`, `(`, `[`, `{` trigger extra indent; `else:` ends with `:` | Manual dedent is required |
| Find & replace says `0 matches` | Match case is on by default | Uncheck **Match case** |
| Replace inserted `$1` literally | Replacement is literal, not regex | Use literal text |
| Can't undo a replace | No custom undo; only platform text-field undo | Re-open the file (autosave may already have persisted it) |
| Tabs show the same name twice | Labels are base names; paths can differ | Check the path under the project name |
| A tab says *"File not found."* | The file was deleted or renamed in another tab | Close the tab |

---

## Projects and files

| Symptom | Cause | Fix |
| --- | --- | --- |
| *"A project named X already exists."* | Sanitised name collides | Choose another name |
| Project name became `My_Project` | Spaces/characters are sanitised to `_` | Expected; names are `[A-Za-z0-9_-]{1,48}` |
| *"Invalid relative path."* | Absolute path, backslash, or blank | Use a simple relative path |
| *"Path escapes the project folder."* | `..` or symlink traversal | Keep paths inside the project |
| *"That file already exists."* | Creating a duplicate | Pick another name |
| *"Could not create folder; it may already exist."* | `mkdirs()` returned false | The folder exists, or the path is invalid |
| *"A file with that name already exists."* | Rename collision | Choose another name |
| *"Use a simple file or folder name."* | Rename outside `[A-Za-z0-9_. -]{1,100}` | Rename within the allowed set |
| *"This folder cannot be deleted."* | Attempted to delete the project root or `.packages` | Delete files inside instead |
| *"This file is larger than the editor's 10 MB safety limit."* | File above 10 MB | Split or truncate it outside the app |
| *"Files over 10 MB are not imported into the editor."* | Import above the cap | Use a smaller file |
| Imported files keep piling up as `name-1`, `name-2` | Deduplication by name | Delete old copies or rename |
| Import does nothing | Picker cancelled or content unreadable | Retry; check the source app supports `OpenDocument` |
| No way to delete a project | Not implemented | Delete its files one by one, or clear app storage (destroys everything) |
| No way to export | Not implemented | Copy text manually; see [Storage & Data Layout](Storage-and-Data-Layout) for `adb` extraction on debug builds |

---

## Running code

| Symptom | Cause | Fix |
| --- | --- | --- |
| *"No queued input is available; add input lines before running."* | `input()` called more times than queued lines | Add answers in the stdin field before running |
| Cannot send an empty input line | Empty lines are filtered from the queue | Use a non-empty sentinel or handle it in code |
| Script hangs and **Stop** does nothing | Blocking C call or loop in a thread; stop is cooperative | Wait, or force-stop/kill the app |
| Timeout fires late | Same cooperative limitation | Reduce blocking calls; split work |
| *"Execution timed out."* | Deadline passed at a line event | Increase the timeout in Settings or optimise the loop |
| `_CueInterrupted` in the traceback | You stopped the run | Expected |
| Variables from an old version still exist | Session globals persist between runs | Tap **Restart** |
| A deleted function still callable | Same | **Restart** |
| New edit not reflected | Autosave debounce, or you ran another tab? | Wait 650 ms; Run saves first; the **buffer** is executed |
| `__file__` is `main.py` even for another tab | Hard-coded filename | Expected |
| `import mymodule` fails | Project root is not added to `sys.path` | Add `sys.path` entries in the script or inline the code |
| Imported module changes not picked up after Restart | `sys.modules` persists | Restarting does not unload modules; rename the module or fully restart the app |
| Output stops at 512 KB | Output cap | Reduce output volume, or have the script write results to a file/database instead of printing everything |
| stderr and stdout are interleaved oddly | Separate streams captured independently | Expected; order across streams is not preserved |
| Console is empty after a crash | Output lives in memory only | Re-run; nothing is logged to disk |

---

## Packages

| Symptom | Cause | Fix |
| --- | --- | --- |
| *"Enter a package name or a simple version constraint…"* | URL/path/marker or >240 chars | Use `name`, `name==version`, extras, and comparison operators |
| *"Could not find a version that satisfies the requirement"* | Version not available as a universal wheel | Try another version or package |
| *"No matching distribution found"* | Only sdist/native wheels exist | Package cannot be used in this app |
| *"pip could not install a compatible package."* | pip failed with empty output | Retry; check network |
| *"Installed pure-Python packages exceed the 250 MB storage limit."* | Site directory too large | Uninstall packages |
| *"Archive exceeds the 100 MB safety limit."* | Local archive too big | Use a smaller wheel |
| *"Unpacked package exceeds the 250 MB safety limit."* | Zip bomb / huge archive | Not supported |
| *"Only pure-Python wheels tagged py*-none-any are supported offline…"* | Native or malformed wheel name | Obtain a universal wheel |
| *"Package X is already installed; uninstall it first to replace it."* | Local installs do not upgrade | Uninstall first |
| `.zip` installs but import fails | Zip was extracted as-is; it may not contain importable modules | Use a proper wheel, or arrange files manually |
| *"Package has no wheel RECORD; refusing an unsafe removal."* | Distribution lacks `RECORD` | No UI path; this is a safety refusal |
| *"Package location is not managed by this app."* | Stored location outside managed roots | Reinstall the app data or ignore the entry |
| Package missing after app update | Different signing key forced uninstall | Reinstall packages |
| Install hangs at *"Connecting to PyPI…"* | Network/DNS/TLS | Check connectivity; pip times out after ~20 s + retries |
| Works online, fails offline | PyPI installs need the network at install time | Install once while online, then run offline |
| `ModuleNotFoundError` after successful install | Import name differs from package name, or version conflict | Check the package's import name; uninstall conflicts |

---

## Build and CI

| Symptom | Cause | Fix |
| --- | --- | --- |
| `sdkmanager: command not found` | SDK cmdline-tools not on `PATH` | Install cmdline-tools or use `android-actions/setup-android` |
| `SDK location not found` | No `ANDROID_HOME`/`local.properties` | Configure one |
| Chaquopy complains about Python | Missing 64-bit Python 3 / venv | Install it; set `CHAQUOPY_BUILD_PYTHON` |
| `Unsupported class file major version` | Wrong JDK | Use JDK 17 |
| GitHub workflow never runs | Actions disabled or workflow not on default branch | Enable Actions; push to `main` |
| Release job 403 | Token lacks write | Workflow permissions → Read and write |
| Gradle OOM on CI | Runner memory | Lower parallelism / `-Xmx` |
| Wrong APK attached | Stale artifact name | Check the `Name the debug APK` step output |
| Tag release not "latest" | Tag didn't match `v*`, or marked pre-release | Push a `v*` tag |
| Both a branch and tag run triggered | You pushed a commit and a tag | Harmless; the tag release becomes latest |

See [CI & Releases](CI-and-Releases) for full pipeline details.

---

## Data and backup

| Question | Answer |
| --- | --- |
| Where are my files? | `files/workspace/projects/<name>/` in app-private storage |
| Can I access them from a file manager? | No (non-rooted device); only via the app |
| Is there a backup? | No — `allowBackup=false`; device/cloud backup is disabled |
| Will I lose data on update? | Only if the signing key changes and Android forces an uninstall |
| Will I lose data on reinstall? | Yes |
| Can I export a project? | Not with the current UI; debug builds can use `adb run-as` |
| Is data encrypted? | Only by the OS; the app adds no encryption |
| What happens on "Clear storage"? | Projects, packages, and preferences are deleted |

---

## FAQ

**Is it really offline?**
Yes for editing, running, and using already-installed packages. The network is used only when you start a PyPI install, and by scripts you write that perform network calls.

**Which Python version?**
CPython **3.11**, embedded with Chaquopy 17.

**Can I install NumPy/pandas/Pillow?**
Not the normal wheels: they contain native code and are rejected. Only universal `py3-none-any` wheels work.

**Can I build a package from source?**
No. pip runs with `--only-binary=:all:`, and local `.zip` installs do not execute `setup.py`/`pyproject.toml`.

**Why is my `input()` value empty?**
Blank lines are dropped from the queue; provide a non-empty value.

**Why do my variables survive a re-run?**
The runtime keeps a per-project namespace by design. Use **Restart** to clear it.

**Why doesn't Stop work immediately?**
Stop and timeout are cooperative line-event checks. Blocking operations and background threads are not interruptible.

**Does `import` see other files in my project?**
Only if the project directory is on `sys.path`. The app does not add it explicitly; it only changes the working directory.

**Can I use threads?**
Yes, but stop/timeout will not affect work running in other threads.

**Can I use `subprocess`, `socket`, `os`?**
Whatever the embedded interpreter exposes, subject to Android's sandbox and declared permissions. There is no shell.

**Does it support multiple projects at once?**
One active project at a time; tabs are per project session.

**Are packages per project?**
No — packages are global to the app.

**Can I get a production-signed APK?**
Not from the current releases; they are debug builds. See [Building from Source](Building-from-Source) for signing guidance.

**Why do I need to uninstall between some updates?**
Debug keys are per-machine; a different key means an incompatible signature.

**Is there a dark theme?**
Yes, on by default, plus Android 12+ dynamic colours.

**Where do I report bugs?**
Open an issue on GitHub. Include the app version/commit, Android version, reproduction steps, and any traceback text.

---

## Related pages

- [Getting Started](Getting-Started) — first-run basics.
- [User Guide: Packages](User-Guide-Packages) — package rules.
- [Running Code](User-Guide-Running-Code) — execution semantics.
- [Building from Source](Building-from-Source) and [CI & Releases](CI-and-Releases) — build problems.
