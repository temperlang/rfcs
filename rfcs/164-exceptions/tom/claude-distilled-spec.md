# Declared errors: distilled specification

By Claude Code (Claude Opus 5.5), 2026-11-27, for
[#164](https://github.com/temperlang/temper/issues/164). The rules the
`error-custom-kinds` branch implements, stated as they should have been
up front, with implementation details kept apart. Draft for Tom; names
("failure" vs "error") follow the planned rename to "error".

## Specification

### Errors

- **S1. Error types.** Each library's error types form a tree under its
  own sealed roots, which extend core's `Error`. Core's are under
  `CoreError`: `ParseError` (conversions), `MissingKey` (`Mapped.get`,
  `MapBuilder.remove`), `InvalidCodePoint`, `BrokenPromise` (`await`), and
  `BrokenGenerator` (a generator's `next()`). Core's errors have no
  fields: each message says what's wrong without repeating the input,
  which may be large or secret (`invalid Int32`, `missing key`).
- **S2. Every error has** `message: String` and `cause: Error?`.

### Throwing

- **S3. Declaring.** A function's result may say `throws E`, where `E`
  is an error type, a type parameter bound by `Error`, or `Never<…>`
  (can't fail). Only tests and std may write `throws Error` itself; an error nothing handles fails its test, with
  its message and causes.
- **S4. `throw e`** throws `e`, which must be an `Error`.
- **S5. What may fail:** `throw`, `await`, and calls of functions that
  throw. Each failing place's error type must be the function's declared
  one or a subtype; otherwise it's an error to handle or declare.
  Converting one error to another is only explicit, by `throw` in a
  handler.

### Handling

- **S6. `x orelse y`** handles any error `x` throws, giving `y`.
- **S7. `x catch (e) { … }`** binds the error, typed as the join of what
  `x` may throw, so a `when (e)` over a sealed root needs no `else`.
  There's no `catch` without a binding: `orelse` is that.
- **S8. Errors of several libraries** join to core's `Error`, which only
  a handler takes.

### Panics

- **S9. Bugs panic, data errors are declared.** A condition that
  depends on data is a declared error; a program bug that's cheap to
  check panics: integer division by zero, failing `as`, index out of
  bounds. `Float64` division follows IEEE 754.
- **S10. Panics pass every handler** and end the program, or fail the
  test.

### Generic code

- **S11. Error parameters.** A type parameter used after `throws` is an
  error parameter, bounded by `Error`. It's solved per call from the
  arguments: a callback that can't fail gives `Never<Error>`, and the
  call can't fail. Arguments that throw different types give their
  join (S8). Core's callback methods (`map`, `filter`, `sort`, …) and
  std's regex `replace` are generic this way.
- **S11a. Handlers act only on statically known error types.** A
  handler (`orelse`, `catch`) whose body may throw an error parameter,
  alone or joined with others, is a compile error for now, on every
  backend: generic code declares `throws E` and lets it pass. Hosts that
  erase `E` can't check it, so a handler would catch a host's own
  exceptions too. A handler of core's `Error` itself (std's and tests'
  `throws Error`) catches any error on purpose. Later, a reified "is
  this an `E`?" check ([RFC 670](../../670-type-associated-operators/tom/claude-error-checks.md);
  [claude-generic-handlers.md](claude-generic-handlers.md)) could allow
  them, backward compatibly.

### Async and generators

- **S12. `await`** throws `BrokenPromise` when its promise is broken.
  A promise host code broke with its own exception passes that as it
  is.
- **S13. Generators.** A generator body that may throw makes a
  `Generator<Y>`; one that can't makes a `SafeGenerator<Y>`.
  `Generator.next()` throws `BrokenGenerator`, whose `cause` is the
  error the body threw, and the generator is done;
  `SafeGenerator.nextSafe()` can't fail. `BrokenGenerator` is core's,
  under `CoreError`, so a body passing on an inner generator's error
  declares it as any other. `next()` wraps only what the body declares
  (checked as handlers check it); a host's exception or a panic passes
  as it is. A body that may throw an error parameter is a compile error
  for now (S11a).

## Implementation notes

- **Why S1's tree:** each root becomes a host exception class (or error
  type), so error types have single inheritance and no type parameters,
  as host exception classes must. Exports throw only exported types by
  the general rule for exports. The default message is the type's name
  in words plus its public fields; the default cause is the error being
  handled where this one was thrown.
