# Contributing

Thanks for considering a contribution. This page covers how to set up, which conventions to follow, and what a reviewable change looks like.

---

## Before you start

- Read [Architecture](Architecture) and the relevant user guide.
- For anything larger than a bug fix, open an issue first so the approach can be agreed on.
- Check [Roadmap & Known Limitations](Roadmap-and-Known-Limitations) for known gaps.
- Be aware of the project's scope: a small, local-first, pure-Python IDE.

---

## Setup

```bash
git clone https://github.com/Twisted-Hell-7/OFFLINE-PYTHON-IDE.git
cd OFFLINE-PYTHON-IDE
./gradlew :app:testDebugUnitTest :app:assembleDebug
```

Requirements are listed in [Building from Source](Building-from-Source): JDK 17, Android SDK 36, build-tools 36.0.0, and a 64-bit Python 3 for Chaquopy.

---

## Code map

| Area | Path | Notes |
| --- | --- | --- |
| UI | `app/src/main/kotlin/…/ui/` | Compose only; no repository imports |
| State | `ui/IdeViewModel.kt` | Single `IdeUiState`, `StateFlow` |
| Contracts | `domain/IdeContracts.kt` | Interfaces + data classes |
| Editor core | `domain/EditorEngine.kt` | Pure Kotlin, Android-free |
| Files | `data/FileProjectRepository.kt` | Path validation, atomic saves |
| Python bridge | `data/ChaquopyPythonRuntime.kt` | Includes the Python bootstrap string |
| Packages | `data/OfflinePackageRepository.kt` | ZIP handling, uninstall |
| DI | `di/AppModule.kt` | Hilt bindings |
| Tests | `app/src/test/`, `app/src/androidTest/` | JVM + device |

### Architectural rules

1. **UI never talks to `data/` directly.** Add a ViewModel method instead.
2. **Domain interfaces stay Android-free.**
3. **All state changes flow through `_state.update { … }`.** Do not mutate UI state from screens.
4. **Long work goes on `Dispatchers.IO`;** tokenisation on `Default`.
5. **Anything touching CPython takes `interpreterLock`.**
6. **New preferences must be clamped on load.**
7. **File operations must canonicalise and validate paths.**

---

## Common tasks

### Add a setting

1. Add a field to `IdeUiState` with a sensible default.
2. Load it in the `init` block with clamping; save it in a setter.
3. Add a control to `SettingsScreen` and wire it in `PythonIdeApp`.
4. Mention it in [Settings & Appearance](User-Guide-Settings-and-Appearance).

### Add a screen

1. Create `ui/YourScreen.kt` taking state + callbacks.
2. Add a `NavItem` in `PythonIdeApp`.
3. Add a `composable("your-route")` block.
4. Keep business logic in the ViewModel.

### Add a file operation

1. Add the method to `ProjectRepository`.
2. Implement it in `FileProjectRepository` with `resolve()` validation.
3. Expose it via the ViewModel and a UI action.
4. Add a test if it touches paths.

### Change the Python bridge

1. Edit the `BOOTSTRAP` string in `ChaquopyPythonRuntime.kt`.
2. Keep the JSON contract in sync with the Kotlin parser.
3. Ensure cleanup in a `finally` block.
4. Add or update an instrumentation test.
5. Document the behaviour in [Python Runtime Internals](Python-Runtime-Internals) and [Running Code](User-Guide-Running-Code).

> The bootstrap is a Kotlin string, so it is not linted as Python. Prefer small, well-named helpers and keep the `_cue_` prefix.

### Change the editor core

1. Add a pure function to `EditorEngine`.
2. Cover it with targeted JUnit tests.
3. If it is a property, consider extending the bounded 1M-case test.
4. Update [Editor Engine](Editor-Engine).

---

## Style

- Kotlin official style (`kotlin.code.style=official`), 4-space indents.
- Prefer small functions and immutable data.
- Follow the existing naming: `onXxx` callbacks, `…Repository`, `…Screen`.
- Compose: keep previews/tooling out unless useful; avoid new dependencies without discussion.
- Use `require(...)` with user-facing messages in repository code, as the rest of the codebase does.
- Do not add logging of user source or file contents.

### Dependencies

- Add versions to `gradle/libs.versions.toml`, then reference via the catalogue.
- Keep the footprint small; the app is intentionally dependency-light.
- Avoid libraries that duplicate Compose/Material features.

---

## Testing expectations

| Change | Minimum |
| --- | --- |
| `EditorEngine` | JVM unit tests, ideally property-style |
| Repositories | Tests with a temp directory |
| ViewModel logic | Coroutine tests |
| UI flows | Compose UI test where practical |
| Runtime bridge | Instrumentation test on a device/emulator |

CI must stay green:

```bash
./gradlew :app:testDebugUnitTest :app:lintDebug :app:assembleDebugAndroidTest :app:assembleDebug
```

Lint warnings are tolerated; errors are not. Do not add new warnings casually.

---

## Commit and PR guidelines

- One logical change per commit; explain **why** in the message.
- Reference issues where applicable.
- Include before/after behaviour and test evidence in the PR description.
- Update user-facing docs and this wiki when behaviour changes.
- Do not commit secrets, keystores, APKs, or generated build output.

Suggested commit prefixes used in history:

```
feat: …      new behaviour
fix: …       bug fix
docs: …      documentation
ci: …        workflow changes
test: …      tests only
refactor: …  no behaviour change
```

---

## Updating this wiki

Wiki sources live in `docs/wiki/` in the main repository, so they are versioned and reviewable with code. Publish with:

```bash
scripts/publish-wiki.sh
```

See the top of that script for the one-time GitHub setup step (the wiki git repository is created lazily by GitHub after the first page is saved in the web UI).

Guidelines:

- One topic per page; keep the sidebar in `_Sidebar.md` in sync.
- Use relative markdown links to page names (`[Testing](Testing)`).
- Label code excerpts that are copied from source.
- Update `Home.md` when adding or renaming pages.

---

## Reporting bugs

Include:

- app version and commit (`b9bdd82…`),
- Android version and device/ABI,
- exact steps,
- expected vs. actual,
- full console/traceback text,
- whether packages or network were involved.

For security issues, see [Security & Privacy](Security-and-Privacy#reporting-security-issues).

---

## Related pages

- [Architecture](Architecture)
- [Testing](Testing)
- [Building from Source](Building-from-Source)
- [Roadmap & Known Limitations](Roadmap-and-Known-Limitations)
