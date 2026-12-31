# bloodstack-lint

A linter and formatter for Blood source, written in **pure Blood Lang**.

This is Source Blender's fork of
[0xLulzSec/bloodstack-lint](https://github.com/0xLulzSec/bloodstack-lint), with the
formatter changed to match how Blood's own packages are written. We use it on
[Serum](https://github.com/sourceblender/serum).

No FFI, no dependencies: a library package (no `entry`, `caps: []`)
plus a command-line program in the `examples/` workspace member.

It tokenizes Blood source (plain and block strings with
interpolation, raw strings with or without hashes, byte literals,
character literals, raw identifiers, comments, numbers, operators),
reports style and naming diagnostics with exact positions, and
formats with a safe whitespace subset that preserves the token
stream exactly.

## Install

No release tag exists yet for this package (local development version 0.1.0), so there is no pinned `blood pkg add github:…@vX.Y.Z` install to copy today. Clone the repository next to your project and vendor it as a path dependency in `package.blood`:

```blood
Dep { name: "bloodstack_lint", source: .Path { path: "../bloodstack-lint" }, caps: [] }
```

Path dependencies must be workspace members: put a `workspace.blood`
at the common ancestor of your project and the clone, declaring both
(a bare `../bloodstack-lint` path dependency without it is refused by the
toolchain):

```blood
Workspace {
    members: ["app", "bloodstack-lint"]
    toolchain: "0.0.28"
}
```

That is, `app/` (your project; replace `app` with its directory name)
sits next to `bloodstack-lint/` under that ancestor, and the `Dep` above goes in
`app/package.blood`. If your layout differs, adjust the member names
and the `Dep` path together so both still resolve to workspace members.

## Command line

The CLI lives in `examples/` (the library manifest has no `entry`).
Run it from there, or build a standalone binary:

```bash
cd examples
blood run -- path/to/file.blood          # lint
blood build -o /tmp/bloodstack-lint      # standalone binary
/tmp/bloodstack-lint src/*.blood         # lint several files
/tmp/bloodstack-lint --check src/*.blood    # fail when unformatted
/tmp/bloodstack-lint --write src/*.blood    # format in place
/tmp/bloodstack-lint --format file.blood    # print formatted source
cat file.blood | /tmp/bloodstack-lint       # lint stdin (or pass -)
cat file.blood | /tmp/bloodstack-lint --format
```

Diagnostics print one per line:

```text
app.blood:3:14: warning [brace-spacing] put a space before `{`
app.blood:5:5: warning [unused-variable] variable `unused_thing` is never used
app.blood:6:4: warning [todo-comment] TODO comment left in source
```

Exit status is `0` when clean, `1` when diagnostics are reported or
`--check` finds unformatted input, and `2` for usage or input/output
errors, so it drops straight into CI and editor save hooks.
Conflicting modes (`--write --check`), `--help`/`--version` mixed
with other arguments, and `--write -` are usage errors (exit 2),
never silently last-wins. `-` as a file argument reads stdin, and
`--` ends option parsing, so a file whose name looks like an option
(for example `--allow-todo`) can be linted instead of silently
changing the configuration. Inputs over 32 MiB are refused.
There is no config file, no include mechanism, and no inline
suppression comment, so source text cannot downgrade a rule.
`--write` does not follow a symlink at the target path: the link
itself is replaced with a regular file and the link target is left
untouched.

Options:

| Option | Effect |
|---|---|
| `--format` | print formatted source (one file or stdin) |
| `--write`, `-w` | format files in place |
| `--check` | exit 1 when a file is not formatted |
| `--max-line-length N` | line length limit, 1 to 100000 (default 100) |
| `--display-width` | measure line length in terminal columns instead of codepoints (lint mode only) |
| `--indent N` | spaces per indent level, 1 to 16 (default 4) |
| `--allow-todo` | do not report TODO-style comments |
| `--no-unused` | do not report unused variables |
| `--unused-functions` | also report unreferenced private functions |
| `--version`, `--help` | print version or usage |

## Library

```blood
namespace app

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let source = "fn main(){\nlet total=1+2\n}\n"

    let diags = bloodstack_lint.lint(source)
    let i: u64 = 0
    loop {
        if i >= diags.len() { break }
        let line = bloodstack_lint.format_diagnostic("app.blood", diags[i])
        std.sys.Stdio.write_out("${line}\n")?
        i = i + 1
    }

    std.sys.Stdio.write_out(bloodstack_lint.format(source))?
}
```

The public surface:

| Function | Returns |
|---|---|
| `tokenize(source)` | `Vec<Token>` with kind, text, line, column, offset |
| `token_texts(source)` | token texts in order, whitespace excluded |
| `lint(source)` | `Vec<Diagnostic>` with default rules |
| `lint_with(source, config)` | `Vec<Diagnostic>` with a `LintConfig` |
| `is_clean(source)` | true when no diagnostics |
| `format(source)` | formatted source |
| `format_with(source, config)` | formatted source with a `LintConfig` |
| `is_formatted(source)` | true when formatting changes nothing |
| `format_diagnostic(path, diag)` | one `path:line:col: severity [rule] message` line |
| `is_snake_case`, `is_pascal_case`, `is_upper_snake_case` | naming predicates |
| `lint_capped`, `lint_capped_with_mode`, `lint_default_capped` | `Result<Vec<Diagnostic>, str>`, refusing oversized input |
| `format_capped`, `is_formatted_capped` | capped formatter entry points |
| `tokenize_capped`, `token_texts_capped` | capped tokenizer entry points |
| `is_clean_capped` | capped clean check |
| `input_within_cap`, `effective_input_cap`, `MAX_INPUT_BYTES` | the input cap itself (32 MiB hard ceiling) |
| `MAX_DIAGNOSTICS_PER_RULE` | report bound per rule per file (100 plus one summary) |
| `lint_with_mode`, `LineLengthMode` | line length by codepoints or display width |
| `display_width`, `display_width_with_tab` | terminal column width of text |

`LintConfig.default()` gives `max_line_length: 100`, `indent_width: 4`,
`max_blank_lines: 2`, `allow_todo: false`, `check_unused: true`, and
`check_unused_functions: false`. Set fields on the value and pass it to
`lint_with` or `format_with`. Numeric fields are capped where an
absurd value would disable a rule or exhaust memory:
`max_line_length` at 100000, `indent_width` at 16, and the indent
depth the formatter emits at 64 levels. Diagnostic severities are
fixed by the rules; there is no severity setting.

For untrusted source, use the capped entry points
(`lint_capped`, `format_capped`, `tokenize_capped`, and friends).
They refuse input over the caller's byte cap before any scanning
and return an error naming sizes only, never truncating into a
partial result that could look clean. A requested cap above
`MAX_INPUT_BYTES` (32 MiB, the CLI limit) is clamped down to it,
and a cap of zero admits only empty input; zero is never read as
unlimited. The plain entry points keep their original unbounded
contract for compatibility, so the cap is opt-in at the library
layer and always on in the CLI.

## Rules

| Rule | Severity | What it reports |
|---|---|---|
| `naming` | warning | functions, methods, variables (including pattern, parameter, closure, match-arm, catch-arm, and `if`/`while` `is` bindings), struct and variant fields, namespace segments, and layer state parameters in snake_case; types, enum variants, type parameters, services, and layers (including wrapping-layer segments) in PascalCase; constants in UPPER_SNAKE_CASE |
| `unused-variable` | warning | a `let`, `for`, match-arm, catch-arm, or `if`/`while` `is` binding, or a layer state parameter, with no use inside its scope; names starting with `_` are exempt, and names used inside string interpolation count as used |
| `unused-function` | warning | a private function never referenced in the source (opt-in, see below) |
| `line-too-long` | warning | lines longer than `max_line_length` codepoints, or display columns with `--display-width` / `LineLengthMode.DisplayWidth` |
| `trailing-whitespace` | warning | spaces or tabs at the end of a line |
| `tab-indentation` | warning | tabs in leading indentation |
| `todo-comment` | warning | `TODO`, `FIXME`, `XXX`, or `HACK` in a comment, matched case-insensitively and through combining-mark, invisible, tag-character, digit (including fullwidth, circled, superscript, subscript, mathematical, and segmented digit forms, and the decimal digits of every other script), separator (`T.O.D.O`, `T-O-D-O`, `TO_DO`), and homoglyph spellings (Cyrillic, Greek, Armenian, Cherokee, Coptic, Lisu, Georgian, Runic, Gothic, Old Italic, Canadian syllabic, accented, small-caps, modifier and subscript letters, fullwidth, circled, squared and negative squared, regional-indicator, letterlike, mathematical alphanumeric, Deseret, Osage, Adlam, Warang Citi, Vithkuqi, Old Hungarian, Hanifi Rohingya, Shavian, Medefaidrin, Glagolitic, Osmanya, Todhri, Garay, Beria Erfe, NKo, and Tifinagh, the capital rams horn, Latin and modifier letters with hook, stroke, curl, tail, and palatal or retroflex marks, and phonetic vowel forms); digit spellings also fold through other number forms whose value is a leet digit (ancient, enclosed, dingbat, and yangqin forms); Unicode punctuation (astral script punctuation included), every Unicode symbol (mathematical, currency, modifier, and other symbols, astral ones included), private-use and unassigned characters, arrows, box lines, and fullwidth, halfwidth, and small-form punctuation separate marker letters like their ASCII shapes; Indic, Arabic, Hebrew, and every other combining mark attaches to the letter before it instead of breaking a marker |
| `brace-spacing` | warning | `{` glued to the previous token, or a word glued to `}` |
| `unneeded-semicolon` | warning | semicolons, which Blood does not need |
| `blank-lines` | warning | more than `max_blank_lines` blank lines in a row |
| `final-newline` | warning | a file that does not end with a newline |
| `line-ending` | warning | CRLF or CR line endings, reported at the first one |
| `unterminated-string` | error | a string or character literal with no closing quote (plain and byte strings may span lines; only EOF leaves one unterminated) |
| `block-comment` | error | a `/* ... */` span, which Blood does not have; write each line as a `//` comment (the span is still one token, so its contents reach no code rule) |
| `non-ascii-identifier` | error | a non-ASCII character in code, where the compiler requires ASCII outside strings and comments |
| `unicode-control` | error or warning | bidirectional embedding, override, or isolate controls anywhere in the source (error); zero-width and invisible characters (including word joiner, invisible operators, deprecated and other format characters, soft hyphen, combining grapheme joiner, tag characters, hangul fillers, line and paragraph separators, noncharacters in any plane, and a variation selector after an ordinary letter), direction marks, control characters (escape, C1, and friends; one diagnostic per line naming the count), or a byte order mark away from the start of the file (warning); a ZWJ joining two emoji or following a virama, a ZWNJ between joiner-script letters, and a variation selector in an emoji, keycap, or ideograph sequence are grapheme orthography, not reported; adjacent characters with the same verdict coalesce into one diagnostic naming the run length, and a line reports at most twenty plus a summary of the rest |

Rules run on the token stream, so markers inside strings and comments
never trigger code rules: a `TODO` inside a string literal is fine, and
braces inside a comment do not affect brace spacing or indentation.
Every literal form is a single token, so a semicolon in a character
literal or a brace in a block string is content, not code. A leading
byte order mark is skipped, as the compiler accepts it there, and CR,
LF, and CRLF each count as one line break, so code after a CR that
ends a comment is still linted as code. Names used inside string
interpolation count as used, including in nested strings; an escaped
dollar (`$$`) and dollars in raw strings, byte literals, and
character literals do not. Diagnostic lines sanitize control and
invisible characters in paths and messages, so a crafted file name
cannot forge a second diagnostic or drive the terminal.

The unused-variable check is a scope-aware heuristic over one source
text at a time. A binding is reported when no use of its name falls
inside its scope (its block, loop body, match block, or `if`/`while`
body) after its declaration, unless a later binding of the same name
shadows that use. Function and closure parameters shadow without
being reported themselves; layer state parameters are reported
when the layer body never uses them, since dead state is a
configuration the service silently ignores (rename it with a
leading `_` to exempt it). Member, field, and label names are not
uses, so a field or method call named like a local cannot mask it,
and two bindings of one name in different scopes are judged
independently. `unused-function` stays a whole-source reference
count and opt-in: a private helper called from another file of the
same package looks unreferenced in its own file. A name in a
diagnostic message is truncated past 64 characters, so a very long
identifier cannot flood the report. The report itself is bounded
per rule per file: the first `MAX_DIAGNOSTICS_PER_RULE` (100)
diagnostics of each rule are reported at their positions and the
rest fold into one summary per rule naming how many more there
were, at the highest suppressed severity, so a diagnostic per
line for a megabyte cannot flood the report and an error past
the cap is never hidden behind warnings. Generation is bounded
too: each rule buffers at most a thousand diagnostics while
scanning and counts the rest into the same summary, so a hostile
file does not build and sort a diagnostic per line before the
report cap applies.

Line length counts codepoints by default. The optional
display-width mode counts terminal columns instead: wide and
fullwidth characters count two, combining marks and zero-width
characters count zero, and a tab advances to the next multiple
of eight columns. It is a column estimate, not full
grapheme-cluster segmentation, but the common emoji clusters
count as one glyph: a ZWJ sequence (family, profession,
heart-on-fire), a skin-tone modifier, a regional-indicator
flag pair, a keycap sequence, and an emoji presentation
selector add no column beyond the base glyph. A ZWJ between
narrow letters joins nothing. Separator marker spellings need
word boundaries and, when they contain spaces, a separator
between every letter, so ordinary prose such as "what to do
next" or a sentence boundary stays clean.

## Formatter

The formatter applies a safe whitespace subset. It never joins or
splits lines, never adds, removes, or reorders tokens, and never
touches the inside of a string or comment. It only:

- normalizes line endings to LF outside literals, preserving a CR
  that is string content byte for byte,
- strips trailing whitespace and collapses blank-line runs to one,
- re-indents each line: one level for the brackets a line leaves open,
  however many there are, and one for a line that carries on the one
  before it (after an operator, or starting with one, with `needs`,
  `fails` or `requires`, or with a method call),
- normalizes spacing between tokens on a line: around operators,
  assignment, arrows, and match arms; after commas and colons; before
  `{`; tight dots, ranges, labels, and call parentheses,
- ends the output with exactly one newline.

Lines touched by a multi-line literal are emitted verbatim, since
their whitespace is string content. Angle brackets keep their original
adjacency, which preserves both generics (`Vec<str>`) and comparisons
(`a < b`) without guessing which one a `<` is. So do bars (`|x| x + 1`)
and keywords used as names (`view.width()`). Spacing is never
removed where two neighbouring tokens would merge into a different
token when read back, so formatting is a fixed point rather than an
oscillation between two spellings.

Two guarantees are covered by tests: formatting is idempotent
(`format(format(x)) == format(x)`), and the token stream is preserved
(`token_texts(format(x)) == token_texts(x)`). Seeded fuzz tests
mutate a corpus 400+400 times, generate 1000 token-soup inputs from
random fragments, and check both, plus an independent
naive oracle (whitespace stripped outside strings/comments) that
shares no code with the tokenizer, so a dropped token is caught even
if the tokenizer were wrong the same way as the formatter. Source
with an unterminated string is left byte-identical by the formatter
(lint reports it as an error) rather than rewritten as code.

## Example

`examples/messy.txt` is a small unformatted source file. From the
package root:

```bash
cd examples
blood run -- messy.txt
blood run -- --format messy.txt
```

See `examples/README.md` for the expected output.

## Development

```bash
blood check
blood test
```

The package lints and formats its own source cleanly, enforced by
`ci-smoke.sh` (which also asserts the README example output above
verbatim, CLI exit codes, and that formatted output typechecks under
the real Blood toolchain):

```bash
cd examples && blood build -o /tmp/bloodstack-lint && cd ..
/tmp/bloodstack-lint *.blood examples/main.blood
/tmp/bloodstack-lint --check *.blood examples/main.blood
bash ci-smoke.sh
```

Tested with Blood toolchain 0.0.28.

## License

MIT. See `LICENSE`.
