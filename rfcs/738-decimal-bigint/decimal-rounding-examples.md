# Financial computations that need particular rounding

Gathered by Claude Code (Claude Opus 5.5) on 2026-12-25 for Mike S.,
to test the idea in
[mvs-notes-on-decimal-precision-in-types.md](mvs-notes-on-decimal-precision-in-types.md)
against real rules. The idea is a decimal type carrying its digits
after the point as a type argument, `Decimal<N2>`. All Temper syntax
here is hypothetical.

The question for each example: would `Decimal<S>`, with
`times: Decimal<Plus<A, B>>`, `plus: Decimal<Max<A, B>>`, and an error
on assigning a wider scale to a narrower one, catch the mistake people
make? If not, would a variation catch it?

Where a source couldn't be read directly, the text says so.

## Verdict in brief

| Example | Rounding the rule requires | Caught by scale in types? |
|---|---|---|
| Compound interest | Each period's balance to 2 places, a named mode | **Yes** |
| Loan amortization | Each month's interest to the cent | **Yes**, for the interest; the payment needs a division target anyway |
| US tax forms | Every amount to whole dollars, or none | **Yes**: fields are `Decimal<N0>` |
| UK VAT, per unit | 4 places, then 3 | **Yes**, and it shows a rule that *requires* rounding twice |
| UK VAT, per line | Down to 0.1p, or to the nearest 1p or 0.5p | Partly: 0.1p is a scale; 0.5p is an increment |
| Euro conversion | Rates to 6 significant figures; amounts to the cent, half up | Partly: only the final cent |
| Canadian cash | Final cash totals to 5 cents, symmetrically | **No**: the scale stays 2 |
| Allocation | Split a total so the cents add up | **No** |
| COBOL `PIC` fields | Truncation by default; `ROUNDED` on request; silent loss of high digits | Scale **yes**; integer digits only at run time |

Scale in types catches the most common bug in this list: an
unrounded value flowing into a variable, field, or record whose scale
a rule or a file layout fixes. It doesn't capture increments (5 cents,
0.5p), significant figures, or the order of operations, which stay
values (`RoundingPolicy`) and library code.

## The examples

### Compound interest

From a COBOL programmer (the case in the notes). The balance has 2
places and the rate 4. The product, 6 places, must be rounded every
period with the mode the governing rules name. `balance =
balance.times(growth)` is a `Decimal<N6>` assigned to a `Decimal<N2>`,
an error until it's rounded. **Caught.**

### Loan amortization

Each month:

```text
interest   = round(balance × annualRate / 12, cents, mode)
principal  = payment − interest
balance   -= principal
```

The level payment comes from `r(1+r)^n / ((1+r)^n − 1)`, which doesn't
terminate, so it needs a division with a target anyway. The monthly
interest is the compound-interest bug again. The division by 12 gives
an inexact result, so it takes a target (`toScale<N2>()`), and the
result type follows. **Caught**, as above.

### US tax forms: whole dollars

The Form 1040 instructions let filers round to whole dollars, but then
"you must round all amounts". Amounts under 50 cents are dropped, and
amounts from 50 to 99 cents go up to the next dollar. That's half away
from zero at scale 0, all or nothing. These quotes come through tax
software sites and Iowa's identical guidance; the IRS text itself
wasn't reached.

Form fields typed `Decimal<N0>` reject a `Decimal<N2>` that wasn't
rounded. Sums of `N0` amounts stay `N0`. Consistency ("all or none")
becomes a choice between two field types. **Caught.**

### UK VAT invoices (VAT Notice 700, 17.5–17.6)

The VAT on each line may be rounded:

- **down to the nearest 0.1p**: "86.76 pence would be rounded down to
  86.7 pence"; or
- **to the nearest 1p or 0.5p**: "86.76 pence would be rounded up to
  87 pence".

