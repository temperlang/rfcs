# Thoughts on RFC 738, decimal and bigint types

By Claude Code (Claude Opus 5.5), 2026-12-23, for
[#738](https://github.com/temperlang/temper/issues/738). A working
doc, distilled from a survey of hosts and a discussion with Tom and
Mike in December 2026. All Temper syntax here is hypothetical.

## Tom's answers so far

From the discussion on 2026-12-18:

- **Markets:** as many as we can reach, especially where support
  across languages is lacking and there are potential customers.
- **Rounding modes:** the full set that others need, not a curated
  subset.
- **Run-time checks only on some backends are fine.** Not every
  guarantee has to be static everywhere.
- **Scale specs as types** (`Fixed<Cents>`) may be OK, but a library
  needs many more specs than cents.
- **Representation by digit count:** worth exploring; fewer digits are
  sometimes enough and sometimes not.
- **Throw or panic:** throw a declared error where failure depends on
  data, or where checking in advance is expensive; panic only for
  programmer error. Division by zero starts as a panic, to revisit if
  a reason to differ turns up (2026-12-23).
- **Methods for every operation now;** operator overloading is looked
  at later (2026-12-23).
- **Plain integers underneath:** Temper's markings (value types,
  connected types) may let some values be stored as plain numbers.

## Recommendation in brief

1. **`std/bigint`** first: an arbitrary `BigInt`, connected to the
   host's own type on C#, Java, JavaScript, and Python, pure Temper
   on C++, Lua, Rust, and the interpreter.
2. **`std/decimal`** next: an arbitrary-precision `Decimal` (a
   `BigInt` coefficient and an exponent) in pure Temper, exact for
   `+`, `-`, and `*`, rounding only where a call names a policy. No
   global context and no default rounding mode.
3. **Fixed point** as separate concrete types by range (`Fixed15`,
   `Fixed18`, `BigFixed`), each generic over a spec type, for speed
   and compile-time scale safety. A money library builds on all of
   it.
4. **Temper owns the text:** one parse grammar and one format on
   every backend, with round trips tested everywhere. Host parsers
   and formatters only behind a Temper-side check.
5. **Methods first.** Comparison, equality, hashing, and
   interpolation come from RFC 670; arithmetic operators and literals
   are separate, later proposals.

## Why this shape

- **Hosts agree on big integers, not on decimals.** C#, Java,
  JavaScript, and Python have standard arbitrary integers with the
  same semantics apart from division rounding. Their decimals differ
  in precision, equality, and text: Java's `BigDecimal` is arbitrary
  with scale-sensitive `equals`, Python's `Decimal` rounds every
  operation to a thread context (28 digits by default), C#'s
  `decimal` is 96 bits, and JavaScript's decimal is a stage 1 TC39
  proposal that normalizes `1.20` to `1.2`. C++, Lua, and Rust have
  neither in their standard libraries.
- **Number text left to hosts goes wrong.** #554 (`Float64.toString`
  differs per backend) and #556 (number parsing accepts different
  non-JSON inputs per backend) show it. For decimals the text *is* the
  value (`1.10` versus `1.1`), so Temper must own both directions.
- **Rules fix rounding per operation, and scale as data.** Laws and
  standards mostly say *where* and *how* to round (per line, per
  invoice, per conversion; half up, round down), and take the scale
  from the currency, instrument, or token, often known only at run
  time. Static scales are mostly storage: SQL `DECIMAL(p, s)`
  columns, wire fields, COBOL records. So the general type takes
  policies as values, and fixed-scale types are an optimization with
  a safety bonus, not the main model.
