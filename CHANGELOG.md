# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

### Source Blender fork

- Fixed: `x >>= 8` and `x <<= 1` became `x >> = 8` and `x << = 1`, which don't compile.
- Fixed: keywords used as names got a space, as in `view .width()` and `std.test .x`.
- Fixed: `{ ..}` is now `{ .. }`, and `| x |`, `! (a)`, `html "x"` and `Option< [u8]>` stay as written.
- Changed: several brackets opened on one line indent once, not once each.
- Changed: lines that start with an operator, a method call, `needs`, `fails` or `requires` are
  indented from the line they carry on.

## [0.1.0] - 2026-12-31

### Audit fixes

- Plain and byte strings may span lines, as the compiler accepts:
  the tokenizer now ends them at the closing quote or EOF, never
  at a newline, so a multi-line string is one terminated token,
  its lines stay verbatim under the formatter, and the following
  code still formats. A trailing backslash at EOF is unterminated
  at EOF instead of slicing one byte past the source. `/* ... */`
  spans are one comment token reported as the new `block-comment`
  error (Blood has no block comments), including inside string
  interpolation; raw strings without hashes (`r"..."`) spanning
  lines are pinned by tests.

### Security and correctness (differential round 10)

- Rules: comment-marker homoglyph folding also covers the
  unicameral alphabets beside the bicameral ones (NKo and
  Tifinagh, emphatic and regional variants included), the
  capital rams horn added after Unicode 15.0 beside the
  phonetic vowel forms, and a yangqin sign whose numeric
  value is one beside the other number forms. An
  unassigned codepoint (Unicode Cn through 17.0,
  noncharacters aside) separates marker letters the way a
  private-use character does: its only glyph is the
  notdef box. A non-ASCII space stays a prose space.
- Tests: 3 new named negative tests (unassigned
  separators, unicameral alphabet spellings, and Latin
  Extended-D and yangqin spellings); `ci-smoke.sh` covers
  an unassigned separator, an NKo marker, and a yangqin
  digit spelling through the CLI.
- Breaking: files that previously linted clean can now
  report round-ten unassigned-separator, unicameral, and
  yangqin marker spellings.

### Security and correctness (differential round 9)

- Rules: comment-marker homoglyph folding also covers the
  phonetic alphabet beside Deseret (Shavian), the remaining
  bicameral alphabets (Medefaidrin and Glagolitic), Osmanya
  letters beside its digits, and the bicameral alphabets
  added after Unicode 15.0 (Todhri, Garay, and Beria
  Erfe). Latin and modifier letters whose base is a marker
  letter, with hook, stroke, curl, tail, and palatal or
  retroflex marks, fold beside the accented forms, and so
  do the phonetic vowel forms beside schwa, open e, and
  alpha. A number form beside the decimal digits whose
  value is a leet digit folds like that digit, in ancient,
  enclosed, and dingbat forms alike.
- Unicode: the tables now run through Unicode 17.0. Every
  remaining symbol (Unicode Sm, Sc, Sk, and So, astral
  symbols included) separates marker letters the way
  punctuation does, and so do the punctuation added after
  Unicode 15.0. The decimal digits of the scripts added
  after Unicode 15.0 fold like every other decimal digit,
  and their nonspacing and spacing combining marks attach
  to the letter before them instead of breaking a marker,
  with the nonspacing marks adding no display column.
- Tests: 4 new named negative tests (symbol
  separators, phonetic and bicameral spellings, other
  number forms, and Unicode 17 spellings); `ci-smoke.sh`
  covers a symbol separator, a Shavian marker, an
  Ethiopic digit spelling, and a Garay digit and combining
  split through the CLI.
- Breaking: files that previously linted clean can now
  report round-nine symbol, phonetic, bicameral,
  number-form, and Unicode 17 marker spellings.

### Security and correctness (differential round 8)

