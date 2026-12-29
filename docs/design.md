# Design Decisions

Records the **reasons (WHY)** behind non-obvious design decisions. Only decisions that make you wonder "why was it done this way?" when looking at the code alone are recorded.

Each decision has 3 sections: `Context / Decision / Consequences`. The document contains only currently valid decisions — when a decision changes, rewrite that section in place, and delete decisions that are no longer valid. Look up earlier decisions in the git history.

Short, obvious decisions (applying the `i` flag across the board, simplifying folder names, removing the `Last Modified` line, etc.) are handled with a `// WHY:` comment next to the code and are not added to this document.

---

## 1. Tree-sitter over TextMate

**Context**: syntax highlighting with only a TextMate grammar is regex-based matching, so it has weak context awareness, and as a static color mapping dependent on the `source.intouch` scope it cannot use the user theme's `semanticTokenColors`. It is also hard to separate, with regexes alone, InTouch-specific structures where the same token means different things depending on position, such as `command_statement` (e.g. `Show` is a keyword as a statement but a function as an expression).

**Decision**: use a Tree-sitter parser (WASM, web-tree-sitter) and register a VSCode `DocumentSemanticTokensProvider`. Being AST-based, it can classify by looking at the parent node type, and through the semantic token API it blends naturally into the user's theme.

**Consequences**:
- The build pipeline gets more complex — `tree-sitter generate` + WASM build (depends on Docker). See [CONTRIBUTING.md](contributing.md).
- External snippets/themes that depended on the TextMate scope (`source.intouch`) lose compatibility. See the migration notes for v2.0.0 in the CHANGELOG.
- In environments where `editor.semanticHighlighting.enabled` is `false`, highlighting is limited.
- Data such as `BUILTIN_FUNCTIONS` must be maintained in both [tree-sitter-intouch/grammar.js](../tree-sitter-intouch/grammar.js) and [src/semanticTokensProvider.ts](../src/semanticTokensProvider.ts) (sync obligation).
- The TextMate grammar is kept as a minimal definition only for recognizing string ranges in VSCode bracket colorization — see §7.

---

## 2. Introducing the `.intouch` extension

**Context**: AVEVA InTouch itself has no standard text extension. WindowMaker only produces `.txt` on export. This extension package has to handle two inputs:
1. WindowMaker exports — always `.txt`, with a `Window Report ...` / `Database Report ...` header on the first line.
2. QuickScript code that users write and manage themselves outside InTouch — pure code with no header.

Handling everything as `.txt` alone would mean either recognizing every `.txt` as the InTouch language or classifying only by firstLine matching. The former pollutes other text files, and the latter has no way to recognize pure code files without a header.

**Decision**: define the arbitrary extension `.intouch`, specific to this extension. Code that users write themselves is saved as `.intouch`, and export files stay `.txt` and are recognized automatically by firstLine matching.

