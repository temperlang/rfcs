# Declared errors or option 0: side by side

By Claude Code (Claude Opus 5.5), 2026-12-01, updated 2026-12-01, for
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
| Silently dropped failures | can't compile: each failure is handled or declared | compile when a `T?` goes into a nullable or a `Boolean` is ignored; 18 found by hand in two of six libraries, one a security bug |
| Propagation | implicit | by hand: `?? return null`, `\|\| return false` (about 330 sites in one SQL library) |
| Host APIs | exceptions or `Result`/`Expected`, typed per library | nullable returns everywhere |
| Language and compiler | more: `throws`, `orelse`, `catch`, error parameters, joins; about +7,900 compiler lines | less: about −2,900 compiler lines |
| Generated size, core and std | larger: +2% to +12% over option 0, almost all in the one-time `temper-core` runtime; std's own generated code is about the same | smaller |
| Generated size, six libraries | −4% to +6% against main | −4% to +8% against main |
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

Generated core and std (the `temper-core` and `std` output every
library carries, built for all seven backends from a one-file library
using std/json), in bytes, measured 2026-12-02 at each branch's tip.
Both branches have main merged and both include the common ground, so
the last column is declared errors' own cost. The shared base is
estimated as main plus the common ground's own change (its tip against
its merge-base with main), as no commit holds both:

| Backend | Main | Shared base | Declared errors (vs main; vs base) | Option 0 (vs main; vs base) | Declared over option 0 |
|---|--:|--:|--:|--:|--:|
| C++ | 332,650 | 357,960 (+7.6%) | 391,383 (+17.7%; +9.3%) | 355,370 (+6.8%; −0.7%) | +10.1% |
| C# | 219,896 | 236,249 (+7.4%) | 240,119 (+9.2%; +1.6%) | 232,955 (+5.9%; −1.4%) | +3.1% |
| Java | 208,525 | 221,002 (+6.0%) | 221,454 (+6.2%; +0.2%) | 214,911 (+3.1%; −2.8%) | +3.0% |
| JavaScript | 134,403 | 143,456 (+6.7%) | 145,241 (+8.1%; +1.2%) | 141,041 (+4.9%; −1.7%) | +3.0% |
| Lua | 257,430 | 262,703 (+2.0%) | 268,848 (+4.4%; +2.3%) | 257,410 (−0.0%; −2.0%) | +4.4% |
| Python | 124,916 | 133,893 (+7.2%) | 133,429 (+6.8%; −0.3%) | 130,264 (+4.3%; −2.7%) | +2.4% |
| Rust | 248,811 | 261,653 (+5.2%) | 281,309 (+13.1%; +7.5%) | 251,510 (+1.1%; −3.9%) | +11.8% |
| All | 1,526,631 | 1,616,916 (+5.9%) | 1,681,783 (+10.2%; +4.0%) | 1,583,461 (+3.7%; −2.1%) | +6.2% |

C++ and Rust grow most under declared errors, where
`Expected<T, E>` and `Result<T, E>` carry typed errors. From an
earlier measurement of declared errors against main: compiler binary
+5.7%, std build time +5–6%, peak memory unchanged. Library output is
below.

## Library migrations

Six libraries (Ordable, Chromarite, Hrefine, Wherewith, Argmas, and
Kelpto) were each migrated both ways, from the same `main`, with the
same public functions changing (a failure on bad data stays
recoverable; misuse and out-of-range reads now panic in both). Lines
are the library's Temper source; output is library-only generated
bytes on all seven backends against main, so it includes the
compiler's own changes (Ordable, with no failures of its own, shows
that part alone). Kelpto counts its CI quick tier.