Per unit or article, the VAT may be worked to "4 digits after the
decimal point and then round to 3 digits", or rounded to the nearest
1p or 0.5p. Per-unit VAT must not be rounded down to nil on a
standard- or reduced-rated item. The invoice's total VAT may be
rounded down to a whole penny. "Whatever you decide, you must be
consistent." Retailers "must not round the VAT figure down", but "may
round (up and down) each VAT calculation".

What scale types do with it:

- **0.1p and 1p are scales.** Line VAT at `Decimal<N3>` (pounds to 3
  places) rounded toward zero, and the total at `Decimal<N2>` rounded
  down, are checked, and summing line VAT before rounding is visible
  in the types.
- **0.5p is an increment, not a scale.** It needs a policy value
  (`toIncrement`), as `claude-thoughts.md` proposes.
- **"4 digits then round to 3" requires rounding twice.** That
  contradicts the proposal's "round exactly once" principle as a rule
  without exceptions. With scale types the two steps are separate
  narrowings (`Decimal<N4>`, then `Decimal<N3>`), so code that does
  both steps type-checks, and code that rounds exact values straight
  to 3 places does too, but differs at the edges. Types don't choose
  for you, but they keep both steps visible in the code.
- **"Not to nil"** and **"be consistent"** are checks on values and
  policies.

**Partly caught.**

### Euro conversion (Council Regulation 1103/97)

Per Articles 4 and 5, as reproduced by lawplayer.com; the official
EUR-Lex text didn't load:

- Rates are "adopted with six significant figures" and "shall not be
  rounded or truncated when making conversions".
- "Inverse rates derived from the conversion rates shall not be used."
- Converting between two national currencies goes through the euro,
  and the euro amount may be rounded to no fewer than three decimals.
  "No alternative method of calculation may be used unless it
  produces the same results."
- Results are rounded to the nearest cent (or national sub-unit), and
  a result exactly halfway is rounded up.

What scale types do with it:

- **Rates are significant figures, not a scale.** The six figures put
  the point anywhere: from memory, 1.95583 DEM, 6.55957 FRF, 0.787564
  IEP, 166.386 ESP, 1936.27 ITL. A rate type with a fixed scale can't
  describe them. Rates are exact constants, so plain `Decimal` (the
  top scale) suits them.
- **"No inverse rates"** means dividing by the rate rather than
  multiplying by `1 / rate`. That's an API shape (no `inverse`, or a
  nominal `Rate<From, To>` whose only operation is the right one), not
  digits.
- **"No fewer than three decimals"** is a permission to round the
  intermediate, not a requirement, so an exact intermediate satisfies
  it. Scales as upper bounds don't need a lower-bound form for this.
- **The final cent, half up:** `divide(rate, toScale<N2>(),
  halfAwayFromZero)` gives `Decimal<N2>`.

**Partly caught**: the final scale only.

### Canadian cash rounding

Since the penny was phased out (2012–2013), cash totals round to the
nearest 5 cents symmetrically: totals ending in 1 or 2 round down, 3
or 4 up, 6 or 7 down, and 8 or 9 up. This applies only to the final
amount of a cash transaction. GST/HST is still calculated to the
penny, and electronic payments settle to the exact cent.

The scale stays 2 before and after, so scale types catch neither
rounding each item nor forgetting the nickel. A nominal distinction
(a `CashTotal` that only a cash-rounding function makes) would,
without any numbers in types. **Not caught.**

### Allocation

Splitting $100.00 three ways must give $33.34, $33.33, and $33.33, so
the parts add up to the total. Translations often divide and round
each share and lose a cent. Every share is `Decimal<N2>` either way.
This is a library function (an allocation that distributes the
remainder), not a type. **Not caught.**

## COBOL `PIC` clauses, and how translations go wrong

A field such as `PIC S9(7)V99` declares a sign, 7 integer digits, and
2 implied fraction digits (`V` marks the point; nothing is stored for
it). COBOL's arithmetic statements are defined in terms of the
receiving field's picture:

- **Low-order digits are truncated by default.** Without `ROUNDED`,
  extra fraction digits are dropped. In COBOL 2014 terms the default
  mode is truncation, according to a Stack Overflow answer and the
  GnuCOBOL list; the ISO text wasn't consulted.
- **`ROUNDED`** rounds instead. COBOL 2014 adds `ROUNDED MODE IS`
  with `NEAREST-AWAY-FROM-ZERO`, `NEAREST-EVEN`, `TRUNCATION`,
  `PROHIBITED`, and others. `PROHIBITED` demands that nothing be lost.
  From memory, plain `ROUNDED` means nearest, half away from zero, but
  check the standard.
- **High-order digits are lost silently** unless the statement has
  `ON SIZE ERROR`.
  - In a `MOVE`, decimal points are aligned and the sender is
    truncated at both ends. A Sonar rule's example has `PIC 9(2)V9`
    receiving 178.7 hold 78.7.
  - For binary fields, IBM's `TRUNC` option changes the rule.
- **Intermediate precision depends on the compiler.** IBM Enterprise
  COBOL keeps up to 30 digits for fixed-point intermediate results, or
  31 under `ARITH(EXTEND)`. Micro Focus uses its own rules, emulating
  older IBM compilers under directives. A quotient's truncated
  intermediate can change `COMPUTE A = B / C * D`.

The usual mistranslations into Java, C#, or Python:

1. **Truncation becomes rounding.** The default truncation turns into
   `HALF_EVEN` (C#'s `Math.Round`, Python's `round`), into `HALF_UP`,
   or into no rounding at all, so cents differ at the edges. A
   billing-migration write-up on HackerNoon reports exactly these
   silent differences, including `BigDecimal` with a different scale
   or mode than the `ROUNDED` clause.
2. **Silent high-order truncation becomes growth or an exception.**
   The COBOL result is the value modulo 10^7; the translation keeps
   the whole value, or overflows differently.
3. **Intermediate precision changes**, so `B / C * D` differs.
4. **Floating point**, as the OpenJDK bug comment from a COBOL-to-Java
   migrator complains.

What scale types offer a COBOL translation:

- **The scale half of `PIC` maps directly**: `V99` is `Decimal<N2>`.
  Every assignment from a wider scale must name a mode. That forces a
  translator, human or tool, to write `towardZero` where COBOL
  truncated silently. Mistranslation 1 becomes a visible, checked
  choice rather than a default.
- **The integer half doesn't type statically.** Scale is closed under
  addition (`Max`), but integer digits grow by one with every add, so
  an accumulator in a loop can't have a static bound. `9(7)` belongs
  in a run-time check on assignment, the analogue of `ON SIZE ERROR`,
  throwing a declared error (or, for a faithful port, an explicit
  modulo). That covers mistranslation 2.
- **Intermediates** are exact in the proposed `Decimal`, which is
  better than COBOL's, but differs from it. A faithful port of
  `B / C * D` needs an explicit division target where COBOL had an
  implicit one, and division taking a target already forces that.

## SQL Server: the idea, shipped, with its failure mode

SQL Server derives the precision `p` and scale `s` of every decimal
expression's type:

| Operation | Result precision | Result scale |
|---|---|---|
| e1 + e2, e1 − e2 | max(s1, s2) + max(p1 − s1, p2 − s2) + 1 | max(s1, s2) |
| e1 × e2 | p1 + p2 + 1 | s1 + s2 |
| e1 / e2 | p1 − s1 + s2 + max(6, s1 + p2 + 1) | max(6, s1 + p2 + 1) |
| e1 % e2 | min(p1 − s1, p2 − s2) + max(s1, s2) | max(s1, s2) |

The scales agree with General Decimal Arithmetic for `+` and `×`, and
with the notes' `Max` and `Plus`. Division gets an arbitrary scale of
at least 6.

Precision, which tracks integer digits, grows by one per add, and is
capped at 38. Past the cap SQL Server reduces the **scale**, rounding
fractional digits nobody asked to round. Its own example multiplies
two `DECIMAL(30, 10)` values and gets a `DECIMAL(38, 6)`, rounding
0.0000009 to 0.000001.

This is real evidence for two of the notes' choices:

- **Track scale, not integer digits, in types.** Integer digits are
  what run into the cap.
- **When a result won't fit, make it an error, never a silent
  adjustment.**

## Variations worth considering

- **Scale only, with integer-digit limits checked at run time.** This
  is the main change the examples suggest. It covers COBOL's `9(n)`
  and SQL's `p` without SQL Server's cap.
- **No lower bounds.** Every "at least n places" rule found is a
  permission, which exact intermediates satisfy.
- **Increments, significant figures, and modes stay values.** That
  covers 0.5p, 5 cents, and euro rates, with nominal types like
  `CashTotal` or `Rate<From, To>` where an order of operations
  matters.
- **Rounding twice can be required.** UK VAT's per-unit rule does it.
  "Round exactly once" should be the default advice, not an
  invariant, and scale types keep each step explicit.

## Sources

Read directly:

- [VAT Notice 700, 17.5–17.6](https://www.gov.uk/guidance/vat-guide-notice-700)
- [HMRC VATREC12010, the rounding concession](https://www.gov.uk/hmrc-internal-manuals/vat-trader-records/vatrec12010)
- [HMRC VATREC12030, rounding up and down](https://www.gov.uk/hmrc-internal-manuals/vat-trader-records/vatrec12030)
- [SQL Server, Precision, scale, and length](https://learn.microsoft.com/en-us/sql/t-sql/data-types/precision-scale-and-length-transact-sql)
- [IBM Enterprise COBOL, intermediate results and arithmetic precision](https://www.ibm.com/support/knowledgecenter/SS6SG3_6.1.0/com.ibm.cobol61.ent.doc/PGandLR/concepts/cpinr02.html)
- [General Decimal Arithmetic, operations](https://speleotrove.com/decimal/daops.html)

Through a reproduction or secondary source:

- [Regulation 1103/97 on lawplayer.com](https://lawplayer.com/eu/act/31997R1103);
  the official [EUR-Lex text](https://eur-lex.europa.eu/eli/reg/1997/1103/2001-01-01/eng)
  didn't load.
- [Canada Revenue Agency, phasing out the penny](https://www.canada.ca/en/revenue-agency/services/forms-publications/publications/gi-131/phasing-penny.html)
  and [Budget 2012](https://budget.canada.ca/2012/themes/theme2-eng.html).
- IRS whole-dollar rounding, via [TaxAct](https://taxact.com/support/14396/forms-w-2-or-1099-rounding-off-to-whole-dollars)
  and [Iowa's guidance](https://tax.iowa.gov/node/3738/printable/print).
  The [Form 1040 instructions](https://irs.gov/instructions/i1040gi)
  weren't read.
- COBOL 2014 rounding modes, via a
  [Stack Overflow answer](https://kiwix.lema.org/stackoverflow.com_en_all_2023-11/questions/30215023/how-cobol-handles-division-rounding-by-default)
  and the [GnuCOBOL list](https://lists.gnu.org/archive/html/gnucobol-users/2010-02/msg00015.html).
- `MOVE` truncation, via [Sonar's COBOL rules](https://rules.sonarsource.com/cobol/tag/cwe)
  and [HP's COBOL manual](https://www.zx.net.nz/mirror/h71000.www7.hp.com/doc/82final/6297/6297pro_019.html).
- Migration drift, via
  [HackerNoon](https://hackernoon.com/modernizing-cobol-based-billing-logic-without-a-big-bang-rewrite)
  and [JDK-4454738](https://bugs.openjdk.org/browse/JDK-4454738).

From memory, to check: the euro rates quoted above, and the meaning of
plain `ROUNDED` in COBOL 2014.
