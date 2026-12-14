# Running Code

This page explains what happens when you press **Run**, how Python state is managed between runs, and the exact semantics of stdin, stop, restart, and timeouts.

---

## The short version

1. Pending edits are saved.
2. The current editor buffer is sent to the embedded CPython interpreter as `main.py`.
3. stdout and stderr are captured separately (512 KiB each).
4. The result — output, traceback, error type, and duration — is shown in the console.
5. Top-level variables and imports survive until you press **Restart** or the process dies.

There is **one interpreter** and **one execution at a time**.

---

## Execution pipeline

```
Editor "Run"
   │
   ├─ cancel autosave job, save active file
   ├─ if already running → return
   ├─ clear console, set isRunning = true
   ├─ split stdin draft into lines (drop empty lines)
   │
   ▼
ChaquopyPythonRuntime.execute(source, sessionId, projectRoot, inputs, timeoutMs)
   │  (Dispatchers.IO, Mutex)
   ├─ request stop for a previous run of this session
   ├─ ensure Python is started
   ├─ (re)install the Python bootstrap into builtins
   ├─ call builtins._cue_ide_execute(...)
   │      ├─ swap sys.stdout / sys.stderr for capped writers
   │      ├─ replace input() with a queue reader
   │      ├─ chdir(projectRoot), extend sys.path
   │      ├─ install a line-level trace hook (stop + timeout)
   │      ├─ compile + exec in the session globals
   │      ├─ format traceback on any BaseException
   │      └─ restore stdio, input, trace, cwd, sys.path
   │
   ▼
JSON → PythonRunResult → IdeUiState → ConsolePane
```

The Kotlin side is `ChaquopyPythonRuntime`; the Python side is the `BOOTSTRAP` string in the same file. [Python Runtime Internals](Python-Runtime-Internals) walks through the bootstrap code.

---

## Sessions: what survives a run

The `sessionId` is the **project name** (`activeSession`), so each project has an independent Python namespace.

The helper keeps:

```python
globals_dict = _cue_sessions.setdefault(session_id, {'__name__': '__main__', '__builtins__': builtins})
```

and executes with:

```python
exec(compile(code, "main.py", "exec"), globals_dict, globals_dict)
```

Consequences:

| Behaviour | Detail |
| --- | --- |
| Variables persist | A variable assigned in run 1 exists in run 2 |
| Imports persist | `import json` in run 1 leaves `json` bound in run 2 |
| Top-level code re-runs | The whole buffer executes each time; previously defined functions are replaced |
| `__name__` | Always `"__main__"`, so `if __name__ == "__main__":` blocks run on every execution |
| `__file__` | Set to `<projectRoot>/main.py`, even if you are running another tab |
| `sys.modules` | Not cleared by restart — imported modules stay cached |
| Switching projects | Uses a different namespace; the old one remains in memory |
| Restart | Pops the namespace for the current project only |

> **Stale-state gotcha:** because variables survive, deleting a line from your script does not delete the corresponding variable from the session. If a run behaves oddly after edits, press **Restart** (the circular-arrow icon in the console header) to get a clean namespace.

The traceback filename is always `main.py`, and `__file__` always points at `main.py`, regardless of which file tab you ran. The buffer you run is whatever is in the editor.

---

## stdin: how `input()` works

Before execution, the console's stdin field is split:

```kotlin
val input = snapshot.inputDraft.split('\n').filter { it.isNotEmpty() }
```

Inside Python, `input()` is replaced by:

```python
def cue_input(prompt=''):
    if prompt:
        stdout.write(prompt)
    try:
        return next(inputs)
    except StopIteration:
        raise EOFError('No queued input is available; add input lines before running.')
```

| Question | Answer |
| --- | --- |
| When is input consumed? | During the run, in order, one call at a time |
| Can I type while it runs? | No — you queue answers *before* running |
| What about prompts? | Written to captured stdout, so they appear in order with `print` output |
| Are blank lines valid input? | **No.** Empty lines are filtered out by the Kotlin split |
| What if I supply too many? | Extras are ignored and the draft is cleared after the run |
| What if I supply too few? | `EOFError` with the message above |
| Are values typed or parsed? | Always strings, exactly as Python's `input()` returns |
| Is the draft cleared? | After a completed run (even one that raised a Python error); not after a Kotlin-level failure |

Example:

```python
name = input("Name: ")
age = input("Age: ")
print(f"{name} is {age}")
```

Queue:

```
Ada
36
```

Output:

```
Name: Age: Ada is 36
```

---

## Stop

Pressing **Stop** does not kill a thread. It sets a flag:

```kotlin
class ExecutionCancellation {
    @Volatile private var requested = false
    fun requestStop() { requested = true }
    fun isCancelled(): Boolean = requested
}
```

The flag is polled by a trace hook:

```python
def cue_trace(frame, event, arg):
    if event == 'line' and frame.f_code.co_filename == filename:
        if cancel_signal.isCancelled():
            raise _CueInterrupted('Execution stopped by user.')
        if time.monotonic() > deadline:
            raise TimeoutError('Execution timed out.')
    return cue_trace
```

This means:

