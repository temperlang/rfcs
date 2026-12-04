# Semicolons after blocks and checked results: corpus study

By Claude Code (Claude Opus 5.5), 2026-12-04, for
[#698](https://github.com/temperlang/temper/issues/698). Evidence for
[claude-distilled-spec.md](claude-distilled-spec.md). Suggestions only.

## Corpus and method

- **Corpus:** Temper `main` at 9672d646: core and std (`lib/`), the
  functional tests (`crates/temper-funtests/cases`), the testkit programs
  (`crates/temper-be-testkit/programs`), and the docs' ```` ```temper ````
  examples; and the `main` branches of the six showcase libraries
  (Argmas, Chromarite, Hrefine, Kelpto, Ordable, Wherewith), pinned at
  the same Temper. About 60,000 lines of code, 82% of them in the
  libraries.
- **Study A (dropped call results)** ran the checker from the
  `error-option-zero` branch (48b9c46b) over `main`'s sources, one
  program at a time, and counted its "result of … is unused" errors.
  That branch also removes failures, so where `main` code uses `orelse`
  or `throws`, some calls get no type and aren't checked. The branch's
  own commits (temper ba712574 and 62059ba6, and each library's
  "mark … @ignoredResult; ignore … results") list the sites it changed
  and fill those gaps.
- **Studies B and C** used a token-level scanner that splits statements
  the way automatic `;` insertion does. As a check, it finds exactly the
  `;`s that #701 had to add (38 funtest lines, 2 in std). I read every
  site it flagged by hand.

## Study A: dropped non-Void call results

On `main`, **356 statements drop a non-Void call result**: 306 in the
libraries, 47 in the test programs, and 3 in std. Core has none. The
docs have about 3 (two `nextSafe()` calls, and a REPL `1 + 2;`).

| Kind | Sites | Fix |
|---|---:|---|
| Handles or ids that builder-like APIs return (Argmas's argument declarations 118, Kelpto's tree-builder ids 111, Wherewith's `advance()` 65, std's `removeLast`/`splice` 3, a testkit `bump` 3) | 300 | 24 `@ignoredResult` marks |
| Status results dropped on purpose (`Boolean`, `T?`, or a state; each is commented in the branch) | 12 | `_ =` |
| Test helpers called for their effect (`reportFound`, `joinEffects`, …) | 16 | `_ =` |
| Constructors and object literals as statements (tests of construction) | 11 | `_ =` |
| Generator steps (`nextSafe`, `step`, `take`) | 9 | `_ =` |
| Casts kept only for their check (`x as T`) | 6 | `_ =` (or `assertPanics`, depending on #164) |
| Trailing-block calls whose value is dropped (`xs.map { … }`, `xs.filter { … }`) | 2 | `_ =` |

- **Accidental drops:** none. The option-0 branch reviewed every site
  that wasn't marked, and each one was deliberate.
- **Marks:** core and std need 4: `ListBuilder.removeLast` and
  `ListBuilder.splice`, `MapBuilder.remove`, and std's
  `Queue.removeFirst`. The libraries need 18 (Argmas 9, Kelpto 8,
  Wherewith 1), and the testkit needs 2. Leave `Generator.nextSafe`
  unmarked, since only tests drop its result.
- **`_ =` edits:** about 60 outside the compiler's unit tests:
  - 12 in the libraries (Argmas 1, Hrefine 1, Kelpto 8, Wherewith 2).
    Option 0's error design adds 8 more in panic tests.
  - About 44 in the test programs.
  - About 3 in the docs.
  - 4 existing `ignore(…)` calls (in `types/list/operations`).

  The compiler's settle and REPL cases add about 90 more (about 73
  settle and REPL inputs and 17 snippets inside Rust tests). Many of
  them test typing with calls written as statements.
- **Removing `ignore` from core** breaks only those 4 calls. Two test
  programs declare their own `ignore` and keep it.

## Study B: dropped values of `if` and `when` (option 2, rule R11)

There are 2,211 non-final `if`/`when` statements. 2,017 have no `else`,
so their value is `Void`. The other 194 have every branch `Void` or
`Never`: they end in `;`, a `Void` call, a jump, a loop, or `void`.
The scanner flagged 12 more, and on reading every one is `Void` or
`Never` (`when` arms ending in a `Void` call, `bubble()`, or a labeled
loop).

- **Under the per-branch rule** (R11: a dropped `if`/`when` passes
  "unused" to each branch's last expression): 0 new errors. The dropped
  calls inside branches are already in Study A's counts.
- **Under the whole-statement form** (`_ = if …` for any non-`Void`
  `if`/`when`): also 0. So the choice doesn't matter for migration, but
  the per-branch rule points the error at the value that's actually
  dropped.
- **Pure values in statement position** (R10, "has no effect"): none in
  compiled code. The only ones are cast and index statements kept for
  their check (`x as T;`, core's `do { this[key]; true }`). They're
  calls, so Study A already counts them.
- **Assignments as branch tails:** an assignment's value is the assigned
  value (`let a: String = do { x = 1 }` reports `Int32`). So
  `if (c) { x = 1 } else { x = 2 }` is an `Int` expression, and only
  treating assignments as statements keeps it legal (R9). The corpus
  happens to have none without a `;`.

## Study C: statements that Rust's by-shape rule would make need `;` (options 1 and 3)

There are about 9,100 `}`s that end a line before another statement.
All but 35 end block-like statements: declarations (classes, functions,
methods), `if`/`when`/`for`/`while`/`do`, labeled loops, and
trailing-block calls.

| Statement ending in `}`, then a line break and another statement | Sites |
|---|---:|
| A property initialized by a trailing-block call: `public static flag: ParamKind = doPure { new ParamKind("flag") }` (one Argmas pattern) | 31 |
| `let x = if (…) { … } else { … }` (std JSON) | 1 |
| `let x = when (…) { … }` (std testing, 2 funtests) | 3 |
| `let f = fn …{ … }`, `let o = { a: 1 }`, `x = … { … }`, `return … { … }`, object literals as statements | 0 |

The other five libraries and the test programs already write `};`
after these, as in Wherewith's `public static sqlite: Dialect =
doPure { … };`. Options 1 and 3 need the same 35 edits; they differ
only in how they're implemented (the parser versus the token adapter).
The table doesn't count statements side by side after a `}` on one
line.
