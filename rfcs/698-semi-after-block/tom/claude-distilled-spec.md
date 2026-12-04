# Statements, semicolons, and unused values: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-04, for
[#698](https://github.com/temperlang/temper/issues/698). Suggestions
only; a draft for Tom. It's complete against Temper's `main`.

- **Part 1** is what the `lambda-semisemi` branch (PR #701) implements.
- **Part 2** is checked results.
- **Part 3** makes assignments in statement position statements, each
  ending in `;`, and puts parentheses around a plain `=` used as a value.

Tom decided the rules on overrides (R12), fun interfaces (R12), `_ =`
of `Void` (R13), `_` and patterns (R13), assignments (R15 and R16: an
assignment statement always ends in a written `;`), named arguments
and parentheses for `=` as a value (R17), prose (R5), the messages
(R8, R10), and the mark's name (R12) on 2026-12-04. Assignments
replace options 1 and 3 (Rust's by-shape `;`).

Checked results stay in this spec as its value rule, not as a
companion spec. They're what makes option 2 (no silently dropped block
values) hold, and the parts share one idea: what counts as a
statement. Part 2 is drawn from the `error-option-zero` branch's
checker, without `ignore(…)` and with Tom's rules for blocks. The
numbers behind it are in [claude-study.md](claude-study.md), and
[claude-initial-thoughts.md](claude-initial-thoughts.md) describes the
options.

Each rule names its tests: parse cases in
`crates/temper-syntax/tests/` (`ast/edge-cases.cases` unless another
file is named), settle cases in `crates/temper-frontend/tests/settle/`
(`types.cases` unless another file is named), and testkit programs.
Tests marked *(new)* don't exist on any branch yet. Tests marked
*(from option 0)* exist on `error-option-zero` and need rewording for
`_ =`.

## Part 1: statement separation (#701)

- **R1. `;` separates statements.** Two statements side by side, on one
  line or on two, are an error: "Expected `;` between statements"
  (`MissingSemicolon`). Both statements still parse. A statement next
  to one that doesn't parse, or after a bracket that recovery inserted,
  gets no second error. A statement ending in a string needs its `;`
  too. *Tests:* "missing semicolon between calls on two lines", "…on one
  line", "missing semicolon before let, var, if, and for", "missing
  semicolon between three statements", "missing semicolon with a
  comment between", "missing semicolon reported once, and what follows
  parses", "missing semicolon after a statement that ends in a string",
  "no missing semicolon after a close bracket that recovery inserted".
- **R2. Except after a `}`.** A `}` that ends a statement (a block's, a
  block lambda's, or an object literal's) needs no `;` before a line
  break, whether or not one is inserted, unless the statement is an
  assignment or a declaration with an initializer (R16). *Tests:* "no
  semicolon needed after a block's close", "no semicolon needed after an
  object literal's close", the two "…in a quote" cases, and "no error
  where the next line continues the expression".
- **R3. Automatic insertion stays as documented.** A `;` goes in after
  a `}` that ends a line, unless a close bracket or a non-prefix
  operator follows. One also goes in before a `{` that starts a line,
  unless an open bracket or a non-postfix operator precedes it. Never
  after the `}` of a `${…}`. *Tests:* the existing insertion cases in
  `parse/` and `ast/`.
- **R4. Bodies are statements too.** A block lambda's body (`{ x =>
  a()` then `b() }`) and a `for` or `while` without a body follow R1.
  *Tests:* "missing semicolon inside a block and a block lambda",
  "missing semicolon after a for or while with no body".
- **R5. Prose never ends a statement.** In `.temper.md`, the prose
  between code blocks (fenced, indented, or in list items) is never a
  statement's end, so the last statement before it needs its `;` (or a
  `}` under R2). Tom agreed to this rule. *Tests:* "missing semicolon
  across code blocks", "…across fenced code blocks", "…across list item
  code blocks" (markdown).
- **R6. `;;` is two `;`s.** It's no longer a token: block lambdas use
  `=>`, and `for (init;; incr)` is `for (init; ; incr)`. Only `;;;`
  before module metadata stays one token. *Tests:* "two semicolons side
  by side", "semicolon runs" (`edge-cases.cases`), "two semicolons
  before metadata" (`module/metadata.cases`), "for headers with empty
  parts".

## Part 2: unused values

- **R7. A dropped value.** An expression's value is dropped where it's
  a statement:
  - a block's statement other than its last;
  - the last statement of a block whose own value is dropped: an
    `if`/`when` branch, a loop body, `do { }` as a statement, or a
    function literal whose type wants `Void`.

  Its value is used everywhere else: as an initializer, an argument, an
  operand, an assigned or returned value, a condition, or a module's
  last top-level expression (the REPL shows it). *Tests:* "a call's
  unused non-Void result is an error" *(from option 0)*. The REPL's
  `basics.cases` and `specials.cases` keep a module's last value.
- **R8. Checked results.** A dropped call whose result isn't `Void`, and
  that doesn't return `Never` (or `Never<…>?`), is an error unless the
  callee is `@mayIgnoreResult` (R12) or the call is written `_ = …` (R13):
  "The result of f is unused; use it or write `_ = …`". The error adds
  "f's author can mark it `@mayIgnoreResult`" when f is a declaration.
  Operators, `as` and `is`, indexing, `new`, and object literals all
  count as calls. An assignment in statement position is a statement
  (R15), never an unused result, so it needs no `_ =`.
  *Tests:* "a call's unused non-Void result is an error" *(from option
  0)*. Testkit: `classes` (a marked method) and `modules` (a marked
  imported function).
- **R9.** (Removed: R15 covers assignments, and declarations and loops
  have no value, so R8 never sees them.)
- **R10. Pure values have no effect.** A dropped name, literal (list
  literals included), or member read that isn't a call is an error:
  "This has no effect". *Tests:* *(new)* "a dropped name, literal, or
  list literal has no effect". Option 0 skipped these silently.
- **R11. `if` and `when` pass "unused" down (option 2).** A dropped
  `if`/`else` or `when` is a statement. Its own value is never an
  error, and each branch's last expression is dropped and checked by
  R8 and R10. When the branches are written as `Void`, it needs
  nothing, and any error points at the value inside the branch. `if`
  and `when` are never `@mayIgnoreResult`. The same goes for a nested
  block's or a `do { }`'s last expression, and both sides of a dropped
  `a orelse b`. *Tests:* *(new)* "a dropped
  if passes unused to each branch: a non-Void call errs at the call", "a
  dropped when with a pure value in an arm: has no effect, at the arm",
  "a Void if/else and when need nothing", "`if (c) { x = 1; } else {
  x = 2; }` as a statement is fine".
- **R12. `@mayIgnoreResult`.** It marks a function or method whose
  callers may drop its result: a handle, an id, the builder itself, or
  what a `remove` removed. It's named like `@mayDowncastTo`;
  `@mayIgnore` was considered, but doesn't say what may be ignored. The
  declaration a call resolves to decides. A call
  to a marked callee may stand as a statement, including a
  trailing-block call written as a block (`builder.section { … }` with
  no `;` or `_ =`). Core marks `ListBuilder.removeLast`,
  `ListBuilder.splice`, and `MapBuilder.remove`; std marks
  `Queue.removeFirst`.
  - **Overrides inherit it and can't remove it.** An override of a
    marked method is marked without repeating it, so a call through
    the base type and one through the subtype agree. If an override
    could drop the mark, the same object's result would be droppable
    through one type and not another, which is weakening. When an
    override overrides several methods, one marked one is enough.
  - **An override may add it.** Marking only says more about the
    narrower type: calls through the base still must use the result,
    and every further override inherits the mark. It's like narrowing
    a return type. Kotlin's checker has the same rules (an inherited
    status; no must-use override of an ignorable function; an
    ignorable override in a must-use class).
  - **Fun interfaces.** A `@fun` interface's method may carry the mark,
    and a call through a value of that type is checked against it. A
    function literal or reference passed as one needs nothing: the
    interface's mark is what callers see.
  - **Backends** carry it where the host has an opt-out equivalent
    (see "Host equivalents" below). Inverting it into hosts' must-use
    marks is open (question 1).

  *Tests:* *(from option 0)* the marked core and std members in
  `builtins.cases`, a marked method and function in `types.cases`, and
  testkit `classes` and `modules`. *(new)* "a marked trailing-block call
  as a statement", "an override inherits @mayIgnoreResult", "an override
  can't remove it, and may add it", "a call through a marked fun
  interface may be dropped".
- **R13. `_ = e` drops a value.** It's the one drop form: an assignment
  to `_`, and only ever a statement (R15), so it always ends in `;`
  (R16). It evaluates `e` and keeps nothing. Generated code is the same
  as for a dropped `Void` call.
  - **`e` must be a value.** `_ = e` where `e` is `Void` is the usual
    "Void expressions cannot be used as values" error, since a `Void`
    expression is never a value. `_ = x` for a name is fine.
  - **Generics never make it `Void`.** On `main` (9672d646), `Void` as
    a type argument is an error, written (`List<Void>`, `r<Void>(x)`)
    or through an alias ("Void is only what a function returns",
    `check_void_type` in `typing.rs`; `core_capabilities` tests it). A
    type argument inferred from a block lambda whose body is `Void`
    binds to its bound, as in `apply { noop() }` with `R` becoming
    `AnyValue`. So a generic call's value is never `Void`, and `_ =` of
    it is fine. Its `Void` body should then be an error, but today
    only translation catches it (t1488).
  - **`_` is reserved.** Reading it, declaring it (`let _`, a parameter
    `_`), or compound assignment to it (`_ += 1`) is an error. That
    keeps `_` free for later: a parameter that binds nothing (`{ _ =>
    … }`) and a drop in patterns (`let { a, b: _ } = …`, `when` arms).
    No RFC covers destructuring yet; the nearest is #686, object
    building, destructuring, and patterns
    ([initial thoughts](../../686-object-building/tom/claude-initial-thoughts.md)).

  *Tests:* "`_ = x` parses as an assignment to the name `_`, which
  settling makes a drop" (`parse/edge-cases.cases`), "`_ = x` drops x's
  value" and "`_` is no name: reading it or declaring it is an error"
  *(from option 0)*. *(new)* "`_ = v()` for a Void v is an error",
  "`_ = apply { 1 }` drops a generic value".
- **R14. `ignore` is gone.** Core no longer declares `ignore`, so a
  library may declare its own, as two test programs do. *Tests:* the
  `names/core-shadows` funtest keeps a module's own `ignore`, and
  "`ignore` isn't declared" *(new)*.

## Part 3: assignments in statement position

Assignments stay expressions, as Mike prefers: familiar, and `a = b =
42` stays legal. Where one stands as a statement, though, it's only a
statement, and it always ends in a written `;`. Tom's reason: required
`;`s are "what provides clarity to people looking at code".

- **R15. An assignment in statement position is a statement.** This
  covers `x = e`, compound assignments (`x += e` and the rest), `++x`,
  `x++`, `--x`, `x--`, and `_ = e` (R13). Statement position is a
  block's statements, its last included, and the sides of a dropped
  `orelse` (R11). Parentheses don't change it. There:
  - **It always ends in a written `;`** (R16), so a block or function
    result is never an assignment: `if (c) { x = 1; } else { x = 2; }`
    is a `Void` statement, as is a loop body ending in `i++;`. `let a =
    do { x = 1; }`, or a non-`Void` function body ending in `x = 1;`, is
    the usual "Void expressions cannot be used as values" error. Today
    `{ x = 1 }` gives the assigned value.
  - **It's never an unused result** (R8), so it needs no `_ =`.

  A `for` header's first and last parts aren't statements: they take
  no `;` of their own (`for (var i = 0; i < n; i++)`), and their values
  are dropped.

  Anywhere else (an operand, an index, an initializer, an argument,
  which includes an `if` or `while` condition, or a returned value) an
  assignment keeps its value, the assigned value, as
  today: `a = b = 42`, `ls[(i = 2)]`, `ls[i++]`, `--i >= 0`. A plain `=`
  there needs parentheses unless it's the right operand of another `=`
  (R17).

  One rule covers every assignment operator. Position alone decides,
  so readers need no list of which operators carry values, `x = x +
  1`, `x += 1`, and `x++` mean the same as statements, and the checker,
  docs, and backends have no special case.

  **No named arguments.** Temper dropped them because they don't
  translate well to public APIs in some backends. So `x = 2` directly
  in argument position, `f(x = 2)`, is an error (R17): "Temper has no
  named arguments; to assign here, write `(x = 2)`". Today it's a
  Kotlin-era leftover read as a named argument, handled inconsistently:
  Python's translation drops the name silently, the REPL panics
  ("Unsupported value"), and `f(a = 2)` with f's real parameter `a`
  says "a has not been declared". Making it one error is a later
  effort (t1489).

  **Not yet translated:** a chained `=` to a local (`let y = x = 5`)
  type-checks, but translation reports "not yet in tmpl: an assignment
  as a value"; `ls[i++]` and chained property assignments translate.
  That's a later effort too (t1490).

  *Tests:* *(new)* "`let a = do { x = 1; }` is an error", "a loop body
  ending in `i++;` is Void", "`a = b = 42`, `ls[i++]`, and `--i >= 0`
  keep their values", "an assignment statement needs no `_ =`", "`(x =
  2) orelse …;` as a statement is fine", "for headers' parts need no
  `;`", "`f(x = 2)` is a no-named-arguments error".
- **R16. Assignments and initialized declarations end in a written
  `;`.** Every assignment statement (R15, `_ =` included) and every
  declaration with an initializer (`let`, `var`, or a property) ends
  in a written `;`: also as a block's or a module's last statement,
  and also when it ends in `}`. A `;` that R3 inserts doesn't count:

  ```temper
  if (c) { x = 1; } else { x = 2; }
  xs.forEach { (x): Void => count += 1; };
  x = if (c) { 1 } else { 2 };
  _ = xs.map { (x): Int => x + 1 };
  let y = when (k) { 1 -> "a"; else -> "b" };
  public static flag: ParamKind = doPure { new ParamKind("flag") };
  ```

  The error is `MissingSemicolon` at the statement's end. Declarations
  whose body is a block (functions, methods, classes) and other
  statements ending in `}` keep R2, and other statements still need no
  `;` as a block's last (R1). The REPL follows the same rule.

  Declarations are folded into the assignment rule (my suggestion, on
  Tom's "keep or fold in"): `let x = 1` reads the same as `x = 1`, and
  "anything with `=` ends in `;`" is easier to remember than one rule
  for assignments and another for declarations ending in `}`. Rust's
  `let` always takes `;` too. It costs nothing more: no initialized
  declaration in the corpus ends a block without its `;`.

  `temper fmt` can add these `;`s. Where a block's value was used (none
  in the corpus), the block becomes `Void` and the type checker says
  so. *Tests:* *(new)* "missing semicolon after a block-final
  assignment: `{ x = 1 }`, `{ i += 1 }`, `{ i++ }`, `{ _ = f() }`", "…in
  a block lambda: `{ count += 1 }`", "…after an assignment ending in a
  block", "…after `_ =` of a trailing-block call", "…after a let
  initialized by if, when, or a trailing-block call", "…after a
  property initializer, last in its class too", "…after a module's last
  assignment", "none needed after a function declaration, in a `for`
  header, or after other block-final statements".
- **R17. A plain `=` used as a value needs parentheses.** Where `x = e`
  isn't a statement (R15), it's written `(x = e)`, unless it's the
  right operand of another `=`, so chains stay bare: `a = b = 42`, and
  `let added = c.added = c.added = 2` (a declaration's `=` counts as
  another `=`). Value position includes every call argument, and `if`
  and `while` are ordinary calls whose condition is an argument (`if
  (a) { b }` parses as a call of `if` with `a` and a block, and `while
  (b) {}` as `(Call while b (Fun (Block)))`). So one rule covers
  `f((i = 2))`, `if ((x = next()) != null)`, and `while ((n = read()) >
  0)`, as well as `ls[(i = 2)]` and `return (x = 1)`. Bare, each is an
  error: "Use parentheses for an assignment as a value: `(x = y)`". In
  an argument, bare `x = 2` says why: "Temper has no named arguments;
  to assign here, write `(x = 2)`". It's a grammar rule, checked when
  parsing, with no types involved. On `main`, a call argument starting
  `name =` already parses as its own form (Kotlin's argument with a
  default), apart from a parenthesized expression, so the error goes
  on that form. Compound assignments and `++`/`--` need no parentheses
  anywhere: `ls[i++]`, `--i >= 0`.

  Why: a bare `=` as a value is easily a mistaken `==`, as in C's and
  JavaScript's `if (x = y)`; GCC's `-Wparentheses` asks for the same
  parentheses, and here it's an error. And `f(x = 2)` looks like a
  named argument from Kotlin, C#, or Python. Compound operators and
  `++`/`--` can't be mistaken for either.

  *Tests:* *(new)* "`ls[(i = 2)]`, `f((i = 2))`, `if ((x = next()) !=
  null)`, and `while ((n = read()) > 0)` parse", "bare `ls[i = 2]` and
  `return x = 1` are errors", "bare `f(i = 2)`, `if (x = y)`, and
  `while (x = y)` are the no-named-arguments error", "`a = b = 42` and
  `let y = x = 5` need no parentheses", "`ls[i++]`, `x += 1` as an
  operand, and `--i >= 0` need none" (`parse/edge-cases.cases`).

## Host equivalents for `@mayIgnoreResult`

Hosts with an opt-out mark take it directly. Hosts with only an opt-in
must-use mark could take it inverted, with every non-Void function or
method that isn't `@mayIgnoreResult` getting it; whether they should is
open (question 1).

| Host | Equivalent | Direction |
|---|---|---|
| C++ | `[[nodiscard]]` (C++17) | inverted |
| C# | none built in; JetBrains.Annotations' `[MustUseReturnValue]` (a dependency) | inverted |
| Java | Error Prone's `@CheckReturnValue` (class or package) with `@CanIgnoreReturnValue` (a dependency) | direct, under a must-use scope |
| JavaScript | none | |
| Lua | LuaLS's `---@nodiscard` (a comment) | inverted |
| Python | none (pyright's `reportUnusedCallResult` is all or nothing) | |
| Rust | `#[must_use]` | inverted |
| C (later) | `[[nodiscard]]` (C23), `__attribute__((warn_unused_result))` | inverted |
| Go (later) | none | |
| Kotlin | `@MustUseReturnValues` (file or class) with `@IgnorableReturnValue`; Kotlin 2.3's checker also reads Error Prone's two | direct, under a must-use scope |
| PHP (later) | `#[\NoDiscard]` (PHP 8.5) | inverted |
| Swift (later) | `@discardableResult` | direct |

