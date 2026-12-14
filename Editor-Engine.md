# Editor Engine

`domain/EditorEngine.kt` is the pure-Kotlin heart of the editor. It has **no Android dependencies**, so it runs in JVM unit tests and is exercised by one million deterministic property cases in CI.

This page documents every public function, its edge cases, and the algorithms behind them.

---

## Public API

```kotlin
object EditorEngine {
    enum class TokenKind { KEYWORD, BUILTIN, STRING, COMMENT, NUMBER, DECORATOR }
    data class Token(val start: Int, val end: Int, val kind: TokenKind)   // end exclusive
    data class Edit(val text: String, val cursor: Int)
    data class Completion(val label: String, val detail: String, val insertText: String)
}
```

| Function | Purpose |
| --- | --- |
| `lineCount(text)` | Number of lines (`1 + count('\n')`) |
| `lineForOffset(text, offset)` | 1-based line containing a character offset |
| `lineStartOffset(text, lineNumber)` | Character offset where a 1-based line starts |
| `lineStartOffsets(text)` | Cached array of every line start (0-based offsets) |
| `lineIndexForOffset(lineStarts, offset)` | 0-based line index via binary search |
| `offsetForLine(lineStarts, lineNumber)` | Offset for a 1-based line |
| `searchOffsets(text, query, matchCase)` | All non-overlapping match offsets |
| `replaceAll(text, query, replacement, matchCase)` | Replace every occurrence |
| `insertWithSmartPairing(text, cursor, inserted, indentUnit)` | Bracket/quote pairing and smart indent |
| `completions(prefix, limit)` | Prefix-filtered keyword/builtin/snippet list |
| `highlightTokens(source)` | Sorted, non-overlapping syntax tokens |

All offsets are UTF-16 indices into the original string (the same units Compose and Kotlin strings use). No function mutates its input.

---

## Line mapping

### `lineCount`

```kotlin
fun lineCount(text: String): Int = 1 + text.count { it == '\n' }
```

`""` → 1, `"a"` → 1, `"a\n"` → 2 (the empty trailing line counts).

### `lineForOffset`

Linear scan from 0 to the coerced offset, counting newlines, starting at 1. `offset` is clamped to `0..length`. Complexity **O(offset)** per call.

### `lineStartOffset`

Returns `0` for line ≤ 1. Otherwise scans for the *n−1*-th newline and returns the index after it. If the line does not exist, returns `text.length`. Complexity **O(n)**.

### `lineStartOffsets`

Builds the whole index once:

```kotlin
starts[0] = 0
for (index in text.indices) {
    if (text[index] == '\n') {
        if (count == starts.size) starts = starts.copyOf(starts.size * 2)
        starts[count++] = index + 1
    }
}
```

- Initial capacity 16, doubled as needed.
- Result is trimmed with `copyOf(count)`, so `starts.size == lineCount(text)`.
- Always contains at least `0` (even for empty text).

### `lineIndexForOffset`

```kotlin
val found = lineStarts.binarySearch(target)
return (if (found >= 0) found else -found - 2).coerceIn(0, lineStarts.lastIndex)
```

- Returns a **0-based** line index.
- An offset equal to a line start returns that line.
- Offsets between starts return the preceding line.
- Offsets beyond the last start clamp to the last line.

### `offsetForLine`

```kotlin
lineStarts.getOrElse((lineNumber - 1).coerceAtLeast(0)) { lineStarts.lastOrNull() ?: 0 }
```

1-based input; line 0 or negative maps to the first line start; too-large lines map to the last.

### Why the cache exists

The UI needs line starts for three things at once: the gutter (one row per line), the caret's line/column, and go-to-line. Building the array once per text change (`remember(editorValue.text)`) avoids O(n) scans on every keystroke and keeps the three readouts consistent.

---

## Search

### `searchOffsets`

```kotlin
fun searchOffsets(text: String, query: String, matchCase: Boolean = false): List<Int>
```