- Rules: comment-marker homoglyph folding also covers the
  bicameral and phonetic alphabets beside the round-seven ones
  (Deseret, Osage, Adlam, Warang Citi, Vithkuqi, Old Hungarian,
  and Hanifi Rohingya, capital and small) and the modifier and
  subscript Cyrillic and Latin forms beside their base letters.
  The decimal digits of every script fold like the ASCII leet
  digits they are, beside the shape-preserving digit forms.
  Every remaining Unicode punctuation character, astral script
  punctuation included, separates marker letters the way ASCII
  punctuation does, and so does a private-use character, whose
  glyph only the author's font knows.
- Unicode: every nonspacing and enclosing mark (Unicode Mn and
  Me) is a combining mark: the Indic vowel signs and nukta, the
  Arabic, Syriac, and Hebrew points beside the ones earlier
  rounds covered, and their astral neighbours split a marker
  invisibly and add no display column, and spacing combining
  marks (Unicode Mc, the Indic spacing vowel signs) attach to
  the letter before them in a comment instead of breaking a
  marker while keeping their own display column. A
  noncharacter at the end of any plane is reported as an
  invisible split like U+FFFE and U+FFFF.
- Tests: 4 new named negative tests (round-eight confusables,
  decimal digit spellings, astral punctuation and private use,
  and combining spellings); `ci-smoke.sh` covers a Deseret
  marker, an Arabic-Indic digit spelling, an astral punctuation
  and a private-use separator, and an Indic combining split
  through the CLI.
- Breaking: files that previously linted clean can now report
  round-eight confusable, digit, separator, and combining
  marker spellings and astral noncharacters.

### Security and correctness (differential round 7)

- Rules: comment-marker homoglyph folding also covers the
  Armenian capitals and remaining small letters, the other
  Georgian cases beside Mtavruli, Cherokee small letters, the
  remaining Canadian syllabic shapes, the Latin-ancestor
  alphabets (Runic, Gothic, and Old Italic), turned Latin
  letters, circle shapes for O and cross shapes for X, and
  digit spellings in shape-preserving forms (fullwidth,
  circled, parenthesized, dotted, superscript, subscript,
  mathematical, segmented, and dingbat circled digits).
  Unicode punctuation separates marker letters the way ASCII
  punctuation does: general punctuation (curly quotes, primes,
  daggers, angle quotes), script punctuation stops and marks,
  arrows, mathematical operators, box drawing lines, stars,
  ornamental and mathematical brackets, supplemental
  punctuation, CJK brackets and stops, vertical presentation
  forms, and superscript and subscript operators.
- Unicode: the remaining format characters (Arabic and Syriac
  signs, Kaithi number signs, Egyptian hieroglyph joiners,
  shorthand and musical format controls), the line and
  paragraph separators, the specials block, and noncharacters
  are reported as invisible splits, and combining blocks
  outside the vowel-sign systems (Coptic, Cyrillic, and
  Latin-extended combining marks, Lao marks, and their
  neighbours) split a marker invisibly and add no display
  column.
- Resource bounds: diagnostics are bounded at generation, not
  only in the report. Each rule buffers at most a thousand
  diagnostics while scanning; the rest are counted, with the
  first suppressed position and highest suppressed severity,
  and fold into the same per-rule summary, so a hostile file
  no longer builds and sorts a diagnostic per line before the
  report cap applies. The sorted first hundred stay exact
  unless a rule passes the buffer and an early-position
  diagnostic is generated after a thousand later-position
  ones of the same rule (only the interleaved unicode-control
  phases can do that); the count, severity, and bound stay
  exact even then.
- Tests: 4 new named negative tests (round-seven confusables,
  round-seven separators, invisible and combining spellings,
  and the generation bound); `ci-smoke.sh` covers a Runic
  marker, curly-quote and arrow separators, a format
  character and a line separator splitting a marker, and a
  marker flood past the generation buffer through the CLI.
- Breaking: files that previously linted clean can now report
  round-seven confusable and separator marker spellings and
  the invisible characters above.

### Security and correctness (differential round 6)

- Rules: comment-marker homoglyph folding also covers Lisu and
  Georgian Mtavruli glyphs, the remaining Armenian lookalikes,
  Greek tonos forms, Cyrillic and Latin extended lookalikes
  (including the O-slash and eth), letterlike and Canadian
  syllabic forms, Coptic theta and ksi, and the digit spelling
  7. Fullwidth, halfwidth, and small-form punctuation, the
  ellipsis, and low lines separate marker letters exactly as
  their ASCII shapes do.
