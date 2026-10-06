# tree-sitter-intouch

A tree-sitter grammar for the AVEVA InTouch QuickScript + Window Report export formats.

The parent package (the VSCode extension) loads it as WASM and uses it as the input to `IntouchSemanticTokensProvider`. See the parent [ARCHITECTURE.md](../docs/architecture.md) for the overall structure and [DESIGN.md](../docs/design.md) for design decisions.

---

## The `ci()` helper

InTouch is a case-insensitive language — `IF`/`if`/`If`/`iF` are all the same keyword. tree-sitter 1.x does not support the inline regex `(?i)` flag, so the `ci()` helper in [grammar.js](grammar.js) builds a character class of the form `[lL]` for each letter.

```js
function ci(word) {
  return new RegExp(
    word.split('').map(c => {
      const l = c.toLowerCase();
      const u = c.toUpperCase();
      return l === u ? c : `[${l}${u}]`;
    }).join('')
  );
}
```

`kw()` wraps `ci()` and gives a stable node name (e.g. `"DIM"`) through `alias` — so the highlights query can capture safely with patterns such as `(declaration "DIM" @keyword)`.

---

## `BUILTIN_FUNCTIONS` sync convention

The `BUILTIN_FUNCTIONS` array in `grammar.js` (currently 131 entries in 9 categories) **must match the `BUILTIN_FUNCTIONS` `Set` in the parent [src/semanticTokensProvider.ts](../src/semanticTokensProvider.ts) 1:1**.

- The grammar side serves *documentation purposes* only — it just records the built-in names, and the parsing rule accepts them as plain `identifier`s.
- Classification (`@function + defaultLibrary`) is decided by `resolveMapping()` on the JS side with a lowercase comparison.
- **Adding to only one side causes missing classifications**. When adding a new built-in, update both sides.

**Why keep it in grammar.js**: to leave room for future grammar rules that reference built-in names directly (e.g. branching on argument shape in `command_statement`). For now it is redundancy.

`BARE_COMMANDS` follows the same convention — kept in sync with `BARE_COMMAND_KEYWORDS`.

---

## Build and tests

**WASM build (Docker required)**:

```bash
npx tree-sitter generate
npx tree-sitter build --wasm
```

`tree-sitter build --wasm` starts an emscripten container and compiles the C sources to wasm. The parent package copies the output `tree-sitter-intouch.wasm` to `out/` in the `build:parser` script of [package.json](../package.json).

**Corpus tests**:

```bash
npx tree-sitter test
```

The cases are defined in [test/corpus/quickscript.txt](test/corpus/quickscript.txt). New cases follow the standard tree-sitter test format:

```
=========================================
Descriptive case name
=========================================
Input code
---
(expected tree)
```

**When corpus tests are needed**:
- When changing a grammar rule or adding a new one
- To prevent regressions after adjusting precedence (`prec`)
- When handling a new pattern of Window Report metadata tokens

Changes that affect only splitter behavior are verified on the splitter side (no unit test infrastructure currently; manual regression).

---

## Grammar structure at a glance

[grammar.js](grammar.js) handles two kinds of input with one grammar:

| Input | Handling |
|---|---|
| `.intouch` (pure QuickScript) | `statement` rules match strictly |
| `.txt` (Window Report export) | `_top_item` first tries well-known headers (`window_report_header`, `application_scripts_marker`, etc.); on failure `_meta_token` tokenizes loosely with negative precedence |

**Key patterns**:
- `_meta_token` is `prec(-10, ...)` — whenever real QuickScript structure can match, it always wins.
- Window Report metadata is captured only as identifier/number/string units, and semantic classification (e.g. "this identifier is a property key") is decided by [queries/highlights.scm](queries/highlights.scm) through parent node patterns (`(source_file (identifier) @label)`).

---

## Common pitfalls

- **Forgetting `compile` after `tree-sitter generate`**: the WASM is rebuilt, but without going through the TS side the dev environment loads the old wasm. Always confirm that `build:parser` finishes all the way through `cp ... ../out/`.
- **Docker not running**: `tree-sitter build --wasm` does not fail silently and prints an error, but the message may not mention the docker daemon. Check with `docker info` first.
- **Predicate regexes**: `#match?` in highlights.scm uses native regex (not PCRE), so inline `(?i)` does not work. Case handling is delegated to `resolveMapping()` in [src/semanticTokensProvider.ts](../src/semanticTokensProvider.ts).
