# Statements, semicolons, and unused values: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-04, for
[#698](https://github.com/temperlang/temper/issues/698). A draft for
Tom, complete against Temper's `main`. Tom decided the rules on
2026-12-04. The numbers behind them are in
[claude-study.md](claude-study.md), and
[claude-initial-thoughts.md](claude-initial-thoughts.md) describes the
options.

Code and tests cite a rule by its name, as `unused-results`, not its
number. "Tests" at the end lists each rule's tests.

## Statements

- **R1. `statement-position`: `;` drops a value.** Parentheses don't
  change where a value goes.
  - **Tails:** a block's or a module's last statement with no `;`
    after it is its **tail**, the block's value; with a written `;`,
    the block is `Void`, so `let a = do { 1; };` is "Void expressions
    cannot be used as values", one error for the one `;`: the `1` it
    drops isn't also an unused value (Tom, 2026-12-29).
    An `if`, `when`, `orelse`, or `do { }` gives its branches' tails.
  - **Dropped:** every statement but a tail, and the branches' tails of
    a dropped `if`, `when` (each arm's), `orelse`, or `do { }`. R8
    checks each.
  - **Unused tails are `Void`:** a tail that nothing uses must be
    `Void`: a loop body's (every kind of loop), a generator's or async
    block's (a generator's call makes the generator), a module's, and a
    function body's whose result type is `Void`, declared or wanted
    where a function literal is (`xs.forEach { x => … }`), through
    branches too. Otherwise it's "Cannot assign to Void from Int32: end
    it with `;`", as for `let f(): Void { 1 }`, `xs.forEach { x =>
    b.removeLast() }`, and `while (c) { b.removeLast() }`, a
    `@mayIgnoreResult` call's too. A `Void` call, as `{ x => log(x) }`,
    or one that never returns needs nothing. Ended with `;`, the value
    is dropped, and R8 checks it.
  - **Shown tails are used:** a REPL input's, which the REPL shows as
    its result, and a checked docs example's (`// ✅`, `// ✅ value`).
  - Every other value is used: an initializer, an argument, an
    operand, an assigned or returned value, or a condition.
