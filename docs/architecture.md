# Architecture

This document describes the internal structure and data flow of vs-intouch-extension. The goal is that you can pick up the splitter flow again within 30 minutes even when coming back six months later.

The **reasons** behind design decisions are in [DESIGN.md](design.md); this document covers only **what is connected to what, and how**.

---

## 1. Modules

The extension has two independent paths:

```
                     +-------------------------+
                     |  VSCode activate()      |
                     |  (src/extension.ts)     |
                     +------------+------------+
                                  |
         +------------------------+------------------------+
         |                                                 |
         v                                                 v
+-----------------------+                       +----------------------+
|  Highlighting path    |                       |  Splitter path       |
|                       |                       |                      |
|  parser.ts            |                       |  commands/split.ts   |
|    └─ web-tree-sitter |                       |    └─ splitter/      |
|       (WASM)          |                       |       (no vscode)    |
|                       |                       |                      |
|  semanticTokensProvider                       |                      |
|    └─ highlights.scm  |                       |                      |
+-----------------------+                       +----------+-----------+
                                                           ^
                                                           |
                                                +----------+-----------+
                                                |  CLI entry point     |
                                                |  scripts/split-cli.ts|
                                                +----------------------+
```

**Key boundary**: [src/splitter/](../src/splitter/) has **no VSCode dependency**. Both the CLI ([src/scripts/split-cli.ts](../src/scripts/split-cli.ts)) and the VSCode command ([src/commands/split.ts](../src/commands/split.ts)) call the same `splitProject()`.

| Path | Entry point | Dependencies |
|---|---|---|
| Highlighting | `activate()` → `IntouchSemanticTokensProvider` | vscode, web-tree-sitter |
| Splitter (VSCode) | `intouch.splitExport` command → `runSplitCommand` | vscode |
| Splitter (CLI) | `npm run split` → `main()` | Node fs/path only |

---

## 2. Splitter pipeline

`splitProject(text)` ([src/splitter/index.ts](../src/splitter/index.ts)) is a composition of three functions:

```
text
  │
  ▼ parseSections(text)
ParseResult { sections, warnings, terminator }
  │
  ▼ buildLayout(sections)
LayoutResult { files, warnings }
  │
  ▼ writeFiles(result, opts)        ← disk I/O happens only here
WriteOutcome { written, cancelled }
```

**Input/output types**: [src/splitter/types.ts](../src/splitter/types.ts)

- `Section { kind, name, category?, startLine, endLine, text }` — the logical unit of splitting
- `SplitFile { pathParts, content }` — the unit written to disk (the path is an array, independent of the OS separator)
- `SplitWarning { code, message, line? }` — 5 codes (`truncated_first_line`, `unknown_top_level`, `empty_instance_name`, `duplicate_name`, `orphan_script_instance`)

**`SectionKind` has 3 values**:
- `'window'` — Window Report (one window = one file)
- `'scriptInstance'` — instances of the 6 script categories
- `'databaseReport'` — Tagname Dictionary (single file)

---

## 3. parseSections state machine

