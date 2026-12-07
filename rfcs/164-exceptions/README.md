# Proposal: Exceptions

Author(s): Tom Palmer

Last updated: 6-Dec-2026

Discussion at https://github.com/temperlang/temper/issues/164

## Abstract

Evaluating existing mechanisms like `orelse` or `??` as the recommended way code can identify a sub-computation
that failed to deliver and propagate failure or switch over to an alternate strategy.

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
JavaScript and Lua, `orelse` also catches `panic()`, and on six backends
it catches an out-of-bounds list read, so a bug and a failure that was
meant to be handled look alike to a handler. Tom's
[findings](tom/claude-findings.md#bugs-found) list twelve such bugs,
most of which come from what `orelse` catches or how builtins fail.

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
callback's failure. Kotlin Temper's special cases come from lacking
that: core's `forEach` is inlined so `bubble()` can escape it, there's an
`asInt64Safe` twin, and `Bubble` type parameters have bugs
([#108](https://github.com/temperlang/temper/issues/108),
[#109](https://github.com/temperlang/temper/issues/109); see the
[recommendation](tom/claude-recommendation.md#why-generics-decide-the-semantics)).

## Proposal

Tom built two complete prototypes, each in the compiler, core, std, all
seven backends, and six showcase libraries (Ordable, Chromarite,
Hrefine, Wherewith, Argmas, and Kelpto), from the same `main`. Each has
a full spec, with the tests for each rule:

| | Declared errors | Option 0 |
|---|---|---|
| Idea | A function says what it may fail with (`throws E`); callers handle it (`orelse`, `catch`) or declare it | No failures: what may be missing is `T?`; bugs panic |
| Spec | [claude-distilled-spec.md](tom/claude-distilled-spec.md) | [claude-option-zero-spec.md](tom/claude-option-zero-spec.md) |
| Compiler branch | `error-custom-kinds` | `error-option-zero` |

The full comparison is
[claude-options-comparison.md](tom/claude-options-comparison.md).

### Common ground

Both proposals share these, which could land first whichever is chosen
([common ground](tom/claude-common-ground.md)):

- **Bugs panic.** Integer division by zero, a failed `as`, and an index
  out of bounds panic; `Float64` division follows IEEE 754.
- **Nothing in Temper catches a panic,** or a host's own exception, on
  any backend. A panic ends the program or fails the test.
- **`return`, `break`, and `continue` are expressions** of type `Never`,
  as `panic()` is, so `let n = parse(s) orelse return null;` and
  `?? continue` work.
- **Typing uses types, never values.** A nullable value is taken where a
  non-null one is wanted only once flow narrows it.
- **Tests fail for what they and their async work do,** and a test that
  panics fails alone while the others run.
- **Failures point at Temper source,** through source maps and `#line`.

### Proposal A: declared errors

A function says what it may fail with, and callers handle it or declare
it ([spec](tom/claude-distilled-spec.md)).

- **Error types.** Each library's error types form a tree under its own
  sealed roots, which extend core's `Error`. Error types have no type
  parameters and single inheritance, as host exception classes need.
  Core's are under `CoreError`: `ParseError`, `MissingKey`,
  `InvalidCodePoint`, `BrokenPromise`, and `BrokenGenerator`; std's
  under `TemporalError` and `JsonError`.
- **Every error has a `message` and a `cause`.** The default message is
  the type's name in words with its public fields; core's and std's
  errors don't echo input, which may be large or secret. `throw new E(…)`
  in a handler takes the handled error as its cause.
- **One type per `throws`.** A function declares `throws E`, one error
  type, an error parameter, or `Never<…>`. Three patterns cover what a
  second type would: declare a same-library root over several errors;
  handle two libraries' errors at the call site, where `catch (e)` binds
  their join; or wrap another library's error in one of your own, which
  takes it as its cause.
- **Required `try`.** Each call whose error propagates out of its
  function is marked `try`, as in Swift: `let n = try s.toInt32();`.
  `try do { … }` marks a whole block.
- **Handling.** `x orelse y` gives `y` for any error `x` throws; `x catch
  (e) { … }` binds the error. Errors of several libraries join to the
  set of their roots, which `when (e)` narrows. No handler takes `Error`
  of no known type, and no handler ever catches a panic or a host's
  exception.
- **Error parameters.** A type parameter after `throws` is solved per
  call, so `map` fails exactly as its callback does, and can't fail when
  its callback can't: `let mapAll<T, R, E>(xs: List<T>, f: fn (T): R
  throws E): List<R> throws E`. Handlers of an error parameter are an
  error for now.
- **Promises and generators wrap what they deliver** in `BrokenPromise`
  and `BrokenGenerator`, with the original error as cause.
- **`Bubble` is gone,** with messages saying how to migrate.
- **Hosts see their own idiom:** exception classes in Python, Java, C#,
  JavaScript, and Lua, and `Result`/`Expected` in Rust and C++.

### Proposal B: option 0, nullables and panics

Temper has no failures, only nullables and panics
([spec](tom/claude-option-zero-spec.md),
[option](tom/claude-option-no-failures.md)).

- **No failure forms.** No `throws`, `bubble()`, `orelse`, `Bubble`,
  error types, or result type in core or std.
- **Absence is `T?`; a bug is a panic.** Conversions, `Regex.find`,
  `Date.fromIsoString`, and `parseJson` give null where there's no
  answer; a failure the caller could have prevented panics, including a
  map read of a missing key.
- **Core and std change shape** where null alone was ambiguous:
  `m.getOrNull(key)`, factories like `Date.fromYmd` where a constructor
  could get bad data, JSON decoding that records misfits in its
  context, and promises that can't break (std/net's `send()` gives
  `Promise<NetResponse?>`).
- **Reading nullables.** `?? return null` passes absence on, and a
  trailing `?` (`x?`) is short for it. A needless `??` is an error.
- **Checked results.** A call whose non-`Void` result is dropped is an
  error, unless its declaration is marked `@ignoredResult` or the call
  is wrapped in `ignore(…)` (or `_ = f(x)`).
- **Reasons, where needed, are a library's own result type,** as
  Argmas's `ParseResult` or Hrefine's `UrlCheck`.
- **Hosts see their own null:** `int | None`, `@Nullable Integer`,
  `int?`, `number | null`, `Option<i32>`, `NullableParam<int32_t>`, and
  `integer|temper.Null`.

### The same code both ways

| Task                                | Declared errors                                                              | Option 0                                                                                     |
|-------------------------------------|------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| Parse, with a default               | `s.toInt32() orelse 0`                                                       | `s.toInt32() ?? 0`                                                                           |
| Parse, passing failure on           | `let port(s: String): Int throws ParseError { try s.toInt32() }`             | `let port(s: String): Int? { s.toInt32() }`                                                  |
| Parse, mid-function                 | `let n = try s.toInt32();`                                                   | `let n = s.toInt32()?;`                                                                      |
| Parse, with a reason                | `s.toInt32() orelse throw new BadPort(s)` (cause: the `ParseError`)          | a library's own result type                                                                  |
| Map key, missing is a bug           | `m[k] orelse panic()`                                                        | `m[k]` (panics)                                                                              |
| Decode JSON, why it failed          | `catch (e) { when (e) { is JsonSyntaxError -> …; is JsonShapeError -> … } }` | null only; no reason                                                                         |
| `map` with a callback that may fail | `texts.map { t => t.toInt32() } orelse []`                                   | `texts.map { t => t.toInt32() }` gives `List<Int?>`; stopping at the first bad one is a loop |
| Await                               | `let body = await response.bodyContent orelse null;`                         | `let body = await response.bodyContent;` (can't fail)                                        |

And what host code sees for one exported function,
`sign(text: String): Int throws SignError` declared, and
`parse(s: String): Int?` under option 0:

| Language   | Declared errors                                                 | Option 0                                                |
|------------|-----------------------------------------------------------------|---------------------------------------------------------|
| Python     | `def sign(text: str, /) -> int`, raising `SignError(Exception)` | `def parse(s: str, /) -> int \| None`                   |
| Java       | `public static int sign(String text) throws SignException`      | `public static @Nullable Integer parse(String s)`       |
| JavaScript | `export function sign(text)`, `@throws {SignError}`             | `export function parse(s)`, `@returns {number \| null}` |
| Rust       | `pub fn sign(text: impl ToArcString) -> Result<i32, SignError>` | `pub fn parse(s: impl ToArcString) -> Option<i32>`      |

C#, C++, and Lua are in the
[comparison](tom/claude-options-comparison.md#what-host-code-sees).

## Rationale

### Meeting developers where they are

Temper libraries are used from other languages, and their users bring
those languages' habits for handling failure.

- **The most widely used languages throw.** Python and JavaScript
  developers expect a failing call to raise or throw, and to catch it;
  so do Java and C# developers. Under declared errors, they get their
  language's own exception classes, with messages, causes, and stack
  traces. Under option 0, they get `None` or `null`, with no reason.
- **Languages widely regarded as good for reliable systems lean on
  result types.** Rust developers expect `Result<T, E>` and `?`. OCaml
  has exceptions too, but using them for failures callers should
  handle is generally considered poor taste, and libraries return
  `result` instead. Infrastructure C++ libraries often have to build
  with and without exceptions (`-fno-exceptions`), so they report
  failures as values. Under declared errors, Rust and C++ hosts get
  `Result` and `Expected` with a typed error, which works with
  exceptions off. Under option 0, they get `Option`, which says nothing
  about why.
- **Least surprise argues for each host's own idiom.** A JavaScript
  developer expects to wrap a call in `try`/`catch`, not to check
  whether its result is `null`, and a Rust developer expects to match on
  `Err`, not on `None`. Declared errors is the only one of the two that
  meets both groups, since results aren't first-class and so can be
  translated either way.

### Ambiguous nulls

A generic function may return `null` for reasons other than failure,
when `null` is a value it was given. If `null` also means "failed", a
caller can't tell the two apart, and a system that can't tell whether an
operation succeeded is less reliable. Option 0 runs into this wherever
null already means something:

- maps with nullable values, where `getOrNull` can't tell a missing key
  from a null value, so it's an error there;
- `OrNullJsonAdapter`, and a top-level JSON `null`, where decoding has
  to record failure in its context instead;
- promises of nullable values.

The [audit](tom/claude-option-no-failures-audit.md) found 8 such sites
across core, std, and the showcase libraries, each needing its own
answer. Under declared errors, a failure is never a value of the
function's result type, so there's nothing to confuse.

### Silent failures

The library migrations showed how failures go unnoticed:

- Under option 0, a call that now gives `T?` compiles without a check
  when its result goes into a nullable field or variable. Hrefine had
  five such sinks. In two, a bad allowlist entry gave a null allowlist,
  which the policy read as "any host": a security bug, found only by
  reading every caller. Kelpto had 13 ignored `Boolean` results.
- Checked results (an unused result is an error) catch the ignored
  `Boolean`s, all 13 of Kelpto's, but not a null stored where null is
  allowed, since that result *is* used. Telling a deliberate null from
  a dropped failure takes a mark on results that mean failure, which
  comes close to declaring errors again.
- Under declared errors, neither can compile silently: each failure is
  handled or declared.

Tom's view is that stored nulls are often what people want when they're
in the groove, though other times they aren't thinking about it, and
that nullables still exist under declared errors, so a null can be
stored by mistake there too.

### Failures in generated documentation

A declared failure is also documentation. Languages that don't check
exceptions still document them, in a form tools cross-reference: KDoc's
and Javadoc's `@throws`, JSDoc's `@throws {Type}`, C#'s
`<exception cref="…">`, Python docstrings' "Raises" sections, Swift's
`- Throws:`, and a `# Errors` section in Rust's docs, which Clippy's
`missing_errors_doc` asks for. Kotlin has no `throws` clauses, yet KDoc
has `@throws`, and its `@Throws` annotation tells Java callers.

Under declared errors, a translator knows each exported function's
failure types, so it can write these into the doc comments it
generates, linked to the error types' own documentation, without the
author repeating them. The prototype already writes JSDoc's `@throws`
and C#'s `<exception cref>`. An error type's doc comment then describes
a failure mode once, and every function that may fail with it points
there. A sealed root can list its variants, so a host user can see
every way a call may fail, which helps most in languages whose
compilers don't check it.

Under option 0, generated docs can only say that a result may be null,
in each host's spelling. Why it's null stays in prose, which a tool
can't cross-reference, unless a library defines a result type and
documents it.

### Pros and cons

|                                      | Declared errors                                                                          | Option 0                                                                                |
|--------------------------------------|------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| A failure says why                   | yes: a typed error with `message` and `cause`                                            | no: `null`, unless a library defines a result type                                      |
| Callers must handle                  | what's declared, checked by the compiler                                                 | nothing forces a check beyond the type `T?`; checked results catch ignored results only |
| Host APIs                            | exceptions or `Result`/`Expected`, typed per library                                     | nullable returns everywhere                                                             |
| Propagation                          | implicit, marked with `try`                                                              | by hand: `?? return null` or `x?`; about 330 sites in Wherewith's parser                |
| Callbacks                            | `map` and friends fail as their callbacks do, typed                                      | a callback returns `R?`; stopping early needs a loop                                    |
| Language surface                     | `throws`, `throw`, `orelse`, `catch`, `try`, error types, roots, error parameters, joins | nothing new beyond nullables, `return` as an expression, and `?`                        |
| Compiler source                      | about +7,900 lines                                                                       | about −2,900 lines                                                                      |
| Generated core and std, all backends | +4.0% over the shared base (C++ +9.3%, Rust +7.5%)                                       | −2.1% under the shared base                                                             |
| Library output                       | −4% to +6% against `main`                                                                | −4% to +8% against `main`                                                               |
| Later change                         | removing declared errors would break code                                                | adding declared errors later is additive, if their keywords stay reserved               |

Claude's [retrospective](tom/claude-retrospective.md) ranks declared
errors with required `try` first, then the common ground alone (`Bubble`
kept but demoted to a real failure that handlers alone catch), then
option 0 with checked results and a trailing `?`, then `main` as it is.
Option 0 could also be a first phase: ship the common ground and option
0, and add declared errors later if libraries miss them, at the cost of
changing host APIs twice
([as a first phase](tom/claude-option-no-failures.md#as-a-first-phase)).

### Alternatives considered

- **First-class results,** which Temper code can hold, store, and
  collect: generics work unchanged, but every exception backend then
  needs a result class wherever one may be held.
- **Keeping `Bubble`, demoted** to an ordinary failure that handlers
  alone catch: the special cases go, but failures still have no reason.
- **Several types per `throws`:** a union in signatures, which would
  widen host signatures and Rust's and C++'s result types; the three
  patterns above cover it.
- **Generic handlers catching any error:** hosts that erase the error
  parameter would swallow host exceptions there
  ([generic handlers](tom/claude-generic-handlers.md)).
- **Implicit conversion between error types,** as Rust's `?` with
  `From`: deferred, since 9 of 14 conversions in the libraries add
  context no factory could infer
  ([failure conversion](tom/claude-failure-conversion.md)).

## Compatibility

Any change other than extending `orelse` as syntactic sugar for a more
nuanced construct, like `try`/`catch`, is likely breaking, as is
anything that retires the *Bubble* type. Both prototypes break
existing code:

- **Declared errors** removes `Bubble`, `bubble()`, and `throws Bubble`,
  each with a message saying how to migrate (an error type, `null`, or
  `panic()`), and requires `try`.
- **Option 0** removes `throws`, `orelse`, and `Bubble`, and changes
  core's and std's signatures from failing to nullable.
- **Both** make builtins that failed panic instead (an index out of
  bounds, integer division by zero), so `orelse` around them no longer
  catches anything.

It is better to break early, while Temper and its libraries are in beta,
than later, when more code depends on today's behavior. The six library
migrations give an idea of the cost: from 5 to about 675 lines changed
per library.

Some choices are compatible to change later and some aren't:

- Option 0 first and declared errors later is additive, if `throws`,
  `orelse`, `try`, and `catch` stay reserved. The reverse is breaking.
- Under declared errors, allowing generic handlers, explicit causes
  (`new E(…) from x`), and conversion by convention later is compatible:
  each makes legal what's an error today. Removing implicit causes
  later wouldn't be, since hosts see causes.
- Removing `throws` from a function that no longer fails is compatible,
  since a `try` over nothing that propagates is accepted silently.
- Changing the failure an exported function can produce changes what
  host code catches or checks, on every backend; adding a variant isn't
  compatible in languages with exhaustive matching. Host-visible names
  belong in `temper.keep` ([RFC 677](../677-temper-keep/)).

## Implementation

Both prototypes are built, on branches of the temper repo, with the six
libraries migrated each way and passing on all seven backends.

### Declared errors

From the [spec's implementation notes](tom/claude-distilled-spec.md#implementation-notes):

- **Representation:** errors are a result type in TmpL
  (`TypeData::Result`). Joins are `TypeData::Join`, the sorted set of
  roots; targets write one as `Error` where a type goes. A handler is
  `Handled::Type` (one type) or `Handled::Roots` (each root of a join);
  there's no catch-all.
- **Exception backends** (Python, Java, JS, C#, Lua): errors are host
  exceptions under each root's class, with native `message` and
  `cause`. Handlers write the host's form (`except (A, B)`, a
  multi-catch, a `when` filter, `instanceof`, `temper.catch`'s list).
  Error parameters are erased from host signatures. Python's core
  errors also extend `ValueError` and `KeyError`.
- **Rust and C++:** `Result<T, E>` and `Expected<T, E>`, with
  `Infallible` and `core::Never` for "can't fail", and "try" forms of
  core's callback methods (`try_map`, `List::tryMap`).
- **Panics** are each runtime's own (Java `AssertionError`, Python a
  `BaseException`, C# `Panic`, plain `Error`s and strings on JavaScript
  and Lua, Rust's `panic!`); division by zero is checked by the runtime.
- **Generators:** the frontend wraps a failing generator body in a
  `catch` that throws `BrokenGenerator`. Where generators are TmpL state
  machines (Rust, C++, Java, C#), each state records the handler it's
  in, as an exception table.
- **Causes:** TmpL's `Throw` has a cause only where its value is a
  `New`, so no runtime decides whether an error has one yet.
- **Rethrowing:** C# writes `throw;` for its `catch` clause's own error,
  and `ExceptionDispatchInfo` for another, so stack traces survive.
- **Size and speed:** compiler binary +5.7% and std build time +5–6%
  against `main`; compiler source +11,535 −3,611 lines. C++'s and Rust's
  try forms and C#'s filters are the first places to look for savings.

### Option 0

From the [spec's implementation notes](tom/claude-option-zero-spec.md#implementation-notes):

- **Removed:** `Function::Throws`, TmpL's `OrElse`, `Bubble` and
  `MAY_BUBBLE`, the validator's failure checks, the interpreter's
  handlers, broken promises, and every backend's
  try/catch/`pcall`/`Result` lowering.
- **Fixed on the way:** nullable bugs that failures used to hide, in C#'s
  explicit-interface bridges, C++'s `NullableParam`, and Rust's
  upcasts of nullable interfaces.
- **`getOrNull`** has a typing check that `V` isn't nullable, until
  [RFC 684](../684-flat-options/README.md) settles non-null bounds.
- **JSON:** a `JsonDecodingContext` holds `failed`; list adapters add a
  nullable element's null through `decodeInto`.
- **Checked results** run once calls are resolved, walking up from each
  call through blocks and `if`s; `ignore(x)` translates as `x`.
- **Trailing `?`** settles into the same tree as `x ?? return null`, so
  typing and backends need nothing new.
- **Size:** compiler source +1,621 −4,472 lines; runtimes net −736.

### Order of work

From the [recommendation](tom/claude-recommendation.md#order-of-work):

1. The common ground, whichever option is chosen, including the bugs
   it settles ([common ground](tom/claude-common-ground.md#bugs-to-fix-as-part-of-the-rfc-work)).
2. The chosen semantics in the compiler.
3. Promise, generator, and host-boundary forms.
4. Syntax, as the team decides it.
5. Migrating `throws Bubble` code, with a rewriting tool.

## Testing

Each rule in both specs names its tests: settle cases in
`crates/temper-frontend/tests/settle/`, testkit programs in
`crates/temper-be-testkit/programs/` run on every backend, funtests,
and the CLI's tests. The six library migrations, each passing its tests
on all seven backends both ways, are the integration test.

### Declared errors

Testkit programs: `declared-errors`, `host-declared-errors`,
`errors-interop`, `error-causes`, `error-params`, `error-generators`,
`error-jumps`, `sealed-whens`, `panic-causes`, `host-exceptions`,
`host-error-tests`, `host-errors`, `test-assert-panics`, and, for the
open `Promise<T, E>` design, `error-async`, run nowhere yet. The
`settle-try/` cases cover required `try`.

```temper
export let sign(text: String): Int throws SignError {
  if (text.isEmpty) { throw new EmptyText(); }
  …
}

let a = Color.parse(text) orelse defaultColor;                         // fall back
let b = Color.parse(text) catch (e) { log(e.message); defaultColor };  // handle, with a reason
let c = lookup(name) orelse throw new LookupFailed(name);              // wrap, with a cause

test("input is rejected") {
  sign("x") catch (e) { assert(e is BadSign); 0 };
}
test("a bug panics") {
  test.assertPanics { ls[5]; }
}
```

Chromarite's `Color.parse`, and what hosts see:

```temper
public static parse(text: String): Color throws InvalidColor { parseCssColor(text) }
```

Python raises `InvalidColor`, with its `reason`; Java declares `throws
InvalidColor`; Rust returns `Result<Color, InvalidColor>`. The tours
print `'not a color' fails to parse: unknown color name`.

### Option 0

Testkit programs: `nullables`, `jump-values`, `json-adapters`,
`panics`, `panic-causes`, `async-turns`, `test-async`,
`test-assert-panics`, and `host-error-tests`; funtests
`control-flow/trailing-quest`, `types/date`, and `types/netresponse`.

```temper
export let parse(s: String): Int? { s.toInt32() }

let n = s.toInt32() ?? return null;       // pass absence on
let m = s.toInt32()?;                     // the same
let v = m.getOrNull(k) ?? 0;              // a map lookup with a default
ignore(editor.setLevel(heading, 2));     // dropping a result on purpose

test("input is rejected") {
  assert(parse("x") == null);
}
```

Chromarite's `Color.parse` gives `Color?`: `'Color | None'` in Python,
`@Nullable Color` in Java, `Option<Color>` in Rust. The tours print
`'not a color' fails to parse`, with no reason.

Hrefine's policy builder, where the silent sink was:

```temper
// Without `?? return null`, a null allowlist compiles and means any host.
public withHosts(hosts: List<String>): UrlPolicy? {
  let parsed = allowedHosts(hosts, false) ?? return null;
  new UrlPolicy(…, parsed, …)
}
```

## Documentation

For whichever proposal is chosen:

- **Function declarations and signatures:** what a function says about
  how it fails. Under declared errors, `throws E`, error types and
  their roots, and error parameters; under option 0, `T?` results,
  factories for constructors that could get bad data, and
  `@ignoredResult`.
- **`orelse`**, if it continues to exist, and `catch`, `try`, and `try
  do`; or, under option 0, `??`, the trailing `?`, and `ignore(…)`.
- **Panics:** which builtins panic, that nothing in Temper catches a
  panic, and `assertPanics`.
- **For host users, per backend:** what a failing function looks like
  from their language (the exception classes, or `Result` and
  `Expected`; or the nullable types), and how panics show.
- **Generated doc comments:** under declared errors, each translator
  writes its host's failure documentation (`@throws`, `<exception
  cref>`, "Raises", `# Errors`) from the declared error types, linked
  to their docs, so error types' doc comments should say what each
  failure means.
- **Migration** from `throws Bubble`, `bubble()`, and `orelse` around
  builtins that now panic.

## Open issues (if applicable)

The decision itself, from the
[comparison's questions](tom/claude-options-comparison.md#questions-for-the-team):

- Do Temper libraries owe host users their language's failure idiom, or
  is `null` plus library-defined results enough?
- For which operations must a caller learn *why* something failed
  (parsing, decoding, I/O)?
- Is declared errors' cost (about +8,000 lines of compiler source, a few
  percent of output) worth it?
- Ship option 0 first and add declared errors later, or settle on
  declared errors now?
- Whichever wins, checked results on `main` as their own PR, and `_ =`
  versus `ignore(…)`?

If declared errors:

- **Generic handlers,** through a reified "is this an `E`?" check
  ([RFC 670](../670-type-associated-operators/tom/claude-error-checks.md)).
- **`Promise<T, E>` and `Generator<Y, E>`,** which need default type
  arguments.
- **`error case`** declarations, parsed but not supported yet.
- **Mapping core's errors to hosts' standard ones** beyond Python's,
  as Java's `NoSuchElementException` and C#'s `KeyNotFoundException`
  for `MissingKey`.
- **`try`'s spelling,** which may still change.
- **`try` through non-escaping lambdas,** once
  [RFC 693](../693-escaping-fns/README.md) lets a callee promise not to
  keep one.
- **Explicit causes** (`new E(…) from x`), and **conversion by
  convention** (`F.from(e)`), both compatible to add later.
- Whether one type per `throws` and no generic handlers are the right
  first limits.

If option 0:

- **`as?`,** with Kotlin's guard idiom `let a = b as? A ?? return;`.
- **Bounds:** `<T extends AnyValue>` admits a nullable `T`, so
  `getOrNull` needs a special check until
  [RFC 684](../684-flat-options/README.md) decides non-null bounds; and
  C#'s nested nullables.
- **Ambiguous nulls:** the 8 sites where null already means something,
  each needing its own answer.
- **Library-defined result types:** whether std offers one shared shape,
  and the `Void` convention (`Boolean`, or a status type).
- **Stored nulls,** which checked results don't catch.
- Whether hand propagation is acceptable in parser-heavy code.
- Whether to reserve `try` and `catch` beside `throws` and `orelse`, so
  declared errors stay addable later.