- **R2. `semicolons-between-statements`: `;` separates statements.** Two
  statements side by side, on one line or on two, are an error:
  "Expected `;` between statements" (`MissingSemicolon`). This holds in
  every body (a block lambda's, and a `for` or `while` without a body),
  after a statement ending in a string, and across `.temper.md` prose:
  the prose between code blocks (fenced, indented, or in list items)
  never ends a statement. `when` arms take `,` instead (R12). Both
  statements still parse, and a statement next to one that doesn't
  parse, or after a bracket that recovery inserted, gets no second
  error. After a statement ending in a block's `}`, a second statement
  on the same line (`do { f() } g();`) isn't reported this way yet
  (t1701).
- **R3. `equals-ends-in-semicolon`: anything with `=` ends in a
  written `;`.** An assignment
  statement (R6) or a declaration with an initializer (`let`, `var`,
  or a property) always ends in a written `;`: also as a block's or a
  module's last statement, and also when it ends in `}`. A `;` that R4
  inserts doesn't count. Any other statement may leave out its `;` as
  a block's or module's last, or when it ends in a `}` (of a block, a
  block lambda, an object literal, or a function, method, or class)
  before a line break. The error, at the statement's last token, in
  the REPL too, is "Expected `;` after an assignment or an initialized
  declaration" (`MissingSemicolon`), and a REPL input with it doesn't
  run. A `for` header's own `;`s and `)` end its parts, which take no
  `;` of their own. A `when` arm's body isn't a statement (R13).

  ```temper
  if (c) { x = 1; } else { x = 2; }
  xs.forEach { (x): Void => count += 1; };
  x = if (c) { 1 } else { 2 };
  _ = xs.map { (x): Int => x + 1 };
  let y = when (k) { 1 -> "a", else -> "b" };
  public static flag: ParamKind = doPure { new ParamKind("flag") };
  ```
- **R4. `semicolon-insertion` stays as documented.** A `;` goes in after
  a `}` that ends a line, unless a close bracket or a non-prefix
  operator follows, and before a `{` that starts a line, unless an
  open bracket or a non-postfix operator precedes it. Never after the
  `}` of a `${…}`.
- **R5. `double-semicolons`: `;;` is two `;`s.** Block lambdas use `=>`,
  and `for (init;; incr)` is `for (init; ; incr)`. Only `;;;` before
  module metadata stays one token. Between statements, the second `;` is
  extra (`no-empty-statements`).

## Assignments

Assignments are `x = e`, the compound forms (`x += e` and the rest),
`++x`, `x++`, `--x`, `x--`, and `_ = e` (R10). Where one is written
alone decides what it means.

- **R6. `assignment-statements`: by syntax alone, an assignment that's
  a block's statement, a `for` header's first or last part, or a side
  of an `orelse` that a `;` ends, is a statement:** `Void`, and never
  an unused result (R8), so it needs no `_ =`. With R3's `;`, a block
  never ends in one: `if (c) { x = 1; } else { x = 2; }`
  is a `Void` statement, as is a loop body ending in `i++;`, while
  `let a = do { x = 1; };` or a declared non-`Void` function ending in
  one (`let g(): Int { x = 1; }`) is the usual "Void expressions cannot
  be used as values" error.
- **R7. `assignment-values`: anywhere else, an assignment is the
  assigned value:**
  `a = b = 42`, `ls[i++]`, `--i >= 0`. A plain `=` there is written
  `(x = e)`, unless it's the right operand of another `=`, a
  declaration's included (`let added = c.added = c.added = 2`).
  Compound assignments and `++`/`--` never need parentheses.
  - Every call argument is a value position, and `if` and `while` are
    calls whose condition is an argument, so `f((i = 2))`, `if ((x =
    next()) != null)`, and `while ((n = read()) > 0)` take
    parentheses, as do `ls[(i = 2)]` and `return (x = 1)`.
  - Bare, each is one error that shows the code as written: "Use
    parentheses for an assignment as a value: `(i = 2)`", a long or
    multi-line target or value as `…`, as `(x = …)`. As any call's
    argument, `f(x = 2)`, `new C(x = 2)`, `g(x = 2) {}`, or a
    condition, `if (x = y)` or `else if (x = y)`, the argument is read
    as its value, so `f(a = 2)`, which other languages read as a named
    argument, for f's own parameter `a` reports nothing more. The
    message doesn't mention named arguments, which Temper doesn't have,
    since a condition gets it too.
  - A declaration's parameters aren't arguments: a word before the
    name (`let f(k = 3)`, `fn (k = 3)`, `class C(k = 3)`), an out type
    (`m(k = 3): Int`), or a class's or interface's member, as
    `constructor(k = 3) {}`, which takes an untyped default as any
    parameter does. A call named `constructor` elsewhere, and calls in
    a member's body, are calls.
  - It's a grammar rule, checked when parsing, with no types involved.

## Unused values

- **R8. `unused-results`: dropped values are checked** (R1 says which
  are dropped, and what unused tails need):
  - **Calls.** A dropped call whose result isn't `Void`, and that
    doesn't return `Never` (or `Never<…>?`), is an error unless its
    callee is `@mayIgnoreResult` (R9) or it's written `_ = …` (R10):
    "The result of f is unused; use it or write `_ = …`", adding "f's
    author can mark it `@mayIgnoreResult`" when f is a declaration, or
    "Get's author can …" for a call through a value of the `@fun`
    interface `Get`, its `apply` called by name too. The name is as
    written: `twice` for an instance extension `twiceInt`, `put` for an
    `@overload("put")` method, `s` for a call `s()` of a `@fun` value.
    Operators, `as` and `is`, indexing, `new`, and object
    literals (as `new`) count as calls, and their names are in
    backticks: "The result of `==` is unused". So does a tagged string,
    whose tag runs, by the tag's name: "The result of sql is unused",
    and a getter's read, core's too, by the getter's name, with no
    author to ask, since a getter can't be marked (R9): "The result of
    dbl is unused; use it or write `_ = …`".
  - **`&&`, `||`, and `??`** are operators too, though they choose
    which operand runs: a dropped one is one error at the operator,
    "The result of `&&` is unused", and its operands aren't dropped
    values.
  - **Unused values.** A dropped name (`this` too), literal (list
    literals and string templates included), or field read: "This
    value is unused". `void`, a `Void` value, needs nothing.
  - **Not `if`, `when`, blocks, `do { }`, or `orelse`.** Their own
    value is never checked, so they need no mark or `_ =` themselves;
    the values they drop are checked, and errors point there.
  - **It's only an error:** the code still means what it says, and
    runs as written.
- **R9. `may-ignore-result`: `@mayIgnoreResult`** marks a function whose
  callers may drop its result: a handle, an id, the builder itself, or
  what a `remove` removed. The declaration a call resolves to decides,
  so a marked trailing-block call may stand as a statement written as a
  block (`builder.section { … };`). Core marks `ListBuilder.removeLast`,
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
    marks only a function or method whose result isn't Void".
    `@mayIgnoreResult()` is "Write `@mayIgnoreResult` without
    parentheses", and still marks. Neither changes what the code
    does.
- **R10. `underscore-drops`: `_ = e` is the one drop form.** It
  evaluates `e` and keeps nothing. It's an assignment statement (R6), so
  it ends in `;` (R3). Core has no `ignore`, so a library may declare
  its own.
  - **Only a statement:** `_ = e` is `Void` wherever it stands, in
    parentheses too, so `let y = (_ = 5);` is "Void expressions cannot
    be used as values".
  - `e` must be a value (R11); `_ = x` for a name is fine.
  - **`_` is reserved:** reading it, declaring it (`let _`, a
    parameter `_`), or compound assignment to it (`_ += 1`) is an
    error: "`_` isn't a value; `_ = …` drops one", or, declared, "`_`
    isn't a name to declare; `_ = …` drops a value".
- **R11. `void-is-no-value`: `Void` is never a value,** so `_ = e` for a
  `Void` `e` (`_ = v();`), and a `Void` last statement of a function
  literal with no result type whose place wants a value, a type
  parameter included (`apply { noop() }`), are "Void expressions
  cannot be used as values". A loop is `Void` there unless nothing
  breaks it, as a `while (true)` or `for (;;)` that returns from
  inside, which never ends. `Void` as a type argument, written or
  through an alias, is an error too, so `_ = apply { 1 }` always drops
  a value.

## `when` arms

- **R12. `when-arm-commas`: `,` separates `when` arms, and `or` an
  arm's alternatives.**
  A `when` body is a comma list, like other lists, and a `,` always
  ends an arm. An arm's alternatives are joined by the word `or`, so
  `1 or 2 or 3 -> "few"` is one arm with three alternatives, and `is A
  or is B -> …` and `0 or is C -> …` work too. A trailing `,` is
  allowed; a `,` right before `->` (`1 or 2, -> b`) isn't. A missing
  alternative after `or` (`1 or -> a`, `1 or or 2 -> a`) is "Expected
  an alternative after `or`", and the alternatives before it stay the
  arm's. An arm with none before its `->`, as after a `,` that ends it
  (`1 or 2, -> b`) or first in the body (`-> b`), is "Expected an
  alternative before `->`", and the items before it are its
  alternatives.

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
  - `return`, `throw`, and `yield` take one value, not a `,` list,
    everywhere: `return a, b;` and `f(throw e, 2)` are "`return` takes
    one value, not a `,` list" (naming the word written), while `f((return
    a), 2)` is fine.
  - `or` binds more tightly than `->` and more loosely than any other
    operator in an arm's patterns, so `a + 1 or b * 2 -> …` is two
    values, `a || b or c -> …` two alternatives, and no parentheses are
    needed.
  - `else` stands alone in an arm: `1 or else -> …` is an error,
    "`else` stands alone in a `when` arm".
  - `or` anywhere else is an error: "`or` only separates a `when`
    arm's alternatives; as a name, write nym`or`", in an arm's body, in
    parentheses within a pattern, and outside `when`.
  - `or` is a keyword, so a bare `or` as a name is that error too,
    wherever it stands: `let or = …`, `f(or)`, `(or: Or)` as a
    parameter, `x.or(y)`, and `!or.isEmpty`. Where an operand must go,
    it still parses as the name, so the code around it checks on.
    ``nym`or` `` is the name `or` anywhere, as ``x.nym`or`(y)``.
  - A `case` pattern may be an alternative: `case f(1) or 2 -> …`.
  - A `,` after an item with no `->` that an arm follows (`1, 2 -> a`)
    is an error: "Use `or` between a `when` arm's alternatives, not
    `,`". The items still parse as that arm's alternatives.
  - A `;` between or after arms is an error: "Use `,` between `when`
    arms, not `;`". A missing `,` is "Expected `,` between `when`
    arms", including after a `}` that ends a line, where R4 puts a `;`:
    a block body still needs its `,`. The arms still parse.
  - Items after the last arm with no `->` are "Missing case value".
- **R13. `one-expression-arms`: an arm's body is one expression, not a
  statement.**
  - **A second top-level `->`** in an arm, in its patterns or its body,
    is an error: "Use parentheses around `->` inside a `when` arm: `1 ->
    (a -> b)`". The first `->` is always the arm's, so if `->` later
    builds a `Pair` (`new Map([a -> b, c -> d])`), no arm changes
    meaning silently.
  - **An assignment body** (R6's forms, parenthesized or not) is an
    error, since an arm can't end in R3's `;`: "Write an assignment arm
    as `-> do { x = 1; }`". It's the arm's only error: where R1 wants a
    `Void` tail, as a loop body's, the assignment's value isn't also
    "end it with `;`".

## Extra `;`s

- **R14. `no-empty-statements`.** A `;` with no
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

No backend writes host marks yet (see "Future work"). Hosts with an
opt-out mark could take it directly, and hosts with only a must-use
mark could take it inverted.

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

- **Later decisions (Tom):** `&&`, `||`, and `??` as one error at the
  operator, and a declared `Void` function's last value keeping its
  error (2026-12-24), which says to end it with `;`, and the same for
  any `Void` result type, a function literal's place's too
  (2026-12-29); "This value is unused" and getter reads as calls
  (2026-12-25); only a REPL input's last value used (2026-12-27); and
  "`;` drops a value" (2026-12-29): every tail nothing uses, a loop
  body's, a generator's, and a module's too, must be `Void`, as a
  `Void` function's is, so loops have no exception, assignment
  statements are decided by syntax alone, and one walk decides where
  every value goes.
- **Why unused tails are `Void`:** a value last in a body looks like
  its result, so where nothing uses it, the `;` that drops it is
  written: "`;` drops a value" is the whole rule, with no list of
  places that drop silently. Rust does the same. In the corpus it
  costs one edit, a Celvet `when` arm that's an assignment at a loop
  body's end, which R13's `-> do { x = 1; }` fixes.
- **One idea, statements.** Checked results are what make option 2 (no
  silently dropped block values) hold, so they share this spec with
  `;`. R8 to R10 come from the `error-option-zero` branch's checker,
  without core's `ignore(…)` and with Tom's rules for blocks.
- **`->` and `,` bind the same everywhere (R12, R13).** `->` binds
  more loosely than any operator and more tightly than `,`, in a
  `when` as in lists and arguments, so `[a -> b, c -> d]` is two
  items, as a `->` that builds a `Pair` needs (`new Map([a -> b, c ->
  d])`). Before, `,` joined an arm's alternatives (`1, 2 -> a`), so in
  a `when`, `,` bound more tightly than `->`: the opposite of a list of
  pairs. With `or` for alternatives and `,` between arms, one rule
  covers both.
- **Assignments stay expressions** (Mike's preference: familiar, and
  `a = b = 42` stays legal), but as statements they're only statements,
  ending in `;`. Tom: required `;`s are "what provides clarity to
  people looking at code". This replaces options 1 and 3 (Rust's
  by-shape `;`), and a block ending in an assignment, as `{ x = 1 }`,
  no longer gives the assigned value. Position alone decides, so
  readers need no list of which operators carry values, `x = x + 1`,
  `x += 1`, and `x++` mean the same as statements, and the checker,
  docs, and backends have no special case.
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
- **`,` between arms (R12):** arms are items of a list, so they take
  the list separator, and a `when` used as a value no longer mixes in
  `;`s that look like statement ends (`let y = when (k) { 1 -> "a",
  else -> "b" };`). C#'s `switch` expressions and Rust's `match`
  separate arms with `,` too. Unlike Rust's `match`, a block body
  still needs its `,` (Tom, 2026-12-04; see "Decided").
- **`or` between alternatives (R12):** with `,` between arms, a `,`
  that joined alternatives too read ambiguously (`1, 2 -> a` looks like
  two arms). `|`, as in Rust, binds more tightly than comparisons, so
  `x > 0 | x < -5 -> …` would silently parse as `x > (0 | x) < -5`
  unless `|` got a rule of its own in patterns, and `is A | is B` would
  misparse too. A word placed just above `->` needs no other
  precedence change, has no bitwise meaning to clash with, and reads
  as in C# 9's patterns (`1 or 2`). The cost is one more operator word,
  and a small one: `or` is a keyword in Python, Lua, and C++, so it was
  already a poor name for anything a library exports.
- **Other separators considered for alternatives (R12):**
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
    alternatives. Mike suggested (2026-12-31) taking a top-level `||`
    in an arm's patterns as alternatives, with a Boolean `||` there in
    parentheses. Its precedence works against `is`, `==`, `in`, `as`,
    and `!` (`is A || is B`, `a == b || c in d` split as wanted), but:
    - **A Boolean subject silently changes meaning.** Today `when
      (flag) { a || b -> … }` compares `flag` with `a || b`; with the
      overload it matches when `flag` is `a` or `b`. Same code, no
      error. (Other subjects are type errors today, so they'd break
      loudly.)
    - **`case` takes the whole `||`:** `case f(1) || 2` is `case (f(1)
      || 2)`, one pattern, unless `case` binds more tightly or its
      patterns split on `||` (and `case` patterns aren't supported
      yet, t2600).
    - **Some `||`s aren't top level:** `orelse` and `??` bind more
      loosely, so `a orelse b || c` is `a orelse (b || c)` and `x ?? y
      || z` is `x ?? (y || z)`; whether the `||` joins alternatives
      depends on what's around it.
    - **Every Boolean `||` in a pattern** needs parentheses, a rule
      readers must remember, where `or` can't be mistaken for logic.

    So `or` stays (t2581).
- **Assignment arms (R13):** an exception to R3 for arm bodies would
  make `x = 1` the one assignment statement with no `;`; `do { x = 1;
  }` keeps R3 whole, and the corpus has 5 such arms.
- **A second `->` (R13):** a `->` that builds pairs is a likely future,
  since Temper leans away from general varargs (`new Map([a -> b, c ->
  d])`). Reserving it now means arms keep their meaning when it comes.

## Implementation notes

- **Where each rule lands:** #701 (`lambda-semisemi`, on `main`) has
  R2, R4, R5, and R3 for statements other than assignments and
  initialized declarations; `checked-results` has R1, R3's written
  `;`, R6 to R11, and R14; `when-commas`, on top of it, has R12 and R13,
  so their tests are on that branch. `docs/internals/detail/01-syntax.md`
  (R7's parse) and `03-typing.md` (R6, R10, and a function literal's
  `Void` result) describe the implementation.
- **R1's written `;`:** the grammar ends a block whose statements end
  in a written `;` with a `void` statement (`TrailingSemi`), so the
  block's value is `void` and what came before is dropped.
- **R7 on `main`:** a call argument starting `name =` already parses as
  its own form (Kotlin's argument with a default), apart from a
  parenthesized expression, so the error goes on that form. Today it's
  handled inconsistently: Python's translation drops the name, the REPL
  panics ("Unsupported value"), and `f(a = 2)` with f's real parameter
  `a` says "a has not been declared". One error is t1489.
- **Chained `=` to a local** (`let y = x = 5`) type-checks, but
  translation reports "not yet in tmpl: an assignment as a value";
  `ls[i++]` and chained property assignments translate (t1490).
- **R11:** `check_void_type` in `typing.rs` rejects `Void`
  type arguments (`core_capabilities` tests it), and
  `check_literal_result` a function literal's `Void` result where its
  place wants a value, a type parameter's bound included (t1488,
  t1534); a loop nothing breaks is `Never` there, any other `Void`
  (t2425).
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
  already errors, aren't checked again, nor is the value that a
  written `;` drops from a block whose value is used, as typing
  reports the block's `Void`. After a call that never
  returns, flow typing leaves some values unknown, which aren't
  checked. R8's errors are the one kind that the interpreter and
  backends ignore, so the code runs as written. A function's body is
  placed by the function's type as typing recorded it, a literal's
  result from what its place wants; a generator's body's tail, a loop
  body's, and a module's are Void-wanted, as a `Void` function's is.
  The same walk reports a Void-wanted tail that isn't `Void` ("Cannot
  assign to Void from Int32: end it with `;`"), so typing only decides
  by syntax which assignments are statements (R6), and a loop's type:
  `Never` if nothing breaks it, as for tmpl's `never_ends`, else
  `Void`.
  `this` is a temporary name, but declared by its class's scope, not
  by expansion, so it's checked. Settling records the name an
  extension or overload call was written with, and a tagged string's
  lowering as a call of its tag. A member read is a getter's when it
  resolves to a `Let` with the getter role or to a core member declared
  `get` (`CoreMember::is_getter`); a misplaced mark on a getter doesn't
  let its reads be dropped.
- **A REPL input's last value** is used: the library marks the file of
  each input (`Library::repl_inputs`, set by `Incremental::settle_input`
  and by the module the REPL's `translate` and `describe` rebuild), and
  R8's walk starts its root as shown (used, but `Void` is fine, so an
  input's `1;` is still an unused value) and every other file's root as
  Void-wanted. The docs'
  checker treats an example as the REPL treats an input: it logs a `//
  ✅ value` block's last value, uses a bare `// ✅` block's trailing
  expression (no `;`), and requires a Boolean one to be true, as the
  previous compiler's docs did, so a `Void` call there ends in `;`
  (`compat/check_doc_examples.py`, its self-tests, and
  `docs/contributing/docs.md`). A dropped `await` isn't checked yet
  (t2319).
