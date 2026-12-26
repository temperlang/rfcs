# Test cases from Cowlishaw, for rating approaches

Gathered by Claude Code (Claude Opus 5.5) on 2026-12-25 for Mike S.

Mike Cowlishaw's
[Decimal Arithmetic FAQ, part 1](https://speleotrove.com/decimal/decifaq1.html)
collects the cases behind General Decimal Arithmetic and IEEE 754's
decimal formats. The numbers below are quoted from it. His ARITH 2003
paper is a compressed PDF that couldn't be read here, so the FAQ is
the source.

Each case is rated against five approaches:

| Key | Approach |
|---|---|
| **F** | `Float64` (the baseline people fall back on) |
| **D** | Exact `Decimal`, scale not in types, every narrowing names a policy (Tom's core) |
| **S** | Named fixed-point specs, `Fixed18<Money>` (Tom's; Ada's style) |
| **T** | Scale in types, Kennedy-style, with subtyping (the notes) |
| **L** | T, plus a lexical `withRounding` block |

The ratings:

- ✅ **Right by construction**, or a compile error until the code is
  right.
- ⚠️ **Right only if** the programmer remembers, or a test catches it.
- ❌ **Wrong.**

## Summary

| # | Case | F | D | S | T | L |
|---|---|---|---|---|---|---|
| 1 | 5% tax on $0.70, to cents | ❌ | ⚠️ | ✅ | ✅ | ✅ |
| 2 | 5% tax on $1.30, half-even | ❌ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| 3 | A million calls | ❌ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| 4 | 9 divided by 10, repeatedly | ❌ | ✅ | ✅ | ✅ | ✅ |
| 5 | 0.1 × 8 vs eight additions | ❌ | ✅ | ✅ | ✅ | ✅ |
| 6 | 1.00 remainder 0.10 | ❌ | ✅ | ✅ | ✅ | ✅ |
| 7 | Loop by 0.1 from 1.1 to 1.5 | ❌ | ✅ | ✅ | ✅ | ✅ |
| 8 | `(int)(x + 0.5)` | ❌ | ✅ | ✅ | ✅ | ✅ |
| 9 | 1.23 + 1.27 is 2.50 | ❌ | ✅ | ✅ | ✅ | ✅ |
| 10 | 7.5 vs 7.500 | ⚠️ | ✅ | ✅ | ✅ | ✅ |
| 11 | 1 euro = 340.750 drachmas | ❌ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| 12 | Daily rate 1.000171, a year | ❌ | ⚠️ | ✅ | ✅ | ✅ |
| 13 | Phone tax to 6 places | ❌ | ⚠️ | ✅ | ✅ | ✅ |
| 14 | 1.200 m vs 1.2 m | ❌ | ✅ | ✅ | ✅ | ✅ |

Cases 4–10 separate decimal from binary, not one decimal design from
another. They belong in the cross-backend run-time suite: a backend
that leans on a host decimal (TC39's normalizing one, C#'s 28 digits)
can still fail them.

Cases 1, 12, and 13 are where scale in types (T, L) and named specs
(S) beat plain exact `Decimal` (D). Cases 2 and 3 are beyond any type
system. Case 14 raised a question, since decided: scales are exact,
so a two-digit money field holds 5.00.

## The cases

### 1. Sales tax: 5% on a $0.70 call

"0.70 × 1.05" in binary is
`0.73499999999999998667732370449812151491641998291015625`, which
rounds to $0.73. The intended value is 0.735, which rounds up to
$0.74.

- **D** gets 0.7350 exactly, but nothing makes the code round it. An
  unrounded 0.7350 can reach a record or an invoice.
- **T** types it `Decimal<N4>`. Assigning it to a `Decimal<N2>` is an
  error until a mode is named.
- **S** needs a policy to convert into `Fixed18<Money>`.

### 2. Sales tax: 5% on $1.30

In binary the result is `1.3650000000000002131628207280300557613372802734375`,
which rounds up to $1.37. The intended 1.365 rounds to $1.36 under
half-even, and to $1.37 under half-up.

Every decimal approach forces a mode to be named. None can know which
mode the jurisdiction requires. The FAQ says half-up is used "for US
tax" and half-even for other financial work "in most US states". This
case tests "no default mode", and needs tests from the rule's own
examples.

### 3. Telephone billing at scale

The FAQ estimates that case 1's error, over a million transactions,
is an overcharge of more than $20, and more than $5 million a year for
two-minute calls. Whether to round each call's tax or the total is an
order-of-operations rule. Each value is `Decimal<N2>` either way, so
no approach checks it.

### 4. Repeated division of 9 by 10

Java `float` gives 0.089999996 for 0.09, then 9.0000003E-7 and
8.9999996E-10 further on. Decimal gives 0.9, 0.09, … 9E-10 exactly.

- **D, S, T** need a target for each division. `unnecessary` (D) or a
  target from the expected type (T) gives the exact quotient.
- Multiplying by `dec"0.1"` instead is exact, and its type grows by
  `Plus`.

### 5. 0.1 × 8 vs 0.1 added eight times

In binary they are `0.8000000000000000444…` and `0.7999999999999999333…`.
They don't compare equal: "multiplied by ten and floored, they give 8
and 7". All decimal approaches give 0.8 both ways, at scale 1.

### 6. Remainder of 1.00 by 0.10

Binary gives `0.0999999999999999500399638918679556809365749359130859375`;
decimal gives 0. Under GDA's rule the result keeps the larger scale,
0.00, and T types it `Decimal<N2>`.

### 7. A loop stepping by 0.1

In binary, stepping from 0.1 to 0.5 shows five numbers, but from 1.1
to 1.5 only four. In decimal both show five. Under T the loop variable
stays `Decimal<N1>`, because `Max<N1, N1>` is `N1`, so the loop needs
no rounding.

### 8. The `(int)(x + 0.5)` idiom

With x = 0.49999999999999994 it gives 1, not 0. With exact decimals
and a `roundTo` function the idiom isn't needed. The idiom is also
wrong for negative numbers under half-away-from-zero.

### 9. Trailing zeros: 1.23 + 1.27

Decimal gives 2.50, "2.40 is stored as 240E-2". Binary, and any host
decimal that normalizes (TC39's), print 2.5. T types the result
`Decimal<N2>`. This is a run-time test for each backend's text output.

### 10. Which is larger, 7.5 or 7.500?

They are equal in value and different in representation. Tom's
`==` by value gives equal. Java's `BigDecimal.equals` gives
not-equal, a trap backends must avoid. Under T, `Decimal<N1>` and
`Decimal<N3>` must still be comparable, through subtyping.

### 11. A euro rate: 1 EUR = 340.750 GRD

The rate's trailing zero matters: euro rates "must be quoted to 6
digits". Six significant figures aren't a scale; other rates have
scales of 5 or 2. D keeps the literal exactly. S and T can type the
literal (`Decimal<N3>`), but can't express "six significant figures"
for rates in general. See
[decimal-rounding-examples.md](decimal-rounding-examples.md).

### 12. A daily rate compounded for a year

R = 1.000171 a day is about 6.4% a year. "R^365 needs 2191 digits for
an exact result": a scale of 6 × 365 = 2190.

- **D** computes the 2191 digits silently, a time and memory bug.
- **T**: the loop variable's type can't grow, so the code doesn't
  compile until it rounds each iteration. This is the COBOL
  compound-interest case again.
- **S**: a fixed type forces rounding too.

### 13. Phone taxes to six places

"Taxes calculated to six places, e.g., $0.000347." The data is
"stored with 18 digits, 6 after the decimal point".

- **T** gives `Decimal<N6>` fields. Narrowing to cents on the bill
  needs a mode.
- **Integer digits** (12 here) are a run-time check, as the notes
  recommend.

### 14. A steel beam: 1.200 m vs 1.2 m

The trailing zeros change the tolerance, from the nearest millimetre
to within 5 centimetres. It isn't financial, but it asked a question
the notes hadn't answered. Should a `Decimal<N2>` field holding `5`
print `5` or `5.00`?

- **"At most S"** (open question 1): `5` stays scale 0. Subtyping is
  free, and money then prints without its cents unless formatting
  looks at the type.
- **"Exactly S"**: widening pads to `5.00`. But types are erased
  before TmpL, so the compiler would have to insert a rescale at every
  widening. Subtyping then becomes a coercion that runs.

**Decided 2026-12-25:** "A two digit money field should hold 5.00,
not 5." Scales are exact, and widening pads. See
[Exact scales](mvs-notes-on-decimal-precision-in-types.md#exact-scales-decided-2026-12-25).

## Other sources of cases

- **The GDA test suite.** Cowlishaw's `dectest` files cover arithmetic
  correctness, operation by operation; Python's `decimal` tests use
  them. They're the conformance suite for any backend implementation,
  but rate run-time behavior, not designs. Not fetched here:
  [speleotrove.com/decimal](https://speleotrove.com/decimal/).
- **The FAQ's rounding examples:**
  - 12.345 → 12.34 half-even, 12.35 half-up;
  - 12.355 → 12.36 under both.
- **The FAQ's needs:**
  - currencies up to about 10^15;
  - typical production precision of 25–30 digits;
  - ISO COBOL 2002's 32-digit intermediates.
