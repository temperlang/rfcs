# Semicolons, checked results, and assignments: corpus study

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
  "mark … @mayIgnoreResult; ignore … results") list the sites it changed
  and fill those gaps.
- **Studies B to E** used a token-level scanner that splits statements
  the way automatic `;` insertion does. As a check, it finds exactly the
  `;`s that #701 had to add (38 funtest lines, 2 in std). I read every
  site it flagged by hand.

## Study A: dropped non-Void call results

On `main`, **356 statements drop a non-Void call result**: 306 in the
libraries, 47 in the test programs, and 3 in std. Core has none. The
docs have about 3 (two `nextSafe()` calls, and a REPL `1 + 2;`).

| Kind | Sites | Fix |
|---|---:|---|
| Handles or ids that builder-like APIs return (Argmas's argument declarations 118, Kelpto's tree-builder ids 111, Wherewith's `advance()` 65, std's `removeLast`/`splice` 3, a testkit `bump` 3) | 300 | 24 `@mayIgnoreResult` marks |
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

## Study B: dropped values of `if` and `when` (option 2, rule R8)

There are 2,211 non-final `if`/`when` statements. 2,017 have no `else`,
so their value is `Void`. The other 194 have every branch `Void` or
`Never`: they end in `;`, a `Void` call, a jump, a loop, or `void`.
The scanner flagged 12 more, and on reading every one is `Void` or
`Never` (`when` arms ending in a `Void` call, `bubble()`, or a labeled
loop).

