# Proposal: `temper fmt`

Author(s): Tom P., written by Claude Code (Claude Opus 5.5) with manual edits
and review.

Last updated: 2026-12-01

Status: Ready for review

Discussion at https://github.com/temperlang/temper/issues/681.
Implemented in [#692](https://github.com/temperlang/temper/pull/692).
The user reference, `docs/tools/fmt.md` there, has these rules with more
detail and examples.

## Abstract

`temper fmt` lays out Temper code in one standard style:

- **No options and no line width.** It sets spacing and indentation and
  keeps the author's line breaks.
- **Lists and blocks are the exceptions:** the author picks a list's
  layout with two signals, a line break after the open bracket and a
  trailing comma; a block is on one line, or has one statement per line.
- **Safe:** it never changes what code means, and checks that before
  writing anything.
- **Everywhere:** the command line, CI (`--check`), and the language
  server, on save by default in VS Code.

## Background

- A formatter with almost no options ends style debates, keeps diffs to
  real changes, and makes code by people and by AI look alike (`gofmt`,
  `rustfmt`, Black).
- Temper libraries are read by people from many languages, and the
  generated code in seven backends is already consistently laid out
  (although we don't currently always guarantee alignment to specific
  backend formatters).
- Formatters come in two families:
  - **Width-driven** (Black, Prettier, rustfmt): break lines to fit a
    width. Lines churn when names change length, and the width needs
    exceptions (data tables, magic trailing commas, opt-outs).
  - **Layout-keeping** (`gofmt`): keep line breaks, fix spacing and
    indentation. Small diffs; long lines are the author's to fix.
- This proposal is layout-keeping, borrowing one idea from the other
  family: list layout chosen by the author's line break and trailing
  comma. (We could change to width-driven in a future RFC if wanted,
  but rules defined here would still be used then.)

## Specification

The rules below stand on their own; each also names the golden cases
that pin it, in the compiler's `crates/temper-syntax/tests/fmt/`
(`rules`, `fmt`, `lines`, `blank-lines`, `lists`, `comments`, `off`,
`edges`), by file.

### Meaning

- **S1. Meaning never changes.** Before writing, `fmt` parses its output
  again and compares: the same tokens, the same parse tree, the same
  comment text (S8), and in `.temper.md` the same prose. If anything
  differs, the file is left as written and reported. So is code that
  doesn't parse, or that has a carriage return without a line feed, a
  `.temper` file starting with a byte-order mark (which the compiler
  rejects too).
  Formatting is idempotent: formatting again changes nothing (tested,
  not checked at run time). *Tests:* `tests/fmt.rs` (every repository
  file, mutated inputs, formatting twice, line endings),
  `src/fmt.rs`'s unit tests (`check_refuses_*`,
  `check_keeps_comments_lines_relative_indentation`), and, for the
  language server's ranges, `crates/temper-lsp/tests/ranges.rs`.

### Spacing

- **S2. Spacing comes from the operator table.** One space around an
  infix operator, none after a prefix one or before a postfix one; one
  inside `{ }` and none inside `( )`, `[ ]`, and a string's `${ }`
  (quasi-quotes as their plain brackets); one after `,`, `;`, and `:`;
  one between a `}` and a word (`} else`); none between a called name
  and `(`, except after `if`, `while`, `for`, `when`, `catch`, and
  `fn`, whatever they name. Words (`return`, `is`, `orelse`, …) keep
  their spacing, a run becoming one; so do `;;;`, a marker's `:`, and
  empty braces `{}`. Two spacings always stay as written:
  - space next to a comment, so aligned trailing comments stay aligned;
  - space before a `<`, line breaks and indentation included, as it
    decides whether `<` opens type arguments (`a<b`) or compares
    (`a <b` becomes `a < b`).

  *Tests:* `rules`, `fmt`.

```temper
let x:Int=f( a ,b )+1;              // before
let x: Int = f(a, b) + 1;           // after
if(ok){go()}else{stop()}            // before
if (ok) { go() } else { stop() }    // after
let p = {x:1, y :2};                // before
let p = { x: 1, y: 2 };             // after
"hi, ${ name }, ${ f({ a: 1 }) }"   // before
"hi, ${name}, ${f({ a: 1 })}"       // after
```

