# Security & Privacy

This page describes the app's trust boundaries, the defenses implemented in code, and what the app deliberately does **not** protect against.

The short version: the app is a local tool, not a sandbox. It stores data in private storage, avoids unnecessary permissions, and hardens file/package handling — but user Python runs with the app's full privileges, and package archives are trusted once installed.

---

## Permissions and manifest

`app/src/main/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:name=".IdeApplication"
        android:allowBackup="false"
        android:fullBackupContent="false"
        android:icon="@drawable/ic_python_ide"
        android:label="Offline Python IDE"
        android:supportsRtl="true"
        android:theme="@style/Theme.OfflinePythonIDE"
        android:usesCleartextTraffic="false">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

| Declaration | Effect |
| --- | --- |
| `INTERNET` | Allows PyPI installs and lets user scripts make network calls |
| `allowBackup=false` + `fullBackupContent=false` | No ADB/cloud backup of app data |
| `usesCleartextTraffic=false` | HTTPS required for app and user network traffic |
| One `exported=true` activity | Launcher entry point only; no other components |
| No storage permissions | File access goes through the Storage Access Framework picker |
| No location, camera, contacts, notifications, etc. | — |

There is no `android:debuggable` flag in the manifest; debug builds get it from the build type.

---

## Trust model

```
┌──────────────────────────────────────────────────────────┐
│ Android app sandbox (UID dev.cue.offlinepythonide)        │
│                                                          │
│  Kotlin UI/logic  ──►  CPython 3.11  ──►  your scripts   │
│       │                    │                             │
│       ▼                    ▼                             │
│  app-private storage   network (INTERNET permission)     │
└──────────────────────────────────────────────────────────┘
```

| Asset | Trusted? | Notes |
| --- | --- | --- |
| The app's own code | Yes | — |
| Projects you write | Yes | You asked to run them |
| Packages installed from PyPI | Semi-trusted | TLS + wheel filtering, no hashes/signatures |
| Local `.whl`/`.zip` archives | Trusted by you | No verification of contents |
| Files imported into a project | Trusted | Treated as text |
| Other apps | No | Sandbox + canonical path checks |
| The network | No | HTTPS, but no certificate pinning |

Python code always runs with the app's UID. It can read/write the app's private files, open sockets (INTERNET is granted), and use any Python API available in the bundled interpreter. Android permissions not declared in the manifest remain unavailable.

---

## File-system defenses

### Project paths

Every project-relative path is validated and canonicalised:

```kotlin
require(relativePath.isNotBlank() && !relativePath.startsWith('/') && '\\' !in relativePath) {
    "Invalid relative path."
}
val root = currentRoot().canonicalFile
val result = File(root, relativePath).canonicalFile
require(result.path.startsWith(root.path + File.separator)) {
    "Path escapes the project folder."
}
```

Blocks:

- absolute paths,
- backslash separators,
- `..` traversal,
- symlink escapes (canonicalisation resolves links).

The project root and `<root>/.packages` are additionally protected from deletion.

### Saves

Writes go to `.<name>.saving` first, then replace the original, with a copy fallback. This limits partial-file corruption on crashes.

### Package archives (ZIP slip)

```kotlin
val relative = entry.name.replace('\\', '/')
require(relative.isNotBlank() && !relative.startsWith('/') && relative.split('/').none { it == ".." }) {
    "Archive contains an unsafe path."
}
val output = File(staging, relative).canonicalFile
require(output.path.startsWith(staging.canonicalPath + File.separator)) {
    "Archive path escapes its install folder."
}
```

- Rejects absolute entries and `..` segments.
- Re-checks canonical containment after resolution.
- Extracts into a fresh staging directory, renamed into place only on success.

### Uninstall safety

PyPI removals are driven by the distribution's `RECORD`:

- no `RECORD` → refuse (`"Package has no wheel RECORD; refusing an unsafe removal."`),
- files recorded by other distributions are never deleted,
- every path is canonicalised and checked against the site directory,
- empty directories are pruned.

Local archives can only be removed from the managed `installed/` root.

### Size limits

| Limit | Purpose |
| --- | --- |
| 10 MB per edited/imported file | Memory/UI protection |
| 100 MB per local archive | Prevents decompression bombs at the file level |
| 250 MB unpacked per package | Running-total check during extraction |
| 250 MB for the PyPI site | Checked before the atomic swap |
| 512 Ki characters per output stream | Prevents runaway output eating memory |

These limits are enforced synchronously; they are not configurable by the user.

---

## Network behavior

| Action | Network? |
| --- | --- |
| Editing, running scripts, importing files | No |
| Installing from a local archive | No |
| Installing from PyPI | Yes — `https://pypi.org/simple` only |
| Uninstalling | No |
| App startup | No |
| Analytics/crash reporting | None implemented |

