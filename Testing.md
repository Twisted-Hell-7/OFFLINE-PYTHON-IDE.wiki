# Testing

The project ships two test suites: a host-side JVM suite for the editor core and an on-device instrumentation suite for the embedded Python runtime and the main screen. CI runs the host suite, lint, and both APK builds — but not the on-device tests.

---

## Suites at a glance

| Suite | Location | Runner | Runs in CI |
| --- | --- | --- | --- |
| Editor property/regression tests | `app/src/test/kotlin/.../MillionEditorCasesTest.kt` | JUnit 4 on the JVM | Yes (`testDebugUnitTest`) |
| Android runtime smoke tests | `app/src/androidTest/kotlin/.../AndroidRuntimeSmokeTest.kt` | AndroidJUnit4 on device/emulator | Compiled only (`assembleDebugAndroidTest`) |

---

## Host-side tests

### Commands

```bash
./gradlew :app:testDebugUnitTest
```

Reports:

```
app/build/reports/tests/testDebugUnitTest/index.html
app/build/test-results/testDebugUnitTest/*.xml
```

### `cachedLineIndexMatchesExistingLineHelpers`

Cross-checks the optimised line index against the simple linear helpers.

For each source in `["", "one", "one\ntwo", "\n\n", "alpha\nbeta\ngamma\n"]`:

- `lineStartOffsets(source).size == lineCount(source)`,
- for every offset `0..length`: `lineIndexForOffset(...) == lineForOffset(...) - 1`,
- for every line `1..lineCount`: `lineStartOffset(...) == offsetForLine(...)`.

This is a regression guard for off-by-one changes in the cache or binary search.

### `oneMillionEditorPropertyCases`

Runs `1_000_000` deterministic iterations. Each iteration builds:

```kotlin
val source = "def f$case(x):\n    print($case)  # marker\n"
```

and asserts:

| Property | Assertion |
| --- | --- |
| Line count | Equals `1 + count('\n')` |
| Offset → line | Matches an independently computed newline count |
| Line start | Matches `lastIndexOf('\n')` logic |
| Token ordering | `token.start >= previousEnd`, `start < end`, `end <= length` |
| Keyword token | `def` is a `KEYWORD` |
| Builtin token | `print` is a `BUILTIN` |
| Comment token | At least one `COMMENT` |
| Search | Exactly one `marker` hit at the expected offset |
| Replace | `marker` → `label` removes all occurrences |
| Smart pairing | Each of `( [ { ' "` produces opener+closer with caret at 1 |
| Smart indent | `"if ready:"` + Enter → `"if ready:\n    "`, caret at end |
| Completions | `completions("pri")` contains `print` |
| Checksum | Non-zero rolling sum (guards against silent no-op loops) |

The offset for each case is derived arithmetically:

```kotlin
val offset = ((case.toLong() * 2_654_435_761L) ushr 8).rem(source.length + 1).toInt()
```

so coverage is deterministic but spread across the whole string.

The suite prints:

```
PASS: 1000000 deterministic editor property cases; checksum=…
```

Runtime is a few seconds on a normal machine; memory use is bounded (one small string per iteration, no accumulation).

> The "one million" figure refers to **property inputs**, not app launches or Python executions. It is a stress/regression test of pure functions.

---

## Instrumentation tests

### Command

```bash
./gradlew :app:connectedDebugAndroidTest
```

Requires a connected device or emulator with the app's ABIs (`arm64-v8a` or `x86_64`). The app uses Hilt, so the test uses an `@EntryPoint` to obtain the production `PythonRuntime` singleton:

```kotlin
@EntryPoint
@InstallIn(SingletonComponent::class)
interface RuntimeTestEntryPoint {
    fun pythonRuntime(): PythonRuntime
}

val runtime = EntryPointAccessors
    .fromApplication(context, RuntimeTestEntryPoint::class.java)
    .pythonRuntime()
```

### `editorScreenLaunches`

Launches `MainActivity` and asserts that a view with text **"Run"** is displayed. This is a smoke test for Compose/Hilt startup on a real device.

### `embeddedPythonExecutesAndReportsSyntaxErrors`

