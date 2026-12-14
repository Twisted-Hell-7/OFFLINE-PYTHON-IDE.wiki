# Python Runtime Internals

`data/ChaquopyPythonRuntime.kt` is the only place that talks to CPython. It owns:

- interpreter startup,
- the Python "bootstrap" (a string of glue code installed into `builtins`),
- execution and cancellation,
- the pip installer,
- package pruning,
- JSON marshalling to Kotlin data classes.

This page is a guided reading of that file.

---

## Object layout

```kotlin
@Singleton
class ChaquopyPythonRuntime @Inject constructor(
    @ApplicationContext private val context: Context,
) : PythonRuntime {
    private val interpreterLock = Mutex()
    private val activeTokens = ConcurrentHashMap<String, ExecutionCancellation>()
```

| Member | Role |
| --- | --- |
| `interpreterLock` | Serialises every operation that touches Python (execute, install, restart) |
| `activeTokens` | One cancellation flag per session (`sessionId` = project name) |
| `context` | Application context for `Python.start` and `filesDir` |

`ExecutionCancellation` is a tiny Kotlin object exposed to Python:

```kotlin
class ExecutionCancellation {
    @Volatile private var requested = false
    fun requestStop() { requested = true }
    fun isCancelled(): Boolean = requested
}
```

Chaquopy bridges this object so Python can call `.isCancelled()` from inside the trace hook.

---

## Interpreter lifecycle

```kotlin
private fun ensureStarted() {
    if (!Python.isStarted()) Python.start(AndroidPlatform(context.applicationContext))
}
```

- The interpreter is process-wide and started lazily on the first execute/install/restart.
- `Python.start` must be called once; subsequent calls are skipped.
- It is never shut down; killing the process is the only teardown.
- All calls happen under `interpreterLock` on `Dispatchers.IO`.

---

## The bootstrap

Rather than shipping a `.py` asset, the glue lives in a Kotlin raw string:

```kotlin
private val BOOTSTRAP = """
import builtins as _cue_b, io as _cue_io, json as _cue_json, os as _cue_os
import sys as _cue_sys, time as _cue_time, traceback as _cue_tb
_cue_sessions = globals().setdefault('_cue_ide_sessions', {})
…
""".trimIndent()
```

It is installed into the `builtins` module's own namespace:

```kotlin
private fun installBootstrap(builtins: PyObject) {
    val namespace = builtins.callAttr("vars", builtins)
    builtins.callAttr("exec", BOOTSTRAP, namespace, namespace)
}
```

Consequences:

| Property | Effect |
| --- | --- |
| Names live in `builtins` | Any executed code can reference `_cue_ide_execute` etc. without imports |
| `_cue_sessions` is global | Sessions survive across calls for the process lifetime |
| Re-installed before every operation | Definitions are refreshed; no state is lost because `setdefault` keeps the dict |
| `_cue_` prefix | Avoids nearly all collisions with user code |
| No Python package needed | Chaquopy does not need to package a source module |

Bootstrap namespace contents:

| Name | Purpose |
| --- | --- |
| `_CueInterrupted` | Exception raised on user stop |
| `_CueLimitedWriter` | Bounded stdout/stderr buffer |
| `_cue_ide_execute` | Run a source string in a session |
| `_cue_ide_reset` | Drop a session's globals |
| `_cue_ide_pip_install` | Invoke pip's internal CLI |
| `_cue_sessions` | `{sessionId: globalsDict}` |

---

## Execution, step by step

### Kotlin side

```kotlin
override suspend fun execute(
    source: String,
    sessionId: String,
    projectRoot: String,
    inputLines: List<String>,
    timeoutMs: Long,
): PythonRunResult = withContext(Dispatchers.IO) {
    activeTokens[sessionId]?.requestStop()
    interpreterLock.withLock {
        val token = ExecutionCancellation()
        activeTokens[sessionId] = token
        try {
            ensureStarted()
            val builtins = Python.getInstance().getModule("builtins")
            installBootstrap(builtins)
            val started = System.nanoTime()
            val payload = builtins.callAttr(
                "_cue_ide_execute",
                source,
                sessionId,
                JSONArray(inputLines).toString(),
                timeoutMs.coerceIn(250L, 120_000L),
                token,
                projectRoot,
                packagesDirectory().absolutePath,
                onlinePackagesDirectory().absolutePath,
                "main.py",
            ).toString()
            …
```

Notable details:

1. A previous run in the same session is asked to stop **before** waiting for the lock.
2. The token is registered **before** `ensureStarted`, so a stop during interpreter startup is remembered.
3. `timeoutMs` is clamped on the Kotlin side as well as in Python.
4. Paths passed to Python:
   - `packagesDirectory()` → `files/python-packages/installed` (created if missing),
   - `onlinePackagesDirectory()` → `files/python-packages/pypi`,
   - `projectRoot` → the active project directory (may be empty).
5. The filename is always the literal `"main.py"`.

### Python side (annotated)

```python
def _cue_ide_execute(code, session_id, input_json, timeout_ms, cancel_signal,
                     project_root, package_root, online_root, filename):
    start = _cue_time.monotonic()
    stdout = _CueLimitedWriter(512 * 1024)
    stderr = _CueLimitedWriter(512 * 1024)
    old_out, old_err, old_input, old_cwd = sys.stdout, sys.stderr, builtins.input, os.getcwd()
    old_trace = sys.gettrace()
    inputs = iter(json.loads(input_json))
    globals_dict = _cue_sessions.setdefault(
        str(session_id), {'__name__': '__main__', '__builtins__': builtins})
    globals_dict['__file__'] = os.path.join(project_root, filename)
    sys.stdout, sys.stderr = stdout, stderr
    …
```

The session dict is the **only** thing preserved between runs. Everything else is swapped in and restored.

#### Input replacement

```python
def cue_input(prompt=''):
    if prompt:
        stdout.write(prompt)
    try:
        return next(inputs)
    except StopIteration:
        raise EOFError('No queued input is available; add input lines before running.')
builtins.input = cue_input
```

- Prompts are captured like normal output.
- Answers are consumed in order.
- Running out raises `EOFError` with a fixed message.
- The generator is new per run; leftovers are discarded.

#### Environment

```python
if os.path.isdir(project_root):
    os.chdir(project_root)
if package_root and os.path.isdir(package_root):
    sys.path.insert(0, package_root)
    for entry in os.listdir(package_root):
        candidate = os.path.join(package_root, entry)
        if os.path.isdir(candidate):
            sys.path.insert(0, candidate)
if online_root and os.path.isdir(online_root):
    sys.path.insert(0, online_root)
```

- The working directory becomes the project root.
- Each locally installed package folder is added to `sys.path` **individually**, in addition to the shared `installed/` root.
- The PyPI site directory is added last (so it ends up first in `sys.path` because of repeated `insert(0)` ordering: PyPI, then installed children in reverse listing order, then installed root).
- The project root is *not* added to `sys.path` explicitly.

#### Deadline and trace hook

```python
deadline = start + max(0.25, float(timeout_ms) / 1000.0)
def cue_trace(frame, event, arg):
    if event == 'line' and frame.f_code.co_filename == filename:
        if cancel_signal.isCancelled():
            raise _CueInterrupted('Execution stopped by user.')
        if _cue_time.monotonic() > deadline:
            raise TimeoutError('Execution timed out.')
    return cue_trace
sys.settrace(cue_trace)
```

- `start` is taken at function entry, so setup time counts against the timeout.
- The hook only inspects `line` events of the code object compiled with filename `main.py`.
- Imported modules, library code, and background threads are not checked.
- `sys.settrace` affects the current thread only.
- The hook returns itself, keeping it installed for the whole call.

#### Compile and execute

```python
compiled = compile(code, filename, 'exec')
exec(compiled, globals_dict, globals_dict)
error_type = ''
```

- Compilation and execution are inside the same `try`, so `SyntaxError` is captured like any runtime error.
- Globals and locals are the same dict, so top-level assignments land in the session.
- `__name__` is `__main__`, `__builtins__` is the module, `__file__` is set explicitly.

#### Error capture

```python
except BaseException as exc:
    error_type = type(exc).__name__
    stderr.write(traceback.format_exc(limit=30))
```

`BaseException` covers `SystemExit`, `KeyboardInterrupt`, `GeneratorExit`, and every normal exception. A traceback of at most 30 frames is written to the captured stderr.

#### Cleanup

```python
finally:
    sys.settrace(old_trace)
    builtins.input = old_input
    sys.stdout, sys.stderr = old_out, old_err
    try:
        os.chdir(old_cwd)
    except Exception:
        pass
    package_roots = (package_root, online_root)
    sys.path[:] = [p for p in sys.path
                   if not any(p == root or (isinstance(p, str) and p.startswith(root + os.sep))
                              for root in package_roots if root)]
```

