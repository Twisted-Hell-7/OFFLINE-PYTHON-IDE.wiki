# CI & Releases

All automation lives in one GitHub Actions workflow:

```
.github/workflows/android-release.yml
```

It builds the debug APK, runs the host tests and lint, and publishes the APK as a **GitHub Release**. There is no GitLab CI configuration in the repository anymore; `.gitlab-ci.yml` was removed.

---

## Triggers

| Event | Build & test | Publish release |
| --- | --- | --- |
| Push to `main` | Yes | Yes — pre-release tagged `build-<run number>` |
| Push of a tag matching `v*` | Yes | Yes — release with that tag, marked latest |
| Pull request | Yes | No |
| Manual **Run workflow** | Yes | Yes — pre-release (same rules as a branch push) |

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:
  workflow_dispatch:
```

Tag pushes do not match the branch filter: a tag ref has no branch, so only the `v*` rule determines the release name.

---

## Permissions and concurrency

```yaml
permissions:
  contents: write

concurrency:
  group: android-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

- `contents: write` is required to create releases and tags; it is declared by the workflow itself.
- Pull-request runs are cancelled when a newer commit arrives; `main`/tag runs are **never** cancelled mid-flight, so a release cannot be cut in half.

For the release step to work, the repository must allow the workflow token to write. If it fails with a 403, enable:

**Settings → Actions → General → Workflow permissions → Read and write permissions**

---

## Job graph

```mermaid
flowchart LR
  B[build<br/>Build and test<br/>ubuntu-latest] --> R[release<br/>Publish GitHub Release<br/>ubuntu-latest]
```

The `release` job:

- `needs: build`,
- is skipped for pull requests (`if: github.event_name != 'pull_request'`),
- downloads the APK artifact produced by `build`.

---

## Build job, step by step

| Step | Details |
| --- | --- |
| Checkout | `actions/checkout@v6` |
| JDK | `actions/setup-java@v6`, Temurin **17** |
| Gradle | `gradle/actions/setup-gradle@v6` (dependency + wrapper caching) |
| Python | `actions/setup-python@v7`, **3.11** for Chaquopy's build-time Python |
| Android SDK | `android-actions/setup-android@v4` with `platform-tools`, `platforms;android-36`, `build-tools;36.0.0` |
| Gradle run | `./gradlew --no-daemon :app:testDebugUnitTest :app:lintDebug :app:assembleDebugAndroidTest :app:assembleDebug` |
| APK naming | copies `app-debug.apk` to `dist/offline-python-ide-<version>-<sha7>-debug.apk` |
| Artifact | `actions/upload-artifact@v6`, name `debug-apk`, 30-day retention, fails if no APK |

Environment for the build:

```yaml
env:
  GRADLE_OPTS: "-Dorg.gradle.daemon=false -Dorg.gradle.parallel=true"
```

### APK name

`app/build.gradle.kts` is parsed with `sed` for `versionName`:

```
offline-python-ide-1.0.0-b5e2a55-debug.apk
```

- `versionName` defaults to `0.0.0` if parsing fails.
- `GITHUB_SHA::7` is the short commit hash.
- The file keeps the `-debug` marker deliberately.

### Caching

`gradle/actions/setup-gradle` restores/saves:

- Gradle dependency caches,
- the Gradle wrapper distribution,
- build caches when configured.

The first run is therefore slower (several minutes); subsequent runs reuse caches.

---

## Release job, step by step

### Metadata resolution

```bash
if [[ "${GITHUB_REF}" == refs/tags/* ]]; then
  tag="${GITHUB_REF_NAME}"
  title="Offline Python IDE ${GITHUB_REF_NAME}"
  prerelease=false
else
  tag="build-${GITHUB_RUN_NUMBER}"
  title="Offline Python IDE build ${GITHUB_RUN_NUMBER}"
  prerelease=true
fi
```

| Trigger | Tag | Pre-release? | Marked latest? |
| --- | --- | --- | --- |
| `main` push / manual | `build-<run number>` | Yes | No |
| `v*` tag push | the tag itself | No | Yes |

`GITHUB_RUN_NUMBER` is monotonic per repository, so `build-2` followed by `build-3`, etc. Tag names can collide only if history is rewritten.

### Release creation

```yaml
uses: softprops/action-gh-release@v3
with:
  tag_name: ${{ steps.meta.outputs.tag }}
  name: ${{ steps.meta.outputs.title }}
  prerelease: ${{ steps.meta.outputs.prerelease == 'true' }}
  make_latest: ${{ steps.meta.outputs.prerelease == 'false' }}
  fail_on_unmatched_files: true
  files: dist/*.apk
```

- The tag is created at the pushed commit if it does not exist.
- One APK asset is attached under **Assets**.
- The release notes start with a direct download link generated from the APK name and tag, so the file is one click away from the release page.
- The release body links the commit and repeats the debug-signing warning.
- `fail_on_unmatched_files` turns a missing APK into a failed job rather than an empty release.

---