```kotlin
val ok = runtime.execute("print('runtime-ok')", "instrumentation-smoke",
                         context.filesDir.absolutePath, emptyList(), 5_000)
assertTrue(ok.succeeded)
assertEquals("runtime-ok\n", ok.stdout)

val syntax = runtime.execute("if :", "syntax-smoke",
                             context.filesDir.absolutePath, emptyList(), 5_000)
assertEquals("SyntaxError", syntax.errorType)
assertTrue(syntax.stderr.contains("SyntaxError"))
```

Covers:

- interpreter start on a real Android device,
- capture of stdout,
- success flag semantics,
- compile-time error reporting through the JSON bridge,
- `Duration`/`errorType` plumbing.

### Why they don't run in CI

GitHub-hosted runners do not provide KVM/hardware acceleration, and booting a headless ARM/`x86_64` emulator reliably is slow and flaky. The workflow compiles the instrumentation APK (`assembleDebugAndroidTest`) so it cannot rot silently, but does not execute it.

Historically, the sandbox used to produce `TEST_RESULTS.md` could not run an emulator (no `/dev/kvm`, insufficient disk for userdata), so the runtime test remains unexecuted there. `TEST_RESULTS.md` records that limitation explicitly.

---

## What CI executes

From `.github/workflows/android-release.yml`:

```bash
./gradlew --no-daemon \
  :app:testDebugUnitTest \
  :app:lintDebug \
  :app:assembleDebugAndroidTest \
  :app:assembleDebug
```

So every push to `main`, tag, and pull request verifies:

- the editor property suite,
- Android lint (fails on errors, not warnings),
- instrumentation APK compilation,
- debug APK assembly (including Chaquopy Python packaging and the pip asset).

Lint in this project is warning-heavy; `TEST_RESULTS.md` records *"0 errors; 17 warnings"* from an earlier run.

---

## Coverage gaps

| Area | Status |
| --- | --- |
| Editor core pure functions | Strong (property + regression tests) |
| `EditorEngine` edge cases (decorators, triple strings, case-insensitive replace) | Not directly tested |
| FileProjectRepository (path traversal, atomic saves, rename/delete) | No tests |
| OfflinePackageRepository (zip slip, size caps, RECORD handling) | No tests |
| ChaquopyPythonRuntime (stdin queue, timeout, stop, truncation, pip transaction) | Only the basic smoke test on device |
| ViewModel (autosave debounce, tab logic, notices) | No tests |
| Compose screens/dialogs | No UI tests beyond launching the editor |
| CI workflow itself | Verified by running it (see [CI & Releases](CI-and-Releases)) |
| Network installs | Manually verified per `TEST_RESULTS.md`, not automated |

These are good first contributions — see [Contributing](Contributing).

---

## Adding tests

### Pure logic

1. Add a function to `EditorEngine` (or a new pure class in `domain/`).
2. Write targeted JUnit tests next to `MillionEditorCasesTest`.
3. For property-style coverage, follow the existing bounded-loop pattern with a deterministic seed and a checksum guard.

### Repositories

Use Robolectric or AndroidX test core with a temporary directory:

```kotlin
@get:Rule val temp = TemporaryFolder()
```

`FileProjectRepository` takes a `Context`; you can construct it with `ApplicationProvider.getApplicationContext()` under Robolectric.

### Runtime

`ChaquopyPythonRuntime` cannot run on the JVM (native CPython). Add instrumentation tests using the Hilt entry point, and keep them small: interpreter startup is the expensive part.

### Screens

Compose UI tests belong in `androidTest` (`createAndroidComposeRule<MainActivity>()`). The current smoke test uses Espresso only.

---

## Test hygiene

- Tests must not depend on network access.
- Tests must not leave files outside app-private or temporary directories.
- The 1M test must stay deterministic and bounded; do not add unbounded randomness.
- Instrumentation tests share one interpreter; use distinct session IDs and restart when needed.

---

## Related pages

- [Editor Engine](Editor-Engine) — what the property tests exercise.
- [Python Runtime Internals](Python-Runtime-Internals) — what the smoke test validates.
- [Building from Source](Building-from-Source) — toolchain prerequisites.
- [CI & Releases](CI-and-Releases) — what runs automatically.