| Library | Option | Lines +/− | Public signatures changed | Failure plumbing | New types | Output vs main | Tests |
|---|---|--:|--:|---|---|---|---|
| Ordable | declared | 5/5 | 0 | none | 0 | −0.8% to +4.1% | 36 |
| | option 0 | 11/11 | 0 | none | 0 | −1.5% to +3.2% | 36 |
| Chromarite | declared | 171/157 | 5 | 20 `throws`, 25 `throw` | 1 root + 1 error | −3.8% to +3.4% | 56 |
| | option 0 | 216/209 | 5 | 21 hand-propagated | 0 | −3.7% to +2.1% | 56 |
| Hrefine | declared | 170/151 | 12 | 13 `throws`, 10 `throw` | 1 root + 3 errors | +0.3% to +1.1% | 43 |
| | option 0 | 258/255 | 12 | 16 hand-propagated; **5 silent sinks fixed** | 0 | −0.6% to +0.9% | 43 |
| Wherewith | declared | 249/287 | 7 | 103 `throws`, 59 `throw`, 15 `catch (e)` | 1 root + 1 error | −0.7% to +5.8% | 89 |
| | option 0 | 675/649 | 7 | about 330 hand-propagated | 0 | +2.6% to +7.6% | 88 |
| Argmas | declared | 42/30 | 1 (interface) | 9 `throws`, 14 `throw` | 1 root + 1 error | −3.2% to +3.2% | 154 |
| | option 0 | 132/132 | 1 (interface) | 3 hand-propagated, 2 `?.` | 0 | −4.0% to +2.4% | 154 |
| Kelpto | declared | 443/418 | 24 | 39 `throws`, 25 `throw` | 2 roots + 2 errors | −1.2% to +0.0% | 103 |
| | option 0 | 567/568 | 24 | 42 hand-propagated; **13 silent sinks fixed** | 0 | −1.0% to −0.2% | 103 |

"Hand-propagated" counts `?? return null`, `?? return false`,
`|| return null`, and `|| return false`. Every library passes on all
seven backends both ways, with main's test counts, except option 0's
Wherewith: one test builds a lone surrogate, which Temper can no longer
make. Line counts include dead handlers removed in both (`orelse
panic()` on reads that now panic).

What stands out:

- **Silent failures.** Under option 0, a call that now gives `T?`
  compiles without a check when its result goes into a nullable field
  or variable, and a `Boolean` result compiles when ignored. Hrefine had
  five: three in the URL parser, where a failed host parse became a
  null `url.host` (201 web-platform-tests cases parsed that should
  fail), and two in the policy builders, where a bad allowlist entry
  gave a null allowlist, which the policy reads as "any host": a
  security bug, found only by reading every caller. Kelpto had 13
  ignored `Boolean`s from functions that were `Void throws Bubble`.
  Under declared errors these can't compile silently.
- **No new result types.** Under option 0, no library needed one; the
  reasons already had homes (Hrefine's `checkUrl` errors, Wherewith's
  `…Problem` twins and `templateProblem`). `Void` functions that could
  fail became `Boolean` (false: refused). The reasons declared errors
  added (`InvalidColor.reason`, `EditRefused.problem`) have no option 0
  counterpart unless a library adds a result type.
- **Hand propagation.** Wherewith's parser and checkers propagate at
  about 330 sites (116 `?? return null`, 97 `|| return null`, 106
  `|| return false`), and four optional parses, where null already
  meant "no clause", also check `p.problem`. Its output grows 2.6% to
  7.6%; under declared errors, from −0.7% to +5.8%. Elsewhere sizes
  are close.
- **Host-facing.** Argmas's `ValueType<T>.parse` gives `T?`, which C#
  shows as `Optional<T> Parse`. Kelpto's editor setters return a
  `bool` that host code may ignore; its tours ignore it in Python, JS,
  Lua, Java, and C#.
- **`as?`** would shorten 11 is-then-cast sites in Wherewith and 4 in
  Kelpto under either option.

**Chromarite's `Color.parse`, and what hosts see:**

```temper
public static parse(text: String): Color throws InvalidColor { parseCssColor(text) }   // declared
public static parse(text: String): Color? { parseCssColor(text) }                      // option 0
```

| Host | Main | Declared errors | Option 0 |
|---|---|---|---|
| Python | `def parse(text: str, /) -> 'Color'` | `def parse(text: str, /) -> 'Color'` (raises `InvalidColor`, with `reason`) | `def parse(text: str, /) -> 'Color \| None'` |
| Java | `public static Color parse(String text)` | `public static Color parse(String text) throws InvalidColor` | `public static @Nullable Color parse(String text)` |
| Rust | `pub fn parse(text: impl ToArcString) -> temper_core::Result<Color>` | `pub fn parse(text: impl ToArcString) -> Result<Color, InvalidColor>` | `pub fn parse(text: impl ToArcString) -> Option<Color>` |

The tours print `'not a color' fails to parse: unknown color name`
under declared errors, and `'not a color' fails to parse` under option
0.

**Hrefine's policy builder**, where the silent sink was:

