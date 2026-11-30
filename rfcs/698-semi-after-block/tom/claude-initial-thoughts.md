# Semicolons after blocks, more like Rust: initial thoughts

By Claude Code (Claude Opus 5.5), 2026-11-30, for
[#698](https://github.com/temperlang/temper/issues/698). Suggestions
only; nothing here is decided.

## What Rust does

- **Expressions and statements:** a block's last expression, without
  `;`, is the block's value; `;` turns an expression into a statement
  whose value is dropped.
- **Block-like expressions** (`if`, `match`, `loop`, `while`, `for`,
  `{ }`, `unsafe { }`) used as statements need no `;`, but must then
  have type `()` unless they're the block's last expression.
- **Everything else needs `;`** as a statement, even when it ends in
  `}`: `let x = S { a: 1 };`, `xs.for_each(|x| { … });`,
  `let y = if c { 1 } else { 2 };`.

## What Temper does today

- **`;` separates statements;** after the `lambda-semisemi` change,
  two statements side by side are an error, except after a `}`.
- **Automatic semicolon insertion** (syntax.md) adds `;` after a `}`
  that ends a line (unless an operator or close bracket follows), and
  before a `{` that starts a line (unless an operator or open bracket
  precedes).
- **A trailing `;` drops the value,** as in Rust: "An expression followed
  by a semicolon is not implicitly the result of the containing block".
- **Control flow is calls with trailing blocks:** `if (c) { … } else
  { … }`, `for`, `while`, and user functions like `xs.forEach { … }`
  share one syntax. So Rust's "block-like expression" has no keyword
  list here; the nearest notion is "an expression ending in a trailing
  block".

## Where they differ

| Code | Rust | Temper today |
|---|---|---|
| `if (c) { a() }` then `b()` | no `;` needed | no `;` needed (`}` ends a line) |
| `let x = if (c) { 1 } else { 2 }` then `b()` | `;` required | `;` inserted |
| `let o = { a: 1 }` then `b()` (object literal) | `;` required | `;` inserted |
| `xs.forEach { x => f(x) }` then `b()` | `;` required (a call) | `;` inserted |
| `if (c) { a() } b()` on one line | no `;` needed | allowed (after a `}`) |
| `{ … }` that isn't a block's last, with a value | must be `()` | value dropped silently |

## Options

1. **Rust's rule, by shape:** `;` may be left out only after a statement
   that *is* a trailing-block call or block (`if`, `when`, loops,
   `do { }`, `xs.forEach { }`), not after a `let`, an assignment, a
   `return`, or an expression that merely ends in a `}` (an object
   literal, `let x = if …`). Simple to state; needs `;` after
   `let x = if (c) { 1 } else { 2 }`.
2. **Rust's value rule too:** a block-like statement that isn't last and
   has a non-`Void` value is an error unless it ends in `;`, so values
   aren't dropped silently.
3. **Keep insertion, narrowed:** insert `;` after a line-ending `}` only
   for block-like statements, so the other cases need an explicit `;`.
4. **Status quo:** keep today's rules; the `lambda-semisemi` change
   already made side-by-side statements an error.

## Questions

- **What counts as block-like:** any expression ending in a trailing
  block, or only statements whose head is such a call? `f(x) { … }.g()`
  ends in a call, not a block.
- **Insertion:** does option 1 replace automatic insertion entirely
  (simpler) or coexist with it?
- **Values:** should dropping a non-`Void` value need an explicit `;` or
  `ignore(…)` (Temper has `ignore`)?
- **Migration:** a census of `let … = if …` and object literals followed
  by a statement without `;` in core, std, and the showcase libraries.
- **`temper fmt`:** its block rule (one statement per line) is unaffected;
  it could add missing `;`s only if they never change meaning.

## Suggestion

Census first, then option 1 with option 2's value check: the rule reads
like Rust's, values are never dropped by accident, and insertion can
likely go. If the census shows `let x = if …` without `;` is common,
keep insertion for line-ending `}` of block-like statements only
(option 3).
