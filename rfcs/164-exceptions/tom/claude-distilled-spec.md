# Declared errors: distilled specification

By Claude Code (Claude Opus 5.5), 2026-11-30, refreshed 2026-12-04, for
[#164](https://github.com/temperlang/temper/issues/164). The rules the
temper repo's `error-custom-kinds` branch implements today, stated as
they should have been up front, with implementation details kept apart.
It's a complete proposal against Temper's `main`: every change the
branch makes is a rule here. Draft for Tom. See also
[claude-options-comparison.md](claude-options-comparison.md).

Each rule names its tests: settle cases in the compiler's
`crates/temper-frontend/tests/settle/` (`errors.cases` unless another
file is named), `settle-std/`, and `settle-try/`, quoted by name, testkit programs
(`crates/temper-be-testkit/programs/`) run on every backend, and the
CLI's tests (`crates/tempest/tests/cli.rs`).

## Specification

### Errors

- **S1. Error types.** Each library's error types form a tree under its
  own sealed roots, which extend core's `Error`. A class extends a root
  or a sealed interface under one, never `Error` itself, and an error
  type has no type parameters and extends one error type, of its own
  library. Core's are under `CoreError`: `ParseError` (conversions),
  `MissingKey` (`Mapped.get`, `MapBuilder.remove`), `InvalidCodePoint`,
  `BrokenPromise`, and `BrokenGenerator`. *Tests:* "error types:
  non-generic, sealed interfaces, one root each", "sealed error types",
  "core's error types: MissingKey under CoreError, joined with others'
  by their roots", "an export's error type must be exported too";
  `declared-errors`.
- **S2. Every error has `message` and `cause`.** The default message is
  the type's name in lowercase words, then its public fields, not
  getters, as `(key: v, …)`, a nested error by its run-time type's
  name (where a field's type is one of the library's error interfaces,
  a root or sealed one) and a list as `List`: `not found (key: y)`,
  `empty text`; a type's own `message`, a `String` field or getter,
  replaces it. `message` is nothing else, and no error type declares
  `cause`, which only `throw new` sets. `throw new
  E(…)` written in a handler takes the handled error as its cause;
  throwing an error that already exists never changes its cause (the
  one being handled, one thrown before, or one made elsewhere), nor
  where it was first thrown, and an
  error thrown by a function the handler calls has its own. Every
  target decides it statically, from the `throw`'s operand. One nothing
  handles ends the run saying its message, where it was thrown, and its
  causes. *Tests:* "an error's message is a String, and its cause is
  the runtime's", "an error's message: its type's words and public
  fields, or its own", "throw new in a handler takes the error it
  handles as its cause; a thrown error keeps its own", "an uncaught
  error says its message, where it was thrown, and its causes";
  `declared-errors` "Messages", `host-declared-errors` "Cause" and "Own
  message", `panic-causes` (with "Uncaught error rethrown"),
  `errors-interop`, `error-causes` "Causes";
  the CLI's stack-trace tests (`js_stack_traces_point_at_temper`,
  `cpp_stack_traces`, `lua_stack_traces`, `rust_uncaught_errors`,
  `csharp_stack_traces`).
- **S3. Core's and std's errors don't echo input.** They have no
  fields, and their messages say what's wrong without the text, which
  may be large or secret: `invalid Int32`, `invalid date`, a JSON syntax
  error's `Expected JSON value`. std's are under their own roots
  (`TemporalError`: `InvalidDate`, `InvalidIsoDate`; `JsonError`:
  `JsonSyntaxError`, `JsonShapeError`). *Tests:* `run.cases`'
  "conversions throw ParseError, saying what they wanted, not the
  input" and "core's errors have no fields, and say what's wrong
  without the input"; `settle-std/json.cases`' "Date.decodeFromJson's
  shape error has the InvalidIsoDate as its cause"; funtests
  `types/date` and `types/json-syntax-tree`.

### Throwing

