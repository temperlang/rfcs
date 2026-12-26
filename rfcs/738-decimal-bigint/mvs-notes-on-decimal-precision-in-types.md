# Notes on decimal precision in types

Mike S.'s notes, written up by Claude Code (Claude Opus 5.5) on
2026-12-24 from a voice note, with a look at feasibility. A working
doc for [#738](https://github.com/temperlang/temper/issues/738). All
Temper syntax here is hypothetical.

It's a response to open question 9 in [tom/claude-thoughts.md](tom/claude-thoughts.md):
*is there a concrete case where type-level arithmetic catches a real
bug that a named target spec doesn't?*
[decimal-rounding-examples.md](decimal-rounding-examples.md) tests the
idea against rounding rules from regulations, COBOL, and SQL Server.

## The example

From a long-time COBOL programmer. An interest rate has 4 digits after
the decimal point. US currency has 2. Compounding a balance yearly for
10 years multiplies it by `1.0000 + rate` each time round the loop. The
product has 6 digits, so it must be rounded back to 2 every
iteration, with the rounding mode the governing rules name. Forget the
rounding and the balance silently carries extra digits. Round once at
the end instead and the answer differs from the one the rules
require, by a cent or more over enough years.

```ts
let rate: Decimal<N4> = dec"0.0425";
var balance: Decimal<N2> = dec"1000.00";
for (var year = 0; year < 10; year += 1) {
  let growth = dec"1.0000".plus(rate);   // Decimal<Max<N4, N4>> = Decimal<N4>
  balance = balance.times(growth);       // Decimal<Plus<N2, N4>> = Decimal<N6>
  //        ^ error: a Decimal<N6> isn't a Decimal<N2>; round it to 2
  //          digits, naming a rounding mode
}
```

The fix the error points to:

```ts
  balance = balance.times(growth).round(toScale<N2>(), halfEven);
```

A loop variable's type can't grow each iteration, so the type checker
forces the rounding inside the loop, where the rules put it. Inside a
single expression, exact intermediate results are still free: only a
narrowing into a declared type needs a mode.

### What a named spec catches, and what it doesn't

`tom/claude-thoughts.md` proposes an exact, arbitrary-precision
`Decimal` plus fixed-point types (`Fixed18<Cents>`) whose narrowing
operations take a target spec.

- With **`Fixed18<Cents>`** holding the balance, `times` must name a
  target and a mode (`a.times(rate, Cents, halfEven)`), so this bug
  can't be written. Named specs catch it.
- With the general **`Decimal`**, which the proposal makes the main
  model, `times` is exact and nothing prompts a rounding. The balance
  just grows digits, which is this bug exactly.

So type-level digits catch the bug for the general type, which named
specs only catch once values are moved into fixed types. They also
document the scale of fields that rules do fix statically, as COBOL's
`PIC 9(7)V99`, SQL's `DECIMAL(9, 2)`, and wire formats do.

## The idea, from the voice note

- **Numbers as type names.** `N0`, `N1`, `N2`, … name the numbers. They
  fit the convention that type names start with a capital letter.
- **Uses:**
  - Sizes of arrays and lists, especially in data types.
  - Digits of precision in decimal types, which legal requirements on
    currency make matter. Getting the digits wrong usually means a
    required rounding was missed.
- **Rounding modes** are what reconcile a result with more digits than
  expected: toward zero, away from zero, up, down, and to nearest, with
  tie-breaking rules at exactly half. IEEE 754 took in IEEE 854's
  decimal rules, so the arithmetic is specified. What the type system
  adds is telling you when you haven't picked a mode explicitly.
- **Operators as generic signatures.**
  - `times<A, B>(Decimal<A>, Decimal<B>): Decimal<Plus<A, B>>`. Digits
    add under multiplication, which the next section confirms.
  - Assignment must decide whether, say, `Decimal<Plus<N2, N2>>` may go
    where a `Decimal<N4>` is wanted. That's the main source of
    complexity.
- **A flavour of dependent typing.** Rounding off `K` digits takes an
  input with more than `K` and gives `Minus<S, K>`. If the rounding
  function takes `K`, or the position to round to, as a value, then the
  value `2` must correspond to the type `N2`. C++ templates manage this
  without being dependently typed.
- **It all has to erase.** Number types can't reach most backends.

## What IEEE 754 and General Decimal Arithmetic say

IEEE 754-2008 took in IEEE 854's decimal arithmetic, and kept it in
the 2019 revision. Its decimal rules come from Cowlishaw's General
Decimal Arithmetic (GDA). Each operation has an *ideal* or *preferred
exponent*, a function of the operands' exponents. When the exact result
is representable, the result uses it; when the result must be rounded
to the format's precision, it doesn't.

Write `Q` for an exponent and `s = -Q` for the scale, the digits after
the point. Because `s = -Q`, IEEE's *minimum* exponent is a *maximum*
scale.

| Operation | Ideal exponent | Scale of an exact result | As a type |
|---|---|---|---|
| add, subtract | min(Q(x), Q(y)) | max(s(x), s(y)) | `Max<A, B>` |
| multiply | Q(x) + Q(y) | s(x) + s(y) | `Plus<A, B>` |
| fused multiply-add | min(Q(x) + Q(y), Q(z)) † | max(s(x) + s(y), s(z)) | `Max<Plus<A, B>, C>` |
| divide | Q(x) − Q(y), only if exact | s(x) − s(y), only if exact | none statically; take a target |
| divide-integer | 0 | 0 | `N0` |
| remainder | min(Q(x), Q(y)) † | max(s(x), s(y)) | `Max<A, B>` |
| quantize(x, y) | Q(y) | s(y) | the target's |
| round to integral | max(Q(x), 0) † | min(s(x), 0) | `N0` if scales are non-negative |
| square root | floor(Q(x) / 2) | ceil(s(x) / 2) | needs halving; out of scope |
| scaleB(x, n) | Q(x) + n † | s(x) − n | `Minus<A, K>` with `K` from a constant |
| abs, negate, plus | Q(x) | s(x) | `A` |
| max, min | the chosen operand's | one of s(x), s(y) | `Max<A, B>`, as a bound |
| reduce (strip zeros) | up to Q(x) + digits | at most s(x) | plain `Decimal` (exact scales, decided) |
| from an integer | 0 † | 0 | `N0` |

Rows marked † are from memory of IEEE 754-2008 §5.2's table of
preferred exponents, which isn't freely available, so check them
against the text. The others are confirmed in GDA's
[arithmetic operations](https://speleotrove.com/decimal/daops.html):

- Add and subtract: "the minimum of the exponents of the two
  operands".
- Multiply: "the sum of the exponents of the two operands", before
  rounding.
- Divide: ideal exponent "the exponent of the dividend less the
  exponent of the divisor", with exactly precision digits if inexact.
- Divide-integer: exponent 0.
- Quantize: the right-hand operand's exponent.
- Square root: half the exponent, rounded toward negative infinity.
- Max and min choose by exponent only among numerically equal
  operands.

What this means for Temper:

- **Inexact results break the rules.** In a fixed-precision format
  (decimal64's 16 digits, decimal128's 34), a rounded result's exponent
  depends on the value's magnitude, not on the operands' exponents, so
  no type can predict it. RFC 738's proposed `Decimal` is
  arbitrary-precision and exact for `+`, `-`, and `*`, so for it the
  rules hold every time. That's one more reason to leave IEEE
  decimal128 out as the type.
- **`Max` and `Plus` cover all of `Decimal`'s exact operations.** Every
  narrowing operation (`divide`, `round`, conversions) takes a target,
  so it needs no arithmetic in types: the target's number is the
  result's. `Minus` appears only for `scaleB` (the proposal's
  `movePoint`). Halving appears only for square root, which is left
  out.
- **"At most" or "exactly".** *Decided 2026-12-25 for "exactly"; see
  [Exact scales](#exact-scales-decided-2026-12-25). This bullet is
  kept for the reasoning.* If `Decimal<S>` means "a scale of at most
  S", then:
  - every row above is a sound upper bound;
  - `max`, `min`, and `reduce` need no exact rule;
  - the bounds compose, because max and + are monotone in both
    arguments: if `s(x) ≤ A` and `s(y) ≤ B`, then
    `s(x) + s(y) ≤ A + B`.

  Subtraction of scales isn't monotone in its second argument: an upper
  bound on the divisor's scale gives no upper bound on the quotient's.
  That's one more reason division takes a target.

## Feasibility in Temper's type system

### How it works today

The frontend's types (`crates/temper-frontend/src/types.rs`) are
interned `TypeData`:

- `Class(SymbolId)` needs a declaration, so `N2` can't simply be a
  declared class, one per number.
- `Applied { base, args }` covers generic types.
- Type arguments are **invariant**. `Types::generic_subtype` and TmpL's
  `analysis::is_subtype` compare argument lists for identity after
  substitution.

Variance was decided in #697, but it isn't implemented in either
checker yet.

### Step 1: concrete numbers, by normalization

Add a builtin family of number types, `TypeData::Nat(u64)` for names
matching `N<digits>`, and builtin type constructors `Max`, `Min`, and
`Plus`. **Normalize when interning**: `Max<N2, N4>` interns as `N4`, and
`Plus<N2, N2>` as `N4`.

Then `Decimal<Plus<N2, N2>>` and `Decimal<N4>` are the same `TypeId`,
and the existing invariant, identity-based check needs no change.
Generic call solving already binds `A = N2` and `B = N4` from the
arguments and substitutes them into `Decimal<Plus<A, B>>`, so interning
gives `Decimal<N6>`. The COBOL example only needs Step 1, because the
balance's declared type and the product's type are both concrete.

### Step 2: `Max<A, B> <: N4`, the asked-for check

*Since scales are exact (decided 2026-12-25), this check decides
where the compiler may insert a padding widening, rather than a
subtype relation. The comparison of numbers is the same.*

Make number types an ordered lattice, with `Nm <: Nn` exactly when
`m ≤ n`. Then `Max` is the join and `Min` the meet, and the rules are
the textbook rules for union and intersection types:

- `Max<A, B> <: C` if and only if `A <: C` and `B <: C`.
- `C <: Min<A, B>` if and only if `C <: A` and `C <: B`.
- `C <: Max<A, B>` if `C <: A` or `C <: B` (sound; complete for
  concrete numbers).
- `Min<A, B> <: C` if `A <: C` or `B <: C` (likewise).

For `A = N2` and `B = N4`: `N2 <: N4` and `N4 <: N4`, so
`Max<N2, N4> <: N4`.

These rules slot into `Types::subtype` beside the `Nullable` cases,
under the depth limit it already has. They're decidable for concrete
numbers.

With type parameters, as inside a generic function's body, they're
sound but incomplete. `subtype` already returns `Option<bool>`, where
`None` means it doesn't know. `Plus` over parameters normalizes to a
sorted multiset of parameters plus a constant. Then `Plus<A, N1> <:
Plus<A, N2>` compares the constants when the parameters match, and
`Plus` distributes over `Max` into a max-of-sums normal form. Full
Presburger arithmetic isn't needed.

One caution: for a safety feature, `None` must be reported as an
error, not accepted the way unknown types are today.

### What Step 2 needs besides

- **Covariance**, under "at most" only. For a `Decimal<N2>` to go where
  a `Decimal<N4>` is wanted, `Decimal`'s parameter must be covariant,
  which waits on implementing #697's variance in both checkers. Under
  "exactly", which was decided, a widening is instead a padding
  conversion the compiler inserts, and #697 isn't needed. See
  [Exact scales](#exact-scales-decided-2026-12-25).
- **Only for `Decimal`, not fixed types.**
  - A `Decimal<N2>` widens to `Decimal<N4>` for free, because its run
    time value carries its own scale.
  - A `Fixed18<N2>` stores whole cents, and widening it multiplies by
    100: a conversion, not subsumption. Fixed types stay invariant, with
    an explicit rescale.
- **Erasure.** The frontend drops number-type arguments when it lowers
  to TmpL, so `Decimal<N2>` becomes `Decimal` and TmpL and the seven
  backends don't change. Only C++ could have carried them, and Rust's
  const generics can't express `Plus` on stable, so erasing loses
  nothing.
- **Where number types may appear.** Only as type arguments, where the
  parameter is bounded by a builtin marker such as `<S extends Nat>`.
  That keeps them out of values, `is` checks, and backends.
- **Scales known only at run time.** The scale for a currency read from
  a table can't be a type. A top number type (or plain `Decimal`, read
  as `Decimal<NTop>`) and a checked narrowing (`round(toScale(n),
  mode)` giving `Decimal<NTop>`) keep that case working, unchecked.

### From types to values, and back

The voice note's worry about dependent typing splits into two
directions, neither of which needs dependent types:

- **From a type to a value.** `round` needs the number 2 at run time
  when `N2` is erased. Temper RFC 670's supporters, which the compiler
  fills in from types, can give it, as C++ non-type template parameters
  do.
- **From a value to a type.** A singleton witness carries the number in
  its type: `toScale<N2>()` gives a `Scale<N2>` holding 2. A rounding
  function `round<T>(to: Scale<T>, mode): Decimal<T>` then types its
  result without looking at the value.

### Rough cost

| Piece | Size |
|---|---|
| Step 1 (interning, name resolution, normalization, the type-argument restriction, erasure when lowering) | 300 to 500 lines of frontend |
| Step 2's subtyping rules | about 100 more |
| Covariance | a prerequisite of its own (#697) |

Errors, not warnings, per the team's lean, with messages that name the
fix ("round it to 2 digits, naming a rounding mode").

## Answers to the earlier objections

`tom/claude-thoughts.md` lists reasons to leave type-level integers
out:

- **"One backend of seven expresses them."** Moot if they erase
  before TmpL. They're a frontend check, like nullability.
- **"Precision grows on every `*`, so something must cap and
  squeeze."** The growth is the point: it's what forces the explicit
  rounding. SQL Server loses digits because it caps silently. Here an
  over-wide result is an error, and nothing is capped.
- **"Rules rarely fix scale statically."** True for scales read from
  tables. But storage fields, COBOL records, and this example fix them
  statically, and the top type keeps the dynamic case working.
- **"Named specs catch the same mixing."** They catch mixing specs.
  They don't catch exact general-`Decimal` arithmetic that never gets
  rounded.

## A tentative design (2026-12-25)

Mike's sketch, with notes on how it fits the rest. All syntax is
hypothetical.

### Literals: `dec"…"`

`dec"19.99"` is a decimal, and the digits written right of the point
are its scale. `dec"19.99"` is `Decimal<N2>`, and `dec"1.0000"` is
`Decimal<N4>`. That answers open question 3 below, yes. Exponents
(`dec"1E-3"`) are open question 2.

It must be a tagged string, not a bare prefix: `dec19.99` lexes as the
identifier `dec19`, then `.99`. And not a suffix: `d` already means
Float64.

### Operators

`+`, `-`, and `*` are exact. Their result scales follow the IEEE 754
table above: `Max<A, B>` for `+` and `-`, `Plus<A, B>` for `*`.
Division is never exact in general, so it always needs a target scale
and a mode.

Fused multiply-add, `fma(a, b, c): Decimal<Max<Plus<A, B>, C>>`.
Because `*` and `+` are exact, *every* expression tree without
division is already "fused": it is computed exactly and rounded once,
where it narrows. An explicit `fma` matters only for fixed-precision
types (`Fixed18`), where intermediates can overflow. It's cheap to
offer and documents intent.

### Rounding functions

One function covers both scales and increments:

```temper inert
x.roundTo(dec"0.01", halfEven)   // Decimal<N2>
x.roundTo(dec"0.05", halfEven)   // Decimal<N2>, Canadian cash
x.roundTo(dec"0.005", halfEven)  // Decimal<N3>, UK VAT's 0.5p
```

The signature is `roundTo<T>(increment: Decimal<T>, mode): Decimal<T>`
for an `x` of any scale. The result is always given exactly scale `T`,
padded if needed, like GDA's `quantize`: rounding 1.1 to `dec"0.05"`
gives 1.10. If `x`'s scale is already at most `T` and the increment is
a power of ten, nothing is lost. The literal carries both the type
and the value, so it needs no explicit type argument, and nothing
moves from a type to a value.

Significant figures (euro rates, `toSignificant(6, mode)`) don't fix a
scale, so they return plain `Decimal`, the top type.

### Rounding modes

Tom's table in [tom/claude-thoughts.md](tom/claude-thoughts.md)
already lists all eleven: the five IEEE 754 rounding attributes, GDA's
other three, ECMA-402's `halfCeiling` and `halfFloor`, and
`unnecessary`.

| Mode | IEEE 754 attribute | GDA |
|---|---|---|
| `halfEven` | roundTiesToEven | round-half-even (required) |
| `halfAwayFromZero` | roundTiesToAway | round-half-up (required) |
| `ceiling` | roundTowardPositive | round-ceiling (required) |
| `floor` | roundTowardNegative | round-floor (required) |
| `towardZero` | roundTowardZero | round-down (required) |
| `awayFromZero` | | round-up (optional) |
| `halfTowardZero` | | round-half-down (optional) |
| `zeroFiveUp` | | round-05up (optional) |
| `halfCeiling`, `halfFloor` | | (ECMA-402 only) |
| `unnecessary` | | (Java; COBOL 2014's `PROHIBITED`) |

The IEEE 754 rows are from memory. The GDA rows are from GDA's own
list.

Two modes look at the last digit *kept*, not the discarded ones:

- `halfEven` breaks a tie toward an even last digit.
- `zeroFiveUp` rounds away from zero only when the last kept digit
  would be 0 or 5. Its use is double rounding: it keeps a later
  rounding to fewer digits correct.

`unnecessary` throws when anything nonzero would be discarded. That
gives checked exact division and COBOL's `PROHIBITED`.

### A lexical rounding mode

```temper inert
Decimal.withRounding(halfAwayFromZero) {
  balance = balance * growth;  // Decimal<N6> into Decimal<N2>: rounds
}
balance = balance * growth;    // error: narrowing needs a mode
```

This relaxes Tom's "every call names a mode" without bringing back
what he objects to. Tom's examples of failures (Python's
`localcontext`, shopspring's package global) are *dynamic*: a callee
inherits a mode it can't see. Here the mode applies only to code
written inside the braces. Functions called from inside don't inherit
it, and neither do lambdas defined elsewhere.

What it would mean:

- **What rounds.** Only narrowings round: assigning or passing a
  `Decimal<A>` where a `Decimal<N>` with `N < A` is expected, and
  division. Exact operators never round. So the block names a mode for
  conversions the types already make visible. Outside a block, the
  same narrowing is an error, so the compound-interest bug is still
  caught.
- **Division's target** comes from the expected type
  (`let monthly: Decimal<N2> = annual / dec"12"`). Without one, it's
  still an error.
- **How.** A block lambda passed to a function is dynamic, not
  lexical. So `withRounding` has to be a compile-time form, a macro
  that rewrites each narrowing in its body into an explicit
  `roundTo(…, mode)`. Nothing is left at run time and the backends
  don't change.
- **Nesting.** The innermost block wins.

Risks:

- One block can cover a rule with two modes, such as UK VAT's per-line
  and invoice-total rounding.
- One block can hide a required order of operations (round per line,
  then sum). The types still show every narrowing, but the code no
  longer names each one.

Explicit `roundTo` stays available for those cases.

## Exact scales (decided 2026-12-25)

Mike: "A two digit money field should hold 5.00, not 5."

So `Decimal<S>` means *exactly* `S` digits after the point, not at
most `S`. That settles open question 1 and
[case 14 of the Cowlishaw cases](cowlishaw-test-cases.md#14-a-steel-beam-1200-m-vs-12-m).

What follows:

- **The exact operations still have exact scales.** Under General
  Decimal Arithmetic, an exact sum's scale is exactly the larger
  operand scale, and a product's is exactly the sum: 5 + 0.00 is 5.00,
  and 0.70 × 1.05 is 0.7350. So `Max` and `Plus` are exact, not
  bounds.
- **Narrowing gives exactly the target.** `roundTo`, `divide`, and
  conversions pad as `quantize` does: rounding 1.1 to `dec"0.05"`
  gives 1.10.
- **Widening is a conversion, not subtyping.** A `Decimal<N2>` going
  where a `Decimal<N4>` is wanted gets padded. That's always exact.
  Types are erased before TmpL, so the compiler inserts the padding,
  as it would for `Int32` to `Int64`.
- **No covariance.** A `List<Decimal<N2>>` isn't a
  `List<Decimal<N4>>`, since that would need a copy. Widening applies
  to values only. So Step 2 doesn't wait on #697's variance, and
  Kennedy's equality-based design fits even better.
- **Joining branches pads.** In `if (waived) { dec"0" } else { fee }`,
  `dec"0"` becomes 0.00.
- **Value-level `max` and `min`** of a `Decimal<N2>` and a
  `Decimal<N4>` return a `Decimal<N4>`, padded.
- **The plain `Decimal` type means any scale.** Operations whose
  result scale depends on the value return it: `stripZeros`, and
  `toSignificant`. Going from `Decimal` to a fixed scale needs a mode,
  or `unnecessary`.
- **Equality stays by value.** A `Decimal<N1>` holding 7.5 equals a
  `Decimal<N3>` holding 7.500; one side is widened before comparing.
- **Formatting needs no type information.** Each run-time value
  carries its scale (Tom's coefficient and exponent), and after the
  padding conversions that scale always matches the static type. So
  `5.00` prints as `5.00` on every backend.

## Related work

Found on 2026-12-25 with about ten web searches, not a literature
database. No work found combines type-level scale arithmetic with
rounding rules taken from regulations.

Ordered by usefulness to this proposal, judged on two things:

- **Examples:** successful uses of decimal arithmetic, or failures we
  can learn from.
- **Static checks:** checks a compiler could run to catch decimal
  mistakes early.

"Read" says how much of each source was actually seen.

| # | Work | Examples | Static checks | Read |
|---|---|---|---|---|
| 1 | Ada 95 decimal fixed point | Good | Strong | Rationale summary |
| 2 | **Kennedy, units of measure (exemplar)** | Good, not decimal | Strongest | Abstracts, slides |
| 3 | Catala | Good | Some | Paper text |
| 4 | Cowlishaw, ARITH 2003, and FAQ | Strong | None | FAQ part 1 |
| 5 | COBOL migration papers | Failures | None | Snippets |
| 6 | Boldo et al., Flocq | A decimal trap | Proofs | Abstracts |
| 7 | Darulova and Kuncak | None financial | Precision analysis | Abstract |
| 8 | Mlang | Real tax code | Little | Abstract |
| 9 | ISO 18037 in GCC | Rounding bugs | None | Title |
| 10 | P2159R1, Big Decimal | Little | None | Snippet |
| 11 | Lawsky | None | None | Snippet |

1. **Ada 95 Rationale, Annex F (Information Systems)**
   ([Rationale](https://www.ocsystems.com/w/index.php/Guide:9x_rationale/rat95-p3-f),
   [RM Annex F](https://ada-lang.io/docs/arm/AA-F)).
   - **What it is.** Decimal fixed-point types (`delta 0.01 digits
     14`) were added to match COBOL's numeric model for financial
     systems.
   - **Examples.** The Rationale rejects floating point for money, and
     Ada 83's binary fixed point ("bias toward powers of 2"). It
     compares a COBOL `PIC` salary field with the Ada declaration.
     There are decades of use in government and defense systems.
   - **Static checks.** Each declaration is a distinct type with its
     scale fixed at compile time, and mixing types needs an explicit
     conversion. That is the named-spec approach Tom recommends.
   - **For us.** Ada's types catch mixing types, but not the
     compound-interest bug inside one type.
   - **To check.** From memory, conversions truncate unless `'Round`
     is used.

2. **Kennedy, units of measure: the exemplar**
   ([Types for Units-of-Measure, 2010](https://researchr.org/publication/Kennedy09/bibtex),
   [Relational Parametricity and Units of Measure, POPL 1997](https://www.microsoft.com/en-us/research/wp-content/uploads/1997/01/relationalparametricityandunitsofmeasure.pdf),
   [thesis](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-391.pdf),
   [F# slides](https://www.kb.ecei.tohoku.ac.jp/ml2008/slides/kennedy.pdf)).
   - **What it is.** Arithmetic on type indices, inferred, checked, and
     erased before code generation, shipped in a mainstream language
     (F#). That is exactly the shape proposed here, and the template
     to follow. See [Kennedy's units as the
     template](#kennedys-units-as-the-template) below for what carries
     over and where `Max` goes beyond it.
   - **Static checks.** Unit exponents add under `*`, as scales do
     (`Plus`). Units must be *equal* under `+`, where scales take
     `Max`.
   - **Examples.** Not decimal ones, but good evidence that
     programmers accept arithmetic in types when inference hides it.

3. **Catala**
   ([ICFP 2021](https://arxiv.org/abs/2103.03198),
   [runtime source](https://ocaml.org/p/catala/0.5.0/src/catala.runtime/runtime.ml.html)).
   - **What it is.** A language for turning statutes into code.
   - **Examples.** It was used on US tax §121 and on French family
     benefits, where it found a bug in the official implementation.
     The paper doesn't say whether that bug involved rounding.
   - **Static checks.** `money` is a separate type ("Monetary amounts
     have type money"). The paper doesn't discuss rounding.
   - **Rounding in practice.** The v0.5 runtime rounds `money ×
     decimal` to the nearest cent, a fixed choice no statute names.
     The statutes' tests are worth mining for examples.

4. **Cowlishaw, "Decimal Floating-Point: Algorism for Computers",
   ARITH 2003**
   ([PDF](https://www.cs.tufts.edu/~nr/cs257/archive/mike-cowlishaw/decimal-arith.pdf)).
   - **What it is.** The reasoning behind General Decimal Arithmetic
     and IEEE 754's decimal formats.
   - **Examples.** The best source of decimal done wrong: binary
     floating point on money, and the case for round-half-up "for tax
     purposes and in Europe". His
     [FAQ](https://speleotrove.com/decimal/decifaq1.html) shows a 5%
     tax on $0.70 coming out as $0.73 in binary instead of $0.74.
     [cowlishaw-test-cases.md](cowlishaw-test-cases.md) rates the
     approaches against its cases.
   - **For us.** It argues for keeping a value's scale through
     arithmetic, which the type rules here encode.
   - **Static checks.** None; it's about run-time arithmetic.

5. **COBOL migration**
   ([IBM WCA4Z testing](https://arxiv.org/abs/2504.10548v1),
   [WCA4Z quality evaluation](https://arxiv.org/html/2507.23356v1),
   [IRONPROOF](https://arxiv.org/pdf/2610.11073)).
   - **Examples.** Failures, mostly by admission. IRONPROOF, a COBOL
     to Python translator with SMT equivalence checking, models values
     as exact rationals, without `ROUNDED` or truncation, so it can
     miss exactly the differences in `decimal-rounding-examples.md`.
   - **Static checks.** None. IBM relies on generated tests, because
     equivalence is undecidable.
   - **For us.** The gap scale types could fill.

6. **Boldo, Faissole and Tourneur, ARITH 2018, and Flocq**
   ([average paper](https://www.lre.epita.fr/dload/papers/boldo.18.arith.pdf),
   [Flocq](https://hal.archives-ouvertes.fr/inria-00534854),
   [binary64/decimal64 comparison](https://core.ac.uk/download/84982381.pdf)).
   - **Examples.** A trap specific to decimal: the usual average
     formula can round wrongly in base 10. It's a good test case.
   - **Static checks.** Proofs in Coq, far heavier than a type
     checker.

7. **Darulova and Kuncak, "Sound Compilation of Reals", POPL 2014**
   ([paper](https://people.mpi-sws.org/%7Eeva/papers/popl2014.pdf),
   [TOPLAS 2017, Rosa](https://arxiv.org/abs/1410.0198)).
   - **Static checks.** A static analysis that picks fixed-point or
     float precision to meet error bounds. Its sizing of
     intermediates is related to `Max` and `Plus`.
   - **For us.** The goal differs: bounded error, not exact rounding
     that a rule prescribes.
   - **Examples.** None financial.

8. **Merigoux, Monat and Protzenko, "A Modern Compiler for the French
   Tax Code", CC 2021**
   ([arXiv](https://arxiv.org/abs/2011.07966v3),
   [Mlang](https://github.com/MLanguage/mlang)).
   - **Examples.** A real tax computation. Its `--precision` option
     suggests the numeric representation was a live issue.
   - **Read.** The numeric sections weren't seen.

9. **Rounding in GCC's ISO 18037 fixed point**
   ([arXiv 2001.01496](https://arxiv.org/pdf/2001.01496)).
   - **Examples.** By its title, a shipped fixed-point implementation
     rounding wrongly. It's a reason to test rounding on all seven
     backends.
   - **Read.** Not read.

10. **P2159R1, A Big Decimal for C++**
    ([proposal](https://www.cstdbill.com/p2159r1.html)).
    - **What it is.** The scale and rounding mode are run-time
      settings, the opposite design.
    - **For us.** Useful as a contrast.

11. **Lawsky, "Tax Law and Flexible Formalizations", 2024**
    ([PDF](https://lawreview.uchicago.edu/sites/default/files/2024-11/Lawsky_Tax%20Law%20and%20Flexible%20Formalizations.pdf)).
    - **For us.** Context on formalizing tax law; no arithmetic.

### Kennedy's units as the template

What carries over directly:

- **Indices on a numeric type**, which never reach the backends. In
  Temper, number types are erased before TmpL.
- **Multiplication adds indices.** A unit `m^a × m^b` is `m^(a+b)`.
  A scale is one natural number, so Kennedy's unification over
  abelian groups shrinks to a single equation, `S = A + B`.
- **Literals get their indices from their text.** F#'s `2.0<m>`
  becomes `dec"2.00"`.
- **Division needs no `Minus`.** Units subtract under `/`, but a
  decimal quotient takes an explicit target scale, so the result type
  comes from the target.

Where the other sources want `Max`, and Kennedy's equality doesn't
give it:

1. **Adding different scales.** General Decimal Arithmetic and IEEE
   754 give a sum the larger scale, and SQL Server's `+` and `-` give
   it `max(s1, s2)` (see
   [decimal-rounding-examples.md](decimal-rounding-examples.md)).
   Kennedy requires equal units, so `balance + interest`, with
   `Decimal<N2>` and `Decimal<N4>`, would need an explicit widening of
   `balance` first. Widening is exact, so it is only noise. Ada's
   rule, from memory, is the same: both operands of `+` must have one
   type.
2. **Joining branches.** SQL Server gives `UNION`, `EXCEPT`, and
   `INTERSECT` the scale `max(s1, s2)`. The Temper equivalent is
   `if (waived) { dec"0" } else { fee }`, which is `Decimal<N2>`.
   Under equality, both branches would need the same scale. (F#
   avoids this for zero alone, with a unit-polymorphic `0.0<_>`.)

No source wants `Min` on scales. SQL Server's only `min` is in the
precision of `%`, which counts integer digits, and integer digits stay
out of types.

How much `Max` actually saves:

- **In concrete code, nothing new is needed.** With implicit widening
  (`Decimal<N2>` to `Decimal<N4>`, padding with zeros), both cases
  above type-check with Kennedy-style signatures, e.g. `plus<S>(x:
  Decimal<S>, y: Decimal<S>): Decimal<S>`. The checker solves `S ≥ 2,
  S ≥ 4` with the least solution, 4, and widens the other operand. It
  computes a maximum, but no `Max` appears in any type.
- **Only generic code needs `Max` written in a type.** Inside
  `fn f<A, B>(x: Decimal<A>, y: Decimal<B>)`, the type of `x + y` is
  `Decimal<Max<A, B>>`, which can't be named otherwise. The
  alternatives are bounded variables (`S >: A, S >: B`), or giving
  both parameters one variable and letting callers widen. Financial
  code mostly uses concrete scales (`N2` for money, `N4` for rates).

So Kennedy's design is a very good template:

- **Start with:**
  - his inference, restricted to one natural number;
  - implicit widening between scales, which pads, with least
    solutions for lower bounds;
  - `Plus` for `*`.
- **Add `Max` as a type operator** only if generic libraries over
  scales turn out to need it.
- **Leave out `Min`.**

That also reorders Steps 1 and 2: widening between concrete scales is
small, and the full lattice with `Max` and `Min` can wait.

What to read first:

- Kennedy's 2010 chapter, as the template for the type rules.
- Ada's Annex F and its `'Round` rules, for the static design.
- Cowlishaw's FAQ, for examples of failure, now in
  [cowlishaw-test-cases.md](cowlishaw-test-cases.md).
- Catala's test suites, for statutory examples with expected answers.

## Open questions

1. ~~**Bound or exact.**~~ Decided 2026-12-25: exactly `S`. See
   [Exact scales](#exact-scales-decided-2026-12-25). Max, min, and
   reduce are covered: max and min pad, and reduce returns plain
   `Decimal`.
2. **Negative scales.** Can scales be negative (`1E+3` has scale −3)?
   Then number types need integers, not just naturals, and `Minus`
   doesn't have to saturate.
3. **Literals.** Should a literal's text fix its scale, so that
   `dec"1.0000"` is a `Decimal<N4>`? GDA keeps the scale of a literal's
   text, and so does the proposed `Decimal`.
4. **Sizes.** Do array and list sizes in data types need more than
   `Plus`, for example `Times` for flattening, and should they share the
   same number types?
5. **Order of work.** Should Step 1 come before #697's variance, given
   that it covers the COBOL example alone?
6. **Lexical rounding.** Should `withRounding` exist, given Tom's "every
   call names a mode"? If so, does it cover lambdas written inside the
   braces, and should it be allowed to cover division as well as
   narrowing?
