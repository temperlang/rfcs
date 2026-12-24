# Notes on decimal precision in types

Mike S.'s notes, written up by Claude Code (Claude Opus 5.5) on
2026-12-24 from a voice note, with a look at feasibility. A working
doc for [#738](https://github.com/temperlang/temper/issues/738). All
Temper syntax here is hypothetical.

It's a response to open question 9 in [tom/claude-thoughts.md](tom/claude-thoughts.md):
*is there a concrete case where type-level arithmetic catches a real
bug that a named target spec doesn't?*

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
| reduce (strip zeros) | up to Q(x) + digits | at most s(x) | `A`, as a bound |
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
- **"At most" works better than "exactly".** If `Decimal<S>` means "a
  scale of at most S", then:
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

- **Covariance.** For a `Decimal<N2>` to go where a `Decimal<N4>` is
  wanted, `Decimal`'s parameter must be covariant, which waits on
  implementing #697's variance in both checkers. Without it, Step 1
  still works, and a widening is an explicit no-op cast
  (`x.asScale<N4>()`).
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

## Open questions

1. **Bound or exact.** Should `Decimal<S>` mean "scale at most `S`"
   (covariant, sound for every operation) or "exactly `S`" (simpler to
   explain, but no rule for max, min, or reduce)?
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