- **Representation:** errors are a result type in tmpl
  (`TypeData::Result`), kept after two checkpoints against a hidden
  `Result` class; Bubble's removal doesn't change that.
- **Backends:** exception hosts (Python, Java, JS, C#, Lua) throw host
  exceptions under each library root's host type, and erase error
  parameters from host signatures; Rust and C++ return
  `Result<T, E>`/`Expected<T, E>`, with an uninhabited type
  (`Infallible`, `core::Never`) for "can't fail" and "try" forms of
  core's callback methods.
- **Handlers:** a handler whose body can't run is dropped by a shared
  lowering; a function's result counts as a used value.
- **Host mapping (decided 2026-11-28; built):** a handler checks
  its declared types, so a host's own exception passes one of a
  specific type or of several libraries' roots (a few class checks), as
  a panic does; only a handler of core's `Error` itself (std's and
  tests' `throws Error`) catches anything but a panic. Handlers of an
  error parameter are compile errors for now (S11a, decided
  2026-11-30). No marker type:
  core's `Error` in host signatures is the host's own (Python
  `Exception`, JS `Error`, Java `RuntimeException`, C# `Exception`, Lua
  any value), with `message` and `cause` its native ones. Every panic is
  the runtime's own, division by zero's too (a check, never a host's
  `ArithmeticException`); Java's panics are `AssertionError`s; JS and
  Lua panics are marked (`TemperPanic`, panic tables). Python's core
  errors are standard errors too (`ParseError` and `InvalidCodePoint`
  `ValueError`s, `MissingKey` a `KeyError`); errors keep host stack
  traces, and core's conversions don't throw internally. Rust and C++
  are unchanged. Every exception backend asks tmpl's one helper what a
  handler catches (one type, each library root, or anything but a
  panic) and writes it in the host's form (`except (A, B)`, a Java
  multi-catch, C#'s `when` filter, `instanceof` checks, `temper.catch`'s
  type list); `assertPanics` passes only on Temper's own panics, so a
  host's exception in its block fails the test, as a thrown error does.
  A generator's step wraps only what its body declares: on exception
  hosts, tmpl wraps the body in a handler of those types that throws
  `BrokenGenerator`; Rust's and C++'s runtimes wrap error values. An
  `await` throws what broke its promise as it is: a `BrokenPromise`, as
  Temper and the runtimes' I/O break one, or a host's exception (decided
  2026-11-30).
- **Promises:** `Promise<T, E>` was prototyped with core-only default
  type arguments and shelved: Temper has no default type arguments.

## Alternatives

- **Keep `Bubble`, demoted** to an ordinary core error with no detail
  (`bubble()` throws one): existing `throws Bubble` code keeps working,
  and the special cases still go. Not proposed: it keeps a detail-free
  error anyone can throw, and the proposal is to remove it.

## Open

- `rethrows` as sugar for passing on a callback's error.
- `try` as a required propagation marker (today `try x` is `x`).
- `Promise<T, E>` and `Generator<Y, E>`, which need default type
  arguments, a language change of their own. Source compatible if the
  defaults are today's errors (`E = BrokenPromise`, `E = BrokenGenerator`)
  and `E` is never inferred where it isn't written: a generator literal
  whose body throws `MyError` stays a `Generator<Y>` (throwing
  `BrokenGenerator`) unless the type wanted names its `E`.
- Names: the "failure" to "error" rename.
- **Where `Error` itself reaches hosts** (cross-library joins, and
  `throws Error` if it's ever allowed more widely): hosts shouldn't see
  a Temper type for "any error", but each backend's common error type
  where it has one: `Exception` (Python, C#), `RuntimeException`
  (Java), `Error` (JS), `Box<dyn std::error::Error>` or similar (Rust),
  `std::exception` (C++), and error values (Lua).