- Unicode: invisible operators, deprecated format characters,
  Mongolian free variation selectors, interlinear annotation
  anchors, and hangul fillers are reported; a variation
  selector after an ordinary letter is an invisible split in
  both the basic and supplement ranges (emoji, keycap, and
  ideograph variation sequences stay clean), and control
  characters anywhere on a line (escape, C1, vertical tab,
  delete) are reported once per line naming the count.
  Diagnostic lines sanitize the C1 range too.
- Resource bounds: the report is capped per rule per file at
  `MAX_DIAGNOSTICS_PER_RULE` (100) diagnostics plus one summary
  naming how many more there were, at the highest suppressed
  severity, so a diagnostic per line cannot flood the report
  across lines and no rule crowds another out. The unused
  check moves same-name binding and use vectors instead of
  cloning them per insert and reads them through views
  instead of cloning them per binding, and diagnostics are
  merge-sorted by index instead of cloning every message at
  every merge level (40k same-name bindings went from about
  6.6 s to about 0.5 s, and 100k marker lines from about
  8.1 s to about 0.6 s, in testing).
- Tests: 4 new named negative tests (round-six confusables,
  round-six separators, invisible and control spellings, and
  the per-rule diagnostic cap); `ci-smoke.sh` covers a Lisu
  marker, a fullwidth-colon separator, an invisible operator,
  a control character, and a multi-line marker flood through
  the CLI.
- Breaking: files that previously linted clean can now report
  round-six confusable and separator marker spellings, the
  invisible and control characters above, and a rule with more
  than a hundred diagnostics in one file reports a summary
  instead of every position past the cap.

### Security and correctness (differential round 5)

- Rules: separator spellings of comment markers (`T.O.D.O`,
  `T-O-D-O`, `T_O_D_O`, `TO.DO`, spaced `T . O . D . O`, and
  Unicode middle-dot and fullwidth-stop forms) are reported,
  with word boundaries and a spaces-must-separate-every-letter
  rule so ordinary prose and sentence boundaries stay clean.
  Homoglyph folding also covers Coptic lookalikes, modifier
  and subscript letters, letterlike script forms, negative
  squared letters, and the remaining Greek, Cyrillic, and IPA
  lookalikes of the marker letters. A layer state parameter
  the layer body never uses is reported as `unused-variable`
  (underscore names exempt, `--no-unused` turns it off with
  the rest of the check); function parameters stay unreported.
- Unicode and resource bounds: a ZWJ joining two emoji or
  following a virama, and a ZWNJ between joiner-script
  letters or after a virama, are grapheme orthography and no
  longer draw `unicode-control`; a joiner anywhere else still
  does. Adjacent invisible or bidirectional characters with
  the same verdict coalesce into one diagnostic naming the
  run length, and a line reports at most twenty
  `unicode-control` diagnostics plus one summary naming how
  many more characters were suppressed on that line, at the
  highest suppressed severity, so alternating visible and
  invisible characters cannot flood the report either (a
  900 KB zero-width file went from 300001 diagnostics and
  about 14 s to 2 diagnostics in testing).
- Line length: display-width mode counts an emoji grapheme
  cluster as one glyph: a ZWJ sequence, a skin-tone modifier,
  a regional-indicator flag pair, a keycap sequence, and an
  emoji presentation selector add no column beyond the base
  glyph; a lone regional indicator counts two and a ZWJ
  between narrow letters joins nothing.
- Tests: 8 new named negative tests (separator spellings and
  prose guards, round-five confusables, grapheme-cluster
  display width, grapheme joiners, unused layer state, run
  coalescing, and the per-line diagnostic cap);
  `ci-smoke.sh` covers separator and Coptic markers, a family
  emoji line in display-width mode, unused layer state, and
  a zero-width flood through the CLI.