| Spacing | Operators |
|---|---|
| One space around, or inside | `=>`, `->`, `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `^=`, `\|=`, `&&=`, `\|\|=`, `<<=`, `>>=`, `>>>=`, `??`, `\|\|`, `&&`, `==`, `!=`, `===`, `!==`, `=~`, `!~`, `<`, `<=`, `>`, `>=`, `\|`, `^`, `&` (infix), `<<`, `>>`, `>>>`, `+` (infix), `-` (infix), `*` (infix), `/`, `%`, `~` (infix), `**`, `{ }`, `\{ }` |
| None around, after, or inside | `@`, `< >`, `::`, `++`, `--`, `+` (prefix), `-` (prefix), `!`, `~` (prefix), `&` (prefix), `*` (prefix), `...`, `?`, `.`, `?.`, `..`, `( )`, `[ ]`, `\`, `\( )`, `${ }` |
| None before, one after | `;`, `,`, `:` (label), `:` (type) |
| As written (a run of spaces and tabs becomes one) | `;;;`, `;;`, `:` (marker), `given`, `return`, `throw`, `yield`, `of`, `case`, `orelse`, `extends`, `implements`, `forbids`, `supports`, `throws`, `in`, `instanceof`, `is`, `as`, `await`, `new` |

The table is rendered from the parser's own operator table, and a test
keeps the user docs' copy in step, so it lists every operator. `;;` is
vestigial (an old block-lambda separator) and is being removed from the
language separately; until then it keeps its spacing as written.

### Lines

- **S3. Line breaks are the author's,** except in blocks (S5) and
  lists (S6); code inside a string's `${ }` keeps its line breaks too.
  Blank lines stay, with three exceptions:
  - a run of blank lines becomes one (at a `.temper.md` code block's
    start and end too);
  - none at the start of a file;
  - none between a hugged list's items (S6).

  *Tests:* `blank-lines`, `lines`, `fmt`, `rules`.
- **S4. Indentation:** a line that opens brackets indents their
  contents two spaces from itself, however many it opens; a line
  starting with a close bracket lines up with the line that opened it.
  A line starting with `;`, `;;` or `,` lines up with the statement or
  item it ends. A line continuing its statement indents two more than the
  statement's first line, but four in a declaration's header (a
  class's, interface's, function's, or function literal's, before its
  body's `{`) and in `( )` whose contents start on the `(` line, so a
  continued header or condition stands apart from the body after it.
  A header with no body, a block lambda's (`{ x =>`), and one whose `{`
  starts a line of its own (the break ends the header) continue by two.
  Indentation grows two spaces per bracket level, up to 256 levels,
  so output stays linear in the input however deep the nesting.
  *Tests:* `fmt`, `lines`.

```temper
let ready = loaded &&
            checked;     // before
let ready = loaded &&
  checked;               // after
outer:
  for (;;) { f() }       // before
outer:
for (;;) { f() }         // after
let parse(text: String): Int
throws Bubble {          // before
  0
}
let parse(text: String): Int
    throws Bubble {      // after
  0
}
if (ready &&
  checked) {             // before
  go();
}
if (ready &&
    checked) {           // after
  go();
}
if (
  ready &&
    checked              // after, with a break after `(`
) {
  go();
}
```

### Blocks and lists

Brackets hold blocks or lists.

- **S5. A block is on one line, or has one statement per line,** so
  none hides at the end of another's line. A block (`{ }` holding
  statements) over several lines gets a line break:
  - after the `{`, or after a function literal's `=>`, its header
    staying where it is;
  - after a `;` with the next statement on its line;
  - before the `}`.

  But a block's only statement, starting on the `{` line (after the
  header, if any) and ending on the `}` line, hugs its braces, as a
  list's lone item hugs its brackets. Object literals are lists (S6);
  the top level of a file or `.temper.md` code block over several lines
  has one statement per line too. *Tests:* `lines`.

```temper
let f(): Void { a();
  b(); }         // before
let f(): Void {
  a();
  b();
}                // after
run { x => a(); b()
}                // before
run { x =>
  a();
  b()
}                // after
let g(): Int { do {
  a()
} orelse 0 }     // stays: its only statement hugs
```

- **S6. The author picks a list's layout** (arguments, parameters, list
  and object literals, type arguments, grouping parentheses, indices):

  | You write | Layout |
  |---|---|
  | no break after the open bracket | all on one line |
  | a break after the open bracket | items together on a line of their own |
  | a trailing comma, the items on one line | one item per line |
  | a trailing comma, the items over several lines | its line breaks as written |

  Also:
  - `fmt` never adds or removes a comma, and keeps an empty list's line
    break.
  - Blank lines around a hugged list's items stay; those between items
    go.
  - An item may span lines; a list's line breaks are only those around
    its commas and brackets. Unless the list keeps its line breaks, the
    next item starts where one ends, and a comma starting a line joins
    the item before it.
  - A list keeps its line breaks where moving one could change meaning
    or isn't the formatter's to move: a comment, a `// fmt: off` region,
    or prose between items, an item that must end its line, or a list
    in a string.
  - What kind of items they are (calls, numbers, literals) never
    matters: a table written over several lines with a trailing comma
    keeps its rows, even with a miscounted one; nothing counts items per
    line.

  *Tests:* `lists`.

```temper
f(a,
  b);        // before
f(a, b);     // after

f(
  a,
  b
);           // before
f(
  a, b
);           // after

f(a, b,);    // before
f(
  a,
  b,
);           // after

let codes = [
    0x41, 0x42, 0x43,
  0x44,
];           // before
let codes = [
  0x41, 0x42, 0x43,
  0x44,
];           // after
```

### What stays as written

- **S7. Text and margins:**
  - **Text stays:** comments' text, strings (`\u{ }` runs included), and
    `.temper.md` prose. Outside strings, trailing spaces and tabs go,
    and a file ends with one line break (a file of only space becomes
    empty). A `\u{ }` escape is part of its string's token, so its
    inner spacing stays too (normalizing it is in Future options).
  - **Multi-quoted strings' margins** are indentation, never content:
    they go under a `"""` (or its tag, `q"""`) that starts its line,
    else one step past the line. A `:` line opening a block indents the
    lines after it one more step, up to the `:` line closing it. No
    space goes after a `:` margin. Comment lines between its lines line
    up with its margins.

  *Tests:* `fmt`, `rules`, `comments`.
- **S8. Comments move with the code; doc comments' framing is fmt's.**
  Comment text is never touched.
  - A comment on its own line indents like the line of code after it
    (before a close bracket, like the bracket's contents).
  - A block comment over several lines moves as a unit, every line by
    as much as its start moves, whether it starts its line or follows
    code, keeping its layout. Moving left, it stays where it is unless
    its later lines share exactly what's before it on its first line
    (code counting as spaces), as far as it moves, and that is spaces.
  - A doc comment over several lines, `/** ... */`, gets the usual
    frame: its star gutter one column past the `/`, inserted where
    missing (` * `, a bare ` *` on blank lines). Text after a gutter
    star stays as written; lines without one keep their text after the
    doc's common indentation, read no further than two columns past the
    gutter, so the doc's text, relative indentation included, is
    unchanged. A `*` indented more than a line without one is a bullet,
    part of the text.
  - A doc comment on one line stays.

  *Tests:* `comments`, `rules`, `fmt`.

```temper
    /**
  * Adds one.
     *   - wraps at the top
  */
let inc(n: Int): Int { n + 1 }

/**
  Adds two.
    - wraps at the top
*/
let add2(n: Int): Int { n + 2 }
```

becomes

```temper
/**
 * Adds one.
 *   - wraps at the top
 */
let inc(n: Int): Int { n + 1 }

/**
 * Adds two.
 *   - wraps at the top
 */
let add2(n: Int): Int { n + 2 }
```

- **S9. `// fmt: off` … `// fmt: on`** keeps lines exactly as written.
  Each marker is that exact comment on a line of its own. The region
  ends at its `// fmt: on` or where the brackets around it close,
  whichever is first, or else at the end of the file or `.temper.md`
  code block. *Tests:* `off`.

```temper
// fmt: off
let sizes = [
  "small",   1,
  "large", 100,
];
// fmt: on
```

### Tools

- **S10. The same everywhere:** `temper fmt [PATH]...` formats files and
  directories; `--check` changes nothing, lists files that need
  formatting, and exits 1 if any do or any can't be formatted; the
  language server formats documents and ranges with the same code, and
  VS Code formats on save by default. *Tests:* the compiler's
  `crates/tempest/tests/cli.rs` (`fmt*`),
  `crates/temper-lsp/tests/lsp.rs` (`formatting*`), and
  `editors/vscode/test/suite.ts` ("formatting on save, by default").

### Literate files

- **S11. In `.temper.md`, only Temper code blocks change.** Each is laid
  out from its own margin (its fence's indentation, or four columns past
  its list item), and consecutive blocks continue each other's brackets.
  A line whose move could turn it into prose or end its block (indented
  with tabs, left of the margin, starting like a fence, or joining a
  list item) keeps its indentation. *Tests:* the `(markdown)` cases in
  `rules`, `fmt`, `lines`, `blank-lines`, `lists`, `comments`, `off`,
  `edges`.

## Implementation notes

Worked out while building it, on
[#692](https://github.com/temperlang/temper/pull/692).

- **Tokens laid out by the tree (S1, S2, S4–S6):** the formatter
  rewrites only the space between the parse's tokens, so comments and
  layout survive, and reads the parse tree for structure: which
  operators are infix, where lists, headers, and statements begin and
  end. It never reprints code from the tree. It runs in time linear in
  its input, on one file's parse, with no typing or
  imports.
- **Safety check for comments (S1, S8):** other comments compare line by
  line without trailing space and the indentation their later lines all
  share exactly, so they may move together, not apart. A doc comment
  compares as its text: each line after its gutter star and one space,
  or after the common indentation, by the same reading that frames it,
  so an added or lined-up gutter passes and any other change is
  refused. That keeps relative indentation, stricter than trimming
  each line.
- **S5's are the only line breaks added** outside lists, and few lines
  change by them (`class X extends Special {}; new X()` in std's regex,
  now split); authors already put only a function literal's header on
  the `{` line, and std json's `{ do {` ... `} orelse panic() }` hugs.
  It counts lines as formatted, so a list made tall by its trailing
  comma can make a block span lines, and formatting again changes
  nothing.
- **Line endings:** a CRLF file stays CRLF. A carriage return without a
  line feed is refused, since editors and Temper disagree on it
  (`crlf_files_keep_their_line_breaks`, `lone_carriage_returns_are_refused`).
- **Editor edits:** the language server sends runs of changed lines
  (a line diff of the formatted text), so range formatting clips by
  line and the cursor stays put in editors that don't minimize edits
  themselves.
- **Writing files:** each is written whole or not at all, to a new file
  beside it with its permissions, then swapped in. Hard-linked files, and
  directories that can't take a new file, are written in place. A
  read-only file is an error. One file's problem doesn't stop the rest.
- **What directories skip:** `temper.out`, `temper.keep`, hidden
  directories, what `.gitignore` and `.temperignore` list, and symbolic
  links, so a link can't make `fmt` write outside. `--ignorefile FILE`
  adds gitignore patterns; files named on the command line are formatted
  anyway.
- **Editors:** refusals are shown, except syntax errors, which
  diagnostics already show. Untrusted workspaces don't run the
  extension. Format on save is turned off with VS Code's own
  `editor.formatOnSave`.
- **The operator table** lives with the parser's operators, and the docs'
  table is rendered from it, so neither drifts.
- **Adoption:** the repository was formatted in one commit, with a CI
  check, an ignore file, and a script that formats the docs' examples.

## Rationale

- **No width:** a width churns lines when names change and needs
  exceptions. Kept line breaks mean diffs show only the author's changes.
  Cost: long lines stay until the author breaks them.
- **Author-chosen list layouts:** two signals people already use, so
  `fmt` makes habits consistent instead of imposing new ones, and they
  work from any editor: add a trailing comma to a one-line list to put
  its items one per line, or remove it to rejoin them, with no editor
  command needed. The trailing comma is Black's (and Ruff's) magic
  trailing comma; the line break after the open bracket is Prettier's
  signal for keeping an object literal expanded.
- **Four-space continuations** keep a continued header or condition
  apart from its two-space body.
- **Spacing in the operator table:** a new operator is spaced with no
  formatter change, and the docs' table can't drift.
- **Tight interpolation** matches the languages users come from.
- **Safety over completeness:** refuse rather than risk a wrong rewrite,
  and keep in place what can't move safely, such as a block comment
  whose lines can't all move left together.
- **Speed:** one file's parse only (no typing or imports), in time
  linear in the input, so formatting on save is instant in practice; a
  test checks the linear growth.

**Measured impact:** over the compiler's repository as it was before
`fmt` (core and std, tests, and the docs' examples) and six libraries,
about 82,000 lines of Temper, about 1% of lines change (883). By kind:

- indentation of multi-quoted strings' margins (330, most in one long
  string in one library);
- indentation of code and comments (291), mostly continuation lines in
  conditions and headers moving from two to four spaces;
- spacing on a line (180), as `while(` becoming `while (`;
- line breaks (82 lines as written): lists with a trailing comma and
  their items on one line going one item per line, lists without one
  hugging, and statements split onto lines of their own.

**Alternatives considered:**

- **Width-driven layout** (Wadler/Prettier documents): tried as
  Black-style list wrapping at 100 columns. It changed 758 lines where
  these rules then changed 548, mostly by splitting long data tables,
  and every break it adds must respect semicolon insertion. Left for a
  separate RFC (Future options).
- **Four-space continuations only for `if`, `while`, and `for`
  conditions,** recognized by name: in Temper those are ordinary calls
  with trailing blocks, not keywords, so a rule naming them would be a
  special case. Instead S4 gives four spaces to any `( )` whose contents
  start on the `(` line, which covers their conditions, and any other
  call's, without naming them.
- **Detecting tables automatically** (rows with the same number of
  items) and aligning their columns: too clever, as one miscounted row
  silently changes the layout, and alignment churns diffs. An opt-in
  marker is in Future options.
- **Sorting imports:** left out. Imports can appear anywhere in code,
  and moving them would be the formatter's only reordering of code; it
  keeps the author's order.
- **Reprinting code from a tree,** the usual design: Prettier and
  rustfmt print from an abstract syntax tree, reattaching comments by
  position, and formatters built on a lossless concrete syntax tree
  (Roslyn's, rust-analyzer's) keep every token, space, and comment in
  the tree itself. Temper's parser builds neither: its parse tree is
  abstract, without comments or the author's line breaks, and there is
  no lossless tree. So `fmt` lays out the existing tokens, using the
  parse tree only for structure (where lists, headers, and statements
  begin and end), which keeps comments and line breaks by construction
  without a new tree type.
- **Options** (indent, width): every option splits an ecosystem's style.

### Answers to review questions (Mike)

| Question | Answer |
|---|---|
| Honor `.editorconfig`, even in an ancestor? | No: there are no options for it to set. Line endings already follow the file, and files are always UTF-8. |
| Long-line wrapping? | Not in this RFC (see "No width"); a width-driven engine was tried and dropped here, and a future RFC can revisit it. |
| `<` spacing and lexing? | Space before `<` always stays as written. |
| Re-lex to check for no changes? | Yes, and more: tokens, comments, and parse tree are compared before writing. |
| A mode that fails when formatting isn't a no-op? | `--check`, used in this repository's CI. |
| Format only a diff's changed lines? | Not on the command line. The language server formats ranges; see Future options. |

## Compatibility

- No language rules or generated code change, apart from one lexer edge:
  a `/` ending an operator at the very end of a file now lexes as it
  would before a line break.
- Adopting it is one formatting commit per repository. The compiler's
  repository formats its Temper sources, docs' examples, and tests, and
  checks them in CI (`.git-blame-ignore-revs` can hide that commit from
  blame). `temper fmt` with no path formats the current directory
  recursively, so a workspace is one command.
- Output may change between Temper versions until 1.0 as rules are
  refined, as with any formatter; `--check` in CI shows when.

## Testing

- **Golden tests** for every rule.
- **Safety properties, checked by the tests apart from `fmt`'s own
  check**, over every Temper file in the repository: the text without
  space is unchanged, tokens lex again the same, comments keep their
  lines' relative indentation, `// fmt: off` regions are byte for byte
  the same, and formatting twice changes nothing. `fmt`'s own check
  (tree included) must pass too.
- **Fuzzing:** randomly mutated inputs, whole and by line ranges, with
  a new seed nightly.
- **Speed:** a test that formatting time grows linearly, on long lines,
  deep nesting, chained trailing blocks, strings, comments, lists, and
  markdown code blocks.
- **Editor:** language-server formatting tests, and VS Code tests for
  format on save.

## Documentation

- `docs/tools/fmt.md`: the user reference (rules, examples, and the
  operator spacing table, rendered from the parser's and checked by a
  test).
- Editor docs and the VS Code README: format on save and how to turn it
  off.
- Release notes: an entry under Unreleased.

## Future options

Not in this RFC, but possible in later ones:

- **Line widths and wrapping,** for a future pre-1.0 RFC. This RFC keeps
  the author's line breaks (see "No width").
- **Opt-in column alignment for tables,** between a marker pair such
  as `// fmt: columns on` and `// fmt: columns off`. Backward
  compatible, since only marked regions change, and it avoids automatic
  alignment's diff churn; for now `// fmt: off` keeps hand-aligned
  columns.
- **Formatting only changed lines** (Mike): a `--diff` mode for PRs.
  Leaning no: `fmt` is fast enough to run on whole files, and `--check`
  keeps them formatted; worth it only for very large repositories.
- **Markdown prose** in `.temper.md` stays as written; calling a
  Markdown formatter could come later.
- **Doc-comment framing** beyond the gutter: one-line versus multi-line,
  `/**` and `*/` on lines of their own, removing stars.
- **Spacing inside `\u{ }` escapes,** kept as written today (S7).