- Restores trace, `input`, stdio, and cwd.
- Removes package roots **and anything under them** from `sys.path`, so imports added during the run do not leak path entries.
- `sys.modules` is left untouched (module objects persist).
- Exceptions during `chdir` restoration are swallowed.

#### Result

```python
return json.dumps({
    'stdout': stdout.getvalue(), 'stderr': stderr.getvalue(), 'error_type': error_type,
    'duration_ms': int((time.monotonic() - start) * 1000),
    'truncated': stdout.truncated or stderr.truncated,
})
```

### Kotlin side parsing

```kotlin
val result = JSONObject(payload)
PythonRunResult(
    stdout = result.optString("stdout"),
    stderr = result.optString("stderr"),
    errorType = result.optString("error_type").takeIf { it.isNotBlank() },
    durationMs = result.optLong("duration_ms", (System.nanoTime() - started) / 1_000_000),
    truncated = result.optBoolean("truncated"),
)
```

If Python throws before returning JSON (bridge error, missing bootstrap, OOM), the `catch (failure: Throwable)` branch produces:

```kotlin
PythonRunResult(
    stdout = "",
    stderr = "${failure.javaClass.simpleName}: ${failure.message.orEmpty()}",
    errorType = failure.javaClass.simpleName,
)
```

Finally `activeTokens.remove(sessionId, token)` removes the flag only if it is still the current one.

---

## The bounded writer

```python
class _CueLimitedWriter:
    def __init__(self, limit):
        self._stream = io.StringIO()
        self._limit = limit
        self._written = 0
        self.truncated = False
    def write(self, value):
        text = str(value)
        remain = max(0, self._limit - self._written)
        if remain:
            self._stream.write(text[:remain])
            self._written += min(remain, len(text))
        if len(text) > remain:
            self.truncated = True
        return len(text)
```

- Enforces a character budget per stream (512 KiB).
- Always reports the full length written, as the file-object contract expects.
- Marks truncation if any write exceeds the remaining budget.
- `flush()` is a no-op; `getvalue()` exposes the buffer.

Both stdout and stderr have independent budgets; the result's `truncated` is their logical OR.

---

## Restart

```kotlin
override suspend fun restart(sessionId: String): Unit = withContext(Dispatchers.IO) {
    activeTokens[sessionId]?.requestStop()
    interpreterLock.withLock {
        ensureStarted()
        val builtins = Python.getInstance().getModule("builtins")
        installBootstrap(builtins)
        builtins.callAttr("_cue_ide_reset", sessionId)
    }
}
```

```python
def _cue_ide_reset(session_id):
    _cue_sessions.pop(str(session_id), None)
```

- Stops the current run first (cooperatively).
- Waits for the interpreter lock, so a blocking script delays restart.
- Removes only the current session's globals.
- Does **not** unload modules or restart CPython.

---

## pip installation internals

### Validation

```kotlin
require(cleanRequirement.length <= 240 && PACKAGE_REQUIREMENT.matches(cleanRequirement)) {
    "Enter a package name or a simple version constraint, such as requests or requests==2.32.4."
}
```

The regex accepts `name`, optional `[extras]`, and comma-separated version constraints using `===`, `==`, `~=`, `!=`, `<=`, `>=`, `<`, `>`. URLs, paths, markers, and whitespace-separated specs are rejected.

### Vendored pip wheel

```kotlin
private fun bundledPipWheel(): File {
    val base = packagesBaseDirectory().apply { mkdirs() }
    val wheel = File(base, "pip-25.2-py3-none-any.whl")
    if (!wheel.isFile || wheel.length() <= 1_000_000L) {
        val staging = File(base, "pip-wheel.tmp")
        …
        context.assets.open("pip-25.2-py3-none-any.whl").use { input ->
            staging.outputStream().use(input::copyTo)
        }
        require(staging.length() > 1_000_000L) { "Bundled pip runtime is missing or incomplete." }
        wheel.delete()
        require(staging.renameTo(wheel)) { "Could not prepare the bundled pip runtime." }
    }
    return wheel
}
```

The APK asset is copied once, validated by size, and reused.

### Python helper

