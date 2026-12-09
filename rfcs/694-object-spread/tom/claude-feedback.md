By Claude Code (Claude Opus 5.5), 2026-12-07, for Tom.

# Feedback on Mike's 2026-12-07 changes

**What changed:** Mike promoted Tom's writeup from `tom/` to the README,
dropped the Go template line, added inline "MVS:" notes on S2, S4, and
S5, asked about `private` properties (README.md:104), and added two test
programs under *Implementation notes* (lines 182-238). His commit
message says 695; the folder is 694.

## Points, most important first

1. **Both new tests contradict S4, so as written they'd be compile
   errors.** Neither `C` (line 187) nor `D` (line 218) is `@data`, and
   S4 allows a spread only of a `@data` class.
   - `C` just needs `@data`; its expected log `C(1, 2, 12, 11, 10)`
     matches S2. It also has a typo: it declares
     `spreadAndOutOfOrderProps` (line 200) and logs
     `spreadOutOfOrderProps` (line 206).
   - `D` can't be fixed that way: a custom constructor and a property
     that isn't a parameter break S7 and S8. "The public interface is
     what we spread" (line 215) is the structural spread the
     *Rationale* defers to #686 because getters and renames make it
     surprising. `D` is that case: the constructor's `x` and the getter
     `x` match by name only. Worth asking Mike whether he wants that
     now; if so it's a spec change, not a test.
2. **The `private` question has an answer that fits the spec:** a spread
   reads properties as the written-out literal would (S5's principle),
   so a private property can be spread only where the literal could
   read it: inside the class, including from other instances, as Temper
   allows. Outside, it's an error naming the property. Adding that
   sentence to S1 closes the question.
3. **Fold the MVS notes into the rules.** S2's note (left to right, as
   if puns were expanded) is a good restatement and could replace S2's
   wording. S5's note ("no spread of the `class` pseudo property")
   belongs to S4, whose test "a spread names its class only as old's"
   already covers it.
4. **Placement.** The two programs would sit better under *Testing*, as
   additions to the shared `spreads` testkit program, than under
   *Implementation notes*.
5. **Public-safety nit in Tom's own text:** line 135 cites an internal
   to-do ID; drop it now that this is the README. *Last updated* is
   still 2026-11-26.

## What looks good

Mike agrees with S4's single leading spread (line 58), and his
order-of-evaluation test is exactly the kind S2 needs; with `@data`
added it's a good addition to `spreads` on all seven backends.

## Questions for Mike

- Should `D`'s shape (getter-backed properties, custom constructor) be
  spreadable now, or wait for #686?
- Is "private spreads only where the literal could read them" the rule
  he wants?
