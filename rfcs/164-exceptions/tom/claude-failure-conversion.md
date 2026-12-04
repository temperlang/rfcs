# Converting failures by convention: worth it?

By Claude Code (Claude Opus 5.5), 2026-12-04, for
[#164](https://github.com/temperlang/temper/issues/164). Suggestions
only.

Mike's notes ([mike-thoughts.md](mike-thoughts.md), "Converting by
convention" and "Only for failures") suggest that where a function
declared `throws F` calls something throwing another error type `E`,
the compiler applies a conventional static factory on `F`, say
`F.from(e: E)`, implicitly. This weighs that against the
[distilled spec](claude-distilled-spec.md), where S4 already offers
three patterns (same-library root, compose at the call site, wrap with
a cause) and S6's joins let one handler take several libraries'
errors.

## What the libraries do today

Every site in the declared-errors branches (`error-custom-kinds`) of
the six showcase libraries, plus core and std, where one error becomes
another error. Tests have none: they handle with `orelse panic()`,
`orelse null`, or a fallback.

| Where | Sites | From → to | What the site adds |
| --- | --- | --- | --- |
| Argmas `values` | 3 | `ParseError` → `InvalidValue(text, reason)` | the input and one of two reasons |
| Chromarite `css`, `named` | 2 | `ParseError`, `MissingKey` → `InvalidColor(text, reason)` | the input and a reason |
| Kelpto-md `walk` | 1 | kelpto-core's `EditConflict` → `EditRefused("edits overlap")` | a fixed message |
| std `json` adapters | 3 | `ParseError` → `JsonShapeError("expected Float64")`, … | the wanted type |
| std `temporal`, `fromIsoString` | 4 | `ParseError` (3), `InvalidDate` (1) → `InvalidIsoDate()` | nothing |
| std `temporal`, `decodeFromJson` | 1 | `InvalidIsoDate` → `JsonShapeError("expected Date")` | the wanted type |
| Hrefine, Ordable, Wherewith, core | 0 | | |

**14 sites in all**, every one an inline `orelse throw new X(…)`; no
`catch (e) { throw new … }` and no helper function converts. Classified:

- **Same conversion, no context (a factory could replace): 5**, in two
  functions: `fromIsoString`'s four and Kelpto's one.
- **Conversion adding context (a factory can't infer it): 9.** The
  input text, a reason that differs between sites with the same source
  type (Argmas's `ParseError` means "out of range" in one place and
  "not a number" in another), or the type a JSON adapter wanted.
- **Pass-through that joins handle: 0.** S4 keeps joins out of
  `throws`, so no function lets two libraries' errors pass; joins
  appear only where a handler takes them.

Nearby but outside the idea: Hrefine turns null into an error 7 times
(`Host.parse(input) ?? throw new InvalidHost()`), and Wherewith turns
errors into data 7 times (`catch (e) { problem = e.problem; null }`).
Mike's "only for failures" excludes both.

## Examples

**1. std `Date.fromIsoString`, the best case.** Today:

```temper
public static fromIsoString(isoString: String): Date throws TemporalError {
  …
  let day   = isoString.slice(beforeDay,    end)       .toInt32(10) orelse throw new InvalidIsoDate();
  let month = isoString.slice(beforeMonth,  afterMonth).toInt32(10) orelse throw new InvalidIsoDate();
  let year  = isoString.slice(String.begin, strIndex)  .toInt32(10) orelse throw new InvalidIsoDate();
  return new Date(year, month, day) orelse throw new InvalidIsoDate();
}
```

Under the convention, with a factory on the declared type:

```temper
export sealed interface TemporalError extends Error {
  @failureFactory  // hypothetical; or a naming convention
  public static fromParseError(e: ParseError): TemporalError { new InvalidIsoDate() }
}
…
  let day   = isoString.slice(beforeDay,    end)       .toInt32(10);
  let month = isoString.slice(beforeMonth,  afterMonth).toInt32(10);
  let year  = isoString.slice(String.begin, strIndex)  .toInt32(10);
  return new Date(year, month, day);
```

Three tails go, three factory lines come. And the last line quietly
changes meaning: `new Date` throws `TemporalError`, the declared type,
so no conversion applies and an `InvalidDate` passes through where the
documentation promises an `InvalidIsoDate`. Today's spelling says which.

**2. Kelpto's `toDocument`.**

```temper
public toDocument(): MarkdownDocument throws EditRefused {
  let splices = blockSplices(root, blockEdits.toList());
  new MarkdownDocument(editAll(root, edits.toList(), splices) orelse throw new EditRefused("edits overlap"))
}
```

A `KelptoMdError.fromEditConflict` factory would remove the tail. It is
the only conversion in the library, so the factory costs more than it
saves, and it becomes public API (below).

**3. Argmas's `IntType.parse`: context the factory can't see.**

```temper
public parse(text: String): Int throws InvalidValue {
  integerText(text, "2147483647", "2147483648").toInt32() orelse throw new InvalidValue(text, "out of range")
}
```

`InvalidValue.fromParseError(e)` has no `text`, and `ParseError` (by S3)
doesn't echo its input, so the converted error would be worse than
today's. The same holds for Chromarite and std's JSON adapters.

**4. Chromarite's `parseNamed`: a conversion too broad.**

```temper
Color.fromList(Space.srgb, intToUnit([namedColors.get(lower) orelse throw new InvalidColor(name, "unknown color name")]).toList())
```

A function-wide `MissingKey` → `InvalidColor` factory would also
convert every other map lookup in the body, including ones that mean a
bug. Today the conversion is exactly where the author meant it.

**5. Mike's example, retryable versus malformed (hypothetical `net`
library).** Today, with joins:

```temper
export sealed interface CatalogFailed extends Error {}
export class TryLater(public url: String) extends CatalogFailed {}
export class Unusable(public url: String) extends CatalogFailed {}

export let loadCatalog(url: String): Catalog throws CatalogFailed {
  let body = fetchText(url) orelse throw new TryLater(url);
  do {
    Catalog.decodeFromJson(parseJson(body), NullInterchangeContext.instance)
  } catch (e) {
    throw new Unusable(url)
  }
}
```

The `do … catch` already converts a whole block's errors, of any
libraries (its binding is their join), in one place, with the cause
attached and the URL kept. A factory pair (`fromNetError`,
`fromJsonError`) would drop both lines but lose `url`, unless the
caller's context leaks into the factory somehow.

## What it would cost

- **Lines saved:** at most 5 tails across 14 sites, offset by 2 or more
  factory declarations. About zero net.
- **A convention or decorator, and lookup rules:** which names count,
  which factory wins when `E` fits several (`ParseError` and
  `CoreError`), a join needing one factory per root (error if one is
  missing), and error parameters, which can't be converted at all (S7's
  reason: no reified "is this an `E`?").
