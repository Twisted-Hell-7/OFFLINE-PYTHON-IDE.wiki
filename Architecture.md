# Architecture

This page describes how the app is structured, how a user action travels through the layers, and the design decisions behind the current shape.

---

## Stack

| Concern | Choice |
| --- | --- |
| Language | Kotlin 2.2.20 |
| UI | Jetpack Compose + Material 3 (Compose BOM 2025.08.01) |
| Navigation | Navigation Compose 2.9.3 |
| DI | Hilt 2.57.1 (KAPT) |
| Async | Kotlin coroutines + `StateFlow` |
| Python | Chaquopy 17.0.0, CPython 3.11 |
| Build | Gradle 8.13 wrapper, AGP 8.13.2 |
| Java target | 17 |
| Min / target SDK | 26 / 36 |

There is no database, no networking library, and no JSON library beyond `org.json` from the platform. Everything is files + coroutines.

---

## Layer diagram

```mermaid
flowchart TB
    subgraph Android
        MA[MainActivity<br/>ComponentActivity]
        APP[IdeApplication<br/>@HiltAndroidApp]
    end

    subgraph UI["ui/ (Compose)"]
        PIA[PythonIdeApp<br/>NavHost + MaterialTheme]
        ES[EditorScreen]
        PS[Projects / FilesScreen]
        PK[PackagesScreen]
        ST[SettingsScreen]
        VM[IdeViewModel<br/>StateFlow of IdeUiState]
    end

    subgraph Domain["domain/"]
        C[IdeContracts<br/>ProjectRepository<br/>PythonRuntime<br/>PackageRepository]
        EE[EditorEngine<br/>pure Kotlin editor core]
    end

    subgraph Data["data/"]
        FPR[FileProjectRepository]
        CPR[ChaquopyPythonRuntime]
        OPR[OfflinePackageRepository]
    end

    subgraph Runtime
        CPY[Embedded CPython 3.11<br/>+ pip 25.2 wheel]
    end

    MA --> PIA
    PIA --> ES & PS & PK & ST
    ES --> EE
    PIA --> VM
    VM --> C
    C -. Hilt binds .-> FPR & CPR & OPR
    CPR --> CPY
    FPR --> FS[(App-private files)]
    OPR --> FS
    APP -. Hilt component .-> VM
```

The dependencies point **inward**: UI knows the ViewModel; the ViewModel knows domain interfaces; only `data/` knows Android and Chaquopy details.

---

## Responsibilities

| File | Responsibility |
| --- | --- |
| `MainActivity.kt` | Hosts Compose; obtains the Hilt ViewModel via `by viewModels()` |
| `IdeApplication.kt` | `@HiltAndroidApp` entry point |
| `di/AppModule.kt` | Binds the three repository interfaces to their implementations as singletons |
| `ui/PythonIdeApp.kt` | Theme, snackbar host, bottom navigation, `NavHost`, document pickers |
| `ui/IdeViewModel.kt` | Single source of UI state; orchestrates saves, runs, installs; persists preferences |
| `ui/EditorScreen.kt` | Editor surface, tabs, toolbar, console, find/replace and go-to-line dialogs |
| `ui/FilesScreen.kt` | Project switcher, file explorer, create/import/rename/delete dialogs |
| `ui/PackagesScreen.kt` | PyPI form, offline install button, installed list, uninstall dialog |
| `ui/SettingsScreen.kt` | Theme switches, font-size and timeout sliders |
| `domain/IdeContracts.kt` | Data classes and repository interfaces |
| `domain/EditorEngine.kt` | Pure Kotlin lexer, line math, search/replace, smart insertion, completions |
| `data/FileProjectRepository.kt` | Project/file CRUD with path canonicalisation and atomic saves |
| `data/ChaquopyPythonRuntime.kt` | Interpreter lifecycle, execution bridge, pip bridge, package pruning |
| `data/OfflinePackageRepository.kt` | Local `.whl`/`.zip` extraction, listing, uninstall |

`EditorEngine` contains no Android imports and is directly unit-testable on the JVM.

---

## State management

`IdeViewModel` exposes a single immutable snapshot:

```kotlin
data class IdeUiState(
    val projectName: String = "",
    val projects: List<ProjectInfo> = emptyList(),
    val files: List<IdeFile> = emptyList(),
    val currentFile: String = "main.py",
    val openTabs: List<String> = listOf("main.py"),
    val code: String = "",
    val output: String = "",
    val stderr: String = "",
    val errorType: String? = null,
    val runtimeMs: Long = 0,
    val isRunning: Boolean = false,
    val consoleVisible: Boolean = true,
    val inputDraft: String = "",
    val timeoutSeconds: Int = 10,
    val fontSize: Int = 15,
    val darkTheme: Boolean = true,
    val dynamicColors: Boolean = false,
    val installedPackages: List<InstalledPackage> = emptyList(),
    val busyMessage: String? = "Starting workspace…",
    val notice: String? = null,
)
```

Rules:

- Screens receive `state: IdeUiState` plus callbacks; they never touch repositories.
- Every mutation goes through `_state.update { it.copy(...) }`.
- `notice` is a one-shot snackbar message; the UI clears it after showing it.
- `busyMessage` drives install progress; `null` means idle.
- The editor buffer (`code`) is the source of truth for the active file; disk is synchronised on a 650 ms debounce.

Transient UI-only state stays in Compose:
- word-wrap toggle,
- dialog visibility,
- scroll positions,
- search dialog fields.