- **S4. Declaring: one type per `throws`.** A function's result may say
  `throws E`, where `E` is one error type, a type parameter bound by
  `Error`, or `Never<…>` (can't fail). No code writes `throws Error`,
  std and tests included, and none throws a join of several libraries'
  errors. A test throws what its body does, their join, which fails the
  test. Three patterns cover what a second type would:
  - **Same-library root:** a function failing several ways declares
    the root or sealed interface over them (`throws SignError` for
    `BadSign` and `EmptyText`), and callers narrow with `when (e)`
    (`sealed-whens`).
  - **Compose at the call site:** a caller of two libraries handles
    both where the calls are, `catch (e)` binding their join, and
    narrows by root.
  - **Wrap with a cause:** catch the other library's error and throw
    one of your own, which takes it as its cause: `lookup(name) orelse
    throw new LookupFailed(name)`.

  *Tests:* "throws takes an error type or an error parameter", "an
  error parameter solved two ways is their join" (the "Cannot throw
  errors of several libraries" cases), `settle-std/testing.cases`' "no
  function may throw Error, the root"; `errors-interop`;
  `test-assert-panics`.
- **S5. What may fail, marked `try`.** `throw e` (of an `Error`), `await`, and calls
  of functions that throw, each argument's call too (`h(g(x))` is two
  failing places). Each failing place's error must be the function's
  declared type or a subtype; otherwise it's handled or declared.
  Nothing is folded first: a call of constants that may fail is a
  failing place, and so is one in a branch a constant condition rules
  out. `throw x` always evaluates `x`, even where no handler reads the
  error. *Tests:* "throw takes an error", "an error needs its
  type in the function's throws", "errors are values", "a branch a
  constant condition rules out still has its errors checked";
  `error-jumps` and `panic-causes` "Panic in orelse whose body throws
  and jumps".

  Each failing place but `throw` whose error propagates out of its
  function, not handled by an `orelse` or `catch` around it, is marked
  `try`, written before it or before an expression holding it, in the
  same function: `let n = try s.toInt32();`, and `try a(x) + b(y)`
  marks both calls. Every library holds to it, core and std too.

  `try do { … }` marks a whole block, nested `if`, `while`, `for`, and
  `do` blocks included: they run at once, as part of the statement,
  even though macros see them as block lambdas. No `try` reaches into a
  function literal passed to a call, which may run later, or into a
  nested function: each marks its own.

  As in Swift, `try` can't follow a binary operator: `try x + f()`, not
  `x + try f()`. Unlike Swift, it binds tighter than assignment:
  `x = try f()`, and `try m[k] -= 1` is an error, written
  `m[k] = try m[k] - 1` or `try do { m[k] -= 1; }`. Swift's `try`
  covers everything to its right, so `try x = f() orelse g()` would
  cover `g()` too, and a handler's own failure would propagate
  unmarked; when in doubt, leave it out.

  A `try` over nothing that propagates is accepted silently (an IDE may
  hint later), for library evolution: removing `throws` from a function
  that no longer fails should be compatible, so its callers' `try`s
  mustn't become errors. Swift only warns here, and Temper has errors
  or nothing, no warnings. A `try` right before `orelse` or `catch` is
  still an error (S16): that's useless whatever the callee. *Tests:*
  `settle-try/require-try.cases` (all of it); the compiler's `try_is_required` (a library and std, as
  it imports it) and `assert_sees_through_try` (`assert(try a == b)`
  keeps assert's message).

### Handling

- **S6. Handlers check their declared types; joins keep their roots.**
  `x orelse y` gives `y` for any error `x` throws; `x catch (e) { … }`
  binds it, typed as the join of what `x` may throw. Errors of several
  libraries join to the set of their roots: an `Error` whose members
  are only `message` and `cause`, which `when (e)` narrows by root, and
  which a handler checks root by root. No handler takes `Error` of no
  known type, and **no handler ever catches a panic or a host's own
  exception**, on any backend. `catch` without a binding is an error
  that points to `orelse`. *Tests:* "an error class, thrown, propagated,
  and handled", "a catch binding has its operand's error type, the join
  of several", "a handler can't take Error itself", "catch needs
  something to handle"; `host-exceptions` "Specific handler", and
  `host-error-tests`, whose host exception passes a handler of
  `ParseError` (Python's is a `ValueError`) and `orelse panic()`, a
  handler of several libraries', and a generic call's handler of
  several libraries (as a panic does, `host-errors`' "division by zero
  in a generic call").
- **S7. No generic handlers yet.** A handler whose operand may throw an
  error parameter is a compile error, bound or not; generic code
  declares `throws E` and lets it pass. *Tests:* "a handler can't take
  an error parameter yet" (`orelse`, `catch`, `do`, a join, a generic
  class, a generic call, `orelse panic()` and `orelse break`, a nested
  function literal, an `async` block, a generic method's own, a bounded
  one, and a generator body).
- **S8. Handlers work across jumps and pauses, on every backend.** An
  `orelse` or `catch` whose operand or block yields or awaits, nested,
  in a loop, or around a `break`, and a `catch` whose block leaves its
  loop, translate everywhere. *Tests:* `error-jumps`; `declared-errors`
  "Handlers as statements, and in async blocks"; `run.cases`' "yield in
  nested orelse".

### Jumps and typing

- **S9. `return`, `break`, and `continue` are expressions** of type
  `Never`, as `panic()` is, so they fit wherever a value goes: `let n =
  parse(s) orelse return null;`, `?? continue`, `orelse break`. A
  `return`'s operand runs to the end of its statement or bracket, and a
  comma can't follow it, so a `return` that isn't an argument list's
  last needs parentheses: `f((y ?? return 0), 1)`. *Tests:*
  `types.cases`' "return, break, and continue as values, typed Never"
  and "a comma after a return's operand is an error, and the rest still
  settles and runs"; `run.cases`' "jumps out of expressions, orelse and
  for … of bodies" and "?? and ?. evaluate their subject once"; the
  parser's "a comma after a return, throw, or yield's operand ends it,
  an error"; testkit `jump-values`.
- **S10. Typing uses types, never values.** A nullable value is taken
  where a non-null one is wanted only once flow narrows it (a null
  check, `??`, an early exit, or a call that never returns, as
  `test.fail`), even where it holds a constant: `take(c)` for `let c:
  String? = "q"` is an error. `is` and `as` checks and a generic call's
  type arguments are judged by static types alone, so `s is Int` for
  `let s: AnyValue = "a"` judges an `AnyValue`. *Tests:* `flow.cases`'
  "nullable locals stay nullable until narrowed" and "a nullable
  constant stays nullable until narrowed"; `class-types.cases`' "is and
  as checks, as Kotlin Temper reports them"; `types.cases`' "generic
  calls solved per call, as Kotlin Temper reports them";
  `settle-std/testing.cases`' "a local's null check that leaves through
  Test.fail narrows it".

### Panics

- **S11. Bugs panic; data errors are declared.** Integer division by
  zero, a failing `as`, and an index out of bounds panic; `Float64`
  division follows IEEE 754. A panic passes every handler and ends the
  program or fails the test; `orelse panic()` keeps the error as the
  panic's cause; `assertPanics` takes a block that can't throw, so
  anything leaving it, a host's exception too, is a panic. Code with a
  compile error panics where it runs. *Tests:* "a panic passes catch",
  "orelse panic() keeps the error as its cause", `run.cases`' "integer
  division by zero panics; Float64's gives IEEE 754's results",
  `names.cases`' "an error panics where it runs, which orelse doesn't
  catch", `settle-std/testing.cases`' "assertPanics' block can't throw
  an error"; `panics`, `panic-causes`, `test-assert-panics`,
  `test-panics`, `host-error-tests`, and `host-errors`, whose tests
  "division by zero", "remainder by zero", and "failed cast" pin each
  runtime's message (Rust's in its own words).

### Tests and tools

- **S12. Tests fail for what they and their async work do.**
  `test.fail(message)` records its message and ends the test as a
  failure, which no handler catches; its result is `Never`, and
  `assertHard` fails the same way. `assertPanics(message) { … }` fails
  the test, saying "expected a panic" or `message`, unless its block
  panics, and lets it go on. A test ends only once the async work it
  started has run as far as it can, so an `assert`, a `fail`, or a
  panic in an `async` block fails the test that started it. A test that
  panics fails alone, with the panic's message, and the others still
  run, on every backend and the interpreter. *Tests:*
  `settle-std/testing.cases`' "Test.fail records its message and ends
  the test, past any orelse" and "a method whose result is Never<T>
  ends its path, as panic() does"; `repl/specials.cases`' "a test that
  panics fails alone, saying why, and the others still run"; testkit
  `test-fails`, `test-async`, `test-panics`, and `test-assert-panics`.
- **S13. Failures point at Temper source.** An uncaught panic or error,
  and a failed test's trace, name the `.temper` or `.temper.md` file
  and line: JavaScript through source maps (`--enable-source-maps`), C++
  and C# through `#line`; C++ and Lua programs print a stack trace for
  an uncaught panic. Generated JavaScript tests run with Node's own
  runner, `node:test` (Node 22 or later), not Mocha. *Tests:* the CLI's
  `js_stack_traces_point_at_temper`, `cpp_stack_traces`,
  `csharp_stack_traces`, and `lua_stack_traces`.

### Generic code

- **S14. Error parameters.** A type parameter after `throws` is bound
  by `Error` and solved per call: `Never<Error>` from a callback that
  can't fail (so the call can't), the join of different arguments'
  errors. Core's callback methods (`Listed`'s and `Mapped`'s as
  extensions, since an interface's overridable methods can't be
  generic) and std regex's `replace` are generic this way. *Tests:* "an
  error parameter is bound by Error where it follows throws", "error
  parameters solve to declared errors", "an error parameter solved two
  ways is their join", "core's functions that take callbacks fail as
  their callbacks do", `types.cases`' "error parameters solved per
  call", `settle-std/regex.cases`' "replace passes on what its callback
  throws, and can't fail where its callback can't"; `error-params`, on
  every backend.

