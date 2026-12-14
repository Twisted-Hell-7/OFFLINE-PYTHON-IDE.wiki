# Editor Guide

The **Editor** tab is the main workspace: a plain-text Python editor with syntax colouring, a line-number gutter, file tabs, and an attached console.

This page documents exactly how the editor behaves, including the small quirks that are easy to miss.

---

## Screen anatomy

```
┌──────────────────────────────────────────────────────┐
│ [Py]  Project name                    [Save] [Term]  │
│       main.py                                        │
├──────────────────────────────────────────────────────┤
│ [ main.py × ] [ helper.py × ] …                      │  ← tabs (scroll horizontally)
├──────────────────────────────────────────────────────┤
│ [▶ Run] / [■ Stop]  [find/replace] [Line]  Wrap [ ] │
├──────────────────────────────────────────────────────┤
│  1 │ # Welcome to your offline Python workspace      │
│  2 │ print('Hello from Python!')                     │
│    │                                                  │
│    │                                                  │
├──────────────────────────────────────────────────────┤
│ ⧉ Python 3.11 · Ln 1, Col 1               39 chars   │
├──────────────────────────────────────────────────────┤
│ Console  12 ms        [copy] [restart] [close]       │
│ …output…                                             │
│ [ stdin for next run · one answer per line         ] │
└──────────────────────────────────────────────────────┘
```

- **Header** — project name, active file path, manual **Save**, and **console toggle**.
- **Tabs** — every file you open in the session, in most-recently-opened order (see below).
- **Toolbar** — Run/Stop, find & replace, go-to-line, word-wrap switch.
- **Gutter** — one number per line, rendered in a separate `LazyColumn`.
- **Status strip** — language label, 1-based line/column of the caret, and character count.
- **Console** — collapsible output pane with stdin queue.

---

## Tabs

| Behaviour | Detail |
| --- | --- |
| Opening | Tapping a file in **Projects** or selecting a tab calls `openFile(path)` |
| Ordering | The newly opened path is removed from the list and appended to the end, so the current tab is always last |
| Switching | `selectTab` is an alias for `openFile`; the current file is saved first |
| Closing | The × button removes the tab. Closing the last remaining tab is a no-op. If you close the *active* tab, the previously-opened tab (the new last item) is opened |
| Switching projects | Tabs are reset to a single file — `main.py` for a new project, or the first `.py` file found for an existing one |
| Duplicates | Impossible: `openTabs` is a `List<String>` filtered with `- path` before appending |

The tab label shows only the base name (`path.substringAfterLast('/')`), so `utils/main.py` and `app/main.py` both display as `main.py`. The header line under the project name shows the full relative path.

### Unsaved changes

- There is **no dirty marker**.
- Typing schedules a save **650 ms after you stop typing**.
- **Save**, **Run**, switching files/projects, and creating/deleting files also save the active buffer first.
- If the process dies within that 650 ms window, the last few keystrokes can be lost.
- The editor state and the saved file share one source of truth: `IdeUiState.code`.

---

## Syntax highlighting

Highlighting is produced by a lightweight lexer in `EditorEngine.highlightTokens()` and applied as a Compose `VisualTransformation`. It does not parse Python.

| Token | Recognised as | Colour source |
| --- | --- | --- |
| `KEYWORD` | 35 Python keywords (`def`, `class`, `return`, `async`, …) | `MaterialTheme.colorScheme.primary` |
| `BUILTIN` | 45 common built-ins (`print`, `len`, `range`, …) | primary at 82% alpha |
| `STRING` | `'…'`, `"…"`, `'''…'''`, `"""…"""`, with backslash escapes | `colorScheme.tertiary` |
| `COMMENT` | `#` to end of line | `colorScheme.error` |
| `NUMBER` | Digits followed by letters/digits/`.`/`_` | fixed `#B7791F` (amber) |
| `DECORATOR` | Identifier whose preceding text, trimmed, ends with `@` | fixed `#9B72CF` (violet) |

### What it understands

- Comments terminate at `\n`; a `#` inside a string is not a comment.
- Strings may be single- or triple-quoted and may contain escaped characters (`\\`, `\"`, …).
- Triple-quoted strings span lines until the matching three quotes or end of file.
- Numbers consume trailing `.`, `_`, and letters, so `0xFF`, `1_000`, and `3.14j` become one token.

### What it does **not** understand

- **No f-string interpolation colouring** — an f-string is one `STRING` token, including its `{expressions}`.
- **No raw-string distinction** — `r"\d"` is parsed with normal escape handling (the colouring still works; it is only lexical).
- **No semantic highlighting** — user-defined functions, classes, parameters, and attributes are not coloured.
- **Decorator detection is textual** — any identifier preceded by `@` counts, including matrix-multiplication expressions like `a @b`.
- **Unterminated quotes** swallow the rest of the file into a single string token.
- No brackets/parenthesis matching, no error squiggles, no indent guides.

### Performance

Re-colouring is debounced:

- **55 ms** after the last edit for files up to 50,000 characters,
- **140 ms** for larger files,
- tokenisation runs on `Dispatchers.Default` (off the UI thread),
- the result is keyed on the theme's primary/tertiary/error colours, so switching themes re-colours the buffer.

Because the transformation uses `OffsetMapping.Identity`, every token offset maps 1:1 to the original text; the transformation never changes text length.

---

## Smart typing