## Cutting a versioned release

```bash
# 1. Make sure main is green and the version is bumped.
#    Edit versionCode/versionName in app/build.gradle.kts.

# 2. Commit and push.
git add app/build.gradle.kts
git commit -m "release: 1.1.0"
git push github main

# 3. Tag and push the tag.
git tag -a v1.1.0 -m "Offline Python IDE 1.1.0"
git push github v1.1.0
```

Result: a non-pre-release GitHub Release `v1.1.0`, marked latest, with `offline-python-ide-1.1.0-<sha>-debug.apk`.

If you only push `main`, you get a `build-<n>` pre-release, which is useful for continuous testing but never becomes "latest".

### Deleting/retagging

If a tag build is wrong:

```bash
git push github --delete v1.1.0
git tag -d v1.1.0
# fix, then re-tag and push
```

Also delete the corresponding GitHub Release/tag in the UI (or with `gh release delete v1.1.0`), otherwise re-pushing the tag may fail or update unexpectedly.

---

## Downloading artifacts

| What | Where |
| --- | --- |
| Release APK | Release assets (`…/releases/download/<tag>/<apk>`) |
| Release list | `…/releases` — shows tags only; open a release for assets |
| Latest stable | `…/releases/latest` — 302s to the list while every build is a pre-release |
| Workflow artifact | Actions run summary → `debug-apk` (30 days) |

Release assets persist until you delete the release; artifacts expire.

> GitHub never shows assets on the releases *list*; they appear inside a release under **Assets** (or via the direct link at the top of the body). Because branch builds are pre-releases, there is no "Latest" badge until you push a `v*` tag.

Direct example:

```
https://github.com/Twisted-Hell-7/OFFLINE-PYTHON-IDE/releases/download/build-2/offline-python-ide-1.0.0-b5e2a55-debug.apk
```

---

## History and known issues

### First pipeline failure (fixed)

The initial run failed at the SDK step:

```
Install Android SDK packages  X  sdkmanager: command not found (exit 127)
```

`ubuntu-latest` no longer exposes `sdkmanager`/`ANDROID_HOME` by default. The fix was to use `android-actions/setup-android@v4` with an explicit package list.

### Successful run

The next push produced a green run:

- Build and test: ✅ (~3–4 min)
- Publish GitHub Release: ✅ (~20 s)
- Release `build-2`, APK 38.2 MB, state `uploaded`

### Warnings you may still see

| Warning | Meaning | Action |
| --- | --- | --- |
| *Gradle 8.13 is out of date* | Gradle 8.13 is past its support window | Optional: bump the wrapper (and verify AGP compatibility) |
| Node 20 deprecation on actions | Older action majors use Node 20 | Already addressed by the current majors (checkout v6, setup-java v6, setup-python v7, setup-gradle v6, artifact v6/v7, gh-release v3) |

Warnings do not fail the job.

---

## Troubleshooting CI

| Symptom | Cause | Fix |
| --- | --- | --- |
| Workflow never starts | Actions disabled, or the workflow file is not on the default branch | Enable Actions; merge/push the workflow to `main` |
| `Resource not accessible by integration` during release | Token lacks write permission | Settings → Actions → General → Workflow permissions → Read and write |
| `sdkmanager: command not found` | Missing setup step | Use `android-actions/setup-android` |
| `Failed to install … build-tools;36.0.0` | SDK repository/network hiccup | Re-run; verify package name |
| Chaquopy can't find Python | `setup-python` missing or wrong version | Keep Python 3.11 step before Gradle |
| Gradle OOM | Runner memory ceiling | Reduce parallelism or `org.gradle.jvmargs` |
| Release created without APK | Artifact missing / glob mismatch | `fail_on_unmatched_files` should fail instead; check upload step |
| Duplicate runs | Two pushes / manual dispatch | Concurrency group helps only for PRs by design |

Logs:

```bash
gh run list --repo Twisted-Hell-7/OFFLINE-PYTHON-IDE
gh run view <run-id> --log-failed
gh run watch <run-id>
```

---

## Relationship to the old GitLab pipeline

The previous GitLab CI (removed in commit `e94a4a2`) did:

- build/test on every push,
- upload the APK to the GitLab Generic Package Registry,
- create a GitLab Release tagged `ci-<pipeline-iid>`.

It never produced a successful pipeline on GitLab (the single pipeline failed with zero jobs), so no GitLab releases exist. The GitHub workflow replaces that flow end to end.

Repository remotes:

```
origin  https://gitlab.com/lenkasunil722/offline-python-ide.git
github  https://github.com/Twisted-Hell-7/OFFLINE-PYTHON-IDE.git
```

Push to `github` to run the workflow; the GitLab copy is not wired to CI and is not automatically updated.

---

## Related pages

- [Building from Source](Building-from-Source) — the same steps locally.
- [Testing](Testing) — what the Gradle invocation covers.
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — app-level problems.
- [Security & Privacy](Security-and-Privacy) — why releases are debug-signed.