- **The usual failures** are hidden contexts (Python's thread
  context, Go shopspring's package-global division precision, Scala's
  silent 34 digits), surprising default modes (half-even in C#'s
  `Math.Round` and Python's `round`, half away from zero in SQL),
  rounding after every operation (rate times quantity times price
  rounded twice), and digits lost without an error (SQL Server's
  derived types capped at 38 digits, C#'s 28 places). Each design
  choice below avoids one of them.
- **No new core numeric types.** RFC 663's D3 lists what each one
  costs (literals, operators, conversions, overflow rules, and host
  mappings on seven backends). These are std classes with methods, no
  implicit conversions, and host mappings only where exact.

## Proposal

### `BigInt`

- **Operations:** `of(Int)`, `of64(Int64)`, `parse`, `plus`, `minus`,
  `times`, `negate`, `abs`, `div` and `rem` (truncating, like `Int`),
  `floorDiv` and `floorMod`, `divRem`, `pow(Int)`, `shiftLeft`,
  `shiftRight`, `signum`, `compare`, `toInt32`, `toInt64`,
  `toFloat64` (correctly rounded), `toString(radix)`.
- **Failures:** division by zero panics, as integer `/` does under
  RFC 164 (the caller can check cheaply, so it's programmer error).
  `toInt32` and `toInt64` out of range, and `parse` of bad or
  oversized text, throw declared errors, since they depend on data.
- **Pure limbs:** base 10^4 in `Int32`, so a limb product plus carry
  stays under 2^31 on every backend, Lua 5.1's doubles included.
  Decimal limbs make parsing, formatting, and scaling by powers of ten
  cheap, which is most of what `Decimal` asks of it. Schoolbook
  multiplication only; Karatsuba isn't worth its code at money and
  JSON sizes.

### `Decimal`

- **Model:** `coefficient: BigInt` times 10^`exponent: Int32`, read
  only. `scale` is `-exponent`. No NaN, no infinities, no signed
  zero.
- **Exact operations:** `plus`, `minus`, `times`, `negate`, `abs`,
  `compare`, `movePoint(n)`, `stripZeros`, `fromFloat64` (every
  double is a finite decimal).
- **Narrowing operations** each take a `RoundingPolicy` and round
  exactly once: `divide(other, policy)`, `round(policy)`,
  `toFloat64()` (correctly rounded, the one fixed mode, as IEEE
  requires), and conversions into fixed types. Computing exactly and
  rounding once into a policy is what stops double rounding.
- **No global or thread state.** Nothing reads a context the caller
  didn't pass.

### Rounding

- **Modes, the full set:** an enum covering Java's eight, Python's
  `ROUND_05UP`, and ECMA-402's two other half modes, with plain names:

  | Temper (proposed) | Java | Python | ECMA-402 |
  |---|---|---|---|
  | `awayFromZero` | `UP` | `ROUND_UP` | `expand` |
  | `towardZero` | `DOWN` | `ROUND_DOWN` | `trunc` |
  | `ceiling` | `CEILING` | `ROUND_CEILING` | `ceil` |
  | `floor` | `FLOOR` | `ROUND_FLOOR` | `floor` |
  | `halfAwayFromZero` | `HALF_UP` | `ROUND_HALF_UP` | `halfExpand` |
  | `halfTowardZero` | `HALF_DOWN` | `ROUND_HALF_DOWN` | `halfTrunc` |
  | `halfEven` | `HALF_EVEN` | `ROUND_HALF_EVEN` | `halfEven` |
  | `halfCeiling` | | | `halfCeil` |
  | `halfFloor` | | | `halfFloor` |
  | `zeroFiveUp` | | `ROUND_05UP` | |
  | `unnecessary` | `UNNECESSARY` | | |

  `unnecessary` throws when the result isn't exact, which also gives
  exact division (`divide(b, toScale(2, unnecessary))`) without a
  second method. Java's `UP`/`DOWN` and the `HALF_UP` that means away
  from zero are a known source of confusion; plain names avoid it.
- **No default mode, anywhere.** Defaults differ across hosts exactly
  at the halves where tax rules care, so every call names one.
- **`RoundingPolicy`:** a plain value of a target and a mode. Targets:
  a scale (`toScale(2, halfEven)`), significant digits
  (`toSignificant(6, halfAwayFromZero)`, as EU Regulation 1103/97's
  euro conversion rates need), or an increment
  (`toIncrement(fiveCents, halfAwayFromZero)`, with `fiveCents` a
  `Decimal` 0.05, for Swiss or Canadian cash rounding). Code in tax, cash, and conversion paths passes
  policies around, and tests them against the regulations' own
  examples.

### Equality and hashing (`1.0` versus `1.00`)

- **`==` by value:** `1.0 == 1.00`, as in C#, Python, and TC39.
  Java's `BigDecimal.equals` compares scale too, which breaks
  `HashMap` keys; Temper's own `Equating` decides, never the host's.
- **Hashing** the normalized form (trailing zeros stripped), so it
  agrees with `==`.
- **`Comparing`** a total order by value; with no NaN, its `equal`
  agrees with `==`.
- **Scale is kept and visible:** `1.10` formats as `1.10`, as C#,
  Java, and Python do and money display wants. Code that cares about
  representation compares `scale` too, or calls a `sameRepresentation`
  method.
- **`MapKey`:** waits for the same question on `Int64`, still a TODO
  in core.

### Text

- **Parsing:** exactly the JSON number grammar (optional `-`, no `+`,
  no leading zeros, ASCII digits, optional fraction and exponent), in
  Temper, identical on every backend, as #556 expects of numbers. Caps
  on digit count and exponent are part of the API (an input like
  `1e999999999` must not expand to digits). A lenient parser
  (`+`, `_` separators) only if a library asks.
- **`toString`:** General Decimal Arithmetic's to-scientific-string
  ([GDA](https://speleotrove.com/decimal/)): `1.10`, `1E+3`,
  `1.0E-7`. Java's `BigDecimal.toString` and Python's `str(Decimal)`
  already implement it, which gives two free cross-checks.
- **`toPlainString`** (never an exponent) and **`toFixed(policy)`**.
- **Round trips:** `parse(x.toString())` gives `x` with the same
  scale, on every backend, as a required test.
- **`BigInt`:** the JSON integer grammar for `parse`, plus radixes for
  `toString`. Python's `int(str)` accepts `_`, whitespace, and
  non-ASCII digits, and JavaScript's `BigInt("0x10")` accepts hex, so
  connected parsing checks the text in Temper first.
- **Locale formatting** is out of scope (see below).

### Fixed point

Separate concrete types by range, sharing a sealed interface, rather
than one type whose storage follows a digit count computed in the type
system (that would need compile-time magic in core):

| Type | Storage | Exact digits | Fast on |
|---|---|---|---|
| `Fixed15<S>` | integer-valued `Float64` | 15 | every backend, JavaScript and Lua 5.1 included |
| `Fixed18<S>` | `Int64` | 18 | C++, C#, Java, Lua 5.3+, Python, Rust |
| `BigFixed<S>` | `BigInt` | unbounded | where `BigInt` is connected |

- **Why three.** On JavaScript, Temper's `Int64` is a wrapped `bigint`,
  about 4 times slower than a `number` for money arithmetic; on
  Lua 5.1 it's a table of halves, hundreds of times slower. IEEE
  doubles behave identically everywhere, so integer-valued `Float64`
  is correct on every backend and fast on the slow two. `Int64` at
  scale 2 or 4 covers invoices and ledgers. Crypto amounts (ERC-20
  `uint256`, 18 decimals) need `BigFixed`.
- **Specs:** `S` is a spec class giving scale (and maybe a digit
  limit). Mixing `Fixed18<Cents>` with `Fixed18<Mills>` is a compile
  error from ordinary nominal generics. Overflow and rounding are
  checked at run time. Every narrowing names its target spec and a
  mode (`a.times(rate, Cents, halfEven)`), so it rounds once. The
  library ships many specs: each ISO 4217 currency's minor units,
  general scales, and significant-digit specs for rates. Users define
  their own.
- **Getting `S`'s scale without a value:** RFC 670's resolution
  covers it (a supporter for the spec, filled in by the compiler), so
  values stay one number. Until that lands, the spec can travel as a
  field, at one pointer per value.
- **Overflow** throws a declared error (checking ahead costs as much as
  the operation). Division by zero panics, as for `BigInt`.
- **Products** need a double-width intermediate before rescaling:
  `i128` in Rust, `__int128` in GCC and Clang (`_mul128` on MSVC),
  `Math.BigMul` in C#, `Math.multiplyHigh` in Java 9+, any `int` in
  Python, and a pure two-word product elsewhere.
- **Conversions** to and from `Decimal` are exact (or throw, going
  into a fixed type that can't hold the value).

## Per backend

`BigInt` connects where the host's type matches exactly after thin
adapters for division, remainder, and text. `Decimal` and the fixed
types are pure Temper everywhere at first, with conversions for host
callers, so `==`, hashing, and text stay Temper's.

### C++

- **`BigInt`:** pure, a generated class over a limb vector. No Boost
  or other dependency.
- **`Decimal`:** generated class; text in and out.
- **Fixed types:** plain structs holding one `double` or `int64_t`,
  RFC 668 value types; operators can be overloaded for host callers.

### C#

- **`BigInt`:** `System.Numerics.BigInteger` itself; `/` already
  truncates.
- **`Decimal`:** a generated class, with `ToSystemDecimal()` (throws
  past 28 places or out of range) and `FromSystemDecimal`.
- **Fixed types:** `readonly struct`s; operator overloads possible for
  host callers (RFC 676).

### Java

- **`BigInt`:** `java.math.BigInteger` itself; `divide` truncates.
- **`Decimal`:** a generated class with exact `toBigDecimal()` and
  `fromBigDecimal` (both use an arbitrary coefficient and an `int`
  scale). Host code must not rely on `BigDecimal.equals` for keys.
- **Fixed types:** classes until Java has value classes; the 128-bit
  product needs a pure fallback on Java 8.

### JavaScript

- **`BigInt`:** the native `bigint`, zero bundle bytes. It's also
  `Int64`'s host type, so the two can't be told apart at run time;
  both keep `@mayDowncastTo(false)`. `JSON.stringify` throws on a
  `bigint`, which host callers should know.
- **`Decimal`:** a generated class, about the size of decimal.js-light
  (see costs). TC39's Decimal isn't a connection target: it's stage 1,
  bounded to 34 digits, and normalizes scale.
- **Fixed types:** `Fixed15` is fast only as a bare `number`. A
  one-field class costs about 3 times the arithmetic, so this wants
  single-field value types that erase to their field on hosts without
  value types (an RFC 668 follow-up, useful to every wrapper type).

### Lua

- **Everything pure.** No LuaRocks module fits generated code (C
  builds, GPL, or 5.3+ only). `BigInt` limbs in `Int32` work on
  doubles and integers alike. `Fixed15` is the fast fixed type on 5.1
  and LuaJIT; `Fixed18` is fast on 5.3+ only. Metatables can give host
  callers operators.

### Python

- **`BigInt`:** `int` itself. `//` floors, so `div` adapts.
  `int(str)` and `str(int)` raise past 4,300 digits by default; the
  adapter converts in chunks rather than touching the process-wide
  `sys.set_int_max_str_digits`.
- **`Decimal`:** a generated class with exact `to_decimal()` and
  `from_decimal`, converting under an explicit context, never the
  thread's. Python is the one host where connecting may pay: pure
  scaled `int` arithmetic is only about 1.3 times faster than C
  `decimal`, so pure `Decimal` over `int` will be slower than native.
  Revisit after benchmarks.
- **Fixed types:** classes; dunder methods can give host callers
  operators.

### Rust

- **`BigInt`:** pure, a generated struct over `Vec<i32>`. No
  `num-bigint` unless measurements demand it.
- **`Decimal`:** generated struct; `Clone`, not `Copy`.
- **Fixed types:** `#[repr(transparent)]` `Copy` structs with
  `PhantomData<S>`; `std::ops` implementations possible for host
  callers.

## Costs

Estimates for pure code, from comparable JavaScript libraries and the
bytes per line of an existing Temper library's minified output:

| Piece | Temper lines | JS min / gz if pure | Notes |
|---|---|---|---|
| `BigInt` core | 600 to 900 | 16 to 24 / 4 to 6 KB | zero bytes on JS; connected on 4 hosts |
| `Decimal` over `BigInt` | 600 to 900 | 16 to 24 / 4 to 6 KB | decimal.js-light is 12.8 / 5.5 KB |
| Fixed types and specs | 400 to 700 | 10 to 18 / 3 to 5 KB | specs table adds data |

For comparison, minified and gzipped: big.js 3.0 KB, bignumber.js
8.7 KB, decimal.js 12.8 KB. Only programs that import a module pay for
it.

Measured on one machine (December 2026), a price at scale 2 times a
quantity at scale 4, rescaled with half-even and summed, in
nanoseconds per operation:

| Host | Representation | ns |
|---|---|---|
| JavaScript (Node 24) | integer-valued `number`, checked | 8.6 |
| JavaScript | `bigint` wrapped to 64 bits (`Int64` today) | 35 to 39 |
| Python 3 | `int` | 270 |
| Python 3 | `decimal.Decimal` with `quantize` | 360 |
| Lua 5.1 | doubles holding integers | 95 |
| Lua 5.1 | emulated `Int64` | about 42,000 |

On C++, C#, Java, Rust, and Lua 5.3+, a scaled `Int64` is a machine
integer: a few nanoseconds, against tens to hundreds for any
arbitrary-precision decimal.

## Deliberately left out

When in doubt, leave it out. Each of these can come back with its own
case.

- **IEEE decimal128 as the type.** Rounds silently past 34 digits (a
  long JSON number isn't exact), brings back NaN, infinities, signed
  zero, and cohorts, and is the largest pure implementation (2,000 to
  3,000 lines), built on 64-bit arithmetic that's slow exactly where
  it would be pure. Only Boost.Decimal and Python's `Decimal` with a
  decimal128 context match it exactly.
- **A C#-compatible 96-bit decimal as the type.** Native on one host,
  emulated on six, and still not enough for JSON's arbitrary numbers
  or crypto. A bounded fixed type already covers the fast path.
- **Type-level integers** (`Decimal<P, S>` with `Add` and `Max` in
  types). One backend of seven (C++) expresses them; Rust's const
  generic expressions are unstable, and the rest erase. Precision
  grows on every `*`, so something must cap and squeeze, which is
  where SQL Server's users lose digits. And rules rarely fix scale
  statically. Named specs and named targets catch the same mixing.
- **Declared decimal types** (Ada's `delta 0.01 digits 14`). New
  syntax for what a spec class already gives.
- **Arithmetic operators and literals,** for now. RFC 670 covers
  comparison, equality, hashing, and interpolation, not `+` or `*`.
  An arithmetic follow-up, and a `dec"19.99"` tag (not a suffix: `d`
  already means `Float64`), are separate proposals. `Decimal` division
  stays a method in any case, since it needs a policy.
- **Hidden contexts and default modes** of any kind.
- **Math functions** (square roots, logarithms, powers with decimal
  exponents) and **locale formatting** (grouping, currency symbols).
  The second belongs to a money or formatting library.
- **Currencies in std.** ISO 4217 data, `Money`, allocation without
  lost cents, cash rounding, and VAT policies go in a money library on
  top, with tests taken from tax authorities' and regulations' own
  examples, run on all seven backends.
- **Host dependencies** (Boost, `num-bigint`, `rust_decimal`) in
  generated C++ and Rust.
- **Fixing `Float64` text (#554, #556) here.** Related, and could
  share code (shortest digits, correctly rounded parsing), but
  separate.

## Testing

- GDA's `dectest` vectors ([speleotrove.com](https://speleotrove.com/decimal/))
  for arithmetic, rounding modes included.
- Round trips of text for both types on every backend.
- Connected `BigInt` checked against the pure fallback on the same
  inputs, especially division signs, Python's digit limit, and odd
  text that host parsers accept.
- Regulation examples (EU 1103/97, HMRC VAT, cash rounding) for the
  money library.

## Open questions

1. **Scope of this RFC:** `BigInt` and `Decimal` only, with fixed
   types in their own RFC, or all three together?
2. **Where fixed types live:** std, or a library first (lighter), with
   only a connected wide multiply added to std if it needs one?
3. **A 38-digit fixed type** (two `Int64` words) for SQL
   `DECIMAL(38, s)` and COBOL's 31 digits, or let `BigFixed` cover
   them until measurements say otherwise?
4. **Limits:** default caps on digits and exponent in `parse`, and
   whether exact operations whose results grow huge (adding
   `1e1000000` to `1e-1000000`) need a cap too.
5. **Value-type erasure:** raise single-field erasure for RFC 668 now,
   since `Fixed15`'s speed on JavaScript depends on it?
6. **Host-facing types:** should Java and Python callers see Temper's
   `Decimal` class with conversions (proposed), or get `BigDecimal`
   and `decimal.Decimal` at the boundary (RFC 676)?
7. **Rounding mode names:** plain names as above, or Java's?
8. **JSON:** should std's JSON keep number text so `Decimal.parse`
   can read it exactly? JSON Schema's `multipleOf` and JSONPath's exact
   comparisons want it.
9. **Mike's type-level arithmetic:** is there a concrete case where it
   catches a real bug that a named target spec doesn't? If not, record
   it as rejected.
