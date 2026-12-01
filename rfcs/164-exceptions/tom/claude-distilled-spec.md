# Declared errors: distilled specification

By Claude Code (Claude Opus 5.5), 2026-11-30, for
[#164](https://github.com/temperlang/temper/issues/164). The rules the
`error-custom-kinds` branch implements, stated as they should have been
up front, with implementation details kept apart. Draft for Tom.

Each rule names its tests: settle cases in the compiler's
`crates/temper-frontend/tests/settle/errors.cases`, quoted by name, and
testkit programs (`crates/temper-be-testkit/programs/`) run on every
backend.

## Specification

### Errors

- **S1. Error types.** Each library's error types form a tree under its
  own sealed roots, which extend core's `Error`. Core's are under
  `CoreError`: `ParseError` (conversions), `MissingKey` (`Mapped.get`,
  `MapBuilder.remove`), `InvalidCodePoint`, `BrokenPromise`, and
  `BrokenGenerator`; they have no fields, so their messages never repeat
  the input, nor do std's errors' (`InvalidDate`, `InvalidIsoDate`, and
  JSON's syntax errors say what's wrong without the text). *Tests:*
  "error types: non-generic, sealed interfaces, one root each", "sealed
  error types", "core's error types: …" (`new ParseError().text` is "No
  member text in ParseError"); `declared-errors`; funtests `types/date`
  and `types/json-syntax-tree`.
- **S2. Every error has `message` and `cause`.** The default message is
  the type's name in lowercase words, then its public fields, not
  getters, as `(key: v, …)`, a nested error by its type's name and a
  list as `List`: `not found (key: y)`, `empty text`; a type's own
  `message` getter replaces it. The cause of an error thrown by a
  `throw` written in a handler is the error being handled (an error
  thrown by a function the handler calls has none). *Tests:* "an
  error's message: …", "a throw in a handler takes the error it handles
  as its cause"; `declared-errors` "Messages" and `host-declared-errors`
  "Cause" and "Own message" on every backend; `panic-causes` and
  `errors-interop`'s host code; `error-causes` (the interpreter and C#
  only; Rust's output doesn't build yet).

### Throwing

- **S3. Declaring.** A function's result may say `throws E`: an error
  type, a type parameter bound by `Error`, or `Never<…>` (can't fail).
  No one writes `throws Error` itself, std and tests included. A test
  throws what its body does, their join. *Tests:* "throws takes an
  error type or an error parameter", "no function may throw Error, the
  root" (std's `testing.cases`); `test-assert-panics` ("fails when its
  body throws a core error").
- **S4. What may fail.** `throw e` (of an `Error`), `await`, and calls of
  functions that throw. Each failing place's error must be the
  function's declared type or a subtype; otherwise it's handled or
  declared. *Tests:* "throw takes an error", "an error needs its type in
  the function's throws", "an export's error type must be exported
  too".

### Handling

- **S5. Handlers act on their declared types.** `x orelse y` gives `y`
  for any error `x` throws; `x catch (e) { … }` binds it, typed as the
  join of what `x` may throw. Errors of several libraries join to the
  set of their roots, an `Error` (whose members are only `message` and
  `cause`) that no function may throw, never to `Error` itself, so every
  handler checks specific roots, and none takes an `Error` of no known
  type. No handler catches a panic or a host's own exception, ever.
  *Tests:* "an error class, thrown, propagated, and handled", "a catch
  binding has its operand's error type, the join of several", "an error
  parameter solved two ways is their join", "a handler can't take Error
  itself"; the syntax cases "catch without a binding is an error: orelse
  is that"; `host-exceptions`, whose host exception passes a handler of
  one type, of several libraries', of a generic call's callback errors
  of several libraries (a panic too), of `ParseError` (Python's is a
  `ValueError`), and `orelse panic()`, as a failed cast and `%` by zero
  do.
- **S6. No generic handlers yet.** A handler whose operand may throw an
  error parameter is a compile error, one bound by a library's own error
  type too. *Tests:* "a handler can't take an error parameter yet"
  (`orelse`, `catch`, `do`, a join, a generic class, a generic call,
  `orelse panic()` and `orelse break`, a nested function literal, an
  `async` block, a generic method's own, a bounded one, and a generator
  body).

### Panics

- **S7. Bugs panic; data errors are declared.** Integer division by
  zero, a failing `as`, and an index out of bounds panic; `Float64`
  division follows IEEE 754. A panic passes every handler and ends the
  program or fails the test; `assertPanics` takes a block that can't
  throw. *Tests:* "a panic passes catch", "orelse panic() keeps the
  error as its cause"; `panics`, `panic-causes`, `test-assert-panics`,
  `test-panics`, `host-error-tests`, and `host-exceptions`' "Division by
  zero …", "A failed cast …", and "A remainder by zero …".

### Generic code

- **S8. Error parameters.** A type parameter after `throws` is bounded
  by `Error` and solved per call: `Never<Error>` from a callback that
  can't fail (so the call can't), the join of different arguments'
  errors. Core's callback methods and std regex's `replace` are generic
  this way. *Tests:* "an error parameter is bound by Error …", "error
  parameters solve to declared errors", "an error parameter solved two
  ways is their join", "core's functions that take callbacks fail as
  their callbacks do"; `error-params`, every core callback method among
  them, on every backend.