- Stop takes effect at the **next line executed in `main.py`**.
- If Python is inside a long-running C call (`time.sleep(600)`, a blocking socket read, a large regex), stop has **no effect until that call returns**.
- Stop is not checked inside imported modules or inside user background threads — only lines whose code object filename is `main.py`.
- The resulting run usually reports `_CueInterrupted` as the error type.
- After stopping, the UI still finishes the current run; the Stop button returns to Run once the call unwinds.

The UI shows *"Stop requested…"* immediately, but it is a request, not a guarantee of prompt cancellation.

---

## Timeout

| Layer | Range | Default |
| --- | --- | --- |
| UI slider (Settings) | 1–120 seconds | 10 s |
| Runtime clamp | 250–120,000 ms | — |
| Python deadline | `max(0.25, timeout_ms / 1000.0)` | — |

The deadline is checked by the same line-level trace hook, so timeouts are **cooperative** for the same reasons stop is:

- a single Python statement that never emits another `line` event cannot be interrupted;
- a blocking native call cannot be interrupted;
- code running in threads is not monitored.

When the deadline passes at a line event, Python raises `TimeoutError`, the traceback is captured, and `errorType` is `"TimeoutError"`.

---

## Output capture and limits

```python
stdout = _CueLimitedWriter(512 * 1024)
stderr = _CueLimitedWriter(512 * 1024)
```

Each stream is capped at **524,288 characters**:

- Writes are truncated at the remaining budget.
- If any write exceeds the remaining budget, `truncated` becomes `True`.
- The result includes `truncated`; the UI shows *"Output was capped at 512 KB."*
- The cap is on *written characters*, not UTF-8 bytes.

stdout and stderr are stored separately and rendered in different colours. Tracebacks go to stderr with `traceback.format_exc(limit=30)` — at most 30 frames.

Error types are the Python exception class name (`NameError`, `ZeroDivisionError`, `SyntaxError`, `SystemExit`, …). A Kotlin-side failure (for example, the interpreter failing to start) is reported with the Java/Kotlin class simple name and message in stderr.

The `succeeded` property of `PythonRunResult` is simply `errorType == null`.

---

## Working directory, imports, `__file__`

For the duration of a run:

| Item | Value |
| --- | --- |
| `os.getcwd()` | The project root, if it exists |
| `__file__` | `<projectRoot>/main.py` |
| `sys.path[0..]` | Installed package root, each child directory of it, and the PyPI root, inserted at the front |
| `sys.argv` | Not set by the app (whatever the interpreter started with) |

After the run:

- cwd is restored to its previous value,
- every `sys.path` entry equal to a package root, or *inside* one, is removed,
- stdout/stderr/input/trace are restored.

> **Importing your own files:** the app changes the working directory to the project root but does **not** explicitly add it to `sys.path`. Whether `import sibling` works depends on the interpreter's existing path entries. To be safe, manipulate `sys.path` in your script if you need sibling imports, or keep utilities in the same file.

---

## Restart

The **Restart** icon in the console header calls:

```python
def _cue_ide_reset(session_id):
    _cue_sessions.pop(str(session_id), None)
```

Effects:

- current project's Python globals are discarded;
- the console output, stderr, and error type are cleared;
- message: *"Interpreter session restarted."*

It does **not**:

- stop the CPython interpreter,
- clear `sys.modules` (already-imported modules remain loaded),
- reset the other projects' namespaces,
- stop a currently running script directly — it first requests a stop, then waits for the execution lock.

---

## Concurrency rules

- `execute`, `installPackage`, and `restart` share a `Mutex`; only one touches Python at a time.
- A new run requests a stop for any previous run in the same session before waiting for the lock.
- The ViewModel also ignores Run taps while `isRunning` is true (after saving pending edits).
- Package installation and code execution cannot overlap.

---

## App lifecycle

Execution happens in `viewModelScope` on `Dispatchers.IO` while the Activity/ViewModel is alive. There is no foreground service or WorkManager job, so if Android kills the process while the app is in the background, the script dies with it and its output is lost.

---

## Reading the console

| Situation | What you see |
| --- | --- |
| Normal completion | stdout text; duration in ms |
| Uncaught exception | stdout, then a stderr traceback in red; duration; error type stored but not shown as a label |
| Syntax error | traceback ending in `SyntaxError`; nothing executed |
| Timeout | traceback ending in `TimeoutError` (or a partial traceback if raised at a line event) |
| Manual stop | traceback containing `_CueInterrupted` |
| Truncated output | text cut at 512 K chars + snackbar notice |
| Missing input | traceback ending in `EOFError` with the queue message |
| Interpreter failure | Kotlin exception class and message in stderr (e.g. `IllegalStateException: …`) |

There is no raw shell, no REPL prompt, and no interactive streaming: output appears when the run finishes, not line by line.

---

## Related pages

- [Python Runtime Internals](Python-Runtime-Internals) — the full bootstrap source and rationale.
- [Packages Guide](User-Guide-Packages) — the other thing that uses the interpreter lock.
- [Editor Guide](User-Guide-Editor) — the console UI.
- [Security & Privacy](Security-and-Privacy) — why "stop" is cooperative.