### Boundaries

- **S15. Promises and generators wrap what they deliver.** Each `await`
  of a broken promise throws a new `BrokenPromise` whose cause is what
  broke it (the `BrokenPromise` `breakPromise()` made, or the host's
  error). A generator body that may throw makes a `Generator<Y>`, whose
  `next()` throws a `BrokenGenerator` caused by the body's declared
  error, after which the generator is done; one that can't makes a
  `SafeGenerator<Y>`, whose `nextSafe()` can't fail, and whose literal
  fits where a function that makes a `Generator<Y>` is wanted. A panic
  or host exception passes unwrapped. *Tests:* "a generator may throw
  any error, which next passes on as a BrokenGenerator's cause", "a
  generator that may throw is no SafeGenerator, next needs handling,
  nextSafe not, and a body may not throw Error"; `run.cases`' "broken
  promises throw BrokenPromise, caught with orelse or catch" and "each
  await of a broken promise throws a BrokenPromise of its own, caused by
  the one that broke it" (the interpreter only: tmpl has no identity
  `==` of objects yet); funtest `control-flow/async`;
  `error-generators`; `host-error-tests`' and `host-errors`' "generator
  step" (a host's exception, and a panic), and `host-exceptions`' "An
  await". `error-async` is the open
  `Promise<T, E>` design's pending spec, run nowhere.