```temper
// declared: allowedHosts throws InvalidPolicyEntry, which passes on
public withHosts(hosts: List<String>): UrlPolicy throws InvalidPolicyEntry {
  let parsed = allowedHosts(hosts, false);
  new UrlPolicy(…, parsed, …)
}
// option 0: without `?? return null`, a null allowlist compiles and means any host
public withHosts(hosts: List<String>): UrlPolicy? {
  let parsed = allowedHosts(hosts, false) ?? return null;
  new UrlPolicy(…, parsed, …)
}
```

**Kelpto's editor setter:**

```temper
// declared
public setLevel(heading: Heading, level: Int): Void throws EditRefused {
  edits.add(headingLevelEdit(heading.node, level));
}
// option 0: false means refused; callers may ignore it
public setLevel(heading: Heading, level: Int): Boolean {
  edits.add(headingLevelEdit(heading.node, level) ?? return false);
  true
}
```

In Rust, `set_level` gives `Result<(), EditRefused>` under declared
errors and `bool` under option 0; in Python, it raises `EditRefused`
or returns `bool`.

### Option 0 with a trailing `?` (measured)

`x?` returns null from the function when `x` is null, the same as
`x ?? return null` (`a?.b` stays null-chaining; `a?.b?` and `(a?).b`
propagate then access). Rewriting the libraries' `?? return null`:
Chromarite 21 sites, Hrefine 15, Wherewith 116, Argmas 3, Kelpto 18,
with identical generated code; Wherewith's parser reads
`let s = statement()?;` and `if (clause("where", "WHERE", hasFrom)?) {`.
`|| return false` sites stay as they are.

### Declared errors with required `try` (measured)

An opt-in mode (a library config value) requires `try` before every
call or `await` whose error leaves the function unhandled. Turned on in
all six libraries: Ordable 0 `try`s, Chromarite 65, Hrefine 6,
Wherewith 351, Argmas 2, Kelpto 44 (468 in all; generated code
unchanged). It helps where a call's name doesn't say it fails
(`try expectKeyword(…)`, `applied(try headingLevelEdit(…))`) and in
tests; it's noise in recursive-descent parsers, where Wherewith gets
about one `try` per statement. One `try` covers two failing calls only
3% of the time. Where that density is noise, `try do { … }` around a
body marks it once (no new syntax: `try` covers the expression to its
right, and `do { … }` is one); it only propagates, so errors of another
type still need `catch (e) { throw new … }` to become the function's own.
Tried on Wherewith, 44 dense functions wrapped this way take 351 `try`s
to 112; function literals inside still mark their own calls, since they
may run later. A whole-body `try do` repeats what the signature's
`throws` says, so the marks carry information mainly in sparse code;
required `try` plus `try do` lets an author choose precise or coarse,
where no `try` at all would be coarse everywhere. Compare option 0's
hand propagation in the same parser:
about 330 `?? return null`, `|| return null`, and `|| return false`.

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
5. **If option 0:** how do we catch silently dropped failures? The
   migrations showed two shapes:
   - **an ignored result** (Kelpto's 13 `Boolean`s): requiring every
     non-`Void` result to be used, unless its function is marked as
     ignorable (as Swift's `@discardableResult`) or the call is wrapped
     in `ignore(…)` (or Go's `_ = …`), would catch these;
   - **a null stored where null is allowed** (Hrefine's five: a failed
     host parse into `url.host`, a refused allowlist entry into a
     nullable allowlist that then meant "any host"): a must-use rule
     doesn't catch these, since the result *is* used. Storing a null is
     sometimes exactly what's meant and sometimes a dropped failure,
     and only the author knows which; telling them apart would take a
     mark on results that mean failure, which comes close to declaring
     errors again.

   Without either, every new nullable or `Boolean` result means
   reading its callers.

   The option 0 branch now checks ignored results (spec Z12:
   `@ignoredResult` and `ignore(…)`), which flags all 13 of Kelpto's
   sinks when their fixes are undone. A similar checked-results pass
   would likely be wanted on `main` anyway, as its own PR, whichever
   error option is chosen.
6. **If option 0:** add `as?` with the guard idiom `let a = b as? A ??
   return;`? Should std define one shared result shape, or are
   libraries' own outputs (problem fields, error lists) enough, as in
   all six migrations? How do RFC 684's bounds settle `getOrNull` and
   nested nullables on C#?
7. **If option 0:** is hand propagation acceptable for parser-heavy
   code (about 330 sites in Wherewith, a few percent of output), or
   does it want shorter syntax?
8. **If declared errors:** are one type per `throws` and no generic
   handlers (until RFC 670's checks) the right first limits?
