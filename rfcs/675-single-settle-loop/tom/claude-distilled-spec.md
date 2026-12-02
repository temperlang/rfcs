# Single settle loop: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-02, for
[#675](https://github.com/temperlang/temper/issues/675). Builds on
[initial thoughts](claude-initial-thoughts.md); the measurements,
today's phases in detail, and the chunked plan are in
[claude-plan.md](claude-plan.md). A draft for Tom; nothing here is
decided.

Scope, as Tom set it (2026-12-02): unify settling and typing where
that's simpler and faster, improve the frontend's compile-time
interpreter, and look for a faster or simpler frontend overall.

Tests don't exist yet; each rule names the tests it would need.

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
time, and settling each library once are the other big speed levers,
tracked beside this RFC.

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
  common supertype: `AnyValue`, or `AnyValue?` if a branch may be null,
  as Kotlin Temper's solver finds it. Today such a value is unknown and
  every backend stops at it. *Tests:* `"${if (c) { 1 } else { "a" }}"`,
  `let x = if (c) { 1 } else { "a" }` then `"${x}"`, and `"${f()
  orelse "none"}"` with `f(): Int throws Bubble`, each built and run on
  all backends.
- **L3. Evaluation never changes typing.** Typing reads only static
  types and syntactic constants (a literal, or a `let` of one, as the
  dead-branch and division checks read them today); compile-time
  evaluation only computes values for code that already type-checks.
  So `take(find("one"))` stays an error even where the compiler could
  run `find`. *Tests:* that case, with `find`'s result `Int?`; an `if`
  whose condition calls a constant function isn't folded for typing.
- **L4. Nothing else changes.** Every program accepted today is
  accepted, every error reported today is reported, and generated code
  is identical, except where L1 and L2 say otherwise and for the order
  of diagnostics (S3). *Tests:* every settle case, golden, and
  functional test unchanged but for those; the showcase libraries'
  output identical.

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

### Compile-time evaluation

- **C1. One evaluator, run on demand from the loop.** Contextual
  autoescaping, configs, and any macro or fold that needs a value ask
  one entry point, which waits until the functions it runs have been
  checked and then runs them in the interpreter, borrowing the
  library's state rather than taking it apart. Nothing runs unless
  asked. *Tests:* a function never asked for is never lowered (a count
  in the stats); autoescaping and config cases unchanged.
- **C2. What may run is unchanged.** The allowlist (a library's own
  code, core, std's pure modules), the budgets (steps, bytes, call
  depth), and "refused means left to run time" stay as they are; a
  failure or an exhausted budget is an error at the use that asked, and
  the build goes on. *Tests:* `compile_time_allowlist`; a runaway
  constant with an error at its use and the rest of the library built.
- **C3. Only safe results are kept.** A result replaces code only if
  it's immutable and the same value run time would give (the
  2026-10-22 rule); closures a run made never leak into the tree.
  *Tests:* the folded `for … of` case; a mutable result left to run
  time.
- **C4. Stats on request.** A flag prints the time per phase (or per
  kind of work, once there's one loop), steps, items forced, and
  compile-time evaluations: calls, steps, and functions lowered. Not a
  diagnostic. *Tests:* the flag on a small library prints each label.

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
   at compile time when its block may run there and its result is
   immutable (C1 to C3), else run time as now? It would change
   generated code (folded values), so it's a choice, not a refactor.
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
   value available to macros early.
2. **Common supertype,** unless a branch's type is
   `@mayDowncastTo(false)`, where the join would lose what can't be
   recovered: then an error asking for a declared type.
3. **Diagnostics sorted by position:** yes.
4. **`doPure`:** match Kotlin Temper, which evaluates it at compile time.
5. **Autoescaping:** touch only as needed; stay compatible.
6. **Separate passes are fine** where they don't cause much churn. As an
   RFC, good changes are welcome.

## Evidence

- On main, an unannotated `let f = fn (x) { x + 1 }` is already an
  error; `[fn (x) { x }]` passes the frontend and fails in tmpl's
  validator (T3), and `let x = if (c) { 1 } else { "a" }` used in a
  template stops every backend ("an expression of unknown type").
  These are the to-dos t1381 and t1395.
- The named-fun-types branch found that typing wants no type for a
  call's arguments under explicit type arguments or named arguments
  (t1378), which is why its untargeted-literal error is still limited
  to `let`.
- Phase timings, walk counts, and line counts: [claude-plan.md](claude-plan.md).