### Boundaries

- **S9. Promises and generators wrap what they deliver.** Each `await`
  of a broken promise throws a new `BrokenPromise` whose cause is what
  broke it. A generator body that may throw makes a `Generator<Y>`,
  whose `next()` throws a `BrokenGenerator` caused by the body's
  declared error (one that can't makes a `SafeGenerator<Y>`, whose
  `nextSafe()` can't fail, and whose literal fits where a function that
  makes a `Generator<Y>` is wanted); a panic or host exception passes
  unwrapped. *Tests:* "a generator may throw any error, …", "a generator
  that may throw is no SafeGenerator, …"; `run.cases`' "broken promises
  throw BrokenPromise …" and "each await of a broken promise throws a
  BrokenPromise of its own …" (the interpreter only: tmpl has no
  identity `==` of objects yet); funtest `control-flow/async`;
  `error-generators`; `host-exceptions`' "A generator's step", "A panic
  in a generator's step", and "An await"; `declared-errors`' async
  section (handlers around an `await` and with one in their block) and
  `error-jumps` (a `catch` whose body leaves its loop, and generator and
  `async` bodies that yield and await in and around handlers, nested,
  and in loops), on every backend. `error-async` is the Open `Promise<T, E>` design's
  pending spec, run nowhere.

## Implementation notes

- **Why S1's tree:** each root becomes a host exception class, so error
  types have single inheritance and no type parameters, as host
  exception classes need. Default message: the type's name in words plus
  its public fields.
- **Representation:** errors are a result type in tmpl
  (`TypeData::Result`), kept after two checkpoints against a hidden
  `Result` class.
- **Joins keep their roots:** the frontend's and tmpl's types have a
  join of several libraries' roots (`Join`), which a generic call's
  error parameter is solved to; targets write it as `Error` where a
  type goes, and handlers check each root.
- **Exception backends** (Python, Java, JS, C#, Lua): errors are host
  exceptions under each root's class; core's `Error` is the host's own
  type (`Exception`, `RuntimeException`, `Error`, any Lua value), with
  native `message` and `cause`; no marker types. Handlers ask tmpl's one
  helper what they catch (a type, or each root) and write the
  host's form (`except (A, B)`, a multi-catch, a `when` filter,
  `instanceof`, `temper.catch`'s list). Error parameters are erased
  from host signatures. Python's core errors also extend
  `ValueError`/`KeyError`. Traces are kept; conversions
  don't throw internally.
- **Rust and C++:** `Result<T, E>` / `Expected<T, E>`, with `Infallible`
  / `core::Never` for "can't fail" and "try" forms of core's callback
  methods.
- **Panics:** each runtime's own (Java `AssertionError`, Python a
  `BaseException`, C# `Panic`, plain `Error`s and strings on JS and Lua);
  division by zero is checked, never a host's exception.
- **Boundaries:** a generator literal wraps its body's declared errors
  in `BrokenGenerator`: the interpreter at the generator, the frontend
  for every target, as a `catch` around the body; no runtime wraps.
  Where generators are state machines (tmpl's, for Rust, C++, Java, and
  C#, whose iterators can't `yield` in a `catch`), each state records
  the handler it's in, as an exception table, and its code that may
  fail is in a handler of its own whose fallback goes to that
  handler's state, its jumps after, so no handler's body jumps.
- **Tests:** each target's own framework runs them, the interpreter
  too, natively, so no Temper code handles a test's errors.
- **Handlers:** one whose body can't run is dropped by a shared lowering.

## Alternatives

- **Keep `Bubble`, demoted** to an ordinary core error with no detail:
  existing code keeps working and the special cases still go. Not
  proposed: it keeps a detail-free error anyone can throw.
- **Generic handlers catching any error:** hosts that erase `E` would
  swallow host exceptions there only. Rejected for S6; see
  [claude-generic-handlers.md](claude-generic-handlers.md).

## Open

- **Generic handlers,** through a reified "is this an `E`?" check
  ([RFC 670](../../670-type-associated-operators/tom/claude-error-checks.md)),
  backward compatibly.
- **`Promise<T, E>` and `Generator<Y, E>`,** which need default type
  arguments: compatible if the defaults are today's errors and `E` is
  never inferred where it isn't written.
- `rethrows` as sugar for passing on a callback's error.
- `try` as a required propagation marker (today `try x` is `x`).
