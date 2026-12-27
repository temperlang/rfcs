# Statements, semicolons, and unused values: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-04, for
[#698](https://github.com/temperlang/temper/issues/698). A draft for
Tom, complete against Temper's `main`. Tom decided the rules on
2026-12-04. The numbers behind them are in
[claude-study.md](claude-study.md), and
[claude-initial-thoughts.md](claude-initial-thoughts.md) describes the
options.

Each rule names its tests: parse cases in `crates/temper-syntax/tests/`
(`ast/edge-cases.cases` unless another file is named), settle cases in
`crates/temper-frontend/tests/settle/` (`types.cases` unless another
file is named), and testkit programs. *(new)* tests don't exist on any
branch yet; *(from option 0)* tests exist on `error-option-zero` and
need rewording for `_ =`.

## Statements

- **R1. Statement position.** A block's or a module's statements, the
  last included, are in statement position, and so are both sides of
  a dropped `orelse`. Parentheses don't change it.
  - A value in statement position is **dropped**, except the last
    statement of a block whose value is used (a branch of a used `if`
    or `when`, a used `do { }`, or the body of a function whose result
    isn't `Void` and that isn't a generator, whose call makes the
    generator, an async block's included) and a module's last
    statement, which the REPL shows. A
    dropped `if` or `when` also drops each branch's last expression, a
    `when` arm's included.
  - Every other value is used: an initializer, an argument, an
    operand, an assigned or returned value, or a condition.
  - A `for` header's first and last parts aren't statements: they take
    no `;` of their own, and their values are dropped.

  *Tests:* the REPL's `basics.cases` and `specials.cases` keep a
  module's last value; *(new)* "for headers' parts need no `;`".
- **R2. `;` separates statements.** Two statements side by side, on
  one line or on two, are an error: "Expected `;` between statements"
  (`MissingSemicolon`). This holds in every body (a block lambda's,
  and a `for` or `while` without a body), after a statement ending in
  a string, and across `.temper.md` prose: the prose between code
  blocks (fenced, indented, or in list items) never ends a statement.
  `when` arms take `,` instead (R11). Both statements still parse, and a statement next to one that
  doesn't parse, or after a bracket that recovery inserted, gets no
  second error. *Tests:* "missing semicolon between calls on two
  lines", "…on one line", "missing semicolon before let, var, if, and
  for", "missing semicolon between three statements", "missing
  semicolon with a comment between", "missing semicolon reported once,
  and what follows parses", "missing semicolon after a statement that
  ends in a string", "no missing semicolon after a close bracket that
  recovery inserted", "missing semicolon inside a block and a block
  lambda", "missing semicolon after a for or while with no body";
  markdown's "missing semicolon across code blocks", "…across fenced
  code blocks", and "…across list item code blocks".
- **R3. Anything with `=` ends in a written `;`.** An assignment
  statement (R6) or a declaration with an initializer (`let`, `var`,
  or a property) always ends in a written `;`: also as a block's or a
  module's last statement, and also when it ends in `}`. A `;` that R4
  inserts doesn't count. Any other statement may leave out its `;` as
  a block's or module's last, or when it ends in a `}` (of a block, a
  block lambda, an object literal, or a function, method, or class)
  before a line break. The error is `MissingSemicolon` at
  the statement's end, in the REPL too. A `when` arm's body isn't a
  statement (R12).

  ```temper
  if (c) { x = 1; } else { x = 2; }
  xs.forEach { (x): Void => count += 1; };
  x = if (c) { 1 } else { 2 };
  _ = xs.map { (x): Int => x + 1 };
  let y = when (k) { 1 -> "a", else -> "b" };
  public static flag: ParamKind = doPure { new ParamKind("flag") };
  ```

  *Tests:* "no semicolon needed after a block's close", "no semicolon
  needed after an object literal's close", the two "…in a quote"
  cases, "no error where the next line continues the expression";
  *(new)* "missing semicolon after a block-final assignment: `{ x = 1
  }`, `{ i += 1 }`, `{ i++ }`, `{ _ = f() }`", "…in a block lambda: `{
  count += 1 }`", "…after an assignment ending in a block", "…after `_
  =` of a trailing-block call", "…after a let initialized by if, when,
  or a trailing-block call", "…after a property initializer, last in
  its class too", "…after a module's last assignment", "none needed
  after a function declaration, in a `for` header, or after other
  block-final statements".
- **R4. Automatic insertion stays as documented.** A `;` goes in after
  a `}` that ends a line, unless a close bracket or a non-prefix
  operator follows, and before a `{` that starts a line, unless an
  open bracket or a non-postfix operator precedes it. Never after the
  `}` of a `${…}`. *Tests:* the existing insertion cases in `parse/`
  and `ast/`.
- **R5. `;;` is two `;`s.** Block lambdas use `=>`, and `for (init;;
  incr)` is `for (init; ; incr)`. Only `;;;` before module metadata
  stays one token. Between statements, the second `;` is extra
  (`no-empty-statements`). *Tests:* "two semicolons side by side: an
  extra `;` between statements, but not in for headers", "semicolon
  runs", "two semicolons before metadata" (`module/metadata.cases`),
  "for headers with empty parts".

## Assignments

Assignments are `x = e`, the compound forms (`x += e` and the rest),
`++x`, `x++`, `--x`, `x--`, and `_ = e` (R10). Position alone decides
what one means.

- **R6. In statement position, an assignment is a statement:** `Void`,
  and never an unused result (R8), so it needs no `_ =`. With R3's
  `;`, a block never ends in one: `if (c) { x = 1; } else { x = 2; }`
  is a `Void` statement, as is a loop body ending in `i++;`, while
  `let a = do { x = 1; }`, or a non-`Void` function body ending in `x =
  1;`, is the usual "Void expressions cannot be used as values" error.
  (Today `{ x = 1 }` gives the assigned value.) *Tests:* *(new)* "`let
  a = do { x = 1; }` is an error", "a loop body ending in `i++;` is
  Void", "`if (c) { x = 1; } else { x = 2; }` as a statement is fine",
  "an assignment statement needs no `_ =`", "`(x = 2) orelse …;` as a
  statement is fine".
- **R7. Anywhere else, an assignment is the assigned value,** as today:
  `a = b = 42`, `ls[i++]`, `--i >= 0`. A plain `=` there is written
  `(x = e)`, unless it's the right operand of another `=`, a
  declaration's included (`let added = c.added = c.added = 2`).
  Compound assignments and `++`/`--` never need parentheses.
  - Every call argument is a value position, and `if` and `while` are
    calls whose condition is an argument, so `f((i = 2))`, `if ((x =
    next()) != null)`, and `while ((n = read()) > 0)` take
    parentheses, as do `ls[(i = 2)]` and `return (x = 1)`.
  - Bare, each is an error: "Use parentheses for an assignment as a
    value: `(x = y)`", or, as an argument, "Temper has no named
    arguments; to assign here, write `(x = 2)`". A declaration's
    parameters aren't arguments (`let f(k = 3)`, `fn (k = 3)`), but a
    constructor's untyped default (`constructor(k = 3)`) is that error,
    and still declares its parameter, so it's the one error.
  - It's a grammar rule, checked when parsing, with no types involved.

  *Tests:* *(new)* "`a = b = 42`, `ls[i++]`, and `--i >= 0` keep their
  values"; in `parse/edge-cases.cases`, "`ls[(i = 2)]`, `f((i = 2))`,
  `if ((x = next()) != null)`, and `while ((n = read()) > 0)` parse",
  "bare `ls[i = 2]` and `return x = 1` are errors", "bare `f(i = 2)`,
  `if (x = y)`, and `while (x = y)` are the no-named-arguments error";
  in `settle/class-types.cases`, "an untyped constructor default is one
  error, and still the parameter";
  "`a = b = 42` and `let y = x = 5` need no parentheses", "`ls[i++]`,
  `x += 1` as an operand, and `--i >= 0` need none".

## Unused values

- **R8. Dropped values are checked** (R1 says which are dropped):
  - **Calls.** A dropped call whose result isn't `Void`, and that
    doesn't return `Never` (or `Never<…>?`), is an error unless its
    callee is `@mayIgnoreResult` (R9) or it's written `_ = …` (R10):
    "The result of f is unused; use it or write `_ = …`", adding "f's
    author can mark it `@mayIgnoreResult`" when f is a declaration, or
    "Get's author can …" for a call through a value of the `@fun`
    interface `Get`, its `apply` called by name too. The name is as
    written: `twice` for an instance extension `twiceInt`, `put` for an
    `@overload("put")` method. Operators, `as` and `is`, indexing,
    `new`, and object literals count as calls, and their names are in
    backticks: "The result of `==` is unused". So does a tagged string,
    whose tag runs, by the tag's name: "The result of sql is unused",
    and a getter's read, core's too, by the getter's name, with no
    author to ask, since a getter can't be marked (R9): "The result of
    dbl is unused; use it or write `_ = …`" (Tom, 2026-12-25).
  - **`&&`, `||`, and `??`** are operators too, though they choose
    which operand runs: a dropped one is one error at the operator,
    "The result of `&&` is unused", and its operands aren't dropped
    values (Tom, 2026-12-24).
  - **Unused values.** A dropped name (`this` too), literal (list
    literals and string templates included), or field read: "This
    value is unused" (Tom, 2026-12-25). `void`, a `Void` value, needs
    nothing.
  - **Not `if`, `when`, blocks, `do { }`, or `orelse`.** Their own
    value is never checked, and they're never `@mayIgnoreResult`; the
    values they drop are, and errors point there. One whose values
    are all `Void` needs nothing.
  - **A declared `Void` function's last value,** through an `if` or
    `when` too, keeps the error it has: `let f(): Void { 1 }` is
    "Cannot assign to Void from Int32", not R8's (Tom, 2026-12-24).
  - **It's only an error:** the code still means what it says, and
    runs as written.

  *Tests:* "a call's unused non-Void result is an error" *(from option
  0)*; testkit `classes` (a marked method) and `modules` (a marked
  imported function); "a dropped name, literal, or list literal is an
  unused value", "a dropped if passes unused to each branch: a non-Void
  call errs at the call", "a dropped when with a pure value in an arm:
  an unused value, at the arm", "a Void if/else and when need nothing",
  "lowered operators and string templates as statements: one error
  each, at the operator (R8)", "a for header's parts and loop bodies
  drop their values (R1, R8)", "an unresolved call is no unused result:
  one error per site (R8)", "a generator's or async block's body drops
  its last value (R1, R8)", "a Void body's statements are checked
  through labeled blocks, constructors, and setters (R8)", "unused
  results name what was written: extensions, overloads, getters,
  apply, this (R8, R9)", "lowered operators in a dropped if's branches
  and a for header: one error each (R8)", "a dropped tagged string is
  its tag's unused result (R8)"; funtest `control-flow/bubble` (drops
  inside an `orelse`'s block run in order).
- **R9. `@mayIgnoreResult`** marks a function whose callers may drop
  its result: a handle, an id, the builder itself, or what a `remove`
  removed. The declaration a call resolves to decides, so a marked
  trailing-block call may stand as a statement written as a block
  (`builder.section { … }`). Core marks `ListBuilder.removeLast`,
  `ListBuilder.splice`, and `MapBuilder.remove`; std marks
  `Queue.removeFirst`. Where the mark lives:
  - **Overrides** inherit it and can't remove it; one may add it, and
    every further override inherits that. Overriding several methods,
    one marked one is enough.
  - **Fun interfaces:** a `@fun` interface's method may carry it, or
    the interface itself in the short form (`@mayIgnoreResult @fun
    interface Step(): Int;`), and calls through that type are checked
    against it. A function literal or reference passed as one needs
    nothing.
  - **Nowhere else:** on anything but a function or method whose
    result isn't `Void`, as a class, a getter, a constructor, or a
    `let` that isn't a function, it's an error: "`@mayIgnoreResult`
    marks only a function or method whose result isn't Void". So is
    `@mayIgnoreResult()`, which still marks. Neither changes what the
    code does.
  - **Hosts** with an opt-out mark carry it (see "Host equivalents").

  *Tests:* the marked core and std members in `builtins.cases` and
  `settle-std/collections.cases`, a marked method and function in
  `types.cases`, and testkit `classes` and `modules`; "a marked
  trailing-block call as a statement", "@mayIgnoreResult marks a
  short-form fun interface's apply, and only functions with results",
  "an override inherits
  @mayIgnoreResult, and can't remove it", "an override may add
  @mayIgnoreResult, and one marked method is enough", "a call through
  a marked fun interface may be dropped".
- **R10. `_ = e` is the one drop form.** It evaluates `e` and keeps
  nothing. It's an assignment statement (R6), so it ends in `;` (R3).
  Core's `ignore` is gone, so a library may declare its own.
  - **`e` must be a value:** for a `Void` `e`, it's the usual "Void
    expressions cannot be used as values" error. `_ = x` for a name is
    fine.
  - **A generic call's value is never `Void`:** `Void` as a type
    argument is already an error, written or through an alias, and a
    type argument inferred from a block lambda with a `Void` body
    binds to its bound (`apply { noop() }` gives `AnyValue`).
  - **`_` is reserved:** reading it, declaring it (`let _`, a
    parameter `_`), or compound assignment to it (`_ += 1`) is an
    error.

  *Tests:* "`_ = x` parses as an assignment to the name `_`, which
  settling makes a drop" (`parse/edge-cases.cases`); *(from option 0)*
  "`_ = x` drops x's value", "`_` is no name: reading it or declaring
  it is an error"; the `names/core-shadows` funtest keeps a module's
  own `ignore`; "`_ = v()` for a Void v is an error", "`_ = apply { 1
  }` drops a generic value", "`ignore` isn't declared", and, of a
  string template or a `?.` call, in "`_ = x` drops x's value"
  (`accepted_cases_validate_in_tmpl` checks its tmpl).

## `when` arms

- **R11. `,` separates `when` arms, and `or` an arm's alternatives.**
  A `when` body is a comma list, like other lists, and a `,` always
  ends an arm. An arm's alternatives are joined by the word `or`, so
  `1 or 2 or 3 -> "few"` is one arm with three alternatives, and `is A
  or is B -> …` and `0 or is C -> …` work too. A trailing `,` is
  allowed; a `,` right before `->` (`1 or 2, -> b`) isn't.

  ```temper
  let name = when (k) {
    0 -> "zero",
    1 or 2 or 3 -> "few",
    is Big -> return null,
    else -> do {
      log(k);
      "many"
    },
  };
  ```

  - An arm's body ends at the next top-level `,`, after `return`,
    `throw`, or `yield` too: `->` binds more tightly than `,` and more
    loosely than any operator of an expression.
  - `or` binds more tightly than `->` and more loosely than any other
    operator in an arm's patterns, so `x > 0 or x < -5 -> …` is two
    comparisons, `a || b or c -> …` two alternatives, and no
    parentheses are needed.
  - `or` anywhere else is an error: "`or` separates a `when` arm's
    alternatives", in an arm's body, in parentheses within a pattern,
    and outside `when`. Being an operator word, `or` can't be a
    declared name (`let or = …` is that error), but a name `or` still
    works wherever an operand must go: `f(or)`, `(or: Or)` as a
    parameter, `x.or(y)`, `!or.isEmpty`, and `i < or.length`.
  - A `case` pattern may be an alternative: `case f(1) or 2 -> …`.
  - A `,` after an item with no `->` that an arm follows, where `,` once
    joined alternatives (`1, 2 -> a`), is an error: "Use `or` between a
    `when` arm's alternatives, not `,`". The items still parse as that
    arm's alternatives.
  - A `;` between or after arms is an error: "Use `,` between `when`
    arms, not `;`". A missing `,` is "Expected `,` between `when`
    arms", including after a `}` that ends a line, where R4 puts a `;`:
    unlike Rust, a block body still needs its `,` (Tom, 2026-12-04).
    The arms still parse.
  - Items after the last arm with no `->` are "Missing case value", as
    today.

  *Tests:* *(new)* "when arms separated by commas, with a trailing
  comma", "when alternatives joined by or: values, is types, mixed,
  and else", "or binds more loosely than any operator in a when arm's
  patterns", "when alternatives over lines, with or starting or ending
  a line", "or outside a when arm's patterns is an error, lifting as its
  left operand", "or as a name in arguments, parameters, and member
  access, but not in a let", "or as a name after an operator that needs
  an operand", "a case pattern as a when arm's alternative, before or
  after or", "a comma between when alternatives is an error that
  suggests or, and the arm parses", "an arm's body ends at a
  comma, after return too", "`;` between when arms is an error, and both
  arms parse", "a trailing `;` after the last arm is an error", "a
  missing comma between arms on one line, and after a `}` that ends a
  line", "a comma before `->` doesn't parse"; in
  `parse/edge-cases.cases`, "`[a -> b, c -> d]` is two arrows"; in
  `settle/macros.cases`, "a trailing pattern with no `->` is a missing
  case value"; the existing "match" case and the Kotlin cases
  `whenBlock`, `whenCurlyIs`, `caseInArrow`, `caseKeywordWhenCases`,
  and `whenCaseBreaks`, rewritten with commas and `or`; in
  `fmt/lists.cases`, "a `when` arm's alternatives stay on its line, and
  lines starting or ending with `or` indent under the arm", "`or` gets
  a space on each side", and "a comment between a `when` arm's
  alternatives stays with them"; testkit and funtest programs keep
  their output.
- **R12. An arm's body is one expression, not a statement.**
  - **A second top-level `->`** in an arm, in its patterns or its body,
    is an error: "Use parentheses around `->` inside a `when` arm: `1 ->
    (a -> b)`". The first `->` is always the arm's, so if `->` later
    builds a `Pair` (`new Map([a -> b, c -> d])`), no arm changes
    meaning silently.
  - **An assignment body** (R6's forms, parenthesized or not) is an
    error, since an arm can't end in R3's `;`: "Write an assignment arm
    as `-> do { x = 1; }`".

  *Tests:* *(new)* "a second `->` in an arm's body or patterns needs
  parentheses", "`else -> ok = false`, `else -> i++`, `else -> _ =
  f()`, and `else -> (x = 1)` are errors", "`else -> do { ok = false;
  }` is fine" (`settle/macros.cases`).

## Extra `;`s

- **R13. No empty statements** (`no-empty-statements`). A `;` with no
  statement before it, first in a block's or module's statements or
  right after another `;`, is an error at that `;`: "Extra `;`: remove
  it" (`ExtraSemicolon`). It makes nothing: no `void` value, and a
  comment before it belongs to the statement after it. `temper fmt`
  removes it.
  - **Not extra:** a `for` header's `;`s (`for (;;)`, R1), and a `;`
    after a `}`, which ends the statement before it, also after the
    `;` R4 inserts there (`if (c) { f() };`, or a `;` starting the next
    line).
  - **Across code blocks** of a `.temper.md` file, as in R2: a block
    ending in `;` and the next starting with one have an extra `;`;
    blocks that each end in `;` don't.
  - After a statement that doesn't parse, its error says enough.

  ```temper
  f();;          // Extra `;`
  do { ; g(); }  // Extra `;`
  if (c) { h() };
  for (;;) { break; }
  ```

  *Tests:* "two semicolons side by side: an extra `;` between
  statements, but not in for headers", "an extra semicolon before a
  first statement, after a last, or alone in a block", "a semicolon
  after a block statement ends it, and isn't extra", "an extra
  semicolon starting a code block, the prose before it kept, but none
  across blocks ending in one", "no extra semicolon error after a
  statement that doesn't parse, and a comment before an extra one
  stays", "two semicolons before metadata" (`module/metadata.cases`),
  and the Kotlin cases `blockOfNop`, `blockOfNopNop`, `generatedTest2`,
  `generatedTest3`, and
  `commentsDoNotCrossOverNopToOccupyResultPosition`; in `fmt/`, "extra
  `;`s go: first in a block or module, or after another `;`" and
  "extra `;`s go, and space between other `;`s stays as written"; in
  `to_tmpl.rs`, `an_empty_void_block_is_void`.

## Decided: a `,` after a block body too

Rust lets an arm whose body is a block leave out its `,`. Leaving it out
here would be unambiguous (R4 puts a `;` after a `}` that ends a line,
and no pattern starts with a close bracket or a non-prefix operator),
but Tom decided on 2026-12-04 to require it:

- **One separator, written.** R3 already says a `;` that R4 inserts
  doesn't stand in for a required written one.
- **One kind of separator.** Every arm ends in a `,`, so arms move and
  reorder with no care.
- **Cost:** 76 commas in the corpus where arms rely on R4's `;` today;
  174 more `}`-ending arms have a written `;`, which becomes a `,`
  either way.

## Host equivalents for `@mayIgnoreResult`

Hosts with an opt-out mark take it directly. Hosts with only a
must-use mark could take it inverted (see "Future work").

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

## Why

- **One idea, statements.** Checked results are what make option 2 (no
  silently dropped block values) hold, so they share this spec with
  `;`. R8 to R10 come from the `error-option-zero` branch's checker,
  without `ignore(…)` and with Tom's rules for blocks.
- **Assignments stay expressions** (Mike's preference: familiar, and
  `a = b = 42` stays legal), but as statements they're only statements,
  ending in `;`. Tom: required `;`s are "what provides clarity to
  people looking at code". This replaces options 1 and 3 (Rust's
  by-shape `;`). Position alone decides, so readers need no list of
  which operators carry values, `x = x + 1`, `x += 1`, and `x++` mean
  the same as statements, and the checker, docs, and backends have no
  special case.
- **Declarations in R3:** `let x = 1` reads like `x = 1`, and "anything
  with `=` ends in `;`" is easier to remember than two rules. Rust's
  `let` always takes `;` too, and it costs no edits beyond R3's
  `}`-ending ones.
- **Parentheses for `=` (R7):** a bare `=` as a value is easily a
  mistaken `==`, as in C's and JavaScript's `if (x = y)` (GCC's
  `-Wparentheses` asks for the same parentheses), and `f(x = 2)` looks
  like a named argument from Kotlin, C#, or Python. Temper has no
  named arguments, since they don't translate well to public APIs in
  some backends. Compound operators and `++`/`--` can't be mistaken
  for either.
- **Overrides (R9):** if an override could drop the mark, the same
  object's result would be droppable through one type and not another.
  Adding it only says more about the narrower type, like narrowing a
  return type. Kotlin's checker has the same rules.
- **The name** follows `@mayDowncastTo`; `@mayIgnore` doesn't say what
  may be ignored.
- **`_ = …` over `let _ = …`:** it reads as a discard, while `let`
  declares a name and `_` isn't one (`let _` would raise `var _`, `let
  _: T`, and decorators). It's already assignment syntax, so it costs
  the grammar nothing. If patterns grow (`let { a, b: _ }`), `_ = e` is
  the one-pattern case, as in Rust 1.59. C# 7, Go, and Swift write `_
  = f()`; Kotlin's checker `val _ = f()`; PHP 8.5 `(void) f();`; Rust
  `let _ = x;` and `_ = x;`. Swift, with `@discardableResult` and
  warnings by default, is closest to this spec.
- **`,` between arms (R11):** arms are items of a list, so they take
  the list separator, and a `when` used as a value no longer mixes in
  `;`s that look like statement ends (`let y = when (k) { 1 -> "a",
  else -> "b" };`). C#'s `switch` expressions and Rust's `match`
  separate arms with `,` too.
- **`or` between alternatives (R11):** with `,` between arms, a `,`
  that joined alternatives too read ambiguously (`1, 2 -> a` looks like
  two arms). `|`, as in Rust, binds more tightly than comparisons, so
  `x > 0 | x < -5 -> …` would silently parse as `x > (0 | x) < -5`
  unless `|` got a rule of its own in patterns, and `is A | is B` would
  misparse too. A word placed just above `->` needs no other
  precedence change, has no bitwise meaning to clash with, and reads
  as in C# 9's patterns (`1 or 2`). The cost is one more operator word,
  and a small one: `or` is a keyword in Python, Lua, and C++, so it was
  already a poor name for anything a library exports.
- **Other separators considered for alternatives (R11):**
  - **`;` between arms,** as before this RFC: arms then look like
    statements, and a `when` used as a value mixes in `;`s that read
    as statement ends.
  - **Commas with a rule** (a `,` joins alternatives when the item
    before it has no `->`): works, but the same `,` means two things
    and `1, 2 -> a` reads as two arms at a glance.
  - **`|` with a pattern-only precedence:** one operator, two
    precedences depending on where it stands.
  - **`||`:** closer in precedence, but it's a Boolean operator on
    values, so `is A || is B` and `1 || 2` would read as logic, not
    alternatives.
- **Assignment arms (R12):** an exception to R3 for arm bodies would
  make `x = 1` the one assignment statement with no `;`; `do { x = 1;
  }` keeps R3 whole, and the corpus has 5 such arms.
- **A second `->` (R12):** a `->` that builds pairs is a likely future,
  since Temper leans away from general varargs (`new Map([a -> b, c ->
  d])`). Reserving it now means arms keep their meaning when it comes.

## Implementation notes

- **PR #701** (`lambda-semisemi`) implements R2, R4, R5, and R3 for
  statements other than assignments and initialized declarations.
- **R7 on `main`:** a call argument starting `name =` already parses as
  its own form (Kotlin's argument with a default), apart from a
  parenthesized expression, so the error goes on that form. Today it's
  handled inconsistently: Python's translation drops the name, the REPL
  panics ("Unsupported value"), and `f(a = 2)` with f's real parameter
  `a` says "a has not been declared". One error is t1489.
- **Chained `=` to a local** (`let y = x = 5`) type-checks, but
  translation reports "not yet in tmpl: an assignment as a value";
  `ls[i++]` and chained property assignments translate (t1490).
- **R10's generics:** `check_void_type` in `typing.rs` rejects `Void`
  type arguments (`core_capabilities` tests it). A block lambda's
  `Void` body bound to a non-`Void` type parameter should be an error,
  but today only translation catches it (t1488).
- **`_ = e`** generates the same code as a dropped `Void` call: only
  what of `e` may do something runs (tmpl's `discarded`), never an
  optional argument left out (`Omitted`), as of `"a${n()}"` or
  `o()?.toString()`, which was invalid tmpl on `main` too (t2302).
  A dropped block value whose statements are each a value alone and
  whose value does nothing, as `do { _ = f(); } orelse …` makes, runs
  just its statements, each spanned as before, so Rust writes
  `if f().is_err()`, not a closure.
- **R8's checker** (`typing/unused.rs`) runs once calls are resolved,
  top down, so each node knows whether its value is dropped. Settling
  records the `if`s and blocks it lowers `&&`, `||`, and `??` to, so
  their parts aren't checked, and the values its other lowerings make
  (`#null`, `#true`, a temporary holding an old value) aren't written,
  so aren't checked either. One error per mistake: a value standing in
  for an assignment that isn't performed (to a `let`) and `a === b`,
  already errors, aren't checked again. After a call that never
  returns, flow typing leaves some values unknown, which aren't
  checked. R8's errors are the one kind that the interpreter and
  backends ignore, so the code runs as written. A function's body is
  placed by the function's type as typing recorded it, a literal's
  result from what its place wants; a generator's is always dropped.
  `this` is a temporary name, but declared by its class's scope, not
  by expansion, so it's checked. Settling records the name an
  extension or overload call was written with, and a tagged string's
  lowering as a call of its tag. A member read is a getter's when it
  resolves to a `Let` with the getter role or to a core member declared
  `get` (`CoreMember::is_getter`); a misplaced mark on a getter doesn't
  let its reads be dropped.
