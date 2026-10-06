# InTouch QuickScript Language Support

A Tree-sitter based VSCode extension that provides syntax highlighting for AVEVA InTouch HMI QuickScript and Window Report export files.

## Features

- **Tree-sitter parser** — accurate parsing based on web-tree-sitter (WASM)
- **Semantic Tokens** — theme-friendly highlighting through `DocumentSemanticTokensProvider`
- **131 built-in functions** — String/Math/IO/Window/Alarm/File/Historian/SQL/System categories
- **TODO/FIXME markers** — special emphasis inside `{ TODO ... }` comments
- **Case-insensitive** — InTouch is not case-sensitive
- **Project splitting** — splits an InTouch project exported as one file into files per window/script

### Recognized files
- `.intouch` — a file extension registered by this extension (not an InTouch standard). Used for writing and managing QuickScript code as separate files.
- `.txt` — automatically recognized as an InTouch export when the first line starts with `Window Report` / `Database Report`.

## Supported QuickScript syntax

### Declaration / assignment
```intouch
DIM motorSpeed INTEGER;
Batch%Conc = SetPoint;                { identifier containing % }
HistTrend.ChartLength = 180;          { tag property assignment }
```

### Control statements
```intouch
IF condition THEN
  ...
ELSE
  IF nestedCondition THEN ... ENDIF;  { ELSE IF is not a separate construct }
ENDIF;

FOR i = 1 TO 10 STEP 2
  ...
NEXT;
```

### Bare commands (built-ins without parentheses)
```intouch
HideSelf;
Show "Window";
Hide "Conveyor";
Ack ReactLevel;
ShowHome;              { user-defined Quickfunction }
```

### Expressions
- Arithmetic: `+`, `-`, `*`, `/`, `^`, `&`, `MOD`
- Comparison: `==`, `<>`, `!=`, `>`, `<`, `>=`, `<=`
- Logical: `AND`, `OR`, `NOT`, `XOR`

### System variables
Every variable starting with `$`, such as `$Second`, `$DateTime`, `$System`, `$Operator`

## Splitting InTouch projects

Splits a project (`.txt`) that WindowMaker exported all at once into one file into files per window, script, and tag DB. The original file is kept as-is.

### Output structure (e.g. for input `docs/samples/demo_1.txt`)

```
docs/samples/demo_1.txt                                    # original kept
docs/samples/demo_1/
├── windows/
│   ├── pctConc.txt                                        # one file per window
│   ├── Conveyor.txt                                       # % replaced with 'pct'
│   └── ... (all remaining Window Reports)
├── application/
│   └── while_application_running_every_100_msec.txt       # one file per trigger
├── condition/         ← one file per Condition Script (by tag name, case preserved)
├── data_change/       ← one file per Data Change Script (by tag name, case preserved)
├── key/               ← one file per Key Script
├── quick_functions/   ← one file per QuickFunction (identifier case preserved)
├── activex_event/     ← one file per ActiveX Event Script
└── database_report.txt                                    # Tagname Dictionary
```

Each window file includes the window's objects, Link Details, Window Scripts, and `Database entries used in "..."`.

### Usage

**VS Code commands**
- Command Palette → `InTouch: Split Project Export…`
- Right-click a `.txt`/`.intouch` file in the Explorer → `InTouch: Split Project Export…`
- Right-click the editor tab (for files recognized as the intouch language)

If the output folder already has files, a modal asks `Overwrite all` / `Cancel`. Progress logs (start/in progress/done) and warnings are written to the `Output → InTouch Split` panel.

The original file is read using VS Code's `files.encoding` setting as-is (global/workspace/folder/`[intouch]` language-specific overrides). If an export saved as EUC-KR/CP949 looks garbled, set `files.encoding` to the encoding matching that file and then split it. The split result files are saved with the same encoding.

**CLI**
```bash
npm run compile                                  # once at first
npm run split -- docs/samples/demo_1.txt         # refuses if the output folder has files
npm run split -- docs/samples/demo_1.txt --force # overwrite
npm run split -- file1.txt file2.txt             # several files at once
npm run split -- file1.txt --encoding cp949      # read a file saved as CP949 (EUC-KR); split results are also saved as CP949
```

### Handled formats

Recognizes every top-level category that InTouch exports:

| Category | Banner | Instance header |
|---------|--------|--------------|
| Window Report | `Window Report for "<name>"` | (the instance unit is the window itself) |
| Application Scripts | `Application Scripts` | `Application Script:` + indented `Script <trigger>:` |
| Condition Scripts | `Condition Scripts` | `Condition Script:<name>` |
| Data Change Scripts | `Data Change Scripts` | `Data Change Script:<tagname>` |
| Key Scripts | `Key Scripts` | `Key Script:<key>` |
| QuickFunctions | `QuickFunctions` | `QuickFunction:<name>( ... )` |
| ActiveX Event Scripts | `ActiveX Event Scripts` | `ActiveX Event Script:<name>` |
| Database Report | `Database Report Printed On : ...` | (single file) |

CRLF/LF line terminators are detected and preserved automatically. Exports missing the `W` on the first line (`indow Report for ...`) are fixed automatically + warned about.

## License

MIT
