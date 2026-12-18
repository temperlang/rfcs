# Proposal: Exceptions

Author(s): Tom Palmer

Last updated: 9-Dec-2026

Status: Proposed (declared errors, chosen at the team meeting of
2026-12-09); implemented on the temper repo's `error-custom-kinds`
branch

Discussion at https://github.com/temperlang/temper/issues/164

## Abstract

Evaluating existing mechanisms like `orelse` or `??` as the recommended way code can identify a sub-computation
that failed to deliver and propagate failure or switch over to an alternate strategy.

**Proposed here: declared errors.** A function says what it may fail
with, `throws E`, where `E` is one of its library's own error types.
Callers handle the error with `orelse` or `catch (e)`, or pass it on,
marking each call that passes it on with `try`. Errors carry a message
and a cause, and each backend shows them in its host's idiom. Bugs
panic, and nothing in Temper catches a panic. `Bubble` is gone. The
[Specification](#specification) gives the rules, S1 to S18, each
with a name.

## Background

### Two ways to say a computation failed

A sub-computation that can't deliver its result has two common ways to
say so.

- **Exceptions.** The callee throws, which unwinds the stack to the
  nearest handler that wants that kind of failure. Callers between the
  two say nothing; failure passes through them. Java, C#, Python,
  JavaScript, and Lua (`error` and `pcall`) work this way, and a thrown
  exception usually carries a message, a cause, and a stack trace.
- **Result types.** The callee returns a value that is either a result
  or a failure, as Rust's `Result<T, E>`, OCaml's `result`, and C++'s
  `std::expected<T, E>`. Each caller unpacks it, and passing a failure
  on is explicit, though often short, as Rust's postfix `?`.

Go sits between them. A function returns its result and an `error` as
two values, and the caller checks `if err != nil`. The two pieces can be
thought of as an un-bundled result: the pair carries the same
information as a `Result<T, error>`, but nothing ties them together, so
nothing but discipline and linters makes the caller check the error
before using the value.

### Temper today

Temper's syntax looks like exceptions, but its signatures describe
results:

- A function that may fail says so in its signature, as `: Int throws
  Bubble`, and the frontend types its result as a result type whose
  success type is `Int` and whose failure type is `Bubble`.
- `bubble()` fails, and a call of a function that may fail propagates
  its failure.
- `x orelse y` gives `y` when `x` fails. It catches any failure.
- `Bubble` is the only failure: it carries no type, message, or cause,
  so a caller can learn that something failed but not why.

Catching any failure has turned out to mean more than intended. On
JavaScript and Lua, `orelse` also catches `panic()` and an out-of-bounds
list read, so a bug and a failure that was meant to be handled look
alike to a handler. Tom's [findings](tom/claude-findings.md#bugs-found)
list twelve such bugs, most of which come from what `orelse` catches or
how builtins fail.

### Results aren't first-class

Temper intentionally treats results as not first-class: user code can't
hold a result in a variable, store it, or pass it around. A result only
exists in flight, between a failing call and the handler or `throws`
that deals with it.

That lets TmpL translate either way, per backend. A backend whose hosts
use exceptions (Java, C#, Python, JavaScript, Lua) erases result types
and lets exceptions propagate; one whose hosts use results (Rust, C++)
keeps them. Since user code never holds a result, an exception backend
never has to trap an exception just to turn it into a result value and
unpack it again later. A failure is only unpacked where it would be
rethrown anyway, so it can just propagate.

The cost is generic code: a function that takes a callback can't say
"I fail when my callback does" without some way to talk about the
callback's failure. Without one, each callback-taking function needs
a special case: inlining so a failure can escape, or a second,
non-failing twin.

*Historical note:* Kotlin Temper had exactly these: core's `forEach`
is inlined so `bubble()` can escape it, there's an `asInt64Safe` twin,
and `Bubble` type parameters have bugs
([#108](https://github.com/temperlang/temper/issues/108),
[#109](https://github.com/temperlang/temper/issues/109); see the
[recommendation](tom/claude-recommendation.md#why-generics-decide-the-semantics)).

## Proposal

Keep failures declared and results not first-class, but give failures
types:

- **Errors have types.** Each library declares its own error types
  under its own sealed roots, and a function declares one, `throws
  ParseError`. Errors carry a `message` and a `cause`.
- **Callers handle or pass on.** `orelse` gives a fallback, `catch (e)`
  binds the error, and a call whose error passes on is marked `try`.
  Converting one library's error to another's is explicit, and the new
  error takes the old as its cause.
- **Generic code fails as its callbacks do.** A type parameter after
  `throws` is solved per call, so `map` fails exactly as its callback
  does, and can't fail when its callback can't.
- **Bugs panic,** and nothing in Temper catches a panic or a host's own
  exception.
- **Hosts see their own idiom:** exception classes in C#, Java,
  JavaScript, Lua, and Python, and `Expected` and `Result` in C++ and
  Rust.

```temper
export sealed interface SignError extends Error {}
export class BadSign(public text: String) extends SignError {}
export class EmptyText extends SignError {}

export let sign(text: String): Int throws SignError {
  if (text.isEmpty) { throw new EmptyText(); }
  …
}

let a = sign(text) orelse 0;                                 // fall back
let b = sign(text) catch (e) { log(e.message); 0 };          // handle, with a reason
let c = try sign(text);                                      // pass it on
let d = sign(text) orelse throw new BadInput(text);          // wrap, with a cause
```

What host code sees for `sign`, from the backends' goldens (testkit
`errors-interop`):

| Language   | `sign(text: String): Int throws SignError`                                                                                                |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| C++        | `temper::core::Expected<int32_t, std::shared_ptr<SignError>> sign(temper::core::Str const & text)`                                        |
| C#         | `public static int Sign(string text)`, doc `<exception cref="SignException">`; `SignException : ErrorsInteropException : Exception`       |
| Java       | `public static int sign(String text) throws SignException`, unchecked: `SignException extends ErrorsInteropException extends RuntimeException` |
| JavaScript | `export function sign(text)`, JSDoc `@returns {number}` `@throws {SignError}`; `SignError extends Error`                                   |
| Lua        | `function sign(text)`, `---@return integer`; raises with `error(e)`, caught with `pcall` and `temper.instance_of`                         |
| Python     | `def sign(text: str, /) -> int`, raising `SignError(Exception)`, `str(e)` the message, `__cause__` the cause                              |
| Rust       | `pub fn sign(text: impl ToArcString) -> Result<i32, SignError>`, with `Display` and `std::error::Error`                                   |

## Specification

The rules are complete against Temper's `main`: every change the
proposal makes is one of them. Each has a number, for reading order,
and a name, which stays put when rules are added or reordered: cite
rules by name alone, as `try-marks-propagation`, not by number. Each names its tests:
settle cases in `crates/temper-frontend/tests/settle/` (`errors.cases`
unless another file is named), `settle-std/`, and `settle-try/`, and
parse cases in `crates/temper-syntax/tests/`, quoted by name; testkit
programs (`crates/temper-be-testkit/programs/`), run on every backend;
funtests (`crates/temper-funtests/cases/`); and Rust tests by name, as
the CLI's (`crates/tempest/tests/cli.rs`). How it's built is in
[Implementation notes](#implementation-notes).

The examples run as one file, `main.temper`, after these declarations.
Comments give what the interpreter logs, or, after a line that's an
error, its message:

```temper
sealed interface SignError extends Error {}
class BadSign(public text: String) extends SignError {}
class EmptyText extends SignError {}
let sign(text: String): Int throws SignError {
  if (text.isEmpty) { throw new EmptyText(); }
  if (text == "+") { return 1; }
  if (text == "-") { return -1; }
  throw new BadSign(text)
}
```

### Errors

- **S1. Error types** (`error-types`). An error type is a class, or a
  sealed interface, under one of its library's *roots*: sealed
  interfaces that extend core's `Error` itself, as `sealed interface
  LookupError extends Error {}`. A library may have several roots. A
  class extends a root, or a sealed interface under one, never `Error`
  itself. An error type has no type parameters, and extends exactly one
  error type, of its own library. An exported function's error type
  must be exported too, though an exported sealed error type may have
  unexported classes. Core's error types are under its root `CoreError`
  (S3 `core-std-errors`).

  ```temper
  sealed interface Positioned extends SignError { public get position(): Int; }
  class At(public position: Int) extends Positioned {}
  class Direct extends Error {}
  // Class Direct can't extend Error itself; declare a root to extend, a sealed interface that does, as `sealed interface MyError extends Error {}`
  interface Loose extends Error {}
  // Interface Loose extends Error, so it must be sealed
  class Box<T>(public t: T) extends SignError {}
  // Cannot introduce type parameters in sealed subtype Box
  // Error type Box can't have type parameters
  ```

  *Tests:* "error types: non-generic, sealed interfaces, one root each",
  "sealed error types", "core's error types: MissingKey under CoreError,
  joined with others' by their roots", "an export's error type must be
  exported too"; temper-frontend's `error_roots_belong_to_their_library`;
  testkit `declared-errors`.
- **S2. Every error has a `message` and a `cause`**
  (`message-and-cause`).
  - `message` is a `String`: by default the type's name in lowercase
    words, then its public fields, not getters, as `(name: value, …)`,
    with an error shown by its run-time type's name and a list as
    `List`: `not found (key: y)`, `empty text`. An error type may
    declare its own `message`, a `String` field or getter, and nothing
    else by that name.
  - `cause` is an `Error?`, which no error type declares. `throw new
    E(…)` written in a handler, a `catch` block or an `orelse`
    fallback, takes the error being handled as its cause: a `throw` in
    the handler's own function, a `for … of` body included, but not in
    a function literal written there, which is a function of its own;
    where handlers nest, the innermost's. A `throw` after an `await` or
    a `yield` in the handler takes it too. Throwing an error that
    already exists never changes its cause, nor where it was first
    thrown, and an error made in a function the handler calls has its
    own. Every target decides this statically, from the `throw`'s
    operand.

    ```temper
    class Unsigned(public text: String) extends SignError {}
    class Odd extends SignError {
      public get message(): String { "odd one" }
    }
    let signOf(text: String): Int throws SignError {
      sign(text) orelse throw new Unsigned(text)
    }
    signOf("x") catch (e) { console.log("${e.message}; caused by ${e.cause?.message ?? "nothing"}"); 0 };
    // logs: unsigned (text: x); caused by bad sign (text: x)
    console.log("${new EmptyText().message}, ${new Odd().message}");
    // logs: empty text, odd one
    class Caused extends SignError { public cause: Error? = null; }
    // Caused can't declare cause; an error's cause is set only where it's thrown in a handler
    ```

  - An error that nothing handles ends the run, saying its type, its
    message, where it was thrown where the host can say, and the same
    for each cause. A module-level `signOf("x");` after the example
    above ends the interpreter's run so:

    ```
    Failed with Unsigned: unsigned (text: x), at main.temper:15:21
    caused by BadSign: bad sign (text: x), at main.temper:8:3
    ```

    Backends say the same in the host's own form. Rust's errors are
    values with no location, and C++'s trace starts where the error
    reached the top level.

  *Tests:* "an error's message is a String, and its cause is the
  runtime's", "an error's message: its type's words and public fields,
  or its own", "throw new in a handler takes the error it handles as its
  cause; a thrown error keeps its own", "an uncaught error says its
  message, where it was thrown, and its causes"; testkit
  `declared-errors` ("Messages"), `host-declared-errors` ("Cause" and
  "Own message"), `panic-causes` ("Uncaught error rethrown"),
  `errors-interop`, `error-causes` ("Causes" and "Whose handler"), and
  `error-generators` ("A cause after an await"); the CLI's
  `js_stack_traces_point_at_temper`, `cpp_stack_traces`,
  `lua_stack_traces`, `rust_uncaught_errors`, and
  `csharp_stack_traces`.
- **S3. Core's and std's errors** (`core-std-errors`).
  - Core's, under `CoreError`: conversions (`toInt32`, `toFloat64`, and
    the like, std/json's `asInt32` and the like too) throw
    `ParseError`; `Mapped.get` (`m[k]`) and `MapBuilder.remove` throw
    `MissingKey`; `String.fromCodePoint`, `String.fromCodePoints`, and
    `StringBuilder.appendCodePoint` throw `InvalidCodePoint`; `await`
    throws `BrokenPromise` and `Generator.next()` `BrokenGenerator`
    (S15 `boundary-wrapping`).
  - std's, under their own roots: `Date`'s constructor and
    `Date.fromIsoString` throw `TemporalError` (`InvalidDate`,
    `InvalidIsoDate`); std/json's parsing throws `JsonSyntaxError`, and
    decoding `JsonError` (`JsonSyntaxError`, `JsonShapeError`);
    `propertyValueOrBubble` becomes `propertyValueOrThrow`, throwing
    `JsonShapeError`. Regex `find` gives `Match?`: not finding a match
    isn't an error.
  - None echoes its input, which may be large or secret. Core's have no
    fields, and say what's wrong. JSON's have a `problem` that
    describes the text, never quotes it: `json syntax error (problem:
    Expected JSON value)`.

  ```temper
  let n = "4x".toInt32() catch (e) { console.log(e.message); 0 };
  // logs: invalid Int32
  let v = new MapBuilder<String, Int>()["k"] catch (e) { console.log(e.message); 0 };
  // logs: missing key
  ```

  *Tests:* `run.cases`' "conversions throw ParseError, saying what they
  wanted, not the input" and "core's errors have no fields, and say
  what's wrong without the input"; `settle-std/json.cases`'
  "Date.decodeFromJson's shape error has the InvalidIsoDate as its
  cause"; `settle-std/regex.cases`' "find gives the first match, or null
  where there's none" and "find's match isn't there without a null
  check"; testkit `json-adapters`; funtests `types/date` and
  `types/json-syntax-tree`.

### Throwing

- **S4. One type per `throws`** (`one-type-per-throws`). A function's
  result may say `throws E`, where `E` is one error type, a type
  parameter bound by `Error` (S14 `error-parameters`), or `Never<…>`
  (it can't fail). No code writes `throws Error`, std and tests
  included, and no function throws errors of several libraries. A test
  with no result type throws what its body does, which fails the test.
  Three patterns cover what a second type would:
  - **A same-library root:** a function failing several ways declares
    the root or sealed interface over them (`throws SignError` for
    `BadSign` and `EmptyText`), and callers narrow with `when (e)`.
  - **Compose at the call site:** a caller of two libraries handles
    both where the calls are, `catch (e)` binding their join (S6
    `typed-handlers`), and narrows by root.
  - **Wrap with a cause:** catch the other library's error and throw
    one of your own, which takes it as its cause: `lookup(name) orelse
    throw new LookupFailed(name)`.

  ```temper
  let parsed(s: String): Int throws SignError {
    s.toInt32() orelse throw new BadSign(s)
  }
  let loose(): Int throws Error { 0 }
  // Error is the root of error types; throws takes a class or sealed interface that extends it
  let both(s: String): Int throws SignError { try s.toInt32() }
  // This call may fail with ParseError, but this function throws SignError; handle it with orelse or catch, and throw a SignError there if need be
  ```

  *Tests:* "throws takes an error type or an error parameter", "an
  error parameter solved two ways is their join" (its "Cannot throw
  errors of several libraries" errors), `settle-std/testing.cases`' "no
  function may throw Error, the root"; temper-frontend's
  `tests_may_throw_any_error`; testkit `errors-interop`,
  `sealed-whens`, and `test-assert-panics`.
- **S5. What may fail, and `try`** (`try-marks-propagation`).
  - **Failing places** are `throw e` (`e` an `Error`), `await`, and
    each call, `new` included, of a function that may fail: `h(g(x))`
    has two. Each failing place's error must be the function's declared
    error type or a subtype, unless an `orelse` or `catch` around it
    handles it. Nothing is folded first: a call of constants that may
    fail is a failing place, and so is one in a branch a constant
    condition rules out. `throw x` always evaluates `x`.
  - **A constructor runs its class's instance field initializers,**
    so its `throws` governs them, and they need `try` as its body
    does; a class without a constructor of its own can't fail, in its
    fields' initializers or its parameters' defaults. A function's
    parameters' defaults are its own, as its body is. Static fields'
    initializers run as module-level code, so they need no `try`, and
    a failure they don't handle ends the run.
  - **`try` marks propagation.** Each failing place but `throw` whose
    error leaves its function, not handled by an `orelse` or `catch`
    around it, is marked `try`, written before it or before an
    expression holding it, in the same function: `let n = try
    s.toInt32();`, and `try a(x) + try b(y)` marks both calls, as `try
    (a(x) + b(y))` does. A test's body
    is a function; module-level code isn't, and needs no `try`. Every
    library holds to this, core and std too.
  - **`try do { … }`** marks a whole block, with the `if`, `while`,
    `for`, and `do` blocks in it, which run as part of it. No `try`
    reaches into a function literal, which may run later, or a nested
    function: each marks its own.
  - **Precedence.** `try` is a prefix operator, as `await` and `!` are:
    it covers its operand, a chain of members, calls, and indexes, as
    `try a.b(c)[i].d`, and nothing beyond it, so `try a(x) + b(y)`
    marks only `a(x)`; write `try a(x) + try b(y)`, or `try (a(x) +
    b(y))`. It may follow any operator, as `x + try f()`. A joined call
    is one call: `try if (c) { a() } else { b() }` covers both
    branches. It binds tighter than assignment, so an assignment's
    target can't be a `try`: `x = try f()`, and `try m[k] -= 1` is an
    error, written `m[k] = try m[k] - 1` or `try do { m[k] -= 1; }`.
  - **A `try` over nothing that propagates** is accepted silently, so
    that removing `throws` from a function that no longer fails doesn't
    break its callers. But a `try` whose operand may fail, with every
    error it would mark handled by an `orelse` or `catch` around it in
    the same function, is an error: it marks nothing that leaves, as in
    `try f() orelse 0` or `do { try f() } orelse 0`.

  ```temper
  let twice(a: String, b: String): Int throws SignError {
    let n = try sign(a);
    let m = try sign(a) + try sign(b);
    try do {
      if (n > 0) { sign(b); }
    }
    n + m
  }
  let fine(): Int { try 1 }
  let unmarked(a: String): Int throws SignError { sign(a) }
  // This call may fail with SignError; write try before it (or handle it with orelse or catch)
  let half(a: String, b: String): Int throws SignError { try sign(a) + sign(b) }
  // This call may fail with SignError; write try before it (or handle it with orelse or catch)
  let counts = new MapBuilder<String, Int>();
  let dec(k: String): Void throws MissingKey { try counts[k] -= 1; }
  // An assignment's target can't be a try, which binds tighter than -=; write counts[k] = try counts[k] - 1, or try do { counts[k] -= 1; }
  ```

  *Tests:* "throw takes an error", "an error needs its type in the
  function's throws", "errors are values", "a branch a constant
  condition rules out still has its errors checked";
  `settle-try/require-try.cases` (all of it); temper-frontend's
  `try_is_required` (a library and std, which it imports) and
  `assert_sees_through_try` (`assert(try a == b)` keeps assert's
  message); "instance fields' initializers are part of the constructor,
  which its throws governs", "a static initializer runs as module-level
  code, so an unhandled failure ends the run"; the parser's "try is a prefix operator like
  await: it covers its operand's postfix chain", "try ends at a comma,
  so arguments each take one", "try inside orelse, and orelse after
  try", "try then catch", "try follows an operator as any prefix does",
  and "try before an assignment covers only its target"; testkit
  `error-jumps`.

### Handling

- **S6. Handlers check their types; joins keep their roots**
  (`typed-handlers`).
  - `x orelse y` gives `y` for any error `x` throws; `x catch (e) { … }`
    binds it, typed as the join of what `x` may throw. `catch` without
    a binding is an error that points to `orelse`.
  - The handler is a block, so `break`, `continue`, and `return` in it
    leave the loop or function around it. `catch` binds tighter than
    `orelse` and chains to the left. A `catch` block ends its
    expression, so `f() catch (e) { 0 } + 1` is an error;
    parenthesized, a `catch` goes wherever an `orelse` does.
  - Errors of several libraries join to the set of their roots: an
    `Error` whose only members are `message` and `cause`, which `when
    (e)` narrows by root, and which a handler checks root by root.
  - No handler takes an `Error` of no known type, and **no handler ever
    catches a panic or a host's own exception**, on any backend.

  ```temper
  let a = sign("x") orelse 0;
  let b = sign("") catch (e) {
    when (e) {
      is BadSign -> 1;
      is EmptyText -> 2;
    }
  };
  let c = (sign("x") catch (e) { 0 }) + 1;
  console.log("${a} ${b} ${c}");
  // logs: 0 2 1
  let j = (sign("+") + "x".toInt32()) catch (e) { console.log(e.message); 0 };
  // logs: invalid Int32 (e is the join of SignError and CoreError)
  let d = sign("x") catch { 0 };
  // `catch` needs a name in parentheses, as in `catch (e) { … }`; without one, use `orelse`, as in `f() orelse 0`
  let f = sign("x") catch (e) { 0 } + 1;
  // A `catch` block ends its expression; put the `catch` in parentheses to use its value
  let r(e: Error): Int { do { throw e } orelse 0 }
  // Can't handle Error itself, as a handler checks the types it catches; throw an error of a declared type
  ```

  *Tests:* "an error class, thrown, propagated, and handled", "a catch
  binding has its operand's error type, the join of several", "a
  handler can't take Error itself", "catch needs something to handle",
  "catch is an expression wherever orelse is", "catch binds tighter than
  orelse, and chains to the left"; the parser's "catch binds tighter than
  orelse, and chains to the left"; testkit `host-error-tests`, whose host
  exception passes a handler of the type it declares, of `ParseError`
  (Python's is a `ValueError`), `orelse panic()`, a handler of several
  libraries' errors, and a generic call's handler, as a panic passes
  `host-errors`' "division by zero in a generic call".
- **S7. No generic handlers yet** (`no-generic-handlers`). A handler
  whose operand may throw an error parameter is a compile error, bound
  or not; generic code declares `throws E` and lets it pass.

  ```temper
  let pass<E>(f: Supplier<Int, E>): Int throws E { try f() }
  let h<E>(f: Supplier<Int, E>): Int { f() orelse -1 }
  // Can't handle generic error type E yet; declare `throws E` and let it pass
  ```

  *Tests:* "a handler can't take an error parameter yet" (`orelse`,
  `catch`, `do`, a join, a generic class, a generic call, `orelse
  panic()` and `orelse break`, a nested function literal, an `async`
  block, a generic method's own, a bounded one, and a generator body).
- **S8. Handlers work across jumps and pauses, on every backend**
  (`handlers-across-jumps`). An `orelse` or `catch` whose operand or
  block yields or awaits, nested, in a loop, or around a `break`, and a
  `catch` whose block leaves its loop, run everywhere.

  ```temper
  for (let t of ["+", "x", "-"]) {
    let n = sign(t) catch (e) { console.log(e.message); break };
    console.log(n.toString());
  }
  // logs: 1, then bad sign (text: x)
  ```

  *Tests:* testkit `error-jumps`, and `declared-errors` ("Handlers as
  statements, and in async blocks"); `run.cases`' "yield in nested
  orelse".

### Jumps and typing

- **S9. Jumps are expressions** (`jumps-are-expressions`). `return`,
  `break`, and `continue` are expressions of type `Never`, as `panic()`
  is, so they fit wherever a value goes: `let n = parse(s) orelse
  return null;`, `?? continue`, `orelse break`. A `return`'s operand
  runs to the end of its statement or bracket, and a comma can't follow
  it, so a `return` that isn't the last argument needs parentheses:
  `f((y ?? return 0), 1)`. The same goes for `throw` and `yield`.

  ```temper
  let firstSign(texts: List<String>): Int? {
    for (let t of texts) {
      let n = sign(t) orelse continue;
      return n;
    }
    null
  }
  let add(a: Int, b: Int): Int { a + b }
  let early(y: Int?): Int { add((y ?? return 0), 1) }
  console.log("${firstSign(["x", "-"]) ?? 0} ${early(null)}");
  // logs: -1 0
  let bad(y: Int?): Int { add(y ?? return 0, 1) }
  // Put this `return` in parentheses: a comma here would be part of what it returns
  ```

  *Tests:* `types.cases`' "return, break, and continue as values, typed
  Never" and "a comma after a return's operand is an error, and the
  rest still settles and runs"; `run.cases`' "jumps out of expressions,
  orelse and for … of bodies" and "?? and ?. evaluate their subject
  once"; the parser's "a comma after a return, throw, or yield's
  operand ends it, an error"; testkit `jump-values`.
- **S10. Typing uses types, never values** (`types-not-values`). A
  nullable value is taken where a non-null one is wanted only once flow
  narrows it (a null check, `??`, an early exit, or a call that never
  returns, as `test.fail`), even where it holds a constant. `is` and
  `as` checks and a generic call's type arguments are judged by static
  types alone, so `s is Int` for `let s: AnyValue = "a"` judges an
  `AnyValue`.

  ```temper
  let take(s: String): String { s }
  let c: String? = "q";
  let m = take(c ?? "");
  let n = take(c);
  // Expected subtype of String, but got String?
  ```

  *Tests:* `flow.cases`' "nullable locals stay nullable until narrowed"
  and "a nullable constant stays nullable until narrowed";
  `class-types.cases`' "is and as checks, as Kotlin Temper reports
  them"; `types.cases`' "generic calls solved per call, as Kotlin
  Temper reports them"; `settle-std/testing.cases`' "a local's null
  check that leaves through Test.fail narrows it".

### Panics

- **S11. Bugs panic; data errors are declared** (`bugs-panic`). Integer
  division and remainder by zero, a failing `as`, and an index out of
  bounds panic (indices already do on `main`); `Float64` division
  follows IEEE 754. A panic passes every handler and ends the program
  or fails the test. `orelse panic()` keeps the error as the panic's
  cause. `assertPanics` takes a block that can't throw, so anything
  leaving it, a host's exception too, is a panic. Code with a compile
  error panics where it runs. Each of these lines, run alone, ends the
  program with the panic's message:

  ```temper
  let n = [1, 2][5] orelse 0;
  // panics: index 5 out of bounds for length 2
  let k = sign("x") orelse panic();
  // panics: panic(), caused by BadSign: bad sign (text: x), at main.temper:8:3
  ```

  *Tests:* "a panic passes catch", "orelse panic() keeps the error as
  its cause", `run.cases`' "integer division by zero panics; Float64's
  gives IEEE 754's results", `names.cases`' "an error panics where it
  runs, which orelse doesn't catch", `settle-std/testing.cases`'
  "assertPanics' block can't throw an error"; testkit `panics`,
  `panic-causes` (its "Panic in orelse whose body throws and jumps" a
  `throw`'s error as the panic's cause), `test-assert-panics`,
  `test-panics`,
  `host-error-tests`, and `host-errors`, whose "division by zero",
  "remainder by zero", and "failed cast" pin each runtime's message
  (Rust's in its own words).

### Tests and tools

- **S12. Tests fail for what they and their async work do**
  (`test-failures`). `test.fail(message)` records its message and ends
  the test as a failure, which no handler catches; its result is
  `Never`, and `assertHard` fails the same way. `assertPanics(message)
  { … }` fails the test, saying "expected a panic" or `message`, unless
  its block panics, and lets it go on. A test ends only once the async
  work it started has run as far as it can, so an `assert`, a `fail`,
  or a panic in an `async` block fails the test that started it. A test
  that panics fails alone, with the panic's message, and the others
  still run, on every backend and the interpreter.

  ```temper
  test("input is rejected") {
    sign("x") catch (e) { assert(e is BadSign); 0 };
  }
  test("a bug panics") { test =>
    test.assertPanics { [1, 2][5]; };
  }
  test("a block that doesn't panic fails") { test =>
    test.assertPanics { sign("x") orelse 0; };
  }
  test("a panic fails its test alone") {
    [1, 2][5];
  }
  // temper test: the first two pass; then
  //   failed  a block that doesn't panic fails - expected a panic
  //   failed  a panic fails its test alone - Panicked: index 5 out of bounds for length 2
  ```

  *Tests:* `settle-std/testing.cases`' "Test.fail records its message
  and ends the test, past any orelse" and "a method whose result is
  Never<T> ends its path, as panic() does"; `repl/specials.cases`' "a
  test that panics fails alone, saying why, and the others still run";
  testkit `test-fails`, `test-async`, `test-panics`, and
  `test-assert-panics`.
- **S13. Failures point at Temper source** (`temper-source-traces`). An
  uncaught panic or error, and a failed test's trace, name the
  `.temper` or `.temper.md` file and line: JavaScript through source
  maps (`--enable-source-maps`), and C++ and C# through `#line`. C++
  and Lua programs print a stack trace for an uncaught panic. Python,
  Java, Rust, and Lua traces name generated lines; pointing those at
  Temper source is future work.

  *Tests:* the CLI's `js_stack_traces_point_at_temper`,
  `cpp_stack_traces`, `csharp_stack_traces`, and `lua_stack_traces`.

### Generic code

- **S14. Error parameters** (`error-parameters`). A type parameter
  after `throws` is bound by `Error` and solved per call: to
  `Never<Error>` from a callback that can't fail, so the call can't
  either, and to the join of different arguments' errors. A function
  type says what it throws through its `@fun` interface
  ([RFC 667](../667-fun-types/README.md)): core's roles (`Mapper`,
  `Predicate`, `Comparator`, `Accumulator`, `Consumer`, `Supplier`,
  `EntryMapper`, and `EntryConsumer`) end with an error parameter,
  which is `Never<Error>` where it's left out, so `Mapper<Int, String>`
  can't fail, and a conversion between interfaces keeps what the
  function throws. Core's methods that take callbacks (`map`, `filter`,
  `reduce`, `join`, `sorted`, `sort`, `forEach`, and `Map`'s
  `toListWith`) and std's `Regex.replace` are generic this way:

  ```temper
  let mapAll<T, R, E>(xs: List<T>, f: Mapper<T, R, E>): List<R> throws E
  ```

  A generic class's constructor may throw one of its class's type
  parameters, solved per `new` as a generic function's call is. So
  `map` fails only where its callback does:

  ```temper
  let empties = ["a", ""].map { t => t.isEmpty };          // can't fail
  let signs = ["+", "x"].map { t => try sign(t) } orelse []; // may throw SignError
  console.log("${empties.length} ${signs.length}");
  // logs: 2 0
  ```

  *Tests:* "an error parameter is bound by Error where it follows
  throws", "error parameters solve to declared errors", "an error
  parameter solved two ways is their join", "core's functions that take
  callbacks fail as their callbacks do", "a generic class's constructor
  fails as its new call solves it", "a generic call with the wrong
  number of arguments says so before checking bounds", `types.cases`'
  "error parameters solved per call", `settle-std/regex.cases`'
  "replace passes on what its callback throws, and can't fail where its
  callback can't"; testkit `error-params`.

### Boundaries

- **S15. Promises and generators wrap what they deliver**
  (`boundary-wrapping`). Each `await` of a broken promise throws a new
  `BrokenPromise` whose cause is what broke it: the `BrokenPromise`
  that `breakPromise()` made, or the host's error. A generator body
  that may throw makes a `Generator<Y>`, whose `next()` throws a
  `BrokenGenerator` caused by the body's error, after which the
  generator is done. One that can't makes a `SafeGenerator<Y>`, whose
  `nextSafe()` can't fail; such a body also fits where one that makes a
  `Generator<Y>` is wanted. A panic or a host's exception passes
  unwrapped.

  ```temper
  let pb = new PromiseBuilder<String>();
  async { (): GeneratorResult<Empty> extends GeneratorFn =>
    pb.breakPromise();
    console.log(await pb.promise catch (e) { "${e.message}, caused by ${e.cause?.message ?? "nothing"}" });
  }
  // logs: broken promise, caused by broken promise
  ```

  *Tests:* "a generator may throw any error, which next passes on as a
  BrokenGenerator's cause", "a generator that may throw is no
  SafeGenerator, next needs handling, nextSafe not, and a body may not
  throw Error"; `run.cases`' "broken promises throw BrokenPromise,
  caught with orelse or catch" and "each await of a broken promise
  throws a BrokenPromise of its own, caused by the one that broke it"
  (on the interpreter only, as tmpl has no identity `==` of objects
  yet); funtest `control-flow/async`; testkit `error-generators`,
  `host-error-tests`' and `host-errors`' "generator step" (a host's
  exception, and a panic), and `host-exceptions`' "An await".

- **S16. Hosts pass plain functions where nothing fails**
  (`plain-host-roles`). Where errors are results (Rust and C++, as
  [Implementation notes](#implementation-notes) says), a parameter of an
  exported function or constructor, or of a public method, whose type
  is a `@fun` interface with a `Never<Error>` error parameter, takes a
  plain function from hosts: `Arc<dyn Fn(i32) -> i32>`,
  `std::function<int32_t(int32_t)>`. It's made a role once, on entry.
  - Results, properties, optional and nullable parameters, roles whose
    error parameter is generic, and roles inside type arguments, such as
    lists, stay roles, returning results.
  - A method that overrides others takes each such parameter as they
    do, if they agree, and plain otherwise. It never depends on later
    overrides, so every library sees one form for a method.
  - Where a method overrides others of both forms, as in a diamond of
    interfaces, each form it doesn't have gets a bridge that converts
    the argument and calls it. C++ hosts calling such a class's method
    directly pass a `std::function`, as a bare lambda fits both.
  - Backends where errors are exceptions have one form already.

  ```temper
  export interface Scales { public applied(f: Mapper<Int, Int>): Int; }
  export class Scaled(public n: Int) extends Scales {
    public applied(f: Mapper<Int, Int>): Int { f(n) }
  }
  console.log(new Scaled(7).applied(fn (x: Int): Int { x * 2 }).toString());
  // logs: 14
  ```

  In Rust, `Scaled::applied` takes `Arc<dyn Fn(i32) -> i32 + Send +
  Sync>`; in C++, `std::function<int32_t(int32_t)>`.

  *Tests:* testkit `async-turns` ("plain" shapes), with the Rust and C++
  host tests' `interop` passing plain closures; testkit `modules` and
  `imports-library` (interfaces of both forms, one-library and
  cross-library diamonds, and redeclaring chains).

### Removed

- **S17. No `Bubble`** (`no-bubble`). `Bubble`, `bubble()`, and `throws
  Bubble` are undeclared names, each saying how to migrate: declare an
  error type, return `null`, or `panic()`. `try` and `catch` are
  reserved words: they are never names, so spelling a declaration,
  member, type parameter, parameter, or assignment target `try` or
  `catch` is a syntax error, whose message suggests nym`try` or
  nym`catch`. After a dot they are members' names, as `promise.catch`,
  with no escape needed. `try` binds tighter than `orelse` and `catch`, so in
  `try f() orelse 0` the `try` marks only what the `orelse` handles,
  an error under S5 `try-marks-propagation`; `try (f() orelse g())`
  covers the fallback, which the message offers where it would do: the
  `try` is the handler's operand, and no other handler is around it.

  ```temper
  let b(): Int { try (sign("x") orelse 2) }
  let parse(s: String): Int throws Bubble { 0 }
  // Bubble has not been declared; Bubble is gone: declare an error type and throw it (sealed interface MyError extends Error {}; throws MyError; throw new MyError()), return null, or panic() for a bug
  let a(): Int throws SignError { try sign("x") orelse 1 }
  // This try marks nothing that propagates, as the orelse around it handles its errors; remove try, or write try (x orelse y) to cover the fallback
  let f(try: Int): Int { 0 }
  // Expected an operand after `try` (`try` is reserved; as a name, write nym`try`)
  let g(nym`try`: Int): Int { nym`try` }
  ```

  *Tests:* "Bubble and bubble() are gone, with a message on how to
  migrate", "a try right before orelse or catch covers nothing that
  propagates", and `settle-try/require-try.cases`' "a try is an error
  where an orelse or catch around it handles all it marks";
  temper-frontend's `undeclared_error_types_translate_past_their_errors`;
  "nym`try` and nym`catch` are names anywhere, and after a dot try and
  catch are members' names"; the syntax tests' "try and catch are
  reserved: …" cases, one for each place a name goes, "try needs an
  operand", "after a dot, try and catch are members' names", "nym try
  and nym catch are names anywhere", and "try and catch are reserved:
  always operators, never names".

- **S18. No hidden failures** (`no-hidden-failures`). A member that
  Temper calls with no call written can't declare `throws`: a getter
  (a property read), a setter (a property assignment), and `toString()`
  (string interpolation, which calls a `toString` that isn't static
  and whose parameters are all optional). So `try` marks every place
  that may fail, and `toString()` stays the host's own string
  conversion, which Java, C#, and Rust can't declare to fail. What may
  fail in such a member's body is handled there, with `orelse` or
  `catch`; a member that may fail is an ordinary method, as
  `setPercent(v)` for a setter that validates. Any operators Temper
  later lets types define fall under this rule too.

  ```temper
  class Gauge { public set percent(v: Int): Void throws SignError {} }
  // A setter can't declare throws, as a property assignment has no call to mark with try; use a method, as setPercent(v)
  class Reading { public get level(): Int throws SignError { 0 } }
  // A getter can't declare throws, as a property read has no call to mark with try; use a method, as getLevel()
  class Meter { public get level(): Int { sign("x") } }
  // This call may fail with SignError, but this getter can't; handle it here with orelse or catch, or make it a method, as getLevel()
  ```

  Options considered, should the rule need loosening:

  - **Operators on user types,** as a dynamically sized vector's
    `a + b`: a size mismatch is a bug, so the operator panics
    (`bugs-panic`), as integer `/` does; a caller who wants to handle
    it calls a method that declares the failure, as `a.tryPlus(b)`, or
    checks sizes first.
  - **Allowing `throws` on getters and setters,** marked as
    `try c.percent` and `try c.percent = 150`, checked as calls are.
    Lifting the rule breaks no code; adding it later would have.

  *Tests:* "getters, setters, and toString can't declare throws", "a
  getter's, setter's, or toString's body handles what may fail there".

## Rationale

### Meeting developers where they are

Temper libraries are used from other languages, and their users bring
those languages' habits for handling failure.

- **The most widely used languages throw.** Python and JavaScript
  developers expect a failing call to raise or throw, and to catch it;
  so do Java and C# developers. With declared errors, they get their
  language's own exception classes, with messages, causes, and stack
  traces.
- **Languages widely regarded as good for reliable systems lean on
  result types.** Rust developers expect `Result<T, E>` and `?`. OCaml
  has exceptions too, but using them for failures callers should
  handle is generally considered poor taste, and libraries return
  `result` instead. Infrastructure C++ libraries often have to build
  with and without exceptions (`-fno-exceptions`), so they report
  failures as values. Rust and C++ hosts get `Result` and `Expected`
  with a typed error, which works with exceptions off.
- **Least surprise argues for each host's own idiom.** A JavaScript
  developer expects to wrap a call in `try`/`catch`, not to check
  whether its result is `null`, and a Rust developer expects to match on
  `Err`, not on `None`. Since results aren't first-class, declared
  errors can be translated either way and meet both groups.

### Failures aren't nulls

Nullables alone, without failures, were tried in full (see
[Alternatives considered](#alternatives-considered)). Two problems
decided against them:

- **Ambiguous nulls.** A generic function may return `null` for reasons
  other than failure, when `null` is a value it was given, as maps with
  nullable values, a top-level JSON `null`, and promises of nullable
  values do. A caller that can't tell the two apart can't tell whether
  an operation succeeded. The [audit](tom/claude-option-no-failures-audit.md)
  found 8 such sites across core, std, and the showcase libraries.
- **Silent failures.** A call that gives `T?` compiles without a check
  when its result goes into a nullable field or variable. Migrating
  Hrefine that way left five such failures. In two, a bad allowlist
  entry gave a null allowlist, which the policy read as "any host": a
  security bug, found only by reading every caller. Checking that
  results are used doesn't catch these, since the null *is* used.

Under declared errors, a failure is never a value of the function's
result type, and each one is handled or declared, so neither can
compile silently. Tom's view is that stored nulls are often what people
want when they're in the groove, though other times they aren't
thinking about it, and that nullables still exist under declared
errors, so a null can be stored by mistake there too.

### Failures in generated documentation

A declared failure is also documentation. Languages that don't check
exceptions still document them, in a form tools cross-reference: KDoc's
and Javadoc's `@throws`, JSDoc's `@throws {Type}`, C#'s
`<exception cref="…">`, Python docstrings' "Raises" sections, Swift's
`- Throws:`, and a `# Errors` section in Rust's docs, which Clippy's
`missing_errors_doc` asks for. Kotlin has no `throws` clauses, yet KDoc
has `@throws`, and its `@Throws` annotation tells Java callers.

A translator knows each exported function's error types, so it can
write these into the doc comments it generates, linked to the error
types' own documentation, without the author repeating them. The
prototype already writes JSDoc's `@throws` and C#'s `<exception
cref>`. An error type's doc comment then describes a failure mode once,
and every function that may fail with it points there. A sealed root
can list its variants, so a host user can see every way a call may
fail, which helps most in languages whose compilers don't check it.

### The rules' limits

- **Sealed roots, single inheritance, no type parameters (S1
  `error-types`):** each root becomes a host exception class, which
  hosts' exception classes need, and lets a host user catch everything
  from one library, as Python code catches `requests.RequestException`.
- **One type per `throws` (S4 `one-type-per-throws`):** host signatures
  and Rust's and C++'s result types stay simple. In the six library
  migrations, the three patterns covered every case, with one to four
  error types per library.
- **Required `try` (S5 `try-marks-propagation`):** a reader sees which
  calls may leave the function. Across the six libraries it took 468
  marks, 351 in Wherewith's parser, which `try do { … }` around dense
  functions takes down to 112: precise by default, coarse by choice.
  Optional marks would tell a reader nothing. Unlike Swift's, `try` is
  a prefix operator like `await`, marking just what it precedes, and
  stops before assignment, `orelse`, and `catch`, so a handler's own
  failure never propagates unmarked.
- **No generic handlers yet (S7 `no-generic-handlers`):** hosts that
  erase an error parameter can't check it, so a generic handler would
  also catch host exceptions there ([generic
  handlers](tom/claude-generic-handlers.md)).
- **Static causes (S2 `message-and-cause`):** no runtime decides
  whether an error "has a cause yet", and an explicit `from` can be
  added later.

### Alternatives considered

- **Nullables and panics only** ("option 0"; built in full on the
  temper repo's `error-option-zero` branch, with the same six libraries
  migrated). Temper would have no failures: what may have no answer
  gives `T?`, read with `??` and passed on with `?? return null` or a
  trailing `?`; bugs panic; a library that wants reasons defines its
  own result type. It's the smallest language, with smaller output and
  nullable returns that every host knows. Not chosen: failures carry no reason or trace; stored
  nulls let failures through silently, even with checked results; null
  is ambiguous where it's already a value; and propagation by hand
  needs about 330 sites in Wherewith's parser alone
  ([comparison](tom/claude-options-comparison.md),
  [retrospective](tom/claude-retrospective.md),
  [spec](tom/claude-option-zero-spec.md)). Its lessons carried over:
  misuse panics, and nullable results where absence is ordinary.
- **Keeping `Bubble`, demoted** to an ordinary failure that handlers
  alone catch: the special cases go and handle-or-declare stays, the
  smallest design that still prevents silent drops, but failures have
  no reason, and hosts see one opaque failure.
- **First-class results,** which Temper code can hold, store, and
  collect: generics work unchanged, but every exception backend then
  needs a result class wherever one may be held.
- **Several types per `throws`:** a union in signatures, which would
  widen host signatures and Rust's and C++'s result types; S4 `one-type-per-throws`'s three
  patterns cover it.
- **A catch-all join,** where errors of several libraries join to
  `Error` and any handler catches it: simpler, but such handlers caught
  host exceptions and, on JavaScript and Lua, panics.
- **Generic handlers catching any error:** hosts that erase the error
  parameter would swallow host exceptions there.
- **No `try`, or optional `try`:** propagation was implicit until the
  last step of the prototype. No `try` hides where a function may
  leave; optional `try` says nothing when it's missing.
- **Implicit conversion between error types,** as Rust's `?` with
  `From`: deferred, since 9 of 14 conversions in the libraries add
  context no factory could infer
  ([failure conversion](tom/claude-failure-conversion.md)).

## Compatibility

Any change other than extending `orelse` as syntactic sugar for a more
nuanced construct, like `try`/`catch`, is likely breaking, as is
anything that retires the *Bubble* type. This proposal breaks existing
code:

- `Bubble`, `bubble()`, and `throws Bubble` are gone, each with a
  message saying how to migrate (S17 `no-bubble`).
- Core's and std's functions that bubbled throw typed errors (S3
  `core-std-errors`), and their callers need `try` where errors
  propagate (S5 `try-marks-propagation`); regex `find`
  gives `Match?`, and `propertyValueOrBubble` is now
  `propertyValueOrThrow`.
- Builtins that failed panic instead (integer division by zero, a failed
  `as`), so `orelse` around them no longer catches anything, and
  `orelse` no longer catches panics or host exceptions on JavaScript
  and Lua.
- `try` and `catch` are reserved words.

It is better to break early, while Temper and its libraries are in beta,
than later, when more code depends on today's behavior. The six library
migrations give an idea of the cost: from 5 to about 675 lines changed
per library, plus the `try` marks.

Some choices are compatible to change later and some aren't:

- Allowing generic handlers, explicit causes (`new E(…) from x`), and
  conversion by convention later is compatible: each makes legal what's
  an error today. Removing implicit causes later wouldn't be, since
  hosts see causes (`getCause()`, `InnerException`, `__cause__`).
- Removing `throws` from a function that no longer fails is compatible,
  since a `try` over nothing that propagates is accepted (S5
  `try-marks-propagation`).
- Changing the error an exported function can throw changes what host
  code catches or checks, on every backend; adding a variant isn't
  compatible in languages with exhaustive matching. Host-visible names
  belong in `temper.keep` ([RFC 677](../677-temper-keep/)).
- `Promise<T, E>` and `Generator<Y, E>` stay compatible to add if their
  default type arguments are today's errors.

## Implementation

The prototype is complete on the temper repo's `error-custom-kinds`
branch: compiler, core, std, and all seven backends, with the six
showcase libraries (Ordable, Chromarite, Hrefine, Wherewith, Argmas,
and Kelpto) migrated, each on its own `error-custom-kinds` branch,
which marks each propagation with `try`. All six pass their tests on
all seven.

### Implementation notes

- **Representation:** errors are a result type in TmpL
  (`TypeData::Result`). Joins are `TypeData::Join`, the sorted set of
  roots, in the frontend and TmpL; targets write one as `Error` where a
  type goes. A handler is `Handled::Type` (one type) or
  `Handled::Roots` (each root of a join); there's no catch-all. Core's
  error types live in core's literate `errors.temper.md`.
- **Exception backends** (Python, Java, JavaScript, C#, Lua): errors
  are host exceptions under each root's class; core's `Error` is the
  host's own type (`Exception`, `RuntimeException`, `Error`, any Lua
  value), with native `message` and `cause`, and no marker types for
  errors or panics. Handlers ask one TmpL helper what they catch and
  write the host's form (`except (A, B)`, a multi-catch, a `when`
  filter, `instanceof`, `temper.catch`'s list). Error parameters are
  erased from host signatures. Python's core errors also extend
  `ValueError` and `KeyError`. Traces are kept; conversions check their
  input rather than catching the host's exception.
- **Rust and C++:** `Result<T, E>` and `Expected<T, E>`, with
  `Infallible` and `core::Never` for "can't fail", and "try" forms of
  core's callback methods (`try_map`, `List::tryMap`), extensions
  included. A value whose type is a `@fun` interface with an error
  parameter returns a result even where that parameter is
  `Never<Error>`, wherever it's kept, so generic code over the error
  parameter takes lists and builders of such values as they are; one
  of an interface without an error parameter is plain. Converting
  between the two wraps the function, adding or unwrapping the result.
  A function literal or reference written as a core method's callback,
  where it can't fail, stays plain and calls the method's plain form.
- **Plain roles for hosts** are as `plain-host-roles` says: tmpl's
  `plain_roles` pass decides each method's form, and Rust and C++ write
  the bridges.
- **Panics** are each runtime's own (Java's `AssertionError`, a Python
  `BaseException`, C#'s `Panic`, plain `Error`s and strings on
  JavaScript and Lua, Rust's `panic!`); division by zero is checked by
  the runtime, never left to a host's exception.
- **Required `try`** is checked once errors are typed (`check_tried`
  and `check_useless_try`, both in typing's `failing.rs`). Code the compiler generates writes
  it too: `@json`'s decoders, with `try do` for sealed types. The
  keyword is one word in the compiler's syntax and builtins
  (`Operator::Try`, `Macro::Try`), so a rename is mechanical.
- **Generators:** the frontend wraps a failing generator body in a
  `catch` that throws `BrokenGenerator` with the caught error as cause,
  for every target; no runtime wraps. Where generators are TmpL state
  machines (Rust, C++, Java, and C#), each state records the handler
  it's in, as an exception table, so no handler body jumps on any
  target.
- **Tests:** each target's own framework runs them, the interpreter's
  too, so no Temper code handles a test's errors. Generated JavaScript
  tests run with Node's own runner, `node:test` (Node 22.8 or later),
  not Mocha.
- **Causes:** TmpL's `Throw` has a cause only where its value is a
  `New` (TmpL validator rule F8), so each `withCause` is a plain set.
- **Rethrowing:** C# writes `throw;` for its `catch` clause's own error
  and `throw Core.Rethrow(e);` (`ExceptionDispatchInfo`) for another
  existing one, so stack traces survive.
- **Handlers that can't fail** are their bodies, and callbacks written
  at core's methods where nothing fails use no try forms.
- **Size and speed:** compiler binary +5.7% and std build time +5–6%
  against `main` (CI's pr-stats, 2026-11-30). Generated core and std
  for all seven backends (a one-file library using std/json,
  2026-12-02): +4.4% (Lua) to +17.7% (C++), +10.2% in all. The six
  libraries' output: −4% to +6%. C++'s and Rust's try forms and C#'s
  filters are the first places to look for savings.

### Order of work

1. **Bring the branch up to date** with `main`, with the docs drift
   fixed (the language docs still say `try` is optional in places).
2. **Review and land it in themed parts,** each with its tests: the
   rules that stand without declared errors (S9
   `jumps-are-expressions` to S13 `temper-source-traces`, with S11
   `bugs-panic`'s panics), then error types, handlers, and `try` (S1
   `error-types` to S8 `handlers-across-jumps`, and S17 `no-bubble`),
   error parameters (S14 `error-parameters`), and the boundaries (S15
   `boundary-wrapping`).
3. **Migrate the showcase libraries** from their declared-errors
   branches, and `throws Bubble` code elsewhere, with a rewriting tool
   for the mechanical part (`Bubble` to an error type, adding `try`).
4. **Syntax changes,** if the team settles a different spelling for
   `try`.

## Testing

Each rule in the [Specification](#specification) names its tests. The
main ones are the settle cases in `errors.cases` and
`settle-try/require-try.cases`, and these testkit programs, run on
every backend: `declared-errors`, `host-declared-errors`,
`errors-interop`, `error-causes`, `error-params`, `error-generators`,
`error-jumps`, `sealed-whens`, `panics`, `panic-causes`,
`host-exceptions`, `host-error-tests`, `host-errors`, `jump-values`,
`test-fails`, `test-async`, `test-panics`, and `test-assert-panics`.
The six library migrations, passing their tests on all seven backends,
are the integration test. S12 `test-failures` shows tests of declared
errors and panics.

Chromarite's `Color.parse`, and what hosts see:

```temper
public static parse(text: String): Color throws InvalidColor { try parseCssColor(text) }
```

Python raises `InvalidColor`, with its `reason`; Java declares `throws
InvalidColor`; Rust returns `Result<Color, InvalidColor>`. The tours
print `'not a color' fails to parse: unknown color name`.

## Documentation

- **Function declarations and signatures:** `throws E`, error types and
  their roots, and error parameters.
- **Handling and propagating:** `orelse`, `catch`, `try`, and `try do`,
  and their precedence.
- **Core's and std's errors,** in their literate sources (core's
  `errors.temper.md`), saying what each failure means.
- **Panics:** which builtins panic, that nothing in Temper catches a
  panic, and `assertPanics`.
- **For host users, per backend:** what a failing function looks like
  from their language (the exception classes, or `Result` and
  `Expected`), and how panics show.
- **Generated doc comments:** each translator writes its host's failure
  documentation (`@throws`, `<exception cref>`, "Raises", `# Errors`)
  from the declared error types, linked to their docs.
- **Migration** from `throws Bubble`, `bubble()`, and `orelse` around
  builtins that now panic.

## Open issues (if applicable)

- **`try`'s spelling.** Required `try` (S5 `try-marks-propagation`)
  is the rule; its spelling may still change.
- **Generic handlers,** through a reified "is this an `E`?" check
  ([RFC 670](../670-type-associated-operators/tom/claude-error-checks.md)),
  backward compatibly.
- **`Promise<T, E>` and `Generator<Y, E>`,** which need default type
  arguments: compatible if the defaults are today's errors and `E` is
  never inferred where it isn't written.
- **Mapping core's errors to hosts' standard ones** beyond Python's, as
  Java's `NoSuchElementException` and C#'s `KeyNotFoundException` for
  `MissingKey`.
- **Stack traces for Rust and C++ errors,** which `Result` and
  `Expected` don't carry yet.
- **`rethrows`** as sugar for passing on a callback's error.
- **`try` through non-escaping lambdas,** once
  [RFC 693](../693-escaping-fns/README.md) lets a callee promise not to
  keep one (like Kotlin's inline lambdas, which allow non-local
  `return`); `@fun` interfaces already carry the error type it needs.
- **std regex's `RegexNode.replace`** as a generic extension, so its
  callbacks may fail too.
- **Explicit causes,** compatible to add later: `new E(…) from x` sets
  the new error's cause to `x` (an `Error?`) anywhere an error is made,
  helpers included, and `from null` suppresses the handled error. Until
  then, an error a helper makes and a handler throws (`orelse throw
  configErrorOf(e)`) gets no cause.
- **Converting errors by convention** (as Rust's `?` with `From`): a
  function declared `throws F` that calls one throwing `E` would apply
  `F.from(e)` instead of an explicit `orelse throw new F(…)`.
  Compatible to add later; deferred, since most conversions add context
  ([analysis](tom/claude-failure-conversion.md)).
- **Checked results,** where a dropped non-`Void` result is an error,
  tried with option 0, are worth considering on their own.
- **Early users:** RFCs [663](../663-blobs/) and
  [664](../664-structs/) still use `throws Bubble`, and name future
  errors (`InvalidUtf8`, `BinaryError`) that should follow S1
  `error-types`.
- Whether one type per `throws` and no generic handlers are the right
  first limits.