Smart behaviour is applied only when the change is a **collapsed-cursor insertion** at the end (or inside) the buffer — the editor compares the old and new strings to find the inserted fragment.

### Bracket and quote pairing

| You type | Result |
| --- | --- |
| `(` | `()` with the caret inside |
| `[` | `[]` |
| `{` | `{}` |
| `'` | `''` |
| `"` | `""` |

A closing character is **not** inserted if the character immediately after the caret is already the same closer. For example, typing `(` before an existing `)` yields just `(`.

Typing a closer yourself (`)`, `]`, `}`, `'`, `"`) is not special-cased — the platform text field inserts it normally, so you can end up with `())` if you type `(` and then `)` too quickly. Pairing only applies to these five openers; multi-character edits, pastes, and selections are untouched.

### Smart indentation

When you press Enter:

1. The indentation of the **current line** is copied.
2. If the trimmed current line ends with `:`, `(`, `[`, or `{`, one extra indent unit (**4 spaces**) is added.
3. The caret lands after the new indentation.

Examples:

```python
if ready:⏎          →  if ready:
                          ␣␣␣␣
```

```python
    value = call(⏎   →      value = call(
                                ␣␣␣␣␣␣␣␣
```

There is **no auto-outdent**: typing `else:` after a block keeps whatever indentation is already on the line. Dedenting is manual. Tabs are preserved only as part of the copied leading whitespace; the inserted unit is four spaces.

---

## Find and replace

Open with the find/replace icon in the toolbar.

| Field / control | Behaviour |
| --- | --- |
| **Find** | Required; empty query disables *Replace all* |
| **Replace with** | May be empty (deletes matches) |
| **Match case** | **On by default**; off = case-insensitive using `Locale.ROOT` |
| **Match counter** | Updates live, e.g. `3 matches` |
| **Replace all** | Replaces every non-overlapping occurrence in the whole file, sets the caret to the end, and marks the buffer dirty (autosave follows) |

Notes:

- Matching is **literal**, not regex. The replacement string is inserted literally, so `$1` and `\n` are not interpreted.
- Search is non-overlapping: `aa` in `aaaa` finds offsets 0 and 2, not 0, 1, 2.
- There is no "replace one", "next", "previous", or selection-scoped replace.
- The dialog is dismissed after a successful *Replace all*.

---

## Go to line

The **Line** button opens a numeric-only dialog.

- Valid range is `1..lineCount`, clamped on submit.
- The caret moves to the **start of the target line**, and focus returns to the editor.
- The field filters out non-digits as you type.
- Line numbers use the same cached line-start array as the gutter, so what you see is what you jump to.

---

## Word wrap

The toolbar switch toggles wrapping:

- **Wrap** — long lines soft-wrap inside the editor width (default).
- **No wrap** — the editor gets a horizontal scroll bar and lines run off-screen.

This is local Compose state: it is **not** persisted across app restarts and does not live in `IdeUiState`.

---

## Typography and status

| Setting | Where it applies |
| --- | --- |
| Font size (11–28 sp, default 15) | Editor text, gutter numbers, placeholder text |
| Line height | Font size + 7 sp |
| Font family | Android monospace |
| Auto-correct | Disabled on the editor field |
| IME action | Default (newline) |

The status strip is computed from the caret and the cached line starts:

```
Python 3.11 · Ln <line>, Col <column>            <n> chars
```

Both line and column are 1-based. Column is measured in UTF-16 code units (the same units Kotlin strings use), so characters outside the BMP (emoji, some CJK extensions) count as two.

---

## The console pane

| Control | Action |
| --- | --- |
| **Run / Stop** | Executes or requests a cooperative stop (see [Running Code](User-Guide-Running-Code)) |
| Spinner | Visible while a run is in progress |
| Duration | Milliseconds reported by the Python helper for the last run |
| **Copy** | Copies `stdout + stderr` as plain text to the clipboard |
| **Restart** | Drops the saved Python globals for the active project and clears console output |
| **Close** | Hides the pane; use the header terminal icon to bring it back |
| stdin field | Up to 3 visible lines; one queued answer per line; cleared after a successful run |
| Empty state | *"Ready. Run a script to see output here."* |

stdout is rendered in the normal text colour and stderr in the theme's error colour, in a single scrollable column.

When the run exceeded the output cap, a snackbar reads **"Output was capped at 512 KB."**

---

## File-size limits

The editor refuses to open, save, or import files larger than **10 MB**:

- `readFile` → *"This file is larger than the editor's 10 MB safety limit."*
- `saveFile` → same message (measured in UTF-8 bytes).
- Import → *"Files over 10 MB are not imported into the editor."*

Large-but-valid files still work; only the size cap applies.

---

## Keyboard and clipboard notes

- Standard Android text selection, copy, cut, and paste are provided by `BasicTextField`.
- There is no custom Tab-key insertion, auto-complete popup, or bracket-deletion handling. Completion data exists in `EditorEngine.completions()` but is **not wired to the UI** in the current build.
- The editor keeps the file content in memory as a `TextFieldValue`; undo/redo is whatever the platform text field provides — the app has no undo UI of its own.

---

## Related pages

- [Projects Guide](User-Guide-Projects) — where the files come from.
- [Running Code](User-Guide-Running-Code) — what happens after **Run**.
- [Editor Engine](Editor-Engine) — the algorithms behind the editor.
- [Settings & Appearance](User-Guide-Settings-and-Appearance) — font size, theme, timeout.