## `_ = …` versus `let _ = …`

Tom chose `_ = …`. The comparison behind it:

- **Reads as a discard.** `_ = f();` says "this goes nowhere". `let _`
  reads as declaring something.
- **Fits Temper.** `let` declares a name, and `_` isn't one. `let _`
  would mean a declaration that declares nothing, and would raise
  questions about `var _`, `let _: T`, and decorators.
- **Grammar cost: none.** `_ = e` is already assignment syntax, and
  settling turns it into a drop. `let _` would need its own case in
  declaration handling.
- **Destructuring.** Temper already has `let { e, pi } = Float64;`. If
  patterns grow (`let { a, b: _ }`), `_` as "no binding" works inside
  them, and `_ = e` is the one-pattern case, as in Rust 1.59, which
  added `_ = e` with destructuring assignment.
- **Elsewhere:**
  - C# 7 has the `_ = f();` discard.
  - Go has `_ = f()`.
  - Kotlin's checker discards with `val _ = f()`.
  - PHP 8.5 has the `(void) f();` statement.
  - Rust has `let _ = x;`, and `_ = x;` since 1.59, with opt-in
    `#[must_use]`.
  - Swift has `_ = f()` with `@discardableResult`, and warns by
    default: the closest model to this spec.

## Evidence

Corpus: Temper `main` 9672d646 (core, std, funtests, testkit, and docs
examples) and the six showcase libraries' `main` branches, about 60,000
lines. Details and method are in [claude-study.md](claude-study.md).