| Aspect | Behaviour |
| --- | --- |
| Empty query | Returns an empty list |
| Case-sensitive | Direct `indexOf` |
| Case-insensitive | Lowercases both sides with `Locale.ROOT` |
| Overlaps | Never: after a hit, scanning resumes at `hit + max(1, query.length)` |
| Order | Ascending offsets |

Examples:

- `searchOffsets("aaaa", "aa")` → `[0, 2]`
- `searchOffsets("Marker marker", "marker")` → `[0, 7]` (default `matchCase = false`)
- `searchOffsets("", "x")` → `[]`

> **Unicode caveat:** case-insensitive matching lowercases the whole string. For characters whose lowercase form has a different length (notably `İ` → `i̇`), the returned offsets refer to the lowercased string and may not line up with the original. ASCII and common scripts are unaffected.

### `replaceAll`

```kotlin
fun replaceAll(text: String, query: String, replacement: String, matchCase: Boolean = true): String
```

- Empty query → unchanged text.
- `matchCase = true` → `String.replace` (literal, all occurrences).
- `matchCase = false` → `Regex(Regex.escape(query), IGNORE_CASE).replace(text) { replacement }`.

Using a lambda means the replacement is inserted **literally**: `$`, `\`, and `$1` are not interpreted as group references. Matching remains non-overlapping and operates on the lowercased form only for comparison, so original casing is preserved in untouched text.

The UI calls this from the find/replace dialog and moves the caret to the end of the resulting buffer.

---

## Smart insertion

```kotlin
fun insertWithSmartPairing(
    text: String,
    cursor: Int,
    inserted: String,
    indentUnit: String = "    ",
): Edit
```

The editor calls this only when the user types a single character into a collapsed selection (it detects this by diffing old and new text). The function itself is unconditional.

### Bracket and quote pairing

For `inserted.length == 1` and one of:

| Opener | Closer |
| --- | --- |
| `(` | `)` |
| `[` | `]` |
| `{` | `}` |
| `'` | `'` |
| `"` | `"` |

it inserts `opener + closer` and places the caret between them — **unless** the character immediately after the caret already equals the closer, in which case only the opener is inserted.

```
text="print()", cursor=6, inserted="("  →  "print(()" ?  no: after is ")", so insert "(" only
text="",        cursor=0, inserted="'"  →  "''", cursor=1
```

Typing a closer is never intercepted; no auto-skip.

### Newline / smart indent

When `inserted == "\n"`:

```kotlin
val line = before.substringAfterLast('\n')
val base = line.takeWhile { it == ' ' || it == '\t' }
val trim = line.trimEnd()
val continues = trim.endsWith(':') || trim.endsWith('(') || trim.endsWith('[') || trim.endsWith('{')
val indent = base + if (continues) indentUnit else ""
```

- Copies the current line's leading spaces/tabs.
- Adds one indent unit (four spaces by default) when the trimmed line ends with `:`, `(`, `[`, or `{`.
- Never removes indentation.
- The caret lands at the end of the inserted indentation.

### Anything else

Plain insertion at the coerced cursor, caret after the inserted text.

---

## Completions

The backing dataset is built once:

| Source | Count | `detail` | `insertText` |
| --- | --- | --- | --- |
| Keywords | 35 | `"Python keyword"` | the word |
| Built-ins | 45 | `"Python built-in"` | `word(` |
| Snippets | 4 | `"Main guard"`, `"Function definition"`, `"For loop"`, `"Class definition"` | see below |

Snippet insert texts:

```python
if __name__ == '__main__':
    <caret>

def function_name():
    pass

for item in items:
    <caret>

class ClassName:
    pass
```

Then:

```kotlin
distinctBy { it.label }.sortedBy { it.label }
```

> **Duplicate-label detail:** `def`, `for`, and `class` already exist as keywords, so `distinctBy` keeps the keyword entries and **drops their snippet variants**. Only the main-guard snippet survives with its multi-line insert text. The builtins' `insertText` still appends `(`, e.g. `print(`.

### `completions(prefix, limit = 12)`

- Blank prefix → empty list.
- Case-insensitive `startsWith` on the label.
- `limit` clamped to `1..100`.
- Result is already alphabetically sorted.

The function exists and is unit-tested, but **the current UI does not display a completion popup**; it is a building block for a future inline completion feature.

---

## Syntax tokenisation

```kotlin
fun highlightTokens(source: String): List<Token>
```

Single left-to-right pass, no allocations beyond the result list and substrings needed for identifier lookup. Guarantees (asserted by the million-case test):

- tokens are sorted by start offset,
- `start < end`,
- `end ≤ source.length`,
- no token overlaps its predecessor.

### Rules in order

| Input | Action |
| --- | --- |
| `#` | Comment from `#` to before the next `\n` |
| `'` or `"` | String; detects a triple quote when the next two characters match; handles `\` escapes; runs to the closing quote or EOF |
| digit | Number; consumes letters, digits, `.`, `_` |
| letter or `_` | Identifier; consumes letters, digits, `_`; then classifies |
| anything else | Skipped |

Identifier classification:

```kotlin
KEYWORD  if word in keywords
BUILTIN  if word in builtins
DECORATOR if source.substring(0, start).trimEnd().endsWith('@')
otherwise no token (plain identifiers are not highlighted)
```

### Keywords (35)

```
False None True and as assert async await break class continue def del elif else
except finally for from global if import in is lambda nonlocal not or pass raise
return try while with yield
```

### Built-ins (45)

```
abs all any bool bytes callable chr classmethod dict dir enumerate filter float
format getattr hasattr hash help id int isinstance iter len list map max min
object open print property range repr reversed round set slice sorted
staticmethod str sum super tuple type zip
```

### Edge cases

- **Unterminated strings** consume everything to EOF as one `STRING` token; there is no error reporting at this layer.
- **Decorators** are detected by looking backwards for `@` after trimming whitespace — so `a @b` marks `b` as a decorator (matrix multiplication false positive), and `@decorator` marks `decorator`.
- **Numbers** swallow letters: `123abc` is a single number token; `3.14.15` is one token.
- **f-strings** are plain strings; `{expr}` inside is not tokenised.
- **Comments inside strings** are ignored correctly because strings are consumed first.
- **Performance:** for each identifier, `substring(0, start).trimEnd()` creates a new string, making tokenisation potentially **O(n²)** on pathological files full of identifiers. Normal source files are fine; a future optimisation could track "previous significant char" instead.

---

## Tests

`app/src/test/kotlin/.../MillionEditorCasesTest.kt` runs:

1. `cachedLineIndexMatchesExistingLineHelpers` — cross-checks `lineStartOffsets`/`lineIndexForOffset`/`offsetForLine` against the linear helpers for several sources, every offset, and every line.
2. `oneMillionEditorPropertyCases` — 1,000,000 deterministic iterations over generated sources, asserting:
   - line count,
   - offset → line and line start,
   - token range invariants and keyword/builtin/comment presence,
   - search hit and replace result,
   - smart pairing for each opener type,
   - smart indentation after `if ready:`,
   - completion of `pri` → `print`,
   - a rolling checksum that must be non-zero.

The count refers to **property inputs**, not one million app launches or Python runs. The suite is bounded and memory-stable, and usually completes in a few seconds.

### Not covered by the property test

- case-insensitive search/replace,
- decorator, string, number token classification,
- triple-quoted strings,
- `lineStartOffsets` reuse across edits,
- the UI's diff-based decision to invoke smart pairing.

Those are candidates for future targeted tests.

---

## Related pages

- [Editor Guide](User-Guide-Editor) — how these functions appear to the user.
- [Architecture](Architecture) — where `EditorEngine` sits.
- [Testing](Testing) — full suite overview.