pip is invoked with:

- `--index-url https://pypi.org/simple` (no extra indexes),
- `--only-binary=:all:` and universal-wheel filters,
- `--no-cache-dir`,
- `--timeout 20 --retries 2`,
- `--use-deprecated=legacy-certs` (uses the bundled certificate environment).

Because `usesCleartextTraffic=false`, plain HTTP is blocked at the platform level. There is no certificate pinning; trust is the device's CA store plus PyPI's TLS.

User scripts can make arbitrary network requests — the app cannot restrict them to PyPI.

---

## Package supply chain

| Check | Done? |
| --- | --- |
| HTTPS to PyPI | Yes |
| Universal pure-Python wheel only | Yes (pip `--platform/--implementation/--abi` flags) |
| Dependency resolution | Yes (still constrained to universal wheels) |
| Hash verification (`--require-hashes`) | No |
| Signature verification | No |
| Malware scanning | No |
| Content inspection of local wheels | No (filename check only) |

Installing a package is an explicit user action, and the package runs with the app's privileges the first time you import it. Treat third-party packages as code you are choosing to trust.

---

## Python execution boundaries

| Boundary | Reality |
| --- | --- |
| Process isolation | None — CPython runs in the app process |
| UID isolation | App UID only; cannot see other apps' data |
| Stop/timeout | Cooperative at line events in `main.py` |
| Blocking calls | Not interruptible until they return |
| Background threads | Not monitored |
| Imported modules | Not monitored by the trace hook |
| Memory limits | None beyond Android's process limits |
| File access | App-private storage; no SAF grants are passed to Python |

The cooperative stop is a usability feature, not a security control. A malicious script can ignore it (for example by looping inside a C function or a background thread).

---

## Data protection

| Aspect | Status |
| --- | --- |
| Storage location | App-private internal storage |
| Encryption at rest | Whatever the OS provides (file-based encryption on modern Android); the app adds none |
| Backup | Disabled by manifest |
| Export | None |
| Logging | No persistent logs; console output lives in memory |
| Clipboard | Only when you tap Copy |
| Screen capture protection | Not enabled (`FLAG_SECURE` absent) |
| Multi-user / work profile | Standard Android behavior; data is per user |

Anyone with an unlocked device and root/debug access can read the files. There is no app-level password or encryption.

---

## Build and distribution security

- Published APKs are **debug-signed**; the debug keystore is generated by the build machine.
- No secrets, keystores, or tokens are committed.
- CI uses the repository-scoped `GITHUB_TOKEN` with `contents: write` to create releases.
- The workflow installs third-party actions pinned to major version tags (not commit SHAs), which is convenient but less reproducible than SHA pinning.

For production distribution you should:

1. create a private release keystore,
2. store it and its passwords in encrypted CI secrets,
3. sign release builds,
4. ideally pin actions by commit SHA.

None of this is configured today.

---

## Threat model summary

| Threat | Mitigation | Residual risk |
| --- | --- | --- |
| Another app reading your code | Android sandbox | Rooted/compromised device |
| Path traversal via file names | Canonical containment | — |
| Zip-slip package archive | Entry + canonical checks | Malicious but valid package contents |
| Runaway output | 512 KiB writers | — |
| Huge file/package | 10/100/250 MB caps | Disk exhaustion by many small files |
| Malicious PyPI dependency | Wheel filter + TLS | No hash pinning; typosquatting |
| Malicious local package | None | You chose the file |
| Script escaping the app | Android UID sandbox | Script can use all app permissions and network |
| Backup exfiltration | Backup disabled | Screen capture, clipboard, rooted device |
| Update hijack | HTTPS + Android signature checks | Debug key is not secret; use a release key |

---

## Reporting security issues

There is no `SECURITY.md` or dedicated private channel in the repository. If you find a vulnerability:

1. Prefer a private report to the maintainer if a contact is available.
2. Otherwise open a minimal issue that describes the impact **without** publishing a working exploit.
3. Include: app version/commit, Android version, reproduction steps, and observed vs. expected behavior.

Please do not test against other people's devices or data.

---

## Related pages

- [Roadmap & Known Limitations](Roadmap-and-Known-Limitations) — missing hardening.
- [Python Runtime Internals](Python-Runtime-Internals) — where the boundaries are implemented.
- [Packages Guide](User-Guide-Packages) — package policy.
- [CI & Releases](CI-and-Releases) — signing and token usage.
