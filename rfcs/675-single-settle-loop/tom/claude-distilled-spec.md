# Single settle loop: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-02, for
[#675](https://github.com/temperlang/temper/issues/675). Builds on
[initial thoughts](claude-initial-thoughts.md); the measurements,
today's phases in detail, and the chunked plan are in
[claude-plan.md](claude-plan.md), and the choice of architecture in
[claude-architecture.md](claude-architecture.md). A draft for Tom.
Tom answered its open questions and approved the architecture overall
(2026-12-02); rules marked *pending* wait on his answers to the
[architecture's open questions](claude-architecture.md#open-questions-for-tom)
(AQ1 to AQ5 below).

Scope, as Tom set it (2026-12-02): unify settling and typing where
that's simpler and faster, improve the frontend's compile-time
interpreter, and look for a faster or simpler frontend overall.

Each rule names the tests it needs, and the
[plan's rules table](claude-plan.md#rules-by-chunk) says which chunk
brings it.

**Status on main `12cf4206a` (2026-12-29).** True on main: S5 and C4;
L2 for `if` and `orelse` (an `AnyValue` join), but not its
`@mayDowncastTo(false)` clause (plan, open question 1); L1 only in an
unannotated `let`. The rest isn't started. Details:
[plan, "Status on main"](claude-plan.md#status-on-main-2026-12-29).

## In one paragraph

Today the frontend parses, runs its scheduler twice (expansion, then
typing), and walks the whole tree about eleven more times between
and after (dead branches, flow facts, parents, checks, definite
assignment, fields first, members, recording every type). Typing works
bottom-up and looks for the type a place wants only for the few
literals that need one, by climbing a parent table. The proposal, in
order of payoff: type each unit in **one top-down walk that carries the
wanted type** (which gives Tom's motivating rules, removes three
whole-tree passes, and is faster), then **one loop** in which a unit is
typed as soon as it has expanded (which lets macros and compile-time
evaluation wait on types), then **compile-time evaluation from the
loop** through one entry point. Parsing, a third of the frontend's
time, is the other big speed lever, tracked beside this RFC; settling
each library once (the library cache) is done.

## Specification

### Language: what users see

- **L1. Every value has a wanted type, or visibly none.** Typing knows,
  at every expression, the type its place wants: a declared type, a
  parameter (with explicit type arguments applied), a result, a field,
  an element of a wanted list, a branch of a wanted value, or nothing
  (a string template's hole, an operand of `==`, a statement, an
  unannotated `let`). A function literal or a function reference whose
  place wants no function type is an error that suggests a type,
  wherever it is, not only in an unannotated `let` as today. Where the
  place is unknown because of another error (an undeclared callee),
  nothing more is reported. *Tests:* the literal and the reference in
  each "nothing wanted" position (list without a wanted type, string
  hole, `==`, unannotated `let`, statement); `ls.map<String> { … }` and
  a call with named arguments typed from their wants; an undeclared
  callee's literal argument gives one error, not two.
- **L2. A branching value with nothing wanted has its branches' common
  type.** An `if`, `when`, `orelse`, or `catch` value whose branches
  share no narrower type, used where nothing is wanted, is their least
  common supertype (`Animal` for a `Dog` and a `Cat`; with `?` if a
  branch may be null), as generic calls already join their bindings.
  If that supertype is above a `@mayDowncastTo(false)` type (`Int32`,
  `String`, `List`, and the other final builtins), so no `is` or `as`
  could recover a branch from it, it's an error asking for a declared
  type, the same rule and message as a generic call's join. *Tests:* `let x =
  if (c) { dog } else { cat }` then `x is Dog`, built and run on all
  backends; `"${if (c) { 1 } else { "a" }}"` and `"${f() orelse
  "none"}"` with `f(): Int throws Bubble`, each the error; the same
  with a declared type, accepted.
- **L3. Evaluation never changes typing.** Typing reads only static
  types and syntactic constants (a literal, or a `let` of one, as the
  dead-branch and division checks read them today); compile-time
  evaluation only computes values for code that already type-checks.
  So `take(find("one"))` stays an error even where the compiler could
  run `find`. *Tests:* that case, with `find`'s result `Int?`; an `if`
  whose condition calls a constant function isn't folded for typing.
- **L4. Nothing else changes.** Every program accepted today is
  accepted, every error reported today is reported, and generated code
  is identical, except where L1, L2, and C6 say otherwise and for the
  order of diagnostics (S3). *Tests:* every settle case, golden, and
  functional test unchanged but for those; the showcase libraries'
  output identical.
- **L5. A hidden receiver leaves bare words lexical** (once RFC 660
  lands; *pending AQ5*). In a block with an implicit receiver, a bare
  word resolves against the receiver's members once the receiver's type
  is known, waiting for it (S7). When an error elsewhere hides that
  type, bare words in the block resolve lexically only, and nothing more
  is reported for them, as for L1's unknown places. *Tests:* a block
  passed to an undeclared callee whose bare word names a local gives
  the callee's one error; the same word resolves to the member once the
  callee is declared.

### Settling: how the compiler behaves

- **S1. One loop.** One run of the scheduler settles a library:
  reading blocks, resolving names, expanding macros, inheriting,
  typing declarations, and checking each unit. A *unit* is a top-level
  statement, a class member, or a function body with everything nested
  in it. A unit is typed and checked once it has expanded, while other
  units may still be expanding. After the loop, only what needs whole
  modules remains: module order, top-level order, contextual
  autoescaping, and code generation. *Tests:* the engine runs once per
  settle (a unit test on `settle`); a macro test that waits on a type
  while a later block is still unread; the REPL's growing sessions and
  the language server settle as before.
- **S2. Each expression is typed once, top-down.** A unit's typing is
  one walk that passes each expression the type its place wants and
  gets back its type, recording the type and, for a call, what it
  calls, and reporting a mismatch at the site, deeper errors first.
  No later pass types expressions again, and no table of parents is
  needed. Object literals are decided in that walk. *Tests:*
  `run-temper --untyped` counts no worse on std, the functional tests,
  and the showcase libraries; the existing types, flow, and class-types
  cases unchanged.
- **S3. Diagnostics come out in a fixed order** that doesn't depend on
  scheduling: by file, then by position, deeper first. *Tests:* the
  fuzzer's "same output twice"; a case with expansion and type errors
  interleaved in one file.
- **S4. Keep on trucking, errors or nothing.** An error in one unit
  never stops another from expanding, typing, or checking; a stuck item
  is still forced, earliest first, and gives an error node or an
  unknown type; code is generated past errors, an error failing where
  it's reached. Running out of steps names the item it stopped at, and
  the units that expanded are still typed and checked. There are no
  warnings: each rule here gives an error or nothing. *Tests:* a unit
  with an error beside a clean one that still checks and runs; a
  runaway macro whose library still reports its type errors elsewhere.
- **S5. Recovery costs stay linear.** Forcing a stuck item costs no more
  than finding the earliest waiting item, so error-heavy input settles
  in time roughly linear in its size. *Tests:* a "type cycles" shape
  (`let aN = bN; let bN = aN;` repeated) added to the linear-growth
  test.
- **S6. Facts are only added.** A resolved name, a declaration's type,
  and a decided object literal never change; reading a declaration's
  type or signature before its unit has expanded waits for it. The debug
  check that no step reads a node a later step rewrites covers typing
  too. *Tests:* the fuzzer, in debug, on every settle and grammar case.
- **S7. Macros may ask for facts and wait.** A macro may ask for a
  declaration's type or signature (and, with RFC 660, a receiver's
  members); it waits until that's known while other work goes on. If it
  can't become known (an error or a cycle), the macro gets "unknown",
  as a forced item does (S4), and reports its own error or nothing.
  *Tests:* a test macro (test builds only) that reads the type of a
  declaration later in the file; the same macro reading an erroneous
  declaration's type gives only that declaration's error.
- **S8. A cycle is an error, never a hang.** When facts depend on each
  other in a true cycle, settling ends it with an answer per kind of
  fact. A type in a cycle is unknown, with an error at the cycle's
  earliest member by position. Purity and effective `@imu` (C5) are
  assumed within the cycle, and each member is still checked under that
  assumption (*pending AQ3*). *Tests:* the existing type-cycle cases
  unchanged; a type cycle a macro asks into (S7); two mutually
  recursive pure functions inferred pure, and the same pair with one
  `print` inferred impure.

### Compile-time evaluation

- **C1. One evaluator, run on demand from the loop.** Contextual
  autoescaping, configs, `doPure` (C6), and any macro that needs a
  value ask one entry point, which waits until the functions it runs have been
  checked and then runs them in the interpreter, borrowing the
  library's state rather than taking it apart. Nothing runs unless
  asked. *Tests:* a function never asked for is never lowered (a count
  in the stats); autoescaping and config cases unchanged.
- **C2. What may run is unchanged.** The allowlist (a library's own
  code, core, std's pure modules), the budgets (steps, bytes, call
  depth), and "refused means left to run time" stay as they are; a
  failure or an exhausted budget is an error at the use that asked, and
  the build goes on: a runaway is never a hang. *Tests:*
  `compile_time_allowlist`; a runaway constant with an error at its use
  and the rest of the library built.
- **C3. Only safe results are kept.** A result replaces code (as
  autoescaping's plans do; never `doPure`'s, C6) only if it's immutable
  (effectively `@imu`, C5) and the same value run time would give (the
  2026-10-22 rule); closures a run made never leak into the tree.
  *Tests:* the folded `for … of` case; a mutable result left to run
  time.
- **C4. Stats on request.** A flag prints the time per phase (or per
  kind of work, once there's one loop), steps, items forced, and
  compile-time evaluations: calls, steps, and functions lowered. Not a
  diagnostic. *Tests:* the flag on a small library prints each label.
- **C5. Purity and immutability are inferred, not declared.** A
  function is *effectively pure* if, given what it calls, it only
  computes and creates objects: it assigns no binding declared outside
  it, mutates no object it didn't create, prints nothing, and calls
  only effectively pure functions (connected ones only where marked
  pure, as std's pure modules are). A type is *effectively `@imu`* if
  its values can't change once made: every field a `let` of an
  effectively `@imu` type, and for an interface, every subtype too
  (so it's sealed). Both are used only by compile-time evaluation:
  purity says which blocks and functions it may run where asked (C1,
  C6), and `@imu` which results it may keep (C3). Neither shows in
  types or the API, changes typing (L3), or is an error by itself.
  Calls aren't evaluated just because they could be; only where asked
  (*pending AQ4*). Cycles: S8. *Tests:* small pure and impure functions
  (a `print`, an outside `var` assigned, a passed-in list mutated) and
  classes with and without a `var` field, checked through C6.
- **C6. `doPure` is evaluated early and still runs.** `doPure { … }`
  gives its block's value, as calling the block would. Once the block
  has settled, if it's effectively pure (C5) and C2 allows it, it's
  evaluated at compile time, so macros (S7) and other compile-time uses
  can read its value. Generated code is unchanged: the `doPure` wrapper
  is erased and the block's code kept (just its expression when the
  block only computes one), so it's computed at run time; the value is
  never folded into output. A block that isn't pure, is refused, or
  fails isn't an error (run time fails the same way); one that runs
  out of budget is an error at the `doPure`, and the build goes on.
  This matches Kotlin Temper's `DoPureFn`, which evaluates the block
  during partial interpretation and erases the wrapper when generating
  code; main only erases the wrapper (`to_tmpl.rs`'s `do_pure`) and
  runs the block at run time. *Tests:* a test macro reads a `doPure`'s
  value; `doPure { 1 + 2 }`'s generated code unchanged on all backends;
  a block that never ends reported at its `doPure`, the rest built; a
  block that prints not evaluated, no error, output unchanged.

## Open questions for Tom

1. **Is one loop (S1) wanted now?** S2, L1, and L2, which are what
   motivated this, work just as well with today's two rounds, and S2
   is where the speed is. One loop adds no speed; it adds macros and
   evaluation that wait on types. Recommendation: S2 first; S1 next if
   you want "no stages" made true now, else when the first such macro
   or Temper-written macro arrives.
2. **L2: common supertype or error?** Kotlin-compatible is the common
   supertype (`AnyValue`); the stricter choice is an error asking for a
   type. Recommendation: the supertype.
3. **S3's order** changes many goldens once (in a commit of its own).
   By position, deeper first, is the proposal; keeping today's
   "expansion errors, then type errors" order is possible but ties the
   output to scheduling.
4. **`doPure`:** today it just runs its block at run time. Evaluate it
   at compile time, as Kotlin Temper does, so macros can read its value
   early (C6)? (Corrected 2026-12-02: an earlier draft said this would
   fold values into generated code. Kotlin keeps the block's code to run
   at run time, so generated code doesn't change; folding into output
   is a separate opt-in, AQ4.)
5. **Autoescaping's session** runs every module's top level through the
   last one it needs, and again after a failed call. On-demand
   evaluation of only the declarations a use reads is faster but needs
   rules for top-level side effects. Keep the module runs (recommended
   for now)?
6. **Beside this RFC or in it:** settling each library once for its
   importers (the library cache; about half of a four-library Kelpto
   build), and a parser speed pass (a third of the frontend's time).
   Recommendation: separate themed changes, measured with C4's flag.

## Tom's answers (2026-12-02)

1. **One loop, yes:** macros that wait on types matter as much as speed.
   Compile-time-safe code is evaluated once it's settled, and its value
   is inlined for later settling, as Kotlin Temper's `doPure` makes a
   value available to macros early. (In the rules: values are available
   to macros and other compile-time uses, C1 and C6; they replace code
   only under C3.)
2. **Common supertype,** unless a branch's type is
   `@mayDowncastTo(false)`, where the join would lose what can't be
   recovered: then an error asking for a declared type.
3. **Diagnostics sorted by position:** yes.
4. **`doPure`:** match Kotlin Temper, which evaluates it at compile
   time for macros and keeps its code for run time (C6).
5. **Autoescaping:** touch only as needed; stay compatible.
6. **Separate passes are fine** where they don't cause much churn. As an
   RFC, good changes are welcome.

## The architecture's open questions, answered

Tom accepted Claude's recommendations, in brackets, on 2026-12-02; the
rules assume them.

- **AQ1.** The hybrid architecture [yes]: no rule depends on it alone,
  but S7, S8, and C5 are written for it.
- **AQ2.** Record queries' reads now or later [later]: no rule; it's for
  the language server's incremental re-settling.
- **AQ3.** Purity and `@imu` assumed within a cycle [yes]: S8.
- **AQ4.** Evaluate any pure call with constant arguments, or only where
  asked [only where asked]: C5, and whether anything ever folds into
  output beyond C3.
- **AQ5.** Bare words lexical when the receiver is hidden [yes]: L5.

## Evidence

- On main (`12cf4206a`), an unannotated `let f = fn (x) { x + 1 }` is
  an error, but a literal in other places with nothing wanted isn't
  yet (t1381). `let x = if (c) { 1 } else { "a" }` is an `AnyValue`
  since #697 (t1676; first found as t1395).
- The named-fun-types branch found that typing wants no type for a
  call's arguments under explicit type arguments or named arguments
  (t1378), which is why its untargeted-literal error is still limited
  to `let`.
- Phase timings, walk counts, and line counts: [claude-plan.md](claude-plan.md).
