# Statements, semicolons, and unused values: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-04, for
[#698](https://github.com/temperlang/temper/issues/698). Suggestions
only; a draft for Tom. It's complete against Temper's `main`.

- **Part 1** is what the `lambda-semisemi` branch (PR #701) implements.
- **Part 2** is checked results, with Tom's decisions of 2026-12-04.

Checked results stay in this spec as its value rule, not as a
companion spec. They're what makes option 2 (no silently dropped block
values) hold, and the two parts share one idea: what counts as a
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
  break, whether or not one is inserted. *Tests:* "no semicolon needed
  after a block's close", "no semicolon needed after an object
  literal's close", the two "…in a quote" cases, and "no error where the
  next line continues the expression".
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
- **R5. Prose doesn't end a statement.** In `.temper.md`, the prose
  between code blocks (fenced, indented, or in list items) doesn't end
  a statement, so the last statement before it needs its `;`. *Tests:*
  "missing semicolon across code blocks", "…across fenced code blocks",
  "…across list item code blocks" (markdown).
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
  callee is `@ignoredResult` (R12) or the call is written `_ = …` (R13):
  "The result of f is unused; use it or write `_ = …`". The error adds
  "f's author can mark it `@ignoredResult`" when f is a declaration.
  Operators, `as` and `is`, indexing, `new`, and object literals all
  count as calls. *Tests:* "a call's unused non-Void result is an
  error" *(from option 0)*. Testkit: `classes` (a marked method) and
  `modules` (a marked imported function).
- **R9. Assignments and declarations are statements.** `x = e`, `x += e`,
  `++x`, `let`, `var`, and loops are never errors when dropped, even
  though an assignment's value is the assigned value. *Tests:* *(new)*
  "if (c) { x = 1 } else { x = 2 } as a statement is fine".
- **R10. Pure values have no effect.** A dropped name, literal (list
  literals included), or member read that isn't a call is an error:
  "This has no effect". *Tests:* *(new)* "a dropped name, literal, or
  list literal has no effect". Option 0 skipped these silently.
- **R11. `if` and `when` pass "unused" down (option 2).** A dropped
  `if`/`else` or `when` is a statement. Its own value is never an
  error, and each branch's last expression is dropped and checked by
  R8 to R10. When the branches are written as `Void`, it needs nothing,
  and any error points at the value inside the branch. `if` and `when`
  are never `@ignoredResult`. The same goes for a nested block's or a
  `do { }`'s last expression. *Tests:* *(new)* "a dropped if passes
  unused to each branch: a non-Void call errs at the call", "a dropped
  when with a pure value in an arm: has no effect, at the arm", "a Void
  if/else and when need nothing".
- **R12. `@ignoredResult`.** It marks a function or method whose callers
  may drop its result: a handle, an id, the builder itself, or what a
  `remove` removed. The declaration a call resolves to decides. A call
  to a marked callee may stand as a statement, including a
  trailing-block call written as a block (`builder.section { … }` with
  no `;` or `_ =`). Core marks `ListBuilder.removeLast`,
  `ListBuilder.splice`, and `MapBuilder.remove`; std marks
  `Queue.removeFirst`. *Tests:* *(from option 0)* the marked core and
  std members in `builtins.cases`, a marked method and function in
  `types.cases`, and testkit `classes` and `modules`. *(new)* "a marked
  trailing-block call as a statement".
- **R13. `_ = e` drops a value.** It's the one drop form, and only a
  statement: it evaluates `e` and keeps nothing. `_` is reserved:
  reading it, declaring it (`let _`, a parameter `_`), or compound
  assignment to it (`_ += 1`) is an error. Generated code is the same
  as for a dropped `Void` call. *Tests:* "`_ = x` parses as an
  assignment to the name `_`, which settling makes a drop"
  (`parse/edge-cases.cases`), "`_ = x` drops x's value" and "`_` is no
  name: reading it or declaring it is an error" *(from option 0)*.
- **R14. `ignore` is gone.** Core no longer declares `ignore`, so a
  library may declare its own, as two test programs do. *Tests:* the
  `names/core-shadows` funtest keeps a module's own `ignore`, and
  "`ignore` isn't declared" *(new)*.

## Options 1 and 3: by-shape `;` (not recommended yet)

Rust's by-shape rule would add one rule. A `}` at a line's end would end
a statement without `;` only after a block-like statement: a
declaration, an `if`/`when`/loop/`do`, or a trailing-block call. A
`let`, an assignment, a `return`, or an expression that merely ends in
`}` would need `;`.

**Suggestion: leave it out for now.** R8 to R11 already stop values
from being dropped silently, which was Rust's reason for the rule, so
option 1 would buy only uniformity. It costs 35 edits, 31 of them one
Argmas pattern (`= doPure { … }` properties); the rest of the corpus
already writes `};`. Under option 1, `temper fmt` could add the missing
`;`s, since they never change meaning.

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
  - Swift has `_ = f()` with `@discardableResult`, and warns by
    default: the closest model to this spec.
  - Go has `_ = f()`.
  - C# 7 has the `_ = f();` discard.
  - Rust has `let _ = x;`, and `_ = x;` since 1.59, with opt-in
    `#[must_use]`.
  - Kotlin's opt-in return-value checker pairs with
    `@IgnorableReturnValue`. I couldn't check from here how it spells
    a discard.

## Evidence

Corpus: Temper `main` 9672d646 (core, std, funtests, testkit, and docs
examples) and the six showcase libraries' `main` branches, about 60,000
lines. Details and method are in [claude-study.md](claude-study.md).

- **Checked results (R8):** 356 dropped non-Void call results.
  - 300 are handles or ids from builder-like APIs, which 24
    `@ignoredResult` marks cover: 4 in core and std, 18 in the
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
- **Options 1 and 3:** 35 `;`s (31 in one Argmas pattern, 1 in std
  JSON, 1 in std testing, 2 in funtests).

## Open questions for Tom

1. **Overrides:** must an override repeat `@ignoredResult`, as option 0
   requires, or inherit it? Kotlin forbids weakening it.
2. **Function values:** a call through a fun interface value has no
   declaration to mark. Should the fun interface's method carry the
   mark?
3. **`_ = e` where `e` is `Void`, or a name:** allow both, so `_ = x`
   can mark a local as used? Or make the `Void` case an error ("nothing
   to drop")? I suggest allowing both: one rule, no special cases.
4. **`_` as a parameter name** (`{ _ => … }`): it's reserved now, which
   leaves unused parameters with real names. Allow `_` as a parameter
   that binds nothing?
5. **Options 1 and 3:** leave them out, as suggested, or take Rust's
   rule for the 35 edits?
6. **Messages:** "The result of f is unused; use it or write `_ = …`"
   and "This has no effect" are the wording proposed here.