---

## Execution flow (sequence)

```mermaid
sequenceDiagram
    participant U as User
    participant VM as IdeViewModel
    participant R as ChaquopyPythonRuntime
    participant P as CPython (builtins)

    U->>VM: Tap Run
    VM->>VM: cancel autosave, save file
    VM->>VM: isRunning = true, clear console
    VM->>R: execute(code, session, projectRoot, inputs, timeout)
    R->>R: Mutex.lock()
    R->>P: Python.start() if needed
    R->>P: install bootstrap into builtins
    R->>P: _cue_ide_execute(...)
    P->>P: swap stdio/input, chdir, sys.path, trace hook
    P->>P: compile + exec in session globals
    P-->>R: JSON {stdout, stderr, error_type, duration_ms, truncated}
    R-->>VM: PythonRunResult
    VM->>VM: isRunning = false, output/stderr/duration
    VM-->>U: ConsolePane update
```

`execute` runs on `Dispatchers.IO`; the main thread only sees state updates.

---

## Installation flow (sequence)

```mermaid
sequenceDiagram
    participant U as User
    participant VM as IdeViewModel
    participant R as ChaquopyPythonRuntime
    participant Pip as pip 25.2 (in CPython)

    U->>VM: Install online (requirement)
    VM->>VM: busyMessage = "Connecting to PyPI…"
    VM->>R: installPackage(requirement)
    R->>R: validate regex, Mutex.lock()
    R->>Pip: _cue_ide_pip_install(requirement, staging, pip.whl)
    Pip->>Pip: resolve + download universal wheels
    Pip-->>R: JSON {return_code, stdout, stderr}
    R->>R: prune duplicates, check 250 MB, atomic swap
    R-->>VM: success message or exception
    VM->>VM: refresh packages, clear busy, snackbar
```

Offline installation bypasses Python entirely: it is a Kotlin ZIP extraction with path and size guards.

---

## Dependency injection

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class AppModule {
    @Binds @Singleton abstract fun bindProjectRepository(implementation: FileProjectRepository): ProjectRepository
    @Binds @Singleton abstract fun bindPythonRuntime(implementation: ChaquopyPythonRuntime): PythonRuntime
    @Binds @Singleton abstract fun bindPackageRepository(implementation: OfflinePackageRepository): PackageRepository
}
```

- All three implementations are `@Singleton`, constructed with the application `Context`.
- `IdeViewModel` is `@HiltViewModel` and receives interfaces, not concrete classes.
- The instrumentation test uses a Hilt `@EntryPoint` to obtain the real `PythonRuntime` without launching the UI.

---

## Threading and concurrency

| Work | Dispatcher |
| --- | --- |
| File operations | `Dispatchers.IO` inside repository methods |
| Python execution/install | `Dispatchers.IO` + `Mutex` |
| Tokenisation | `Dispatchers.Default` |
| UI state updates | main thread via `viewModelScope` |

Shared mutable state:

| State | Guard |
| --- | --- |
| CPython interpreter | `interpreterLock: Mutex` |
| Cancellation tokens | `ConcurrentHashMap<sessionId, ExecutionCancellation>` |
| UI state | `MutableStateFlow` (atomic updates) |
| Autosave job | cancelled and replaced on each keystroke |

Because the interpreter is a process-wide singleton, `installPackage`, `execute`, and `restart` serialise on one mutex. A second run of the same session requests a stop for the first before waiting.

---

## Key design decisions

| Decision | Rationale / consequence |
| --- | --- |
| Embed the Python glue as a Kotlin string | One source of truth for the bridge; no Python asset packaging step. Downside: the bridge is not directly testable as a `.py` file. |
| Sessions keyed by project name | Cheap persistence of variables across runs, scoped per project. Downside: stale globals after editing. |
| Cooperative stop/timeout via `sys.settrace` | Portable across Chaquopy; no thread killing. Downside: cannot interrupt blocking C calls or background threads. |
| File-based workspace | Simple, inspectable, no DB migrations. Downside: no transactions, no metadata, no project export. |
| Copy-on-install package staging | All-or-nothing PyPI updates and safe rollback. Downside: temporary disk usage ~2× the package set. |
| Pure-Python wheel policy | Guarantees the package can run on the bundled interpreter. Downside: excludes most scientific packages. |
| One activity, four routes | Minimal navigation surface; state survives tab switches. |
| Debug-signed releases | Zero secret management in CI. Downside: install-over-update friction and no Play distribution. |

---

## Extending the app

Common extension points:

1. **New screen** — add a route in `PythonIdeApp`, a composable, navigation item, and callbacks into the ViewModel.
2. **New repository operation** — add it to the interface in `IdeContracts.kt`, implement in `data/`, expose through `IdeViewModel`.
3. **New editor behaviour** — add a pure function to `EditorEngine` and unit-test it with the existing property-test style.
4. **New runtime capability** — extend the `BOOTSTRAP` Python string and its JSON contract, then update `ChaquopyPythonRuntime` parsing.
5. **New preference** — add to `IdeUiState`, load/save in the ViewModel with clamping, expose a control in Settings.

See [Contributing](Contributing) for a checklist.

---

## Related pages

- [Editor Engine](Editor-Engine) — the pure-Kotlin core.
- [Python Runtime Internals](Python-Runtime-Internals) — the Chaquopy bridge.
- [Storage & Data Layout](Storage-and-Data-Layout) — on-disk contracts.
- [Testing](Testing) — how each layer is exercised.