- **Open question (Tom):** whether a module's last value should be
  used only in the REPL (`MODULE_VALUE` in `unused.rs`). A dropped
  `await` isn't checked yet (t2319).
- **R9's marks** are kept by the `Let` they mark (`@mayIgnoreResult`
  on a function or member), with the mark's span, and core's by
  `CoreMember`; an override is marked if any member it overrides in its
  class's supertypes is. A short-form `@fun` interface hands its mark
  to the `apply` it declares. R8's walk checks each mark it passes, so
  a misplaced one is reported once, and like R8's errors, it doesn't
  stop the interpreter or backends.
- **Constructors' untyped defaults (R7):** the grammar makes `k = 3`
  in a constructor's parameters an assignment with its error, and the
  frontend reads it as the parameter `k` with default 3, so nothing
  else is reported.
- **R13 (Shaw and Tom on #701, 2026-12-10):** the grammar reports each
  extra `;` as it skips it, keeping the tree. `temper fmt` asks the
  grammar which `;`s are extra, removes them, and checks the tree stays
  the same; its other checks compare both sides without them, so the
  language server's range formatting works too. Kotlin keeps an empty
  block's `;` as a `void` value (`do { ; }`), and drops a comment before
  a `;` that ends no statement. The one `;` in `main`'s std was a
  fallback written `orelse do { ; }` for want of an empty block's
  value, which tmpl now makes `void` where `Void` is wanted.
- **Migration:** a script, not `temper fmt`, adds R3's `;`s and
  rewrites R11's separators, since `temper fmt` keeps every token as
  written. Where a block's value was used (none in the corpus), the
  block becomes `Void` and the type checker says so.
- **`temper fmt` for R11:** a `when` body isn't an ordinary list, so
  fmt lays it out by the arms the grammar groups, not by its commas:
  one arm per line, alternatives together on their arm's line (`1 or 2
  or 3 -> "few",`), or, where written over lines, continuing indented
  under the arm's start, as any line starting or ending with an infix
  operator does (fmt has no line width); an arm list never
  hugs onto one line. Ordinary lists, including a
  future `[a -> b, c -> d]`, keep their usual layouts. fmt's `when`
  cases move to commas.
- **R11's parse:** in the operator precedence parser, `->` moves from
  below `,` to above it, and `return`, `throw`, `yield`, and the new
  infix `or` above `->`,
  which also makes `[a -> b, c -> d]` two arrows. A block's statement that's a comma list holding `->` items
  lifts to the same flat `\case test value` sequence `when` reads
  today, each `or` alternative its own `\case`, so the `when` macro
  doesn't change. A stray `or` lifts as its left operand after its
  error. The separator errors come
  from the grammar, which sees whether a `;` between two such
  statements was written or inserted. `given` guards, which the
  grammar has never lifted, parse differently but stay unsupported.

## Future work

- **Inverted host must-use marks.** Backends whose hosts have only a
  must-use mark (C++, Lua, Rust, later C and PHP) could put it on
  every exported non-`Void` function without `@mayIgnoreResult`. Tom
  agreed to leave it for later.
  - **Compatibility:** removing a mark later is compatible for hosts
    (it only removes warnings), while adding one can break strict
    builds (`-Werror`, `clippy -D warnings`).
  - **The tours** would warn 0 times in Rust and Lua and 8 in C++, all
    deliberate "does it throw?" probes; C++ `std::expected` on the
    declared-errors branch removes those 8. Carrying `@mayIgnoreResult`
    over is essential (Argmas's 7 drops per tour). No real bugs caught;
    the mark would catch dropped immutable `with…` results.
  - **Host practice:** standard libraries mark pure functions and leave
    mutators alone (Rust's std, libstdc++, LuaLS), and popular Rust
    crates mark little. A declared `@pure` would tie host marks to an
    intentional promise instead of to every non-`Void` result, and
    experiments inferring purity could run during implementation.
  - **To try:** build the tours and host tests with marks under strict
    settings, behind a backend option, off by default, with beta users.
- **`_` in patterns:** a parameter that binds nothing (`{ _ => … }`)
  and drops in patterns (`let { a, b: _ } = …`, `when` arms). No RFC
  covers destructuring yet; the nearest is #686
  ([initial thoughts](../../686-object-building/tom/claude-initial-thoughts.md)).

## Evidence

Temper `main` 9672d646 and the six showcase libraries, about 60,000
lines; details in [claude-study.md](claude-study.md).

- **R8:** 356 dropped non-`Void` results, none accidental: 300 handles
  and ids covered by 24 marks (4 in core and std, 18 in the libraries,
  2 in the testkit), and 56 deliberate drops for `_ =`. About 60 `_ =`
  edits, plus about 90 in the compiler's own test cases. Pure values:
  0. Dropped `if`/`when`: 2,211, all `Void` or `Never`, so 0 new
  errors.
- **R13:** 1 extra `;` in compiled code (std's JSON), none in the
  libraries, the testkit, the funtests, or the docs, apart from 9
  `;;`s in old release notes' block lambdas, kept as history.
- **R3:** 56 statements gain a `;` in compiled code: 21 block-final
  assignments (10 in `main`, 11 in Chromarite) and 35 statements
  ending in `}` (4 `let`s, 31 Argmas properties); 1 in the docs.
- **R11, R12:** 140 `when`s in compiled code have 775 arms (`else`
  included): 690 `;`s between and after arms become `,`s (109 in
  Temper `main`, 581 in the libraries), 26 arms have several
  alternatives (104 in all), and 5 bodies are assignments (4 in std, 1
  in Wherewith). Of arms ending in `}`, docs included, 76 rely on R4's
  `;` and 174 have a written one. The docs add 10 `when`s, 32 arms, and 28 `;`s.
- **R6, R7:** no assignment ends a block whose value is used; 2 chains
  and 13 `++`/`--` values in compiled code (9 more in the docs) stay;
  0 bare `=` as a value. 3 docs examples written with named arguments
  need rewording.
- **Host marks:** 957 non-`Void` functions in the libraries' generated
  APIs, 10 of them `@mayIgnoreResult`; the tours' counts are above.
