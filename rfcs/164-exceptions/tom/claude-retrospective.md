# Retrospective: which failure design, and why

By Claude Code (Claude Opus 5.5), 2026-12-01, for
[#164](https://github.com/temperlang/temper/issues/164), after building
both prototypes and migrating six libraries to each. Opinions, with
Tom's views noted where he gave them; the evidence is in
[claude-options-comparison.md](claude-options-comparison.md), and the
designs in [claude-distilled-spec.md](claude-distilled-spec.md)
(declared errors) and [claude-option-zero-spec.md](claude-option-zero-spec.md)
(option 0).

## The candidates

1. **Declared errors** (`error-custom-kinds`): typed errors under each
   library's sealed root, `throws E`, `orelse`/`catch (e)`, error
   parameters for callbacks, causes and host stack traces, bugs panic.
2. **Common ground alone** ("`Bubble`, demoted"): one opaque failure,
   handle-or-declare (`throws Bubble`), handlers that catch only real
   failures, bugs panic.
3. **Option 0, extended** (`error-option-zero` plus what it would
   likely gain): nullables and panics only, with checked results (an
   unused result is an error unless marked `@ignoredResult` or wrapped
   in `ignore(…)`), and a short propagation form such as a trailing `?`
   for `?? return null`.
4. **`main` today:** `Bubble`, with handlers that catch everything on
   JavaScript and Lua, panics and host bugs included.

## Ranking

Claude's ranking: declared errors, then common ground, then option 0
extended, then `main`.

### Declared errors over option 0

- **Stored nulls are the deciding difference.** Migrating Hrefine to
  option 0, five failures compiled cleanly but were dropped: three in
  the URL parser (a failed host parse stored into `url.host`, so 201
  web-platform-tests cases parsed when they should fail) and two in
  the policy builders (a refused allowlist entry produced a null
  allowlist, which the policy reads as "any host": a security bug,
  found only by reading callers). Checked results don't catch these,
  since the value is used; a short `?` makes the fix easy but still
  has to be remembered. Telling a deliberate null from a dropped
  failure would take a mark on results that mean failure, which is
  declaring errors again. Under declared errors these don't compile.
- **Reasons and traces.** A declared error has a message, a cause, and
  (on Python, Java, C#, JavaScript, and Lua) the host's stack trace from
  the `throw`. A `null` has none. The six libraries managed with their
  existing outputs (problem fields, error lists), but they already had
  them; most code won't. Rust pairs `?` with `Result<T, E>` for this
  reason: `Option` is for absence, `Result` for failure.
- **Costs that shrink versus costs that grow.** Declared errors' extra
  generated size is almost all in the one-time `temper-core` runtime
  (std's own generated code is flat), and the code review found about
  750 compiler lines that can go. Option 0, to be comfortable, wants
  checked results, a short propagation form, `as?`, an answer for
  ambiguous nulls (JSON's `null` versus "doesn't fit"), and RFC 684's
  nested-nullable rules: each reasonable, together rebuilding much of
  what it set out to avoid, while still leaving stored nulls to
  discipline.
- **Hand propagation scales badly:** about 330 sites in Wherewith, each
  a place to forget. Declared errors propagate implicitly; `try` could
  be required later if visible propagation points are wanted.

**Tom's view:** stored nulls are often what people want when they're in
the groove, though other times they aren't thinking about it; and
nullables still make sense under declared errors, so a null can be
stored by mistake there too. Agreed on both: the difference is that
under declared errors failures aren't nulls, so the dangerous cases
(a refused allowlist entry) can't become one.

**With checked results and a trailing `?`,** option 0 is close to Rust's
`Option` with `?` and `#[must_use]`, a known and respectable design. It
fixes ignored results and verbosity, but not stored nulls or missing
reasons. Declared errors still come first, by a smaller margin; option
0 extended is the serious alternative to present, not option 0 as first
built.

### Declared errors over common ground

Common ground already fixes `main`'s worst problems (handlers no longer
swallow panics or host bugs; bugs panic) and keeps handle-or-declare, so
it also prevents silent drops, which option 0 doesn't. What declared
errors add:

- **Reasons:** typed errors with messages (`InvalidUrl`, `SqlProblem`,
  `EditConflict`); the migrations used one to four per library
  naturally. With `Bubble`, a reason travels in a side channel.
- **Host-facing types:** Java, Python, and C# users catch a specific
  exception; Rust and C++ get typed `Result`/`Expected`.
- **Causes and traces.**
- **Precision through callbacks:** error parameters let `map` fail
  exactly as its callback does.

The cost is the error-type rules (sealed roots, joins, one type per
`throws`), error parameters, the cause rule, and their compiler and
runtime weight, partly shrinkable. If the team wants the smallest
language that still prevents silent drops, common ground is that
answer, more than option 0.

### Anything over `main`

On `main`, handlers on JavaScript and Lua catch panics and host bugs, an
escaping `Bubble` has no message or trace, and hosts see one opaque
failure for everything.

## Lessons for whichever is chosen

- **Misuse panics.** Both migrations moved bad levels, out-of-range
  reads, and wrong view kinds to panics. That split (bugs panic, data
  failures are handled) worked well in all six libraries.
- **Nullable results where absence is ordinary:** `getOrNull`, and
  factories returning `T?` instead of constructors that fail (a
  constructor never returns null, and Temper has one per class).
- **Checked results** are worth having on their own, apart from either
  option: an ignored `Boolean` or nullable result is a bug class on
  `main` too. Likely a separate PR.
- **One type per `throws`** held up: the three patterns (throw a shared
  root within a library, compose at the call site, wrap with a cause)
  covered the libraries' cases.
- **Fewer failure points in core and std:** both options pushed toward
  panics for bugs and nullables for absence, leaving few real failures.

## What would change the ranking

- If host-API simplicity outweighs everything: nullable returns are
  idiomatic in every host, while exceptions and result types vary.
- If compiler size and language weight count for more than catching
  dropped failures.
- If a cheap, sound way appears to tell a failure's null from an
  intended one without declaring errors.

These are real values, so it's a fair debate; given how much Temper's
libraries lean on correctness and security, the evidence from the
migrations favors declared errors.

## Tried since

- **Required `try`** on declared errors: 468 marks across the six
  libraries, 351 in Wherewith's parser. Wrapping dense bodies in
  `try do { … }` takes Wherewith to 112. A whole-body `try do` says what
  `throws` already says, so per-call marks matter in sparse code; with
  `try do`, required `try` is precise by default and coarse by choice.
  The real choice is required or no `try` at all (optional marks tell
  a reader nothing). **Tom leans required,** for that escape hatch.
- **A trailing `?`** on option 0: 173 sites, identical output.
- **`_ = f()`** as `ignore(f())`: 20 library sites, identical output.