```python
def _cue_ide_pip_install(requirement, target, pip_archive):
    os.makedirs(target, exist_ok=True)
    out, err = io.StringIO(), io.StringIO()
    added_path = pip_archive not in sys.path
    if added_path:
        sys.path.insert(0, pip_archive)
    try:
        from pip._internal.cli.main import main as pip_main
        args = [...]
        with contextlib.redirect_stdout(out), contextlib.redirect_stderr(err):
            return_code = pip_main(args)
    except BaseException as exc:
        return_code = 1
        err.write(type(exc).__name__ + ': ' + str(exc))
    finally:
        if added_path:
            try:
                sys.path.remove(pip_archive)
            except ValueError:
                pass
    return json.dumps({'return_code': return_code or 0, 'stdout': out.getvalue(), 'stderr': err.getvalue()})
```

It calls pip's internal CLI in-process, capturing output. The wheel path is removed from `sys.path` afterwards.

### Kotlin transaction

```kotlin
val staging = File(base, "pypi-staging")
val backup  = File(base, "pypi-backup")
…
if (installed.isDirectory) installed.copyRecursively(staging, overwrite = true) else staging.mkdirs()
val previousDistributions = distributionDirectories(staging).map { it.name }.toSet()
val payload = builtins.callAttr("_cue_ide_pip_install", cleanRequirement, staging.absolutePath, pipWheel.absolutePath).toString()
…
require(result.optInt("return_code", 1) == 0) { transcript.ifBlank { "pip could not install a compatible package." } }
pruneSupersededDistributions(staging, previousDistributions)
require(directorySize(staging, MAX_ONLINE_PACKAGES_BYTES) <= MAX_ONLINE_PACKAGES_BYTES) { … }
if (installed.exists()) require(installed.renameTo(backup)) { … }
if (!staging.renameTo(installed)) { if (backup.exists()) backup.renameTo(installed); error(…) }
backup.deleteRecursively()
```

Failure paths:

- pip failure → staging deleted, installed untouched.
- rename failure → backup restored, exception surfaced.
- any throwable → cleanup in `catch`/`finally`.

### Pruning duplicates

```kotlin
val newlyAdded = distributions.filter { it.name !in previousNames }
    .mapNotNull { directory -> distributionName(directory)?.let { directory to canonicalDistributionName(it) } }
val replacements = newlyAdded.groupBy { it.second }.mapValues { (_, entries) -> entries.maxBy { it.first.lastModified() }.first }
val obsolete = distributions.filter { directory ->
    val name = distributionName(directory)?.let(::canonicalDistributionName) ?: return@filter false
    name in replacements && directory != replacements[name]
}
```

Then for each obsolete distribution:

1. Read its `RECORD` (CSV first column).
2. Skip files also recorded by a **retained** distribution.
3. Delete files with canonical path containment checks.
4. Remove now-empty parent directories.
5. Delete the `.dist-info` directory.

### Size accounting

```kotlin
private fun directorySize(directory: File, limit: Long): Long
```

Walks the tree, summing file lengths, and throws as soon as the 250 MB cap is exceeded. Called after pruning, before the swap.

---

## Kotlin directory helpers

| Helper | Path |
| --- | --- |
| `packagesBaseDirectory()` | `filesDir/python-packages` |
| `packagesDirectory()` | `…/python-packages/installed` (mkdirs on access) |
| `onlinePackagesDirectory()` | `…/python-packages/pypi` |
| `bundledPipWheel()` | `…/python-packages/pip-25.2-py3-none-any.whl` |
| `distributionDirectories(site)` | Directories ending in `.dist-info` containing `METADATA` |
| `distributionName(dir)` | First `Name:` line of `METADATA` |
| `canonicalDistributionName` | Lowercase, `[-_.]+` → `-`, trimmed |

---

## Failure modes and how they surface

| Failure | Behaviour |
| --- | --- |
| `Python.start` throws | Result with Kotlin exception name in `errorType`, message in `stderr` |
| Bootstrap installation fails | Same; no user code runs |
| Non-JSON return value | `JSONObject` parse throws → caught → error result |
| Python crashes the process (native crash) | App dies; unsaved console output is lost |
| Missing pip asset | `Bundled pip runtime is missing or incomplete.` |
| Disk full during install | Exception; staging/backup cleanup attempts; previous set restored if possible |
| Two concurrent executes | Serialised by mutex; the newer one requests a stop of the older |

---

## Related pages

- [Running Code](User-Guide-Running-Code) — user-visible semantics.
- [Packages Guide](User-Guide-Packages) — product-level package rules.
- [Storage & Data Layout](Storage-and-Data-Layout) — directories and limits.
- [Security & Privacy](Security-and-Privacy) — process and trust boundaries.
