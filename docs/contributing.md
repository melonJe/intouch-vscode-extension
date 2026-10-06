# Contributing

Procedures that contributors/maintainers run into often. See [ARCHITECTURE.md](architecture.md) for the big picture and [DESIGN.md](design.md) for the reasons behind design decisions.

## Development environment setup

**Requirements**:
- Node.js 20+
- Docker (for the tree-sitter WASM build — `tree-sitter build --wasm` starts an emscripten container)

**First build**:

```bash
npm install
npm run build:parser   # tree-sitter generate + WASM build + copy to out/
npm run compile        # TypeScript → out/
```

Press F5 in VSCode to launch the Extension Development Host → open `sample/test.intouch` or `docs/demo_*.txt` to check behavior.

**Common commands**:

| Command | Purpose |
|---|---|
| `npm run compile` | Recompile TS only (when the grammar has not changed) |
| `npm run build:parser` | Rebuild the WASM after a grammar change (Docker required) |
| `npm run package` | Create a `.vsix` (for distribution) |
| `npm run split -- <file>` | Check splitter behavior from the CLI |
| `cd tree-sitter-intouch && npx tree-sitter test` | Grammar corpus tests |

---

## Adding a new category

When InTouch introduces a new export category (e.g. a hypothetical `Touch Push Buttons`), or when adding a category that was previously missing.

### 1. Add an entry to [src/splitter/categories.ts](../src/splitter/categories.ts)

Add a `ScriptCategory` object to the `SCRIPT_CATEGORIES` array. Decide five fields:

```ts
{
  banner: /^Touch Push Buttons\s*$/i,        // the export's category header
  instance: /^Touch Push Button:\s*(.*?)\s*$/i,   // instance line (capture group = name)
  folder: 'touch_buttons',                   // output folder name
  preserveIdentifier: true,                  // true if the name is a code identifier
  triggerFallback: undefined,                // define only when instances are empty
}
```

**Per-field decision guide**:

- **`banner` / `instance`**: always the `i` flag. InTouch exports are not case-consistent across environments (no ADR in [DESIGN.md](design.md) — see the `// WHY:` comment next to the code).
- **`folder`**: a short name that does not look odd in output paths. Existing: `application` / `condition` / `data_change` / `key` / `quick_functions` / `activex_event`.
- **`preserveIdentifier`**: see the table in [DESIGN.md §3](design.md#3-preserveidentifier-flag-criteria). `true` if the instance name is **an identifier that appears with the same case in code/tags**, `false` (default) if it is a human-readable trigger expression.
- **`triggerFallback`**: define only for categories whose instance lines come out empty and must be split into **a separate file per trigger** (currently only Application Script). A regex that restores the name from the inner `    Script <trigger>:` line. You must understand the gate behavior in [DESIGN.md §4](design.md#4-triggerfallback-gate-pendingstart--undefined): it **fires only when `pendingStart !== undefined`**.
- **`nameField` / `fallbackNamePrefix`**: define only for categories whose instance lines come out empty but whose triggers must be **merged into one file** (currently only Condition Script). `nameField` is a regex for a label field in the body (e.g. `Comment:`) (capture group 1 = name), and `fallbackNamePrefix` is the prefix used to auto-generate `<prefix>_<n>` when that field is empty too. Do not define it together with `triggerFallback` — the two have mutually exclusive purposes: "split files per trigger" vs "merge triggers". See [DESIGN.md §8](design.md#8-condition-script-namefield-comment-based-merging) for the full background.
- **`postProcessName`**: strips extra parts from the extracted name (e.g. cutting off a QuickFunction's `(args)`). Optional.
- **`stripFieldLine`**: if the body has a field line repeating the same information as the instance name (e.g. a Key Script's `    Key: <combo>`, a Condition Script's `Comment:`), give a matching regex to remove it. Use it only when the information is already known from the file name and is noise in the body — do not remove real content unrelated to the name, like a Condition Script's `Condition:`.
- **`bodyStartField`**: for exports where a copy duplicating a body field comes first after the instance header (the repeated condition expression in Condition Scripts), the regex of the field where output should start. Output starts at the first match and everything before is discarded. With no match nothing is discarded, so it is safe for variants with a different header structure.
- **Per-category application caveat**: `nameField`, `stripFieldLine`, `bodyStartField`, and the label-preserving dedent are all keyed on `p.category`, so they apply to **every instance** of that category. If you need conditional behavior such as "only when the instance line is empty", you must add a separate branch ([DESIGN.md §9](design.md#9-condition-script-output-shape-deduplication--relative-indentation)).

### 2. Add samples to [tree-sitter-intouch/test/corpus/](../tree-sitter-intouch/test/corpus/) (optional)

If you have an export sample for the new category and the grammar is affected, add a corpus test case. Skip it if only the splitter is affected.

### 3. Update the handled formats table in [README.md](../README.md)

Add a row for the new category, with the banner / instance header format on one line.

### 4. Check the impact on the "category branching" table in [ARCHITECTURE.md](architecture.md) §4

If the new category fits within the existing 3-way branch (`window` / `databaseReport` / `scriptInstance`), no separate update is needed. If a new `kind` is needed, you must extend `SectionKind` in [src/splitter/types.ts](../src/splitter/types.ts) + add a branch in [src/splitter/buildLayout.ts](../src/splitter/buildLayout.ts) + update ARCHITECTURE.

### 5. Update [DESIGN.md §3](design.md#3-preserveidentifier-flag-criteria) if the `preserveIdentifier` criterion changes

Add the new category's row to the table. The criterion rarely changes, but if a new case shakes the guideline, reinforce the decision record.

### 6. Regression check

Run `npm run split -- <sample>` and check:
- Is the new folder created?
- Are file names sanitized as intended?
- Are existing categories unaffected?

---

## Error handling conventions

**Responsibilities per layer**:

| Layer | Error handling |
|---|---|
| `src/splitter/*` (domain logic) | Unrecoverable format errors `throw new Error(message)`. Recoverable anomalies accumulate as `SplitWarning`. |
| `src/commands/split.ts` (VSCode entry) | Catches every throw with try/catch, logs it to the `OutputChannel` + shows a `showErrorMessage` toast. Never terminates the process. |
| `src/scripts/split-cli.ts` (CLI entry) | Prints throws with `console.error` + `process.exit(1)`. Whether one file's failure should not block the next file is undecided — currently it aborts immediately. |

**Warnings vs errors**:
- Warnings: minor defects in the export format (missing W on the first line, empty instance name, instance without a banner, avoiding duplicate paths). Processing continues.
- Errors: progress is impossible (file read failure, no `Window Report` / `Database Report` header at all → `splitProject` throws).

**When adding a warning code**: add it to the `SplitWarningCode` union in [src/splitter/types.ts](../src/splitter/types.ts) + `warnings.push({ code, message, line? })` at the point where it occurs + confirm both entry points (VSCode/CLI) print it the same way.

---

## Preventing stale docs

No CI enforcement is introduced. Instead, keep a one-line PR check in mind:

> If you touched the splitter pipeline/state machine or category definitions, check whether [ARCHITECTURE.md](architecture.md) §3·§4 need updating.
> If you made a new non-obvious decision, add a section to [DESIGN.md](design.md). If you changed an existing decision, rewrite that section.
> A short decision is fine as a `// WHY:` comment next to the code.

**WHY comment rules**:
- Use the `// WHY:` prefix uniformly.
- 1-2 lines at most. Do not write HOW (how it works) — the code is enough.
- TODOs only for externally blocked items (e.g. `// TODO: remove X in web-tree-sitter 0.21`).

**DESIGN.md update principles**:
- Contains only currently valid decisions. When a decision changes, rewrite that section in place, and delete decisions that are no longer valid. Look up earlier decisions in the git history.
- Even when rewriting a decision, keep "why not the other alternatives" in Context — to avoid repeating the same discussion.

---

## Package build and release

**Version bump flow**:

1. Change `version` in [package.json](../package.json) → commit
2. Create an annotated tag: `git tag -a vX.Y.Z -m "Release X.Y.Z — ..."`
3. Push: `git push origin main && git push origin vX.Y.Z`
4. (Optional) create a `.vsix` with `npm run package` — `*.vsix` is in `.vscodeignore`, so it is not included in the package itself.

**Semantic versioning**:
- patch: bug fixes only
- minor: feature additions, output format changes (splitter folder names, etc. — changes that affect users)
- major: broad compatibility changes such as TextMate→tree-sitter

CHANGELOG records only facts from the user's point of view. The reasons behind decisions are kept separately in DESIGN.md.