[src/splitter/parseSections.ts:123-311](../src/splitter/parseSections.ts#L123-L311) is a simple accumulator that scans the text line by line and builds up a `Pending` array. It has 3 state variables:

| Variable | Meaning | When it changes |
|---|---|---|
| `currentIdx` | The `pendings` index of the currently open section (`undefined` if none) | Set in `openSection()`, cleared in `closeAt()` |
| `activeCategory` | The category of the most recently seen banner ([categories.ts](../src/splitter/categories.ts)) | Changes on a banner match, a Window/DB Report, or an orphan instance match |
| `pendingStart` | The line index where an empty instance line occurred (the first trigger fallback uses it as startLine) | Set on an empty instance such as `Application Script:`, cleared on a banner/window/DB Report match. A trigger fallback firing does not clear it by itself — several triggers (Startup/periodic/Shutdown, etc.) can come under the same empty instance, so the gate must stay open for each to open its own section |

### State transitions per line type

| Line pattern | Action | `currentIdx` | `activeCategory` | `pendingStart` |
|---|---|---|---|---|
| `Window Report for "..."` | Open a new window section | new index | reset to undefined | reset to undefined |
| `Database Report Printed On :` | Open a new databaseReport section | new index | reset to undefined | reset to undefined |
| Category banner (`Application Scripts`, etc.) | Close the current section, activate the category | undefined | the banner's category | reset to undefined |
| Named instance (`Condition Script: TAG`) | Open a new scriptInstance section | new index | kept | reset to undefined |
| Empty instance, not a `nameField` category (`Application Script:`) | Close the current section, set pendingStart | undefined | kept | current line index |
| Empty instance, `nameField` category (`Condition Script:`, only a condition expression without a name) | Immediately open a new scriptInstance section with an empty name (`''`) — does not wait for a trigger | new index | kept | irrelevant (unused) |
| `nameField` line (`    Comment: ...`) AND the current section's name is `''` | If the captured text is not empty, fill in that section's name | kept | kept | kept |
| Trigger line (`    Script While ...:`) AND `pendingStart !== undefined` (i.e. a category with `triggerFallback` and no `nameField`) | Close the previous trigger section (if any), open a new section (the first trigger from pendingStart+1, later triggers from their own line) | new index | kept | kept (reused for the next trigger in the same empty instance) |
| Any other line | No change (body of the current section) | kept | kept | kept |
| EOF | Close the last section (`closeAt` settles a fallback name for empty names) | undefined | — | — |

**`triggerFallback` vs `nameField`**: both start from the same signal — "the instance line has no name" (`raw === ''`) — but have opposite purposes. `triggerFallback` (Application Script) creates **a separate file** per trigger — getting the name from the trigger line. `nameField` (Condition Script) **merges** several triggers **into one file** — getting the name from a body field unrelated to the triggers (`Comment:`), and keeping the `Script <trigger>:` labels in the output instead of removing them. A category never needs both fields at once (they are currently used mutually exclusively). See [DESIGN.md §8](design.md#8-condition-script-namefield-comment-based-merging) for the background.

### Recovering orphan instances

When an instance line is encountered while `activeCategory === undefined` ([src/splitter/parseSections.ts:218-230](../src/splitter/parseSections.ts#L218-L230)) — to handle exports missing a banner, the category is inferred backwards from the instance regexes and a warning (`orphan_script_instance`) is recorded.

### Filling in a missing `W` on the first line

InTouch exports sometimes lose the `W` on the first line and start with `indow Report for ...`. [src/splitter/parseSections.ts:161-170](../src/splitter/parseSections.ts#L161-L170) adds the `W` back automatically and raises a warning (`truncated_first_line`).

### Post-processing (building the section text)

In the final mapping of `parseSections`, in order:

1. Strip trailing whitespace from every line and filter out `LAST_MODIFIED` lines (all sections). Blank lines between code paragraphs are kept
2. If the category has `bodyStartField`, cut from its first match (`trimToBodyStart`) — for exports where a copy duplicating a body field appears after the instance header (the repeated condition expression in Condition Scripts). **With no match, the original is kept**
3. If the category has `stripFieldLine`, remove matching lines (`stripFieldLines`) — for field lines repeating information already shown in the file name (a Key Script's `Key: <combo>`, a Condition Script's `Comment:`). If both sides of a removed line are blank, one trailing blank line is removed too
4. For `scriptInstance`, apply `dedentScriptBodies(slice, preserveLabels)` — `preserveLabels` is whether the category has `nameField`
5. For `scriptInstance` whose category does **not** have `nameField`, filter out `TRIGGER_LABEL` (`Script ...:`) lines — `nameField` categories (Condition, etc.) merge several triggers into one file, so the labels are kept to tell them apart
6. Remove leading and trailing blank lines (`trimBlankEdges`)
7. For `stripBraceWrapper` categories (QuickFunction, ActiveX), remove the first line (`FuncName( )   {`) and the last line (`}`)
8. Remove leading and trailing blank lines again — removing the wrapper exposes the blank lines inside it
9. Join with the original line terminator (`\r\n` / `\n`) and end the file with one terminator

**Order dependency**: step 6 (removing leading and trailing blank lines) must come before step 7 (`stripBraceWrapper`) for the `{` and `}` pattern matches to work.

### Two dedent modes

The trigger-anchor path of `dedentScriptBodies` splits on `preserveLabels`:

| Mode | Target | Label | Body |
|---|---|---|---|
| `false` (default) | Categories whose labels are removed in step 5 anyway (Application, Key, etc.) | Unchanged (removed anyway) | Down to column 0 via `dedentByMin` |
| `true` | `nameField` categories (Condition) | Moved to column 0 | Moved left only by the label's indentation — preserves indentation relative to the label |

With `preserveLabels: true`, pushing the body to column 0 would put the kept label and the body in the same column and lose the block structure, so the whole block moves only by the label's indentation (`shiftBlockByLabelIndent`). Example: label 8 spaces, body 16 spaces → label 0, body 8.

See [DESIGN.md §5](design.md#5-script-body-auto-dedent) for the `dedentScriptBodies` branching, [DESIGN.md §6](design.md#6-removing-output-file-headers-and-wrappers) for the header/wrapper removal decision, and [DESIGN.md §9](design.md#9-condition-script-output-shape-deduplication--relative-indentation) for the Condition Script output shape.

---

## 4. Category branching

[src/splitter/buildLayout.ts:39-50](../src/splitter/buildLayout.ts#L39-L50) builds the output path per `kind`:

| kind | Path pattern | Sanitize function | Notes |
|---|---|---|---|
| `window` | `windows/<name>.txt` | `sanitizeWindowName` | Spaces preserved, `%`→`pct` |
| `databaseReport` | `database_report.txt` | (fixed name) | Single file |
| `scriptInstance` | `<category>/<name>.txt` | `sanitizeIdentifier` (preserveIdentifier) or `sanitizeScriptName` | Branches by category definition |

**Why a 3-way branch?** The three kinds of output differ structurally:
- A Window Report is one chunk including the window objects, Link Details, and Window Scripts — flattened under `windows/` without category folders
- A Database Report is the Tagname Dictionary, so it is always a single file — there is no category at all
- The script categories (6 kinds) are homogeneous paths defined in [categories.ts](../src/splitter/categories.ts) by banner/instance regexes, folder names, and `preserveIdentifier`

Duplicate paths are avoided by `dedupe()` with `_2`, `_3` suffixes, recording a `duplicate_name` warning.

---

## 5. Highlighting pipeline

[src/semanticTokensProvider.ts](../src/semanticTokensProvider.ts) converts tree-sitter captures into VSCode semantic tokens.

```
Document text
  │
  ▼ parser.parse(text, oldTree?)        ← oldTree on incremental updates
Tree (cache: trees Map<uri, {version, tree}>)
  │
  ▼ query.captures(rootNode)
QueryCapture[]                           ← @keyword, @function, etc.
  │
  ▼ resolveMapping(capture)              ← BARE_COMMAND/BUILTIN reclassification
{ type, mods? }
  │
  ▼ pushNodeRange / scanCommentForTodos
PendingToken[]
  │
  ▼ sort by (line, col) → builder.push
SemanticTokens
```

### Cache key

The `trees` Map key is `document.uri.toString()`, and the value is `{ version, tree }`. `getOrParseTree` reuses the tree if the version matches; otherwise it `delete()`s the previous tree and parses anew. `forget()` cleans up closed documents.

### Incremental update

`onDidChangeTextDocument` → `applyEdits()` applies `tree.edit()` for the changes in reverse order (largest offset first), then reparses with `parser.parse(text, oldTree)`. tree-sitter reuses unchanged subtrees.

### Capture → token mapping

`CAPTURE_MAP` in [src/semanticTokensProvider.ts:35-49](../src/semanticTokensProvider.ts#L35-L49) is the primary mapping. For `@function` captures, `resolveMapping()` branches further:

- If the parent is `command_statement` and the name is in `BARE_COMMAND_KEYWORDS` → `keyword`
- If the name is in `BUILTIN_FUNCTIONS` → `function + defaultLibrary` modifier
- Otherwise → `function`

This branching moved to the JS side because the `#match?` predicate in highlights.scm cannot take a case-insensitive regex inline.

### TOKEN_TYPES / TOKEN_MODIFIERS order

In the two arrays in [src/semanticTokensProvider.ts:9-26](../src/semanticTokensProvider.ts#L9-L26), **the declaration order is the numeric ID**. SemanticTokensBuilder encodes indexes in this order, so **reordering them shifts every existing token**. Always append to the end.

### TextMate grammar (bracket colorization only)

[syntaxes/intouch.tmLanguage.json](../syntaxes/intouch.tmLanguage.json) defines only two scopes: `string.quoted.double.intouch` and `comment.block.intouch`. Semantic tokens override the actual coloring, so the TextMate rules are invisible to users. It exists because VSCode bracket pair colorization looks at the `string` scope to exclude brackets inside strings from counting. See [DESIGN.md §7](design.md#7-keeping-the-textmate-grammar-for-bracket-colorization) for the decision background.

---

## 6. VSCode ↔ CLI division of labor

Both entry points call the same `splitProject()` + `writeFiles()` combination, but **their logging and conflict-handling UX differ**.

| Item | VSCode ([commands/split.ts](../src/commands/split.ts)) | CLI ([scripts/split-cli.ts](../src/scripts/split-cli.ts)) |
|---|---|---|
| Input selection | URI argument → active editor → showOpenDialog | argv (several files at once) |
| Progress log | Start/in-progress/done lines in the `InTouch Split` OutputChannel | stdout/stderr |
| Conflict handling | Modal `Overwrite all` / `Cancel` buttons | `--force` flag (aborts without it) |
| Error display | `showErrorMessage` toast + channel line | stderr line + non-zero exit |

There is room to extract shared logic, but they are intentionally kept separate for now. The UX differences are essential, and bundling them into one function would explode the options.

---

## Build output structure

Result of running `npm run vscode:prepublish` (= `build:parser` + `compile`):

- `out/extension.js`, `out/parser.js`, `out/semanticTokensProvider.js` — TS compile output
- `out/splitter/*.js`, `out/commands/split.js`, `out/scripts/split-cli.js`
- `out/tree-sitter-intouch.wasm` — generated by `build:parser` in [tree-sitter-intouch/](../tree-sitter-intouch/) and copied

`semanticTokensProvider.findHighlightsScm()` iterates over 3 candidate paths so that `highlights.scm` can be found both in dev and in the package.

`syntaxes/intouch.tmLanguage.json` — TextMate grammar (bracket colorization only, see [DESIGN.md §7](design.md#7-keeping-the-textmate-grammar-for-bracket-colorization))
