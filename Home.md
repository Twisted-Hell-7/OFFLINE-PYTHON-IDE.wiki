# Offline Python IDE — Wiki

**A local-first Python 3.11 workspace for Android.**

Offline Python IDE is a native Android application written in Kotlin with Jetpack Compose and Material 3. It embeds CPython 3.11 through [Chaquopy](https://chaquo.com/chaquopy/) so you can create projects, edit Python files, run scripts, and keep pure-Python packages on your phone or tablet — without a server and without a desktop.

This wiki is the long-form manual for the project. It covers the product, the internals, and the build/release pipeline.

---

## Quick links

| I want to… | Read |
| --- | --- |
| Install the app and run my first script | [Getting Started](Getting-Started) |
| Learn the editor shortcuts and behaviours | [Editor Guide](User-Guide-Editor) |
| Manage projects, files, and folders | [Projects Guide](User-Guide-Projects) |
| Understand execution, stdin, stop, and timeouts | [Running Code](User-Guide-Running-Code) |
| Install packages from PyPI or from a file | [Packages Guide](User-Guide-Packages) |
| Change the theme, font size, or timeout | [Settings & Appearance](User-Guide-Settings-and-Appearance) |
| Understand how the app is put together | [Architecture](Architecture) |
| Read the editor-core algorithms | [Editor Engine](Editor-Engine) |
| Read the CPython bridge line by line | [Python Runtime Internals](Python-Runtime-Internals) |
| Know exactly what is stored where | [Storage & Data Layout](Storage-and-Data-Layout) |
| Build an APK yourself | [Building from Source](Building-from-Source) |
| Run and extend the test suites | [Testing](Testing) |
| Understand the GitHub Actions release pipeline | [CI & Releases](CI-and-Releases) |
| Review the security model | [Security & Privacy](Security-and-Privacy) |
| Fix a problem | [Troubleshooting & FAQ](Troubleshooting-and-FAQ) |
| See what is *not* supported | [Roadmap & Known Limitations](Roadmap-and-Known-Limitations) |
| Contribute code | [Contributing](Contributing) |

---

## What the app is

| Area | Summary |
| --- | --- |
| Platform | Android 8.0+ (`minSdk` 26), targets API 36 |
| Language runtime | Embedded CPython **3.11** (Chaquopy 17), `arm64-v8a` + `x86_64` |
| UI | Kotlin 2.2.20, Jetpack Compose, Material 3, Hilt, Navigation Compose |
| Storage | App-private files for projects and packages; no storage permission required |
| Network | Only used when *you* start a PyPI install; scripts may also use it |
| Distribution | Unsigned-for-production debug APKs published as GitHub Releases |

### Feature snapshot

- **Projects** — multiple named projects, folders, Python files, import from device storage, rename and delete.
- **Editor** — syntax colouring, line-number gutter, tabs, smart indentation and bracket/quote pairing, find & replace, go-to-line, word wrap, adjustable font size, live line/column indicator.
- **Execution** — on-device CPython with separate stdout/stderr, tracebacks, duration, queued stdin, cooperative stop, restart, and a configurable timeout.
- **Packages** — online PyPI installation of pure-Python wheels (with dependency resolution) and offline installation of `.whl`/`.zip` archives, plus safe uninstall.
- **Appearance** — dark/light themes, optional Android dynamic colours.

### What it deliberately is *not*

- It is not a full IDE: there is no debugger, language server, type-aware completion, Git client, or terminal.
- It cannot run native-extension packages (NumPy, Pillow, pandas wheels with compiled code, etc.) and cannot build packages from source.
- It is not a sandbox: user code runs inside the app process under the app's UID.
- The published APKs are debug-signed and are not Play Store releases.

Read [Roadmap & Known Limitations](Roadmap-and-Known-Limitations) for the complete list.

---

## At a glance: versions

| Component | Version |
| --- | --- |
| Android Gradle Plugin | 8.13.2 |
| Gradle wrapper | 8.13 |
| Kotlin | 2.2.20 |
| Compose BOM | 2025.08.01 |
| Hilt | 2.57.1 |
| Chaquopy | 17.0.0 |
| Python | 3.11 |
| Java / Kotlin target | 17 |
| `compileSdk` / `targetSdk` / `minSdk` | 36 / 36 / 26 |
| App version | `1.0.0` (`versionCode` 1) |
| Application ID | `dev.cue.offlinepythonide` |

---

## Repository map

```
.
├── .github/workflows/android-release.yml   # build + GitHub Release pipeline
├── app/
│   ├── build.gradle.kts                    # Android + Chaquopy configuration
│   └── src/
│       ├── main/kotlin/dev/cue/offlinepythonide/
│       │   ├── IdeApplication.kt            # @HiltAndroidApp
│       │   ├── MainActivity.kt              # Compose entry point
│       │   ├── data/                        # repository implementations
│       │   ├── di/                          # Hilt bindings
│       │   ├── domain/                      # contracts + EditorEngine
│       │   └── ui/                          # Compose screens + ViewModel
│       ├── main/assets/pip-25.2-py3-none-any.whl
│       ├── test/                            # host-side unit tests
│       └── androidTest/                     # on-device smoke tests
├── gradle/libs.versions.toml                # dependency catalogue
├── docs/wiki/                               # source of this wiki
└── README.md
```

---

## Getting the app

- Prebuilt debug APKs: [Releases](https://github.com/Twisted-Hell-7/OFFLINE-PYTHON-IDE/releases)
- Source: `git clone https://github.com/Twisted-Hell-7/OFFLINE-PYTHON-IDE.git`
- Build instructions: [Building from Source](Building-from-Source)

---

## Wiki conventions

- Commands assume a Linux/macOS shell unless stated otherwise.
- File paths are relative to the repository root.
- "The app" means this Android application; "the runtime" means the embedded CPython instance.
- Code samples labelled *actual* are copied from this repository and may drift as the project evolves.

_Last reviewed: December 2026 · Applies to app version 1.0.0 and `main` at the time of writing._
