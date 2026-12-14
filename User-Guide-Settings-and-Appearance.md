# Settings & Appearance

The **Settings** tab holds a small set of app-wide preferences. Every change is applied immediately and written to `SharedPreferences("ide_preferences")`, so it survives restarts and process death.

---

## Preference reference

| Setting | Key | Type | Range / values | Default |
| --- | --- | --- | --- | --- |
| Dark theme | `dark_theme` | Boolean | `true` / `false` | `true` |
| Dynamic colours | `dynamic_colors` | Boolean | `true` / `false` | `false` |
| Editor font size | `font_size` | Int | 11–28 sp | `15` |
| Execution timeout | `timeout_seconds` | Int | 1–120 s | `10` |

Values are clamped when loaded, so a corrupted or out-of-range preference cannot break the UI.

---

## Dark theme

- **On by default.**
- Selects `darkColorScheme()` / `lightColorScheme()` from Material 3.
- Affects every screen and the syntax colours (keywords use `primary`, strings use `tertiary`, comments use `error`).
- When toggled, the editor re-runs syntax colouring with the new palette after the usual 55/140 ms debounce.

The app does not follow the system theme automatically — this switch is the only control.

---

## Dynamic colours

- Uses Android 12+ (API 31) wallpaper-derived colours via `dynamicDarkColorScheme` / `dynamicLightColorScheme`.
- **Off by default**; enabling it on API 26–30 has no visual effect (the switch still stores the value).
- Dynamic colours replace the entire Material colour scheme, including editor syntax colours.

The Android manifest theme (`Theme.OfflinePythonIDE`) is a light Material theme with a warm `#F6F4F0` background for the window before Compose draws. Dark mode is applied inside Compose, not by the platform theme.

---

## Editor font size

- Slider from **11 to 28 sp**, default **15**, step 1 (the Slider declares 16 intermediate steps for a 17-value range).
- Applies to:
  - editor text,
  - line-number gutter,
  - the `# Write Python here…` placeholder,
  - line height (`fontSize + 7 sp`).
- The console always uses **12 sp**, independent of this setting.
- The status strip and other UI labels use Material typography, not the editor size.

---

## Execution timeout

- Slider from **1 to 120 seconds**, default **10**.
- Converted to milliseconds and passed to the runtime, which clamps to 250 ms–120 s.
- Enforced cooperatively at Python line events in the main script file; see [Running Code](User-Guide-Running-Code) for the limitations (blocking calls, threads, imported modules).
- Changing it affects the **next** run; an in-flight run keeps its original deadline.
- Persisted immediately on each slider move (the value is clamped in the setter).

---

## Where the UI shows these values

| Screen | Usage |
| --- | --- |
| Editor → Settings strip | Font size drives text and gutter |
| Console | Duration in ms from the last run (not a setting) |
| Settings footer | `Offline Python IDE · Python 3.11 · Android API 26+` |

---

## Notification and feedback behaviour

The app uses snackbars (Material 3 `SnackbarHost`) for transient messages:

- saves and rename/delete results,
- package install progress/outcomes,
- output truncation,
- stop/restart confirmations,
- errors from file operations.

Messages are one-shot: `LaunchedEffect(ui.notice)` shows the snackbar and immediately calls `dismissNotice()`, so rotation or recomposition does not repeat them.

There is no notification permission, no background notifications, and no sound/vibration.

---

## Navigation and back behaviour

- Four bottom destinations: **Editor**, **Projects**, **Packages**, **Settings**.
- Navigation uses `popUpTo(startDestination) { saveState = true }`, `launchSingleTop`, and `restoreState`, so tabs keep their scroll position and state.
- The system back button follows the Navigation Compose back stack; pressing back at the start destination exits the app.
- The app does not override back presses to warn about unsaved changes — autosave already handles ordinary edits.

---

## Preferences vs. project state

| Stored in `ide_preferences` | Stored in `ide_state` | Not persisted |
| --- | --- | --- |
| Theme, dynamic colours | Active project name | Open tabs |
| Font size | | Current file |
| Timeout | | Console output |
| | | Wrap toggle |
| | | Scroll positions (Compose state restoration only) |

Open tabs are reset on process death and on project switch; they are not part of preferences.

---

## Resetting settings

There is no "reset to defaults" button. To restore defaults you can:

1. Move each slider/switch back manually, or
2. Clear the app's storage in Android settings (this **also deletes projects and packages**), or
3. Use `adb` on a debuggable build:

```bash
adb shell run-as dev.cue.offlinepythonide \
  rm -f shared_prefs/ide_preferences.xml
```

Clearing `ide_preferences.xml` while the app is running may not take effect until it restarts.

---

## Related pages

- [Editor Guide](User-Guide-Editor) — what the font size affects.
- [Running Code](User-Guide-Running-Code) — timeout semantics.
- [Storage & Data Layout](Storage-and-Data-Layout) — preference file locations.