- Breaking: files that previously linted clean can now report
  separator and round-five confusable marker spellings and
  unused layer state parameters. Files with emoji ZWJ
  sequences or joiner-script ZWNJ no longer report those
  joiners, display-width line lengths for emoji clusters
  shrink to the rendered width, and a line with more than
  twenty invisible or bidirectional characters reports a
  summary instead of one diagnostic per character.

### Security and correctness (differential round 4)

- Library: additive capped entry points (`lint_capped`,
  `lint_capped_with_mode`, `lint_default_capped`, `format_capped`,
  `is_formatted_capped`, `tokenize_capped`, `token_texts_capped`,
  `is_clean_capped`) refuse input over a caller byte cap before
  scanning, returning a sizes-only error instead of truncating.
  The cap is clamped to the 32 MiB `MAX_INPUT_BYTES` hard ceiling
  and zero admits only empty input. The plain entry points keep
  their unbounded contract; the CLI now routes through the
  capped forms. No existing signature changed.
- Rules: comment-marker homoglyph folding now covers Cyrillic,
  Greek, Armenian, and Cherokee lookalikes, accented Latin,
  small caps, fullwidth, circled, parenthesized, squared,
  regional-indicator, and mathematical alphanumeric spellings,
  letterlike symbols, Roman numerals, digit spellings
  (`T0D0`, `H4CK`, `F1XME`), combining marks, word joiner, and
  invisible tag characters (a tag D folds to D). Layer names,
  wrapping-layer segments, and layer state parameters are
  naming-checked, with state parameters shadowing through the
  layer body; `view` types and parameters were probed against
  the toolchain oracle and need no naming rule of their own.
  `unicode-control` also reports soft hyphen, combining
  grapheme joiner, Arabic letter mark, and tag characters.
- Line length: optional display-width mode
  (`LineLengthMode.DisplayWidth`, CLI `--display-width`, lint
  mode only) counts terminal columns instead of codepoints,
  with `display_width` / `display_width_with_tab` helpers.
- Tests: 10 new named tests (capped refusal and non-truncation,
  homoglyph spellings and clean-comment guards, display width,
  layer naming/shadowing, view types, invisible Unicode);
  `ci-smoke.sh` covers homoglyph and display-width CLI vectors,
  layer naming, a capped consumer call, and a layer/view
  toolchain oracle on formatted output.
- Breaking: files that previously linted clean can now report
  disguised comment markers, layer and layer-parameter naming,
  and invisible Unicode spellings above; `--display-width`
  combined with `--format`, `--write`, or `--check` is a usage
  error.

### Security and correctness (differential round 3)

- Rules: match-arm, catch-arm, and `if`/`while` `is` pattern
  bindings are naming-checked and tracked for unused, including
  or-patterns (one logical binding), guards, struct patterns, and
  scrutinees that are struct literals, if expressions, or nested
  matches. Struct and variant fields, enum variants, type
  parameters, and service names are naming-checked. The
  unused-variable check is scope-aware: uses must fall inside the
  binding's scope and survive shadowing by parameters, closure
  parameters, and later bindings, and member, field, and label
  names no longer count as uses, so duplicate names in different
  scopes and shadowed bindings are judged independently instead of
  masking each other. A pattern longer than the bounded scan is
  checked over its scanned prefix instead of not at all. Names in
  diagnostic messages are truncated past 64 characters. The
  anonymous struct literal `.{ ... }` no longer draws a
  brace-spacing warning.
- Tests: 14 new named negative tests (match/catch/`is` bindings,
  field/variant/type-parameter/service naming, scope and shadowing,
  member/field/label masking, suppression comments, long
  identifiers, deeply nested brackets) and a 1000-case seeded
  token-soup formatter fuzz checking idempotence and token
  preservation. `ci-smoke.sh` also covers `--write` on a symlink to
  a directory, an ignored config file, suppression comments, match
  bindings through the CLI, and `--format -`.
- Breaking: files that previously linted clean can now report
  match/catch/`is` binding naming and unused, field, variant,
  type-parameter, and service naming, and unused bindings that were
  previously masked by a same-named binding, field, member, label,
  or parameter elsewhere in the file.