**Consequences**:
- [README.md](../README.md#recognized-files) and this document state that `.intouch` is not an InTouch standard — to prevent user confusion.
- Both extensions are accepted as input to the `intouch.splitExport` command (see `menus` in [package.json](../package.json)).
- The extension itself carries no meaning. Users who want a different name can map it with VSCode `files.associations`.

---

## 3. `preserveIdentifier` flag criteria

**Context**: when building script file names, the names extracted from InTouch are sanitized. There are two paths:
- `sanitizeScriptName` — lowercase + everything other than `[a-z0-9_]` becomes `_`. Suitable for turning human-readable trigger expressions ("While application running, every 100 msec") into clean file names ("while_application_running_every_100_msec.txt").
- `sanitizeIdentifier` — preserves case, replaces only spaces and forbidden characters with `_`. Suitable for identifiers where case matters (`L2_S135_ROLL_CHANGE_ALARM`, `L2S212InputClear`).

Which category gets which treatment depends on whether the category's names are **trigger expressions** or **code identifiers**.

**Decision**: fix the per-category classification as the following table.

| Category | What the instance name is | preserveIdentifier | Example → file name |
|---|---|---|---|
| Application Script | Trigger expression (English natural language) | (false) | `While application running, every 100 msec` → `while_application_running_every_100_msec.txt` |
| Condition Script | Tag name, or the `Comment:` field text when the instance line is empty (§8) | true | `GROUP_CONFIRM_1` → `GROUP_CONFIRM_1.txt` |
| Data Change Script | Tag name | true | `L2_S135_ROLL_CHANGE_ALARM` → `L2_S135_ROLL_CHANGE_ALARM.txt` |
| Key Script | Key combination expression | (false) | `Ctrl F1` → `ctrl_f1.txt` |
| QuickFunction | Function name (code identifier) | true | `L2S212InputClear` → `L2S212InputClear.txt` |
| ActiveX Event Script | Event handler identifier | true | `L2S291Scroll` → `L2S291Scroll.txt` |

Criterion: **is the file name likely to be referenced from code?** QuickFunction names are called by other scripts with `CALL`, and Condition/Data Change Script names are monitored tags, so they appear with the same case in code and the Tagname Dictionary. In such cases, preserving case helps grep/search.

**Consequences**:
- This table must be extended when adding a new category (see [CONTRIBUTING.md](contributing.md#adding-a-new-category)).
- When a Condition Script's name comes from the `Comment:` field, `preserveIdentifier: true` also preserves that text's case as-is.

---

## 4. `triggerFallback` gate (`pendingStart !== undefined`)

**Context**: in Application Script exports, the instance line is always empty (only `Application Script:` with nothing after it). With no name, the name has to be restored from an inner trigger line such as `    Script While application running, every 100 msec:` — the `triggerFallback` regex in [categories.ts](../src/splitter/categories.ts) exists for this purpose.

If it fired just because a category defines `triggerFallback`, the multiple trigger blocks (`Script On True:`, `Script On False:`, `Script While True every 1000 msec:`) inside a named instance (e.g. `Condition Script: GROUP_CONFIRM_1`) would also match the regex and open new sections. Then:

1. The named section would be closed by the next trigger line right after opening, cutting off its body
2. Sections named after triggers, such as `On_False` and `On_True`, would collide on file names with other instances (with different names)
3. Deduplication would yield `on_true.txt`, `on_true_2.txt`, ..., losing the instance name information

**Decision**: `triggerFallback` fires only when `pendingStart !== undefined` ([parseSections.ts:263](../src/splitter/parseSections.ts#L263)). `pendingStart` is the signal that "an empty instance line was encountered", so trigger lines act as a substitute for the instance name only when this signal is present. While a named instance is open, trigger lines are absorbed as part of the body.

**Consequences**:
- The body of a named instance is preserved as one section — multiple trigger blocks go into one file.
- Application Scripts get one file per trigger — `pendingStart` is always set and is not cleared after the first match, so a new section opens for each trigger. The gate closes at the next banner/instance/EOF.
- Currently Application Script is the only category that defines `triggerFallback`. Empty Condition Script instances are handled through the `nameField` path, not `triggerFallback` (§8).

---

## 5. Script body auto-dedent

**Context**: script bodies in InTouch exports usually come out with 16 spaces of indentation. Output as-is, the code starts in the middle of the screen and is hard to read. We want to reduce the indentation automatically, but simply "dedenting by the minimum indentation of the whole section" has no effect, because the header lines (`Condition Script:`, `Comment:`, etc.) are at column 0 and the minimum becomes 0.

Where the body starts splits into two cases by category:
- **Application/Condition/Data Change/Key**: there is a `        Script <trigger>:` label, and the body starts on the next line.
- **QuickFunction/ActiveX Event Script**: there is no trigger label, and the body sits inside a `{ ... }` block (e.g. the body starts on the line after `L2S212InputClear( )   {`).

**Decision**: `dedentScriptBodies()` in [parseSections.ts:78-101](../src/splitter/parseSections.ts#L78-L101) branches into two paths:

- **Trigger-anchor path**: if the section contains at least one `TRIGGER_LABEL` match, each body block runs from the line after a trigger line to just before the next trigger line. For categories that remove labels, each body block is dedented with `dedentByMin(body, skipColumnZero=false)` — treating every line the same on the assumption that body blocks contain no column-0 lines. `nameField` categories, which keep labels, are shifted differently (§9).
- **Fallback path**: if there is no trigger label, `dedentByMin(lines, skipColumnZero=true)` is applied to the whole section — excluding column-0 lines (the instance header `QuickFunction: ...`, the function signature `L2S212InputClear( )   {`, the closing `}`) from both the minimum calculation and the dedent.

`dedentByMin` ([parseSections.ts:18-33](../src/splitter/parseSections.ts#L18-L33)) has standard textwrap.dedent semantics: strip the minimum indentation of the non-empty lines, and remove all leading whitespace from shorter lines.

**Consequences**:
- Application/Key Script output starts the body at column 0 — the trigger labels are removed in a later step (§6).
- QuickFunction output starts the body between `{` / `}` at column 0.
- **Behavior is undefined when the assumption is violated**: if a column-0 line gets into a body block on the trigger-anchor path, it pulls the minimum down to 0 and can neutralize the dedent. Never seen in real exports, but worth collecting as a regression case.
- To tune the dedent strength later (e.g. reduce only down to column 4), add an optional floor argument to `dedentByMin`.

---

## 6. Removing output file headers and wrappers

**Context**: including section header lines (`Application Script:`, `Condition Script: TAG`, `QuickFunction:FuncName( )`) in the output makes the first line of every output file a header, and QuickFunction/ActiveX files also get the `FuncName( )   {` signature line and the closing `}` in their body. This information is already known from the file and folder names, so it is redundant noise.

**Decision**: strip trailing whitespace from every line first (all sections, including `window` and `databaseReport`), so whitespace-only lines become empty and the leading/trailing blank line removal (`trimBlankEdges`) catches them. Blank lines between code paragraphs are kept because they carry the author's structure. Lines are trimmed individually rather than with a `\s+\n` regex on the joined text, because `\s` also matches `\n` and `\r`: it would delete blank lines and turn CRLF into LF.

Then remove headers/wrappers in 3 steps.

1. **Exclude the instance header line**: set the `startLine` of `scriptInstance` sections to `i + 1` (slice from the line after header line `i`). Since the previous section's `endLine` is computed from `startLine - 1`, pass a separate `closeBefore` parameter (`i - 1`) to `openSection` to separate the boundaries.

2. **Remove trigger label lines**: after the dedent, remove lines matching the `TRIGGER_LABEL` pattern (`Script ...:`) with `filter`. However, `nameField` categories keep the labels (§8). The first trigger section of an Application Script excludes the trigger line itself from the slice with `startLine: pendingStart + 1`, and later trigger sections open including the label line and are cleaned by this filter.

3. **Remove the `{...}` wrapper** (`stripBraceWrapper`): QuickFunction and ActiveX Event Script bodies are wrapped in `FuncName( )   {` … `}`. When the category in `categories.ts` has the `stripBraceWrapper: true` flag, after removing leading and trailing blank lines, the first line (matching `/\{\s*$/`) and the last line (matching `/^\s*\}\s*$/`) are removed with `slice`.

**Consequences**:
- Only the pure code body remains in output files — the file and folder names replace the header information.
- `openSection` takes the `closeBefore` parameter. The `window`, `databaseReport`, and `scriptInstance` calls all pass `i - 1` explicitly.
- Leading/trailing blank line removal must come **before** `stripBraceWrapper` for the `{` and `}` matches to work, and again after it — the blank lines that followed a removed header, label, or `{` would otherwise become the first lines of the file.
- Every output file still ends with one line terminator, which editors display as an empty last line.
- `window` and `databaseReport` sections are not subject to header removal (keeping their value as structural documents).

---

## 7. Keeping the TextMate grammar (for bracket colorization)

**Context**: the actual syntax highlighting is done by semantic tokens (§1). However, VSCode's bracket pair colorization looks at the TextMate grammar's `string` scope to exclude brackets inside strings from counting. Without a TextMate grammar, `(` `)` inside a string such as `"Show (all)"` get paired with brackets outside the code and are colored wrongly.

**Decision**: keep [syntaxes/intouch.tmLanguage.json](../syntaxes/intouch.tmLanguage.json) as a minimal definition. Only two scopes are defined: `string.quoted.double.intouch` (`"..."`) and `comment.block.intouch` (`{...}`). The actual syntax highlighting is done by semantic tokens, so the TextMate rules do not affect colors.

**Consequences**:
- Bracket pair colorization correctly ignores brackets inside strings and comments.
- The `source.intouch` tokens produced by the TextMate grammar are overridden by semantic tokens — no visual conflict.
- Even in environments that do not use semantic tokens (e.g. `editor.semanticHighlighting.enabled: false`), at least string/comment colors are shown based on the TextMate theme.

---

## 8. Condition Script `nameField` (Comment-based merging)

**Context**: some exports have no name on the `Condition Script:` instance line. The structure differs fundamentally from Application Scripts:

```
Condition Script:
EQP_USE_CTC1 == 0 AND
...
    Condition:
EQP_USE_CTC1 == 0 AND
...
    Comment:    

        Script On False:
                EQP_USE_A00 = 1;
        Script On True:
                EQP_USE_A00 = 0;
```

After the instance line comes a multi-line boolean condition expression instead of a name, and the human-assigned name is in the `Comment:` field (which may be empty). The multiple trigger blocks — `On True`/`On False`/`While True`/`While False`, etc. — belong to **one Condition Script set**. Splitting them into a separate file per trigger like Application Scripts would scatter the code belonging to the same condition across files and lose its meaning.

**Decision**: use the `nameField`/`fallbackNamePrefix` fields of [categories.ts](../src/splitter/categories.ts) for the `condition` category. `condition` does not define `triggerFallback`.

- When the instance line is empty and the category defines `nameField`, a section opens immediately without waiting for a trigger line, with its name left as an empty string ([parseSections.ts:234-237](../src/splitter/parseSections.ts#L234-L237)).
- While scanning the body, when a line matches the `nameField` regex (the `Comment:` line) and the text is not empty, the name is filled in at that point ([parseSections.ts:250-256](../src/splitter/parseSections.ts#L250-L256)).
- If the name is still empty when the section closes (`closeAt`) (no Comment / empty value), it is auto-generated as `${fallbackNamePrefix}_${n}` — for `condition`, `Condition_1`, `Condition_2`... (`fallbackNamePrefix: 'Condition'` is set so it starts with a capital letter, unlike the folder name `condition`).
- The `Script <trigger>:` labels are **not removed** from the final output, for `nameField` categories only — several triggers are merged into one file, so without the labels you could not tell which code belongs to which trigger ([parseSections.ts:289-293](../src/splitter/parseSections.ts#L289-L293)).
- Cases whose instance line carries the name directly (`Condition Script: GROUP_CONFIRM_1`) take the name from the instance line — `raw !== ''`, so they do not take the branch above. However, the output shape (§9) applies per category, so it applies to named instances as well.

**Consequences**:
- `nameField` is currently used only by `condition`, but it can be reused if another category (e.g. Data Change Script) shows the same export structure (empty instance + named by a body field + multiple triggers merged).

---

## 9. Condition Script output shape (deduplication + relative indentation)

**Context**: if, per §8, multiple triggers are merged into one file with labels kept but the original slice is output as-is, three hard-to-read leftovers remain:

1. **The condition expression appears twice** — once right after the instance header (`Condition Script:`), and again, identically, under the `    Condition:` field.
2. **The `Comment:` line stays in the body** — its value is already the file name (§8). The same redundancy as the `Key:` line removed from Key Scripts.
3. **Labels and bodies end up in the same column** — applying §5's `dedentByMin` as-is pushes both `Script On False:` (originally 8 spaces) and its body (originally 16 spaces) to column 0, so you cannot visually tell which code belongs to which trigger.

**Decision**: use two category fields and one dedent mode.

- **`bodyStartField`** (`condition` = `/^\s*Condition:/i`): output starts at the first match of this pattern. The header copy before it is discarded. **With no match, the slice is left as-is** — a safety net so that exports with a different header structure are not wiped out entirely, and no warning is produced either (no new `SplitWarningCode` for a case never observed).
- **`stripFieldLine`** (`condition` = `/^\s*Comment:/i`): uses the same field as Key Scripts. Removing only the field line would leave the blank lines around it doubled, so when both sides are blank, the following one is removed too.
- **`dedentScriptBodies(slice, preserveLabels)`**: `nameField` categories move each whole trigger block (label + body) left **only by the label's indentation**. Label 8 spaces, body 16 spaces → label 0, body 8. Categories that remove labels (Application, Key) go to column 0 through the `dedentByMin` path.

**Consequences**:
- `bodyStartField`/`stripFieldLine`/`preserveLabels` are keyed on `p.category`, so they apply **per category**, not per instance — named instances such as `Condition Script: GROUP_CONFIRM_1` also get their `Comment:` line removed and their labels moved to column 0. Only the file name comes from the instance line.
- That all three flags apply per category must be kept in mind when adding these fields to a new category — if conditional application such as "only for empty instances" is needed, a separate branch is required.
- The indentation shift counts spaces only (`/^ */`). Bodies indented with tabs are not moved — §5's `dedentByMin` has the same constraint, so it is consistent, and every observed export uses spaces.
