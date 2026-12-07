By Claude Code (Claude Opus 5.5), 2026-12-07, for Tom.

# Review of the new README

**What changed:** Mike had Claude replace the template README with a
600-line draft built from the notes in `tom/`, "in preparation for
reworking into my own words". It presents both prototypes (declared
errors, option 0) side by side, with rationale, costs, and open issues.

## Points, most important first

1. **The abstract contradicts the body.** README.md:11-12 still says the
   RFC evaluates "existing mechanisms like `orelse` or `??` as the
   recommended way"; the body proposes two new designs, and neither
   keeps `orelse` as it is. A one-line abstract naming the two options
   and the decision asked for would fix it.
2. **It's a decision document, not a proposal yet.** *Proposal* lists A
   and B; the only ranking is the retrospective's (line 322). That's
   fine for a review meeting, but a *Status:* line (missing; other RFCs
   have one) such as "Draft: choosing between A and B" would make that
   explicit.
3. **Faithful to the distilled spec.** I checked the numbers against
   [claude-distilled-spec.md](claude-distilled-spec.md) and the
   comparison: +7,900 and −2,900 lines, +4.0% generated code, Rust
   +7.5%, 9 of 14 conversions, 8 ambiguous-null sites all match. Three
   spec rules that matter for the `try` spelling discussion are
   missing: `try` binds tighter than assignment, unlike Swift (S5);
   `try` right before `orelse` or `catch` is an error (S16); and
   `SafeGenerator` for bodies that can't fail (S15). Line 139's "as in
   Swift" should note the difference.
4. **Byline and voice.** "Author(s): Tom Palmer" (line 3) while Mike
   plans to rewrite it; other RFCs write "Tom P." and credit drafting
   by Claude Code. Third-person lines ("Tom built two complete
   prototypes", line 85; "Tom's view is…", line 277) will read oddly
   once it's Mike's text. *Last updated* uses `6-Dec-2026`; others use
   ISO dates.
5. **Host tables show four of seven backends** (lines 202-207) and send
   C#, C++, and Lua to the comparison. Those three differ most
   (`Expected`, C# filters, Lua's `temper.catch`), so a full table, in
   alphabetical order (C++, C#, Java, JavaScript, Lua, Python, Rust),
   would serve readers better.
6. **The spec stays under `tom/`.** If the team picks declared errors,
   the distilled spec should move up beside the README, as 694's did.

## Cross-RFC

RFC 663 and RFC 664, drafted the same day, still use `throws Bubble`
and name future errors (`InvalidUtf8`, `BinaryError`) only for declared
errors. Under option 0 their decoders would return nullables. Worth
listing them under *Open issues* as early users of whichever wins.

## What looks good

The background on exceptions vs. results and Go's un-bundled pair is
crisp, the "same code both ways" table is the clearest summary yet, and
*Silent failures* gives the Hrefine allowlist bug its due. It's fair to
option 0, including Tom's point about stored nulls.

## Questions Tom might raise with Mike

- Does he want the README to recommend one option before the meeting,
  or present both?
- Should his rewrite keep the measured numbers, or link to them?