- **Checked results (R8):** 356 dropped non-Void call results.
  - 300 are handles or ids from builder-like APIs, which 24
    `@mayIgnoreResult` marks cover: 4 in core and std, 18 in the
    libraries, and 2 in the testkit.
  - The other 56 are deliberate drops for `_ =`: status results,
    test helpers, constructions, generator steps, casts, and 2
    `map`/`filter` trailing-block calls.
  - None were accidental.

  Estimated edits: about 60 `_ =` outside the compiler's unit tests,
  plus about 90 in its settle, REPL, and Rust-embedded cases.
- **R10 (pure values):** 0 in compiled code.
- **R11 (`if`/`when`):** 2,211 non-final `if`/`when` statements, every
  one `Void` or `Never`. Neither the per-branch rule nor the
  whole-statement `_ = if …` form would change any. The dropped calls
  inside branches are in R8's count.
- **R12 for trailing blocks:** 2 dropped trailing-block values
  (`xs.map { … }`, `xs.filter { … }`), both written as `_ =`.
- **R15 (assignments):** assignments in value position keep their
  values:
  - 2 chained in `main`, none in the libraries: docs' `a = b = 42;`
    and testkit `classes`' `let added = c.added = c.added = 2;`.
  - `++`/`--` as values: 13 in compiled code (std JSON's 2 `ls[i++]`,
    10 testkit `generics` statements testing their order, a testkit
    `--i >= 0`), and 9 in the docs; none in the libraries.
  - Assignments ending a block whose value is used (a branch's value,
    a function's result): 0.
  - Funtest `constness`'s four `(x = 2) orelse …` are statements (R11).
- **R16 (`;` after assignments and declarations):** 56 statements in
  compiled code, plus 1 in the docs:
  - Assignment statements without a written `;`: 21 in compiled code,
    every one the last statement of a block. `main` has 10 (core 2,
    std 4, funtests 3, testkit 1) and the libraries 11, all in
    Chromarite's CSS parser; Argmas, Hrefine, Kelpto, Ordable, and
    Wherewith have none. They're 18 `=` and 3 compound; no `++`/`--`
    or `_ =`. They end 12 loop bodies (`while (…) { i = text.next(i) }`,
    `{ i += 1 }`), 3 `if` branches, and 6 `do { … }` arms (`orelse do
    { hadBubble = true }`); no lambdas or function bodies. The docs
    have 1 (builtins.md's REPL example `(new C()).p = "a value"`,
    which shows the assigned value and would need rewording).
  - Statements ending in `}`: 35, as before: 4 `let`s (`let x = if …`
    in std JSON, `let x = when …` in std testing and 2 funtests) and
    31 properties, one Argmas pattern (`public static flag: ParamKind =
    doPure { … }`). The other libraries already write `};`.
  - Folding in declarations adds none: no initialized `let` or
    property ends a block without its `;` (3 docs snippets end a
    snippet with one).
- **R17 (parentheses for `=` as a value):** 0 bare plain `=` as a
  value outside chains, in `main` and the libraries. The only look-alikes
  are named arguments in the docs: `near(x, y, absTol = 0.01)` (2, in
  0.5.0 release notes) and syntax.md's desugaring `foo(x, fn { … }, bar
  = fn (f) { … })`, which needs rewording.

## Open questions for Tom

1. **Inverted host marks.** Should backends whose hosts have only a
   must-use mark (C++, Lua, Rust, and later C and PHP) put it on every
   exported non-`Void` function without `@mayIgnoreResult`? Tom's
   concern: it might make Temper-built libraries more robust for host
   callers, but it shouldn't spam host users or break their
   expectations, and host language design may not match Temper's.
   - **The tours** (the showcase libraries' host-language demos, which
     code directly against the generated API) are the best evidence.
     With `@mayIgnoreResult` carried over, inverted marks would warn:
     - Rust: 0. Argmas's 7 dropped declarations (`cli.flag(…);`) are
       marked, and fallible calls already return `Result`, which is
       must-use, so the tours match on them.
     - Lua (LuaLS only): 0, the same 7 Argmas drops aside.
     - C++: 8, all deliberate "does it throw?" probes inside `try`
       (`Color::parse("not a color");`, `Identifier::named(longName);`,
       2 each in Chromarite, Hrefine, Kelpto, and Wherewith). Each
       would need a `(void)` cast, which C++ readers know.
     - Real bugs caught: none. Builders (Wherewith's `appendSafe`,
       Kelpto's `paragraph`, Hrefine's `params.set`) return `Void`, so
       get no mark. The mark would catch the classic slip with
       immutable `with…` methods (`heading.withLevel(2);` doing
       nothing), which the tours use correctly.
     - Without Argmas's marks, its 7 drops per tour would warn, so
       carrying `@mayIgnoreResult` over is essential.
   - **Generated APIs:** the six libraries export 957 non-`Void`
     functions in their generated Rust: 431 getters, 242 constructors
     and constants, and 284 methods with arguments. 10 are
     `@mayIgnoreResult` (Argmas 9, Wherewith 1). The rest are queries,
     conversions, and `with…` methods, which Rust's std and C++'s
     library mark too; no public setters return `this`, and no
     `Boolean` results are statuses.
   - **Host standard libraries** mark pure functions and leave
     mutators alone: Rust's std marks 33 to 45% of stable value-returning
     functions (but only 38 of 264 `&mut self` ones; `insert`, `pop`,
     and `remove` aren't), libstdc++ 14 has 1,444 `[[nodiscard]]`s on
     observers (`empty`, `begin`, `size`, `find`) and none on `insert`
     or `erase`, LuaLS's meta marks 145 of 220 value-returning
     functions, and popular Rust crates mark little (502 of 8,116, 15
     of 24 crates none). Details are in [claude-study.md](claude-study.md).
   - **Risks:**
     - Broken builds: C++ `[[nodiscard]]` (and C23's) warnings under
       `-Werror`, or Rust's `unused_must_use` lint under `-D warnings`,
       turn a library update into a failed host build.
     - Mismatched idioms: results Temper callers must use, host callers
       may drop by habit, mostly from mutators (Rust's `HashMap::insert`).
       Temper libraries' public APIs have few value-returning mutators.
     - Versioning: adding or removing a Temper mark becomes a
       host-visible change.
     - Lua's `---@nodiscard` reaches only LuaLS users: low risk, low
       gain.
   - **Still to do:** build the tours and the libraries' host tests
     with the marks under strict settings (`-Wall -Werror`, `clippy -D
     warnings`) to confirm the counts above; and try it behind a
     backend option, off by default, with beta users.

Decided on 2026-12-04: `++` and `--` keep their values like every
assignment (R15), so the docs' prefix and postfix distinction stays.
Value-position `=` needs parentheses outside chains (R17).