### Removed

- **S16. No `Bubble`.** `Bubble`, `bubble()`, and `throws Bubble` are
  undeclared names, each saying how to migrate (an error type, `null`,
  or `panic()`). `try` (S5) and `catch` are reserved.
  `try` binds tighter than `orelse` and `catch`, so one that is their
  left operand, as `try f() orelse 0`, covers nothing that propagates:
  an error in every library, decided from syntax, so a callee's errors
  never change it (`try (f() orelse g())` covers the fallback).
  *Tests:* "Bubble and bubble() are gone, with a message on how to
  migrate"; "a try right before orelse or catch covers nothing that
  propagates".

## Implementation notes

- **Why S1's tree:** each root becomes a host exception class, so error
  types have single inheritance and no type parameters, as host
  exception classes need. Core's error types live in core's literate
  `errors.temper.md`.
- **Representation:** errors are a result type in tmpl
  (`TypeData::Result`). Joins are `TypeData::Join`, the sorted set of
  roots, in the frontend and tmpl; targets write one as `Error` where a
  type goes. A handler is `Handled::Type` (one type) or
  `Handled::Roots` (each root of a join); there's no catch-all.
- **Exception backends** (Python, Java, JS, C#, Lua): errors are host
  exceptions under each root's class; core's `Error` is the host's own
  type (`Exception`, `RuntimeException`, `Error`, any Lua value), with
  native `message` and `cause`; no marker types for errors or panics.
  Handlers ask tmpl's one helper what they catch and write the host's
  form (`except (A, B)`, a multi-catch, a `when` filter, `instanceof`,
  `temper.catch`'s list). Error parameters are erased from host
  signatures. Python's core errors also extend `ValueError`/`KeyError`.
  Traces are kept; conversions check their input rather than catching
  the host's exception.
- **Rust and C++:** `Result<T, E>` / `Expected<T, E>`, with
  `Infallible` / `core::Never` for "can't fail" and "try" forms of
  core's callback methods (`try_map`, `List::tryMap`), extensions
  included.
- **Panics:** each runtime's own (Java `AssertionError`, Python a
  `BaseException`, C# `Panic`, plain `Error`s and strings on JS and Lua,
  Rust's panic); division by zero is checked by the runtime, never a
  host's exception.
- **Generators:** the frontend wraps a failing generator body in a
  `catch` that throws `BrokenGenerator` with the caught error as cause,
  for every target; no runtime wraps. Where generators are tmpl state
  machines (Rust, C++, Java, and now C#), each state records the
  handler it's in, as an exception table; a protected state's code but
  its trailing jumps is in a handler whose fallback goes to the
  handler's state, so no handler body jumps on any target.
- **Tests:** each target's own framework runs them, the interpreter
  too, natively, so no Temper code handles a test's errors.
- **Causes:** tmpl's `Throw` has a cause only where its value is a
  `New` (validated, F8), so no runtime decides whether an error "has
  one yet": each `withCause` is a plain set.
- **Rethrowing:** C# writes `throw;` for its `catch` clause's own error
  and `throw Core.Rethrow(e);` (`ExceptionDispatchInfo`) for another
  existing one, as `throw e;` would reset its stack trace.
- **Handlers that can't fail** are their bodies (`dead-handlers.tmpl`,
  `dead_handlers.rs`), and code where nothing fails has no try forms
  (each backend's `no_try_forms_where_nothing_fails`).
- **Size and speed:** compiler binary +5.7% and std build time +5–6%
  against main (CI's pr-stats, 2026-11-30). Generated core and std for
  all seven backends (a one-file library using std/json, 2026-12-02):
  +4.4% (Lua) to +17.7% (C++), +10.2% in all, against main; against the
  base shared with option 0 (main plus the common ground: S9, S10, S12,
  S13, and S11's index panics), −0.3% (Python) to +9.3% (C++), +4.0% in
  all. Per backend in
  [claude-options-comparison.md](claude-options-comparison.md). C++'s
  and Rust's try forms and C#'s filters are the first places to look
  for savings.

## Alternatives

- **Keep `Bubble`, demoted** to an ordinary core error with no detail:
  existing code keeps working and the special cases still go. Not
  proposed: it keeps a detail-free error anyone can throw.
- **Generic handlers catching any error:** hosts that erase `E` would
  swallow host exceptions there only. Rejected for S7; see
  [claude-generic-handlers.md](claude-generic-handlers.md).
- **A catch-all join** (several libraries' errors joining to `Error`,
  caught by any handler): simpler, but it caught host exceptions and,
  on JS and Lua, panics. Replaced by joins that keep their roots.
- **Several types per `throws`:** a union in signatures. Not needed
  given S4's three patterns, and it would make host signatures and
  Rust's and C++'s result types wider.
- **No failures at all,** only nullables and panics: simpler, but a
  caller learns why something failed only from each library's own
  result types.

## Open

- **Generic handlers,** through a reified "is this an `E`?" check
  ([RFC 670](../../670-type-associated-operators/tom/claude-error-checks.md)),
  backward compatibly.
- **`Promise<T, E>` and `Generator<Y, E>`,** which need default type
  arguments: compatible if the defaults are today's errors and `E` is
  never inferred where it isn't written.
- **`error case`** declarations (parsed, reported as not supported).
- **Mapping core's errors to hosts' standard ones** beyond Python's
  (Java's `NoSuchElementException`, C#'s `KeyNotFoundException` for
  `MissingKey`).
- `rethrows` as sugar for passing on a callback's error.
- **`try`'s spelling.** Required `try` (S5) is the rule; its spelling
  may still change (Mike is considering syntax). It's one word in the
  compiler's syntax and builtins, so a rename is mechanical.
- **Future work: `try` through non-escaping lambdas.** A callee's
  promise not to keep a lambda ([RFC 693](../../693-escaping-fns/),
  escaping functions; like Kotlin's inline lambdas, which allow
  non-local `return`) could later let `try` and propagation reach into
  lambdas it doesn't keep, once fun interfaces can carry an error type
  (`E`).
- std regex's `RegexNode.replace` as a generic extension, so its
  callbacks may fail too.
- **Explicit causes,** compatible to add later: `new E(…) from x` sets
  the new error's cause to `x` (an `Error?`), anywhere an error is made,
  helpers included; an explicit `from` wins over the implicit rule, and
  `from null` suppresses the handled error as cause. `from` after a
  `new …(…)` isn't valid today, `cause` stays reserved, and backends
  already set causes at construction. Until then, an error a helper
  makes and a handler throws (`orelse throw configErrorOf(e)`) gets no
  cause, by the static rule. Removing implicit causes later would not
  be compatible, since hosts see causes (`getCause()`,
  `InnerException`, `__cause__`).
- **Converting failures by convention** (Mike's idea, as Rust's `?`
  with `From`): a function declared `throws F` that calls one throwing
  `E` would apply a conventional static on `F` (`F.from(e)`; interfaces
  may have statics) instead of an explicit `orelse throw new F(…)`.
  Compatible to add later, since it only makes legal what's an error
  today. Deferred: of 14 conversions in the six libraries, core, and
  std, 9 add context no factory could infer, and an implicit conversion
  would hide where a call's error type changes
  ([analysis](claude-failure-conversion.md)).