- **Under the per-branch rule** (R1 and R8: a dropped `if`/`when` passes
  "unused" to each branch's last expression): 0 new errors. The dropped
  calls inside branches are already in Study A's counts.
- **Under the whole-statement form** (`_ = if …` for any non-`Void`
  `if`/`when`): also 0. So the choice doesn't matter for migration, but
  the per-branch rule points the error at the value that's actually
  dropped.
- **Pure values in statement position** (R8, "has no effect"): none in
  compiled code. The only ones are cast and index statements kept for
  their check (`x as T;`, core's `do { this[key]; true }`). They're
  calls, so Study A already counts them.
- **Assignments as branch tails:** an assignment's value is the assigned
  value (`let a: String = do { x = 1 }` reports `Int32`). So
  `if (c) { x = 1 } else { x = 2 }` is an `Int` expression today.
  Under R6 an assignment ending a block is a statement, so it's a
  `Void` statement and needs no special rule. The corpus
  has none used as a value (Study D). R3 now requires the `;` there
  too, so a block never ends in an assignment (Study E).

## Study C: statements ending in `}` that newly need `;` (R3)

This is the part of R3 that Rust's by-shape rule (options 1 and 3)
would need too: an assignment, a `_ =`, or a declaration with an
initializer that ends in `}`, followed by another statement. Study E
counts the rest (block-final assignments).

There are about 9,100 `}`s that end a line before another statement.
All but 35 end block-like statements: declarations (classes, functions,
methods), `if`/`when`/`for`/`while`/`do`, labeled loops, and
trailing-block calls.

| Statement ending in `}`, then a line break and another statement | Sites |
|---|---:|
| Assignments, compound assignments, and `_ =` | 0 |
| `let x = if (…) { … } else { … }` (std JSON) | 1 |
| `let x = when (…) { … }` (std testing, 2 funtests) | 3 |
| A property initialized by a trailing-block call: `public static flag: ParamKind = doPure { new ParamKind("flag") }` (one Argmas pattern) | 31 |
| Not under R3, and none anyway: `return … { … }`, object literals as statements | 0 |

- **`let`s:** 4. **Properties:** 31. **Assignments and `_ =`:** 0, though
  the 2 trailing-block drops of Study A get their `;` when written as
  `_ = xs.map { … };`.
- The other five libraries and the test programs already write `};`
  after these, as in Wherewith's `public static sqlite: Dialect =
  doPure { … };`.
- The table doesn't count statements side by side after a `}` on one
  line, which R2 already covers.

## Study D: assignments used as values (R6, R7)

R7 keeps assignments in value position as values, so every site
below stays legal. R7's parentheses touch none of them: the chains
stay bare, and `++`/`--` need none. Bare plain `=` as a value outside
a chain (an argument, an `if` or `while` condition, an index, a
returned value): 0 in `main` and the libraries.

The scanner flags assignments that are
chained (`a = b = c`, `let y = x = 1`), returned, inside parentheses or
brackets (arguments, conditions, indexes; not `for` headers or
parameter defaults), at the end of an `if`/`when`/`do` branch whose
value is used, or at the end of a function body with a non-`Void`
result. I read every site.

| Use | `main` | Libraries |
|---|---:|---:|
| Chained: docs' `a = b = 42;` (builtins.md, which also says an assignment's value is the assigned one), testkit `classes`' `let added = c.added = c.added = 2;` | 2 | 0 |
| In a condition or an argument, returned, a branch's value, or a function's result | 0 | 0 |
| `++`/`--` as a value in compiled code: std JSON's `ls[i++]` (2), testkit `generics`' tests of their order (10 statements), testkit `libraries`' `--i >= 0` (1) | 13 | 0 |
| `++`/`--` as a value in the docs (builtins.md's section on them) | 9 | 0 |

- **Statements, not values:** funtest `constness`'s four `(x = 2)
  orelse …` are dropped `orelse`s, so the assignments are statements
  (R1, R6). The 6 `do { x = … }` arms in core's generators and std
  JSON and testing end in assignments, so they're `Void`, and they're
  in dropped `when`s or `orelse`s anyway.
- **False positives** (6): Kotlin-era named arguments in docs examples
  (3: `near(x, y, absTol = 0.01)` twice in the 0.5.0 release notes,
  and syntax.md's desugaring `foo(x, fn { … }, bar = fn (f) { … })`;
  on `main`, `x = 2` inside call parentheses still reads as a named
  argument, and R7 makes it an error, t1489), declarations spanning
  lines that the scanner misread (2), and a deliberately malformed
  testkit declaration.

## Study E: assignment statements without a written `;` (R3)

R3 makes every assignment statement end in a written `;`, the last in
a block included. The scanner lists every assignment
statement (`=`, compound, `++`/`--`, `_ =`) that ends without one; I
read every site. `for` headers' parts aren't statements, so they're
not counted.

| Corpus | Sites | What they are |
|---|---:|---|
| core | 2 | `is ValueResult<YIELD> -> do { this._done = false }` (generators) |
| std | 4 | JSON's `char'f' -> do { keyword = "false"; n = 5 }` (3), testing's `fun(test) orelse do { hadBubble = true }` |
| funtests | 3 | loop bodies ending in `i -= 1`, `i += 1`, `pathElement = path.previous` |
| testkit | 1 | `for (…) { out = "${out}${fill}" }` (functions) |
| Chromarite | 11 | one-line loop and `if` bodies in its CSS parser: `while (…) { i = text.next(i) }` (7 loops, 3 `if`s), `{ scale *= 10.0 }` |
| Argmas, Hrefine, Kelpto, Ordable, Wherewith | 0 | |
| docs | 1 | builtins.md's REPL example `(new C()).p = "a value"`, shown with its value |

- **Totals:** 21 in compiled code (`main` 10, libraries 11), all the
  last statement of a block: 12 loop bodies, 3 `if` branches, and 6
  `do { … }` arms. None in lambdas (`{ count += 1 }`) or function
  bodies, and none ends in `i++`.
- **By operator:** 18 `=`, 3 compound, 0 `++`/`--`, 0 `_ =`.
- **None used as a value:** every one is in a dropped block, so adding
  the `;` changes nothing else.
- **Initialized declarations:** folding them into R3 adds 0 in
  compiled code (no `let` or property ends a block without its `;`),
  beyond Study C's 35. 3 docs snippets end with one.
- The scanner also flagged an inert Kotlin snippet in the docs; it's
  not counted.

## Study F: must-use marks in hosts (future work)

Local sources only: the libraries' tours, their generated code (built
2026-12-01 in each `temper.out`), and toolchains and caches already on
this machine. A line-based scanner does the counting, and I read
every tour site.

**The tours** (`demos/tour` in each library, `demos/example` too in
Wherewith) code directly against the generated API. Calls that drop a
non-`Void` result, and so would trip an inverted mark:

| Host | Drops | Kind |
|---|---:|---|
| Rust | 7 | Argmas's site examples declaring arguments whose handles go unused (`cli.flag(…);`, `cli.option_or(…);`): natural, and `@mayIgnoreResult` in Temper |
| C++ | 7 + 8 | The same 7 Argmas drops, and 8 "does it throw?" probes inside `try` (`Color::parse("not a color");`, `pair->get(0, 5);`, `parseUrl("setup.html");`, `UrlPolicy::fetch()->withHosts(…);`, `heading->withLevel(7);`, `definition->withLabel("two words");`, `Dialect::postgres()->quoteString(withNul);`, `Identifier::named(longName);`): deliberate, need `(void)` |
| Lua | 7 | The same Argmas drops (LuaLS only) |

- **With `@mayIgnoreResult` carried over:** 0 warnings in Rust and Lua,
  8 in C++. Rust and Lua tours use the throwing calls' results
  (`match` on `Result`, `pcall`), since fallible calls return `Result`
  in Rust, a must-use type already.
- **Real bugs caught:** none. Builders return `Void` in all six
  libraries (Wherewith's `append…`, Kelpto's `MarkdownBuilder` and
  `MarkdownEditor`, Hrefine's search params), so they'd get no mark.
  Immutable `with…` methods (Kelpto's `withLevel`, Hrefine's
  `withHosts`, Kelpto's `MarkdownRenderer.with…`) are where the mark
  would catch a real slip, and the tours use them correctly.

**Generated APIs** (the libraries' own Rust crates; the API is the
same in every backend):

| Library | Public non-`Void` fns | Getters | Constructors, constants | With arguments |
|---|---:|---:|---:|---:|
| Argmas | 372 | 167 | 92 | 113 |
| Chromarite | 79 | 24 | 24 | 31 |
| Hrefine | 192 | 105 | 31 | 56 |
| Kelpto | 18 | 5 | 4 | 9 |
| Ordable | 36 | 13 | 8 | 15 |
| Wherewith | 260 | 117 | 83 | 60 |

- 10 are `@mayIgnoreResult` on the option-0 branches: Argmas's 9
  argument declarations and Wherewith's `advance()` (Kelpto's 8 marks
  are on private methods).
- The `Boolean` results with arguments (32) are queries (`accepts`,
  `eq`, `has`, `isKeyword`, `sameOrigin`), not statuses. No public
  setter returns `this`.

**Host standard libraries and popular code:**

- **Rust's std** (rustdoc source pages of 1.99, stable value-returning
  pub fns): core 455 of 1,003 marked, alloc 133 of 365, std 190 of
  577. Methods taking `&mut self` are rarely marked (38 of 264):
  `insert`, `pop`, `remove`, `drain`, and `take` aren't. Unmarked
  functions returning `Result` (311) are must-use through the type.
- **Rust crates** in the local cargo registry (24 well-known ones, all
  `pub fn`s, including some not exported): 502 of 8,116 marked (6%).
  15 crates mark none (serde_json, regex, hyper, http, url, syn, rustls,
  toml_edit, and others); chrono (41%) and clap_builder (21%) mark the
  most. `&mut self` methods: 6 of 1,131.
- **libstdc++** headers 12, 13, and 14: 926, 1,230, and 1,444
  `[[nodiscard]]` marks, growing each release, on observers (`empty`,
  `begin`, `size`, `find`, `allocate`, `try_lock`), none on `insert`,
  `erase`, or `push_back`.
- **glibc** headers: 262 `__wur` (`warn_unused_result`) marks, only
  active under `_FORTIFY_SOURCE`, on results whose drop is a bug
  (`read`, `write`, `realloc`, `setuid`, `system`).
- **LuaLS** 3.19.2's bundled meta: 145 of 220 value-returning
  functions `---@nodiscard`, the pure ones (`string.format`,
  `math.floor`, `tostring`); not `table.remove`, `pcall`,
  `setmetatable`, `io.write`, or `os.remove`.
- **Guava** 33.8 (Java, the direct model like Temper's): 226 classes
  use `@CanIgnoreReturnValue` under package-wide `@CheckReturnValue`.
- **Kotlin** stdlib 2.2 (in Gradle's distribution) declares
  `@MustUseReturnValues` and `@IgnorableReturnValue` but applies
  neither.

**Not available locally:** Swift (no toolchain or stdlib source),
Kotlin 2.3's stdlib, libc++, PHP 8.5, rust-src (rustdoc's source pages
stand in), and the C# JetBrains annotations.

**Worth surveying later** (Tom decides access):

- libc++ and Abseil (`ABSL_MUST_USE_RESULT`): github.com/llvm/llvm-project
  and github.com/abseil/abseil-cpp, read-only.
- Swift's stdlib (`@discardableResult`): github.com/swiftlang/swift.
- Kotlin 2.3's stdlib marks: a kotlin-stdlib 2.3 jar from Maven
  Central, or github.com/JetBrains/kotlin.
- PHP 8.5's `#[\NoDiscard]` in its stdlib: github.com/php/php-src.
- More Rust crates (itertools, serde, rayon): crates.io downloads
  (static.crates.io).
- Chromium's `[[nodiscard]]` use: github.com/chromium/chromium is
  already allowed for Chromium checks, but this would be a new use.

## Study G: `when` arms (R11, R12)

Same corpus, a token scanner over `when` bodies: 140 `when`s in
compiled code with 775 arms, 26 with several alternatives (104 in all),
197 with `do { … }` bodies, 5 with assignment bodies, and 690 `;`s
between and after arms; the docs add 10 `when`s, 32 arms, and 28 `;`s.

| Group | `when`s | `;`s |
|---|---|---|
| core | 3 | 2 |
| std | 13 | 65 |
| funtests | 9 | 21 |
| testkit | 9 | 21 |
| Argmas | 7 | 23 |
| Chromarite | 7 | 52 |
| Hrefine | 6 | 35 |
| Kelpto | 54 | 277 |
| Wherewith | 32 | 194 |
| docs | 10 | 28 |

Arms ending in `}` (a `,` after a block body, now required),
docs included: 76 are followed by R4's inserted `;` (a `}` ending the
line), 146 by a written `;` before the next arm, and 28 by a written
`;` as the last arm. R4 inserts a `;` before every pattern start tried
(`2`, `-1`, `+1`, `!x`, `"s"`, `(`, `[`, `is`, `case`, `else`, `new`,
`@`), checked with #701's parser.
