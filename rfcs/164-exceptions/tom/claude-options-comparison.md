# Declared errors or option 0: side by side

By Claude Code (Claude Opus 5.5), 2026-12-01, for
[#164](https://github.com/temperlang/temper/issues/164), for the team
meeting of 2026-12-02. Both options are built as prototypes on branches
of the temper repo, from the same common ground: `error-custom-kinds`
(declared errors, [spec](claude-distilled-spec.md)) and
`error-option-zero` (nullables and panics only,
[spec](claude-option-zero-spec.md)). This page compares them; it
doesn't pick one.

## In short

| | Declared errors | Option 0 |
|---|---|---|
| A failure says why | yes: a typed error with `message` and `cause` | no: `null`, unless a library defines a result type |
| Where it went wrong | host stack trace from the `throw` on Python, Java, C#, JS, Lua (Rust and C++ `Result`/`Expected`: none yet) | none for absence; panics alone carry traces |
| Callers must handle | what's declared (`throws E`), checked by the compiler | nothing forces a check beyond the type `T?` |
| Host APIs | exceptions or `Result`/`Expected`, typed per library | nullable returns everywhere |
| Language and compiler | more: `throws`, `orelse`, `catch`, error parameters, joins; about +7,900 compiler lines | less: about −2,900 compiler lines |
| Generated size (std) | larger: about +1% (Python) to +8% (Rust) | smaller: about −2% to −5% |
| Bugs | panic, never caught | panic, never caught |

## The two options

**Declared errors.** A function says what it may fail with, `throws E`,
where `E` is one error type under its library's own sealed root. Callers
handle errors with `orelse` (a fallback) or `catch (e)` (with the
error), or let them pass. Errors carry a `message` and a `cause`, and
each backend presents them as its host's own: exception classes in
Python, Java, C#, JS, and Lua, `Result`/`Expected` values in Rust and
C++. Functions that take callbacks are generic over their callbacks'
errors (`throws E`). Bugs panic, and no handler ever catches a panic or
a host's own exception.

**Option 0.** Temper has no failures, only nullables and panics. What
may have no answer returns `T?`, read with `??`, `?.`, and null checks;
`?? return null` passes absence on. Bugs panic. Where a reason matters,
a library defines its own result type. Core and std change shape where
null alone was ambiguous: `getOrNull` for maps, `Date.fromYmd` as a
factory, JSON decoding that records misfits in its context, and
promises that can't break.

## The same code both ways

| Task | Declared errors | Option 0 |
|---|---|---|
| Parse, with a default | `s.toInt32() orelse 0` | `s.toInt32() ?? 0` |
| Parse, passing failure on | `let port(s: String): Int throws ParseError { s.toInt32() }` | `let port(s: String): Int? { s.toInt32() }` |
| Parse, mid-function | `let n = s.toInt32();` (propagates; `try` optional) | `let n = s.toInt32() ?? return null;` |
| Parse, with a reason | `s.toInt32() orelse throw new BadPort(s)` (cause: the `ParseError`) | a library's own result type, as `PortResult` |
| Map key, with a default | `m.getOr(k, 0)` or `m[k] orelse 0` | `m.getOr(k, 0)` or `m.getOrNull(k) ?? 0` |
| Map key, missing is a bug | `m[k] orelse panic()` | `m[k]` (panics) |
| Map key, passing on | `m[k] orelse throw new NoSuchUser(k)` | `m.getOrNull(k) ?? return null` |
| Decode JSON | `Point.jsonAdapter().decodeFromJson(parseJson(text), ic) orelse null` | `decodeFromJson(Point.jsonAdapter(), parseJson(text) ?? return null, ic)` |
| Decode JSON, why it failed | `catch (e) { when (e) { is JsonSyntaxError -> …; is JsonShapeError -> … } }` | null only; no reason |
| `map` with a callback that may fail | `texts.map { t => t.toInt32() } orelse []` (fails as its callback does) | `texts.map { t => t.toInt32() }` gives `List<Int?>`; stopping at the first bad one is a `for` loop with `?? return null` |
| Writing such a function | `let mapAll<T, R, E>(xs: List<T>, f: fn (T): R throws E): List<R> throws E` | `let mapAll<T, R>(xs: List<T>, f: fn (T): R): List<R>` |
| Await | `let body = await response.bodyContent orelse null;` | `let body = await response.bodyContent;` (can't fail) |
| A request with no response | `await request.send() orelse …` (`BrokenPromise`, caused by the host's error) | `await request.send() ?? …` (`Promise<NetResponse?>`) |
| Test: input is rejected | `assert((sign("x") orelse null) == null)`, or `sign("x") catch (e) { assert(e is BadSign); 0 }` | `assert(parse("x") == null)` |
| Test: a bug panics | `test.assertPanics { ls[5]; }` | the same |

## What host code sees

One public function, `sign(text: String): Int throws SignError` declared,
and `parse(s: String): Int?` under option 0, from each branch's backend
goldens (testkit `errors-interop` and `jump-values`; option 0's shown
exported).

| Language | Declared errors | Option 0 |
|---|---|---|
| C++ | `temper::core::Expected<int32_t, std::shared_ptr<SignError>> sign(temper::core::Str const & text)` | `core::NullableParam<int32_t> parse(core::Str const & s)` |
| C# | `public static int Sign(string text)`, doc `<exception cref="SignException">`; `SignException : ErrorsInteropException : Exception` | `public static int? Parse(string s)` |
| Java | `public static int sign(String text) throws SignException` (unchecked: `SignException extends ErrorsInteropException extends RuntimeException`) | `public static @Nullable Integer parse(String s)` (boxed) |
| JS/TS | `export function sign(text)`, JSDoc `@returns {number}` `@throws {SignError}`; `SignError extends Error` | `export function parse(s)`, JSDoc `@returns {number \| null}` |
| Lua | `function sign(text)`, `---@return integer`; raises with `error(e)`, caught with `pcall` and `temper.instance_of` | `function parse(s)`, `---@return integer\|temper.Null` |
| Python | `def sign(text: str, /) -> int`, raising `SignError(Exception)`, `str(e)` the message, `__cause__` the cause | `def parse(s: str, /) -> int \| None` |
| Rust | `pub fn sign(text: impl ToArcString) -> Result<i32, SignError>`, with `Display` and `std::error::Error` | `pub fn parse(s: impl ToArcString) -> Option<i32>` |

Under declared errors, a host gets its language's own failure idiom and
a reason. Under option 0, every host gets `null` or its option type,
with no reason; Java's `int` result becomes a boxed `Integer`.

## Costs and benefits

| | Declared errors | Option 0 |
|---|---|---|
| Host APIs | Idiomatic exceptions or results, with message, cause, and type | Null or options everywhere; a failure's reason only where a library defines one |
| Where a failure shows | At the call that failed, with its message and causes | Where a null is first used, maybe far from the cause, unless checked |
| Language surface | `throws`, `throw`, `orelse`, `catch`, `try`, error types, roots, error parameters, joins | Nothing new beyond nullables and `return` as an expression |
| Rules to learn | One type per `throws` and its three patterns; no generic handlers yet; wrapping at promise and generator boundaries | Absence versus bug; constructors versus factories; ambiguous nulls |
| Callbacks | `map` and friends fail as their callbacks do, typed | A callback returns `R?`; stopping early needs a loop |
| Core and std | Errors per domain (`ParseError`, `MissingKey`, `JsonError`, `TemporalError`, …), messages that don't echo input | `T?` results, `getOrNull`, `Date.fromYmd`, a JSON decoding context, unbreakable promises |
| Libraries | One error convention across libraries and hosts | One result convention per library, if any |
| Run-time cost | Plain results; a failing call throws, or returns `Result`/`Expected` on Rust and C++ | Nullable numbers box on the JVM, and cost across calls on .NET |
| Later change | Removing declared errors would break code | Adding declared errors later is additive, if their keywords stay reserved |
| Open work | Generic handlers ([RFC 670](../../670-type-associated-operators/tom/claude-error-checks.md)), `Promise<T, E>`, `error case`, size review | `as?`, non-null bounds ([RFC 684](../../684-flat-options/README.md)), C#'s nested nullables, result type conventions |

## Compiler impact and generated size

Changes against the shared common ground, from git (compiler source is
`crates/*/src`; runtimes are `crates/*/runtime`; declared at its last
commit before merging main, option 0 at its second commit):

| Lines | Declared errors | Option 0 |
|---|--:|--:|
| Compiler source | +11,535 −3,611 (net **+7,924**) | +1,621 −4,472 (net **−2,851**) |
| Runtimes | +3,837 −1,355 (net **+2,482**) | +759 −1,495 (net **−736**) |
| Tests and goldens | net +60,280 | net −13,370 |
| core and std | +384 −325 | +244 −207 |

Generated output, from two different measurements, so read them as
directions rather than a match:

| Backend | Declared errors, std output, vs main | Declared errors, less the common ground's share (derived) | Option 0, a one-file std/json library, vs the common ground |
|---|--:|--:|--:|
| C# | +11.9% | ≈ +3.8% | −2.2% |
| Java | +7.2% | ≈ +0.8% | −3.1% |
| JavaScript | +9.2% | ≈ +2.0% | −2.9% |
| Lua | +4.8% | ≈ +2.6% | −2.6% |
| Python | +8.2% | ≈ +0.7% | −3.5% |
| Rust | +13.8% | ≈ +8.2% | −4.8% |

Declared errors against main (with the common ground): compiler binary
+5.7%, std build time +5–6%, peak memory unchanged. C++ isn't in either
measurement. The library migrations below measure both options on the
same base.

## Library migrations

To be filled from the migrations of the six showcase libraries, each
done both ways, in copies. Lines changed are the library's own source;
output sizes are each backend's generated bytes against the library's
version before migration.

| Library | Option | Lines changed | Notable patterns | C++ | C# | Java | JS | Lua | Python | Rust | Tests |
|---|---|--:|---|--:|--:|--:|--:|--:|--:|--:|---|
| Argmas | declared | | | | | | | | | | |
| Argmas | option 0 | | | | | | | | | | |
| Chromarite | declared | | | | | | | | | | |
| Chromarite | option 0 | | | | | | | | | | |
| Hrefine | declared | | | | | | | | | | |
| Hrefine | option 0 | | | | | | | | | | |
| Kelpto | declared | | | | | | | | | | |
| Kelpto | option 0 | | | | | | | | | | |
| Ordable | declared | | | | | | | | | | |
| Ordable | option 0 | | | | | | | | | | |
| Wherewith | declared | | | | | | | | | | |
| Wherewith | option 0 | | | | | | | | | | |

Patterns worth counting: `?? return null` lines; is-checks that only
cast and fall back (where `as?` would help); library result types added
or removed; error types and roots declared; `orelse panic()` that
became plain code.

## Questions for the team

1. **Host APIs:** do Temper libraries owe their host users their
   language's failure idiom (exceptions, `Result`), or is `null` plus
   library-defined results enough?
2. **Reasons:** for which operations must a caller learn *why* it
   failed (parsing, decoding, I/O), and is a library result type an
   acceptable way to say so?
3. **Cost:** is declared errors' size and compiler cost (about +8,000
   lines of compiler source, a few percent of output) worth it, against
   option 0's removals?
4. **Order:** ship option 0 first and add declared errors later if
   libraries miss them (keeping `try`, `catch`, `throws`, and `orelse`
   reserved), or settle on declared errors now?
5. **If option 0:** add `as?` with the guard idiom `let a = b as? A ??
   return;`? Should std define one shared result shape? How do RFC
   684's bounds settle `getOrNull` and nested nullables on C#?
6. **If declared errors:** are one type per `throws` and no generic
   handlers (until RFC 670's checks) the right first limits?
