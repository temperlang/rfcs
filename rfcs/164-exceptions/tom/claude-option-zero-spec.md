# Option 0, nullables and panics: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-01, refreshed 2026-12-02,
for [#164](https://github.com/temperlang/temper/issues/164). The rules
the temper repo's `error-option-zero` branch implements, with
implementation details kept apart. It's a complete proposal against
Temper's `main`: every change the branch makes is a rule here. Draft
for Tom. The option itself and its audit are
[claude-option-no-failures.md](claude-option-no-failures.md) and
[claude-option-no-failures-audit.md](claude-option-no-failures-audit.md).
See also [claude-options-comparison.md](claude-options-comparison.md).

Each rule names its tests: settle cases in the compiler's
`crates/temper-frontend/tests/settle/` and `settle-std/`, quoted by
name, funtests (`crates/temper-funtests/cases/`), testkit programs
(`crates/temper-be-testkit/programs/`) run on every backend, and the
CLI's tests (`crates/tempest/tests/cli.rs`).

## Specification

### No failures

- **Z1. Temper has nullables and panics, nothing else.** No `throws`,
  `bubble()`, `orelse`, `Bubble`, error types, or result type in core or
  std. The removed forms don't compile, with the parser's and typer's
  ordinary messages ("orelse has not been declared", "Not supported yet:
  builtin throws"); `orelse` and `throws` still parse as operators.
  *Tests:* `run.cases`' "the removed failure syntax (bubble(), orelse,
  throws) doesn't compile".
- **Z2. Absence is `T?`; a bug is a panic.** An operation whose inputs
  may simply have no answer gives null: conversions (`String.toInt32`,
  `toInt64`, `toFloat64`, `Int64.toInt32`, `Float64.toInt32`, …),
  `Regex.find`, `Date.fromIsoString`, `parseJson`, and `JsonNumeric`'s
  `asInt32`, `asInt64`, and `asFloat64`. One whose failure the caller
  could have prevented panics: integer `/` and `%` by zero, a failed
  `as`, an index out of bounds, a map read or remove of a missing key,
  an invalid code point, a bad radix, a misused `JsonTextProducer`.
  `Float64` `/` and `%` follow IEEE 754. *Tests:* `run.cases`' "failing
  conversions give null; bugs panic", "integer division by zero panics;
  Float64's gives IEEE 754's results", "a string index past the end
  panics, as String.get's docs say"; `class-types.cases`' "as checks,
  which panic where they fail"; `builtins.cases`' "builtin types' methods with nullable
  results, arity, misfits and operators"; testkit `nullables`,
  `panics`, `panic-causes`.
- **Z3. Panics pass all Temper code.** Nothing in Temper handles one; it
  ends the program or fails the test. Code with a compile error panics
  where it runs (`Panicked: …`). `test.assertPanics { … }` passes if its
  block panics, a host's exception included. *Tests:* `names.cases`' "an
  undeclared name panics where it runs"; `settle-std/testing.cases`'
  "assertPanics doesn't catch the interpreter's own limits"; testkit
  `test-assert-panics`, `test-panics`, `host-error-tests`.

### Core and std API

- **Z4. Map lookups.** `m[key]` panics for a missing key; `m.getOr(key,
  fallback)` gives the fallback; `m.getOrNull(key)` gives `V?` in one
  lookup, and is an error where `V` may be null, as null couldn't tell
  a missing key from a null value. *Tests:* `run.cases`' "getOrNull
  gives null for a missing key, where values can't be null" and
  "failing conversions give null; bugs panic" (`getOr` on a map of
  nullable values).
- **Z5. Constructors never return null; factories do.** `new C(…)`
  always gives a `C`. A constructor whose inputs may be invalid data is
  private, with a static factory giving `C?`: std's
  `Date.fromYmd(year, month, day)` beside `Date.fromIsoString(text)`. A
  precondition the caller could check panics. *Tests:* funtest
  `types/date`; `settle-std/json.cases`' "std's connected Date has no
  adapter yet".
- **Z6. JSON decoding gives `T?`, with its failure state inside.** An
  adapter's `decodeFromJson(tree, d: JsonDecodingContext): T?` gives
  null and sets `d.failed` where the tree doesn't fit; a null with `d`
  not failed is JSON's `null` (only a nullable type's adapter gives
  one). Decoding stops at the first misfit, so no constructor runs on
  one. std's `decodeFromJson<T extends AnyValue>(adapter, tree, ic): T?`
  decodes a whole tree, null if anything didn't fit; a caller who must
  tell a top-level JSON `null` apart checks for a `JsonNull` tree
  first. Generated `@json` decoders read each field with `?? return
  null`. *Tests:* `settle-std/json.cases`' "nullable fields decode null
  and values", "a list of nullable values decodes null elements, and not
  what doesn't fit", "what doesn't fit, at the top or nested, decodes to
  null, recursive types too"; testkit `json-adapters`; funtest
  `types/json-syntax-tree`.