- **R9's marks** are kept by the `Let` they mark (`@mayIgnoreResult`
  on a function or member), with the mark's span, and core's by
  `CoreMember`; an override is marked if any member it overrides in its
  class's supertypes is. A short-form `@fun` interface hands its mark
  to the `apply` it declares. R8's walk checks each mark it passes, so
  a misplaced one is reported once, and like R8's errors, it doesn't
  stop the interpreter or backends.
- **Constructors' untyped defaults (R7):** a class's or interface's
  members declare their parameters (`note_members` in the grammar), so
  `constructor(k = 3) {}` there is the parameter `k` with default 3, as
  any parameter's default is, and needs no recovery. A call named
  `constructor` outside a class body is a call, its `k = 6` argument
  the usual error, read as its value.
- **R14 (Shaw and Tom on #701, 2026-12-10):** the grammar reports each
  extra `;` as it skips it, keeping the tree. `temper fmt` asks the
  grammar which `;`s are extra, removes them, and checks the tree stays
  the same; its other checks compare both sides without them, so the
  language server's range formatting works too. Kotlin keeps an empty
  block's `;` as a `void` value (`do { ; }`), and drops a comment before
  a `;` that ends no statement. The one `;` in `main`'s std was a
  fallback written `orelse do { ; }` for want of an empty block's
  value, which tmpl now makes `void` where `Void` is wanted.
- **Migration:** a script, not `temper fmt`, adds R3's `;`s and
  rewrites R12's separators, since `temper fmt` keeps every token as
  written. Where a block's value was used (none in the corpus), the
  block becomes `Void` and the type checker says so.
- **`temper fmt` for R12:** a `when` body's arms are a list, laid out
  by the list rules (a trailing `,` puts one arm per line; a line break
  after the `{` without one puts them together), by the arms the
  grammar groups, not by every `,`. An arm's alternatives stay together
  on its line (`1 or 2 or 3 -> "few",`), or, where written over lines,
  continue indented under the arm's start, as any line starting or
  ending with an infix operator does (fmt has no line width).
- **R12's parse:** in the operator precedence parser, `->` moves from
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
  Today `1 or else -> …` reports "else has not been declared"; a clearer
  message is in progress.

## Future work

- **Host must-use marks.** No backend writes host marks yet. Hosts with
  an opt-out mark (Java and Kotlin under a must-use scope, Swift later)
  could carry `@mayIgnoreResult` directly (see "Host equivalents").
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
- **Top-level `||` instead of `or`** (Mike, 2026-12-31): see "Other
  separators considered" for its risks; `or` stays unless they're
  answered (t2581).
- **A dropped `await`** should count as a call for R8, as `new` does
  (t2319).
- **`_` in patterns:** a parameter that binds nothing (`{ _ => … }`)
  and drops in patterns (`let { a, b: _ } = …`, `when` arms). No RFC
  covers destructuring yet; the nearest is #686
  ([initial thoughts](../../686-object-building/tom/claude-initial-thoughts.md)).

## Tests

Parse cases are in `crates/temper-syntax/tests/` (`ast/edge-cases.cases`
unless another file is named), settle cases in
`crates/temper-frontend/tests/settle/` (`types.cases` unless another
file is named), and testkit programs. A name starting "…" shares the
start of the name before it.

| Rule | Tests |
|---|---|
| `statement-position` | the REPL's `basics.cases` and `specials.cases` keep an input's last value, and "each input's last value is its result, a call's or a literal's" (`basics.cases`), and `translate` an input ending in one (`tools.cases`); "a module's last value needs to be Void, as a call's result", "…, as a literal", and "a module's last statement may be Void or a declaration"; "a dropped name is an unused value, and the last input's value still shows" (`basics.cases`); "a for header's parts drop their values, and every loop body needs a Void tail"; "a block ended with `;` is Void where its value is used, one error for the `;`"; "a generator's or async block's body needs a Void tail"; "a declared Void function's last value is an error that says to end it with `;`", "a Void result from the place a function literal is in needs a Void last statement too"; "a when arm's assignment is one error, at a loop body's tail or mid-body, and a do block makes it a statement"; "a used orelse's assignment is the assigned value"; in `ast/kotlin-build-tree-tests.cases`, `trailingSemi` and `trailingSemiBlock` |
| `semicolons-between-statements` | "missing semicolon between calls on two lines", "…on one line", "missing semicolon before let, var, if, and for", "missing semicolon between three statements", "missing semicolon with a comment between", "missing semicolon reported once, and what follows parses", "missing semicolon after a statement that ends in a string", "no missing semicolon after a close bracket that recovery inserted", "missing semicolon inside a block and a block lambda", "missing semicolon after a for or while with no body"; markdown's "missing semicolon across code blocks", "…across fenced code blocks", and "…across list item code blocks" |
| `equals-ends-in-semicolon` | "no semicolon needed after a block's close", "no semicolon needed after an object literal's close", the two "…in a quote" cases, "no error where the next line continues the expression"; "missing semicolon after a block-final assignment", "…in a block lambda", "missing semicolon after an assignment ending in a block, and after `_ =` of a trailing-block call", "…after a let initialized by if, when, or a trailing-block call", "…after a property initializer, last in its class too", "…after a module's last assignment", "…after a declaration list with an initializer anywhere", "…after an object literal initializer, and before a line-starting brace", "no semicolon needed after a function declaration, in a for header, or after other block-final statements", "assignments and initialized declarations ending in a written semicolon", "no missing semicolon after an assignment or initialized declaration that a recovered bracket ends"; markdown's "missing semicolon after a markdown code block's last assignment, last in the module"; the REPL's "an assignment or initialized declaration without a written semicolon doesn't run, and the session goes on" (`errors.cases`) |
| `semicolon-insertion` | the existing insertion cases in `parse/` and `ast/` |
| `double-semicolons` | "two semicolons side by side: an extra `;` between statements, but not in for headers", "semicolon runs" (the lexer's `edge-cases.cases`), "two semicolons before metadata" (`module/metadata.cases`), "for headers with empty parts" |
| `assignment-statements` | "an assignment in statement position is a Void statement", "member and index assignments as statements need no `_ =`", "`(x = 2) orelse …;` as a statement is fine", "a block lambda's Void body where a value is wanted"; in `settle/classes.cases`, "a setter's assignment ending a block is a Void statement, as any assignment is" |
| `assignment-values` | "`a = b = 42`, `ls[i++]`, and `--i >= 0` keep their values", "compound assignments to members keep their values", "`f(x = 2)` is one error, and settles on as `f(2)`"; in `settle/classes.cases`, "a setter's assignment as a value is the assigned value: a used orelse's body, returned, or an argument"; in `settle/class-types.cases`, "an untyped constructor default is typed from its default, as a method's is"; in `parse/edge-cases.cases`, "`ls[(i = 2)]`, `f((i = 2))`, `if ((x = next()) != null)`, and `while ((n = read()) > 0)` parse"; "assignments as values in parentheses: `ls[(i = 2)]`, `f((i = 2))`, conditions, and `return (x = 1)`", "bare `ls[i = 2]` and `return x = 1` are errors that show the assignment", "a bare `=` as any call's argument is one error, and the argument is its value", "a bare `=` in a condition, a call with a block, or a joined call is the same error, and the argument is its value", "an assignment as a value shows its target and value as written, a long or multi-line one as `…`", "`a = b = 42` and `let y = x = 5` need no parentheses", "`ls[i++]`, `x += 1` as an operand, and `--i >= 0` need none", "a parameter's default, a for header's `=`, and statements' `=` need none", "untyped defaults need no parentheses after a word, before an out type, or in a class member, but a decorator's `d(y = 1)` is an argument's error", "a class or interface body's members declare their parameters, decorated or not, but their bodies' calls and other calls named `constructor` don't", "a function literal's untyped defaults need no parentheses, as a declaration's"; the REPL's "an assignment as an argument is one error, not a panic" (`errors.cases`); in `fmt/fmt.cases`, "parentheses around an assignment as a value stay, as all parentheses do" |
| `unused-results` | "a call's unused non-Void result is an error"; testkit `classes` (a marked method) and `modules` (a marked imported function); "a dropped name, literal, or list literal is an unused value, and an object literal is new's result", "a dropped if passes unused to each branch: a non-Void call errs at the call", "a dropped when with a pure value in an arm: an unused value, at the arm", "a Void if/else and when need nothing", "a dropped when with or alternatives: one unused value per arm body, none for its patterns", "lowered operators and string templates as statements: one error each, at the operator", "an unresolved call is no unused result: one error per site", "a Void body's statements are checked through labeled blocks, constructors, and setters", "unused results name what was written: extensions, overloads, getters, apply, this", "lowered operators in a dropped if's branches and a for header: one error each", "a dropped tagged string is its tag's unused result", "an unused result is only an error: the code runs as written"; funtest `control-flow/bubble` (drops inside an `orelse`'s block run in order) |
| `may-ignore-result` | "core marks ListBuilder.removeLast and splice, and MapBuilder.remove, @mayIgnoreResult" (`builtins.cases`) and "std marks Queue.removeFirst @mayIgnoreResult" (`settle-std/collections.cases`), a marked method and function in `types.cases`, and testkit `classes` and `modules`; "a marked trailing-block call as a statement", "@mayIgnoreResult marks a short-form fun interface's apply, and only functions with results", "an override inherits @mayIgnoreResult, and can't remove it", "an override may add @mayIgnoreResult, and one marked method is enough", "a call through a marked fun interface may be dropped" |
| `underscore-drops` | "`_ = x` parses as an assignment to the name `_`, which settling makes a drop" (`parse/edge-cases.cases`); "`_ = x` drops x's value", "`_` is no name: reading it, declaring it, or compound assignment to it is an error", "`_ = e` is Void wherever it stands, in parentheses too"; the `names/core-shadows` funtest keeps a module's own `ignore`; "`ignore` isn't declared", "`_ = e` checks all of e: its type errors, undeclared names, and failures it doesn't handle", "`_ = e` drops only e's own value: what e drops inside is still checked", and, of a string template or a `?.` call, in "`_ = x` drops x's value" (`accepted_cases_validate_in_tmpl` checks its tmpl) |
| `void-is-no-value` | "`_ = v()` for a Void v is an error", "`_ = apply { 1 }` drops a generic value", "a block lambda's Void body where a value is wanted", "Void is never a value", "a loop with no exit never completes, so it may end a body that wants a value, but a loop that ends gives Void (t2425)" |
| `when-arm-commas` | "when arms separated by commas, with a trailing comma", "when alternatives joined by or: values, is types, mixed, and else", "or binds more loosely than any operator in a when arm's patterns", "when alternatives over lines, with or starting or ending a line", "or outside a when arm's patterns is an error, lifting as its left operand", "a bare or as a name is an error that suggests nym`or`, and lifts as the name", "a bare or as a name after an operator that needs an operand is the same error", "nym`or` is a name anywhere: arguments, parameters, members, lets, and after operators", "nym`or` names labels, properties, imports, class members, and declarations, where a bare or is the error", "else among a when arm's alternatives is an error, and lifts as else", "a case pattern as a when arm's alternative, before or after or", "a comma between when alternatives is an error that suggests or, and the arm parses", "a when arm's body ends at a comma, after return, throw, and yield too", "return, throw, or yield before a comma is an error", "a semicolon between when arms is an error, and both arms parse", "a trailing semicolon after the last when arm is an error", "a missing comma between when arms on one line, and after a close brace that ends a line", "a missing comma after a block body on the same line, before else or a pattern", "a missing comma before else or an is pattern", "a comma before a when arm's arrow doesn't parse", "a broken or between a when arm's alternatives expects an alternative after it, and the arm keeps those before it", "a given guard in a when arm is an error", "when arms outside a when body are an error", "an arm body that doesn't parse is an error alone, and the arms around it parse", "comments between when arms", "a when nested in an arm, and a when in a string hole"; in `parse/edge-cases.cases`, "`[a -> b, c -> d]` is two arrows"; in `settle/macros.cases`, "a trailing pattern with no arrow is a missing case value" and "else among a when arm's alternatives is one error, and the arm keeps its others", and "an arm with no alternatives is one error, and a comma before its arrow leaves it those before"; in `to_tmpl.rs`, `dropped_results_and_else_alternatives_translate`; in `settle/types.cases`, "a dropped when with or alternatives: one unused value per arm body, none for its patterns"; the existing "match" case, and `whenBlock`, `caseKeywordWhenCases`, and `whenCaseBreaks` (`ast/kotlin-build-tree-tests.cases`) and `whenBlock`, `whenCurlyIs`, and `caseInArrow` (`parse/kotlin-parse-tests.cases`), rewritten with commas and `or`; in `fmt/lists.cases`, "a `when` body's arms follow the list rules: a trailing comma puts one arm per line, a line break after the `{` and none puts them together", "`when` arms with block bodies follow the list rules too, `},` ending an arm", "comments between or after `when` arms keep its line breaks, as in lists", "a nested `when` over lines in an arm indents under its arm", "a `when` arm's alternatives stay on its line, and lines starting or ending with `or` indent under the arm", "`or` gets a space on each side", "nym`or` is a name to fmt: no spaces around it, and a line starting with it starts a statement", "a lone `when` arm, an empty `when`, a comment before the first arm, and a `when` as an argument follow the list rules too", and "a comment between a `when` arm's alternatives stays with them"; testkit and funtest programs keep their output |
| `one-expression-arms` | "a second arrow in a when arm needs parentheses", "several arrows in a when arm are one error", "an assignment as a when arm's body is an error, but not in a do block", "more assignments as when arm bodies are errors"; in `settle/macros.cases`, "an assignment arm written as a do block"; in `settle/types.cases`, "a when arm's assignment is one error, at a loop body's tail or mid-body, and a do block makes it a statement" |
| `no-empty-statements` | "two semicolons side by side: an extra `;` between statements, but not in for headers", "an extra semicolon before a first statement, after a last, or alone in a block", "a semicolon after a block statement ends it, and isn't extra", "an extra semicolon starting a code block, the prose before it kept, but none across blocks ending in one", "no extra semicolon error after a statement that doesn't parse, and a comment before an extra one stays", "comments around an extra semicolon group as they would without it", "two semicolons before metadata" (`module/metadata.cases`), and `blockOfNop`, `blockOfNopNop`, `generatedTest2`, `generatedTest3`, and `commentsDoNotCrossOverNopToOccupyResultPosition` (`ast/kotlin-build-tree-tests.cases`); in `fmt/`, "extra `;`s go: first in a block or module, or after another `;`", "an extra `;` with comments on its line goes, and the comments stay", and "extra `;`s go, and space between other `;`s stays as written"; in `to_tmpl.rs`, `an_empty_void_block_is_void` |

## Evidence

Temper `main` 9672d646 and the six showcase libraries, about 60,000
lines; details in [claude-study.md](claude-study.md).

- **R8:** 356 dropped non-`Void` results, none accidental: 300 handles
  and ids covered by 24 marks (4 in core and std, 18 in the libraries,
  2 in the testkit), and 56 deliberate drops for `_ =`. About 60 `_ =`
  edits, plus about 90 in the compiler's own test cases. Pure values:
  0. Dropped `if`/`when`: 2,211, all `Void` or `Never`, so 0 new
  errors.
- **R14:** 1 extra `;` in compiled code (std's JSON), none in the
  libraries, the testkit, the funtests, or the docs, apart from 9
  `;;`s in old release notes' block lambdas, kept as history.
- **R3:** 56 statements gain a `;` in compiled code: 21 block-final
  assignments (10 in `main`, 11 in Chromarite) and 35 statements
  ending in `}` (4 `let`s, 31 Argmas properties); 1 in the docs.
- **R12, R13:** 140 `when`s in compiled code have 775 arms (`else`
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