### Security and correctness (differential round 2)

- Tokenizer: every Blood literal form is one token (block strings,
  raw strings without hashes, byte literals, character literals, raw
  identifiers), so markers inside them no longer mask code or draw
  false diagnostics, and the formatter no longer rewrites their
  contents or splits their prefixes. A leading byte order mark is
  skipped instead of hiding the first declaration, and CR/CRLF count
  as line breaks, so code after a CR ending a comment is linted.
  The literal scanner is iterative: deeply nested interpolation
  (500000 levels in testing) no longer overflows the stack.
- Rules: comment markers match case-insensitively and through
  zero-width and homoglyph spellings; escaped dollars and dollars
  in non-interpolating literals no longer count as variable uses,
  while nested interpolation does; pattern, parameter, and closure
  bindings and bindings named with contextual keywords are checked;
  line endings are reported at the first non-LF ending anywhere in
  the file. New `non-ascii-identifier` (error) and `unicode-control`
  (error for bidirectional controls, warning for zero-width
  characters) rules.
- Formatter: spacing is never removed where neighbouring tokens
  would merge into a different token, which previously made some
  inputs oscillate instead of reaching a fixed point; line endings
  are normalized only outside literals, so a CR inside a string is
  preserved instead of becoming a newline; indent width and depth
  are capped, so hostile nesting or configuration cannot make the
  output grow quadratically.
- CLI: `--` ends option parsing, so an option-shaped file name
  cannot change the configuration; `--indent` and
  `--max-line-length` are bounded; inputs over 32 MiB are refused.
  Diagnostic output sanitizes control and invisible characters in
  paths and messages. There is still no config file, include
  mechanism, inline suppression, or severity setting.
- Performance: diagnostic sorting is merge sort instead of
  quadratic insertion (50000 diagnostics: over 30 s to about 1 s in
  testing); a 100000-line file lints in seconds instead of timing
  out.
- Breaking: files that previously linted clean can now report
  lowercase or disguised comment markers, pattern/parameter/closure
  naming, unused pattern bindings, non-ASCII code, and invisible or
  bidirectional Unicode. Configuration values above the caps are
  clamped in the library and rejected by the CLI. Formatting strips
  a leading byte order mark. Character literals report
  `unterminated-string` with a character-literal message.

- CLI: conflicting modes (`--write --check`) and `--help`/`--version`
  mixed with other arguments are usage errors (exit 2) instead of
  silent last-wins/truncation; `-` reads stdin; `--write -` refused.
- Formatter: source with an unterminated string is left untouched
  instead of rewriting literal content as code (found by the new
  seeded fuzz tests).
- Tests: seeded fuzz (400 destructive + 400 whitespace mutations)
  with idempotence, token-preservation, and an independent naive
  oracle; differential checks against the default config.
- `ci-smoke.sh`: CLI exit codes, README example output verbatim,
  own-source lint/format cleanliness, toolchain oracle
  (`blood check` on formatted output), clean consumer package.
- README commands corrected to the `examples/` CLI location;
  `SECURITY.md` added.

- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

### Added

- Tokenizer for Blood source with positions, interpolation-aware
  strings, raw strings, comments, numbers, and operators.
- Lint rules for naming, unused variables, line length, trailing
  whitespace, tab indentation, TODO-style comments, brace spacing,
  semicolons, blank-line runs, final newline, line endings, and
  unterminated strings, plus an opt-in unused-function check.
- Formatter applying a token-preserving whitespace subset: LF line
  endings, trailing-whitespace removal, blank-line collapsing,
  depth-based indentation, and token spacing, with idempotence and
  token-preservation tests.
- Command line tool with lint, `--format`, `--write`, and `--check`
  modes over files or stdin, with CI-friendly exit statuses.

### Known limitations

- The formatter applies a token-preserving whitespace subset only; it
  does not reflow or rewrite code.
- `unused-variable` is a scope-aware heuristic over one source text,
  and `unused-function` is opt-in and whole-source, so a helper called
  from another file of the same package looks unreferenced in its own.

Tested with Blood toolchain 0.0.28.