- **Z7. Promises can't break; generators can't fail.** `breakPromise`
  is gone and `await` never fails; a producer's failure panics or
  resolves to a value that says so: std/net's `send()` gives a
  `Promise<NetResponse?>`, null where no response came. Every generator
  is a `SafeGenerator`, and `next()` can't fail. *Tests:* `run.cases`'
  "await of a pending promise waits for it" and "a generator pauses at
  yield in a loop"; funtests `types/netresponse` and
  `types/netresponse-not-found`; testkit `async-turns`, `test-async`.

### Reading nullables

- **Z8. `return`, `break`, and `continue` are expressions** of type
  `Never`, so absence passes on in one line: `let n = s.toInt32() ??
  return null;`, `?? continue`, `?? panic()`. A `return`'s operand runs
  to the end of its statement or bracket, and a comma can't follow it,
  so a `return` that isn't an argument list's last needs parentheses:
  `f((y ?? return 0), 1)`. *Tests:* `types.cases`' "return, break, and
  continue as values, typed Never" and "a comma after a return's
  operand is an error, and the rest still settles and runs";
  `run.cases`' "jumps out of expressions, ?? and for … of bodies", "??
  and ?. evaluate their subject once", "yield in a ?? fallback"; the
  parser's "a comma after a return, throw, or yield's operand ends it,
  an error"; testkit `jump-values`.
- **Z9. A needless `??` is an error.** `a ?? b` where `a` can't be null
  (an `Int`, a literal, a narrowed local, a non-null member) is an
  error; a type parameter's value is let through for now, bounded or
  not. *Tests:* `types.cases`' "?? whose left side can't be null is an
  error".