- **Joins blur it:** a call throwing a join would convert root by root,
  so one failing call could reach several factories.
- **Where the cause goes:** S2 attaches a cause only to `throw new` in
  a handler, decided statically (tmpl's `Throw` has a cause only where
  its value is a `New`). A factory is an ordinary call that may return
  an existing error, which S2 says never gains a cause. The convention
  needs a new rule ("factories must return `new`" or "the compiler sets
  the cause on whatever comes back"), reopening the dynamic "has one
  yet?" check the branch removed.
- **Hidden control flow:** a call's error changes type with nothing
  at the call site to say so; adding a factory changes code elsewhere.
- **Host-facing:** Temper has only per-class private, so a factory the
  function's module calls must be public, and appears in every
  backend's API as `TemporalError.fromParseError(…)`, meaningless to
  host users.
- **Errors or nothing:** a surprising conversion can't be flagged as a
  warning, only allowed silently or refused.
- **Keep Temper light:** a third conversion mechanism beside `orelse
  throw new` and `catch`, for 5 sites.

**With required `try`:** an implicitly converted call still leaves the
function, so it would need `try`, and `try` would then mean "propagates,
maybe as something else." The comparison doc's measurement found `try`
noisy only where calls already pass through unchanged; conversion sites
are rare and already marked by their `orelse throw`.

## Prior art: Rust's `?` and `From`

Rust does exactly this, and it's common: `?` on a `Result<T, E>` in a
function returning `Result<U, F>` calls `F::from(e)` if `F` implements
`From<E>`. Libraries declare those conversions in bulk with `thiserror`'s
`#[from]`, and applications often skip typed errors with `anyhow`. The
experience supports this note's counts: Rust code adds context with
`.context("reading config")` (anyhow) or `map_err` far more than it
relies on bare `From`, because a converted error without the input or
the step that failed is hard to act on, and `#[from]` is discouraged
when one source type can arise in several places that need different
messages. Rust also needs `?` at every call, so its conversions are at
least visible where they happen; Temper propagates implicitly (or with
`try`), so an implicit conversion would be less visible than Rust's.

## Alternatives

- **Joins plus today's wrap (status quo).** Covers all 14 sites, keeps
  context and causes, and `do { … } catch (e) { throw new X(…) }`
  already converts a block at once.
- **`orelse throw F.from(e)` with a helper.** Works today, but by S2 a
  helper's error thrown in a handler gets no cause, which is a quiet
  trap. Worth a sentence in S2's docs; no language change.
- **An explicit `rethrows as F` clause.** Visible in the signature,
  but still converts every call in the body (example 4's problem) and
  still needs factories and the cause rule.

## Causes from helpers

Under the static cause rule, only a `throw new F(…)` written in a
handler takes the handled error as its cause, so an error made by a
helper (`orelse throw F.from(e)`) has none. Options: document it (a
helper that wants a cause takes the caught error as an argument and
sets it, if constructors may accept an explicit cause); or let an error
class's constructor take an optional `cause` argument, which makes
chaining explicit everywhere at the cost of one more rule about the
reserved `cause` name. No library site needs it today, so the first is
enough for now.

## Recommendation

**Leave it out.** Of 14 conversions, 9 carry context a factory can't
infer, 5 could use one, and those save no lines once the factories are
written. Joins already make the cross-library case (Mike's example) a
single `do … catch`. The costs touch S2's cause rule, the public API,
and hidden control flow. Adding it later is backward compatible, since
it only makes code legal that is an error today, so revisit it if
I/O-heavy libraries show many identical, context-free conversions.
