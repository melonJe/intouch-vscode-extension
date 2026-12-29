# Changelog

All notable changes to this project are recorded in this file. The format follows [Keep a Changelog](https://keepachangelog.com/), and the project adheres to [Semantic Versioning](https://semver.org/).

## [2.6.1] — 2026-12-29

### Fixed

- **Removed blank lines at the start of split output files**: the blank lines that followed a removed header, trigger label, or `{` used to remain as the first lines of the file. Blank lines between code paragraphs are kept, and each file still ends with one line break.

### Related files

- `src/splitter/parseSections.ts`

---

## [2.6.0] — 2026-12-29

### Changed

- **Removed trailing whitespace from every line of all split output files**: applies to windows, scripts, and the database report. Whitespace-only lines become empty lines, and blank lines between code paragraphs are kept. The original line endings (CRLF/LF) are kept.

### Related files

- `src/splitter/parseSections.ts`

---

## [2.5.0] — 2026-09-21

### Changed

- **Removed the duplicate header from Condition Script output**: of the condition expression repeated once after the instance header (`Condition Script:`) and again under the `Condition:` field, the earlier copy is removed and output starts at `Condition:`. Exports with a different header structure and no `Condition:` field discard nothing.
- **Removed the `Comment:` line from the body**: its value is already the file name (2.4.0), so it is redundant in the body. Same handling as the `Key:` line of Key Scripts.
- **Preserve relative indentation against trigger labels**: in Condition Scripts, which keep labels such as `Script On True:` / `Script On False:`, the body used to be pushed to column 0 and sit in the same column as the label; it now moves only by the label's indentation (label 8 spaces, body 16 spaces → label 0, body 8). Application/Key Scripts, which remove labels, still go to column 0 as before.
- These three behaviors apply per category, so the body shape also changes for the `Condition Script: TAG` format whose instance line carries the name directly (the file name still comes from the instance line as before).

### Related files

- `src/splitter/categories.ts`
- `src/splitter/parseSections.ts`

---

## [2.4.0] — 2026-09-20

### Fixed

- **Application Script: fixed multiple triggers being merged into the first file**: when one `Application Script:` instance had several triggers, such as `Script On Application Startup:` / `Script While application running, ...:` / `Script On Application Shutdown:`, everything after the first trigger used to be merged into the first file. Now each trigger is correctly split into its own file.
- **Condition Script: fixed unnamed (Comment-based) instances being wrongly split per trigger**: in the export format where the instance line has no name and the name comes from the `Comment:` field in the body, a separate file used to be created per trigger (`On True`/`On False`/`While True`/`While False`, etc.), and their names collided. Now one Condition Script set (all triggers belonging to the same condition) is merged into one file named after the `Comment` value (auto-named `Condition_1`, `Condition_2`... when there is no Comment), and the `Script <trigger>:` labels stay in the file so you can tell which code belongs to which trigger. The existing format whose instance line carries the name directly (`Condition Script: TAG`) is not affected.
- **Key Script: removed the duplicated `Key:` field line from the body**: the instance name (`Key Script:Ctrl+Shift+t`) is already reflected in the file name, but the `    Key:        Ctrl+Shift+t` line repeating the same key combination was left in the body. Fixed.

### Related files

- `src/splitter/categories.ts`
- `src/splitter/parseSections.ts`

---

## [2.3.2] — 2026-08-10

### Fixed

- **Apply the original encoding when saving split results too**: when running `InTouch: Split Project Export…`, the VS Code `files.encoding` value used to decode the original file is now also used to save the split result files. Previously they were always saved with Node.js's default `utf8`, so splitting an original in `cp949`/`euc-kr` etc. produced garbled or different result encodings.
- The CLI (`npm run split`) also applies the encoding given with `--encoding <id>` when saving.

### Related files

- `src/splitter/encoding.ts`
- `src/splitter/writeFiles.ts`
- `src/commands/split.ts`, `src/scripts/split-cli.ts`

---

## [2.3.1] — 2026-08-05

### Fixed

- **Fixed garbled encoding in the Split feature**: fixed `InTouch: Split Project Export…` always decoding the original file as `utf8`. Export files saved as EUC-KR/CP949 etc. had their characters garbled when split.
- It now reads and decodes with VS Code's `files.encoding` setting as-is (the effective value merged in the order global → workspace → folder → `[intouch]` language-specific override). If `files.encoding` is already set so the file displays correctly, the split results are handled correctly too.
- Added the `--encoding <id>` option to the CLI (`npm run split`) as well (default `utf8`).

### Related files

- `src/splitter/encoding.ts` (new)
- `src/commands/split.ts`, `src/scripts/split-cli.ts`

---

## [2.0.0] — 2026-04-25

Major release that switched to Tree-sitter based semantic highlighting.

### Added

- **Tree-sitter parser**: parses the InTouch QuickScript + Window Report export grammar accurately with `web-tree-sitter` (WASM).
- Registered **`DocumentSemanticTokensProvider`** — colors are applied according to the theme's `semanticTokenColors` setting.
- Categorized **131 built-in functions** (String / Math / IO / Window / Alarm / File / Historian / SQL / System) → `function.defaultLibrary` modifier.
- **Bare command keywords** (`HideSelf`, `Show`, `Hide`, `Ack`) are reclassified as keywords in statement position.
- Emphasis for **TODO / FIXME / HACK / NOTE / BUG / XXX** marker words inside comments (`comment.documentation`).
- **Case-insensitive** handling — every keyword/type/operator matches regardless of case.
- Parse results are cached by URI + `document.version` to avoid reparsing when returning to a tab.
- Incremental updates with `Tree.edit()` + partial reparsing on edits.

### Changed

- Replaced the highlighting engine **TextMate → Tree-sitter**.
- Updated the VSCode engine compatibility range to `^1.80.0`.

### Removed

- Removed the **TextMate grammar (`syntaxes/intouch.tmLanguage.json`)**, judging that the tree-sitter highlights query emits all of the same 7 scopes (comment, string, keyword, type, operator-word, system-variable, number).
  - **Note**: external themes/snippets that depended on the TextMate scope (`source.intouch`) may be affected.

### Compatibility / migration notes

- Colors are not shown where `editor.semanticHighlighting.enabled` is `false` (the default `configuredByTheme` is recommended).
- Themes without semantic token support may show sparse colors.

### Related commits

- `efc9d6b` Migrate to tree-sitter-based semantic highlighting
- `d1c5f1a` Switch to full-document semantic tokens provider
- `1b8d0d3` Remove redundant TextMate grammar

---

## [1.0.0] — 2026-04-23

First stable release based on the TextMate grammar. (Until then the `package.json` version was `0.1.0`, but when the tree-sitter introduction was labeled v2.0.0, the last TextMate version was retroactively tagged v1.0.0.)

### Added

- **TextMate grammar (`syntaxes/intouch.tmLanguage.json`)** — regex-matching highlighting based on the `source.intouch` scope.
- Supported scopes: `comment.block.intouch`, `string.quoted.double.intouch`, `keyword.control.intouch`, `storage.type.intouch`, `keyword.operator.intouch`, `variable.language.intouch`, `constant.numeric.intouch`.
- **Language identifier**: `intouch` — detects the `.intouch` extension + `.txt` (Window Report export) through content-based firstLine matching.
- **Bracket matching / auto-closing** settings (`language-configuration.json`).
- Built-in function keywords for the SQL / Math / File / Window categories.
- Corrected bracket handling inside multi-line SQL strings.

### Related commits

- `02c9521` Initial commit: InTouch QuickScript VSCode Extension
- `f3bebf1` Add .txt file support with firstLine pattern matching
- `eb772bc` Add SQL functions and missing math/file functions
- `20fdc48` Add missing keywords and SQL functions from IDE screenshots
- `f21f4b6` Fix bracket highlighting in multi-line SQL strings
- `76a419c` Fix bracket highlighting: move unbalancedBracketScopes to package.json grammars section

---

[Unreleased]: https://github.com/melonJe/intouch-vscode-extension/compare/v2.3.2...HEAD
[2.3.2]: https://github.com/melonJe/intouch-vscode-extension/releases/tag/v2.3.2
[2.3.1]: https://github.com/melonJe/intouch-vscode-extension/releases/tag/v2.3.1
[2.0.0]: https://github.com/melonJe/intouch-vscode-extension/releases/tag/v2.0.0
[1.0.0]: https://github.com/melonJe/intouch-vscode-extension/releases/tag/v1.0.0