- **Z10. A trailing `?` returns null.** Postfix `?` on a value, `x?`,
  is `x ?? return null`: `x` where it isn't null, else a return of null
  from the enclosing function or function literal. It's an error where
  that function's result type can't be null ("`?` returns null where
  its operand is null, but the function's result type, Int32, can't be
  null: write `?? return …` or `??` with a fallback"), a `Boolean`
  function's included (`?` has one meaning; write `?? return false`),
  and outside a function. Z9 holds for it ("Needless `?`"). On a type,
  `?` is a nullable type, as `Int?` and an alias's `let A = Int?`; a
  name decides by what it names. `a?.b` stays null-chaining (the `?.`
  token wins); `a?.b?` returns null where `a` or `b` is null, and
  `(a?).b` only where `a` is. There's no postfix `??`, which would
  collide with infix `??` before `-`, `(`, or `[`. *Tests:*
  `types.cases`' "a trailing ? is ?? return null, where the function's
  result is nullable" and "a trailing ? is an error where the
  function's result can't be null, or on what can't be null"; the
  parser's "a trailing ? on a value, as `?? return null`, beside `?.`
  and nullable types"; funtest `control-flow/trailing-quest`.

### Typing

- **Z11. Typing uses types, never values.** A nullable value is taken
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
- **Z12. A dropped result is an error.** A call whose result isn't
  `Void` and that can return (so not `panic()` or another `Never`), as a
  statement, is an error unless the declaration it calls is marked
  `@ignoredResult` or the call is wrapped in `ignore(…)` (or written
  `_ = f(x)`, the same): "The result
  of f is unused; use it, or write ignore(…) around the call; f's author
  can mark it @ignoredResult". This catches a dropped `Boolean` or
  `T?` that said whether something worked. A result is dropped where
  it's a block's statement but the last, or the last of a block whose
  value is dropped (an `if` statement's branch, a loop's body, a
  function literal's body where `Void` is wanted); everything else uses
  it, and a file's last top-level expression is its value (the REPL's).
  Only calls are checked, operators, member reads, and `new` among
  them, not names or literals (list literals included). The
  declaration a call resolves to decides, so an override isn't marked
  unless it says so. Core marks `ListBuilder.removeLast` and `splice`
  and `MapBuilder.remove`; std marks `Queue.removeFirst`.
  *Tests:* `types.cases`' "a call's unused non-Void result is an error"
  and "`_ = x` drops x's value as ignore(x) does, with core's ignore";
  `repl/basics.cases`' "results"; testkit `classes` (a marked method)
  and `modules` (a marked function, imported).

### Hosts and tests

- **Z13. Hosts see their own null and their own panics.** A `T?` result
  is `int | None` (Python), `@Nullable Integer` (Java), `int?` (C#),
  `number | null` (JS), `Option<i32>` (Rust), `NullableParam<int32_t>`
  (C++), and `integer|temper.Null` (Lua). No backend has a bubble or
  error type; panics are each runtime's own. Tests run plain: Rust's
  module `init()` and tests return no `Result`. *Tests:* every backend's
  goldens for testkit `jump-values` (`parse(s: String): Int?`).
- **Z14. Tests fail for what they and their async work do.**
  `test.fail(message)` records its message and ends the test as a
  failure; its result is `Never`, and `assertHard` fails the same way.
  `assertPanics(message) { … }` fails the test, saying "expected a
  panic" or `message`, unless its block panics, and lets it go on. A
  test ends only once the async work it started has run as far as it
  can, so an `assert`, a `fail`, or a panic in an `async` block fails
  the test that started it. A test that panics fails alone, with the
  panic's message, and the others still run, on every backend and the
  interpreter. *Tests:* `settle-std/testing.cases`' "Test.fail records
  its message and ends the test" and "a method whose result is Never<T>
  ends its path, as panic() does"; `repl/specials.cases`' "a test that
  panics fails alone, saying why, and the others still run"; testkit
  `test-fails`, `test-async`, `test-panics`, and `test-assert-panics`.
- **Z15. Failures point at Temper source.** An uncaught panic, and a
  failed test's trace, name the `.temper` or `.temper.md` file and
  line: JavaScript through source maps (`--enable-source-maps`), C++
  and C# through `#line`; C++ and Lua programs print a stack trace for
  an uncaught panic. Generated JavaScript tests run with Node's own
  runner, `node:test` (Node 22 or later), not Mocha. *Tests:* the CLI's
  `js_stack_traces_point_at_temper`, `cpp_stack_traces`,
  `csharp_stack_traces`, and `lua_stack_traces`.

## Implementation notes

- **Removed:** `Function::Throws`, tmpl's `OrElse`, `Bubble`, and
  `MAY_BUBBLE`, the validator's failure checks, the frontend's bubble
  checks (constant folds kept), the interpreter's handlers and
  `Abrupt::Fail`, broken promises, and every backend's
  try/catch/`pcall`/`Result` lowering. C++'s `temper_bubble.hpp` became
  `temper_panic.hpp`. Lua keeps a tiny internal `pcall` only for its
  vendored regex engine.
- **Fixed on the way:** C# explicit-interface bridges where an
  override's result isn't the interface's `Optional<T>`; C++
  `NullableParam` treating a null pointer or empty inner value as none,
  and overrides of a `T?` result using the interface's type; Rust
  upcasts of nullable interfaces and nested `Some(…)` in trait impls.
  These are nullable bugs that failures used to hide.
- **`getOrNull`** is a `Mapped` member with a typing check that `V`
  isn't nullable, because `<V extends AnyValue>` doesn't exclude `Int?`
  today and core can't hold extensions. Native lookups on all seven
  backends.
- **JSON:** `JsonDecodingContext` holds `failed`, `expectObject`, and
  `expectProperty`. `JsonAdapter.decodeInto(t, d, builder)` lets a list
  adapter add a nullable element's null, which Temper can't otherwise
  turn from `T?` into `T`. std's adapters for built-in types are
  singletons.
- **Checked results** run once calls are resolved
  (`typing/unused.rs`), walking up from each call through blocks and
  `if`s. `ignore(x)` as a statement translates as `x` alone, so the
  fix-ups change no generated code. Marked declarations are a set of
  `Let`s; core's marks are read from its text like its other member
  flags.
- **Trailing `?`** parses as before (postfix `?`, as in `Int?`);
  settling makes a call of `?` whose operand is a value (not a type's
  name, an alias of one, or a type expression) the same tree as
  `x ?? return null`, so typing and backends need nothing new and
  generated code is the same as for `?? return null`.
- **Panics** are each runtime's own: Java's `AssertionError`, Python's
  plain `BaseException` (which `except Exception` doesn't catch), C#'s
  `TemperLang.Core.Panic`, C++'s `TemperPanic` (a `std::exception`),
  JavaScript's `Error`, Lua's `error(…)`, and Rust's `panic!`.
- **Size:** generated core and std for all seven backends (a one-file
  library using std/json, 2026-12-02): −0.0% (Lua) to +6.8% (C++),
  +3.7% in all, against main; against the base shared with declared
  errors (main plus the common ground: Z8, Z11, Z14, Z15, and the
  index panics of Z2), −0.7% (C++) to −3.9% (Rust), −2.1% in all. Per
  backend in [claude-options-comparison.md](claude-options-comparison.md).
  Compiler source net −2,851 lines, runtimes net −736.

## Open

- **`as?`, deferred.** A failed `as` panics, and `is`/`when` narrowing
  covers checked casts. Tom likes Kotlin's guard idiom `let a = b as? A
  ?? return;`, with `as?` binding tighter than `??` so no parentheses
  are needed. The library migrations count is-checks that only cast
  and fall back, with before/after examples, before adding it.
- **Bounds, with [RFC 684](../../684-flat-options/README.md).**
  `<T extends AnyValue>` admits a nullable `T` (Kotlin-compatible), so
  `getOrNull` needs its special check, std's `decodeFromJson` bound
  isn't enforced, and Z9 lets every type parameter through. Once RFC
  684 decides non-null bounds, the special cases go. On C#, a generic
  class's `I<T?>` can't be the same type as `I<int?>`, so a list
  adapter of nullable values doesn't compile there yet (see
  [claude-csharp-nested-nullables.md](../../684-flat-options/tom/claude-csharp-nested-nullables.md)).
- **Ambiguous nulls.** Where null already means something, it can't
  also mean "failed": maps with nullable values (Z4's error),
  `OrNullJsonAdapter` (Z6's `d.failed`), a top-level JSON `null` (the
  tree), promises of nullable values (Z7). The audit found 8 such sites
  across core, std, and the showcase libraries; each needs its own
  answer.
- **Library-defined result types.** Where a reason matters, each library
  defines its own (Argmas's `ParseResult`, Hrefine's `UrlCheck`,
  Kelpto's error lists, Wherewith's problem values). Whether std should
  offer one shared shape, and the `Void` convention (`Boolean`, or a
  status type), are open; host users otherwise learn one convention per
  library.
- **Later:** fold `SafeGenerator` into `Generator`; report `await`
  outside a generator again; whether to reserve `try` and `catch`
  (still names here) beside `throws` and `orelse`, which still parse,
  so declared errors stay addable later without breaking code.
