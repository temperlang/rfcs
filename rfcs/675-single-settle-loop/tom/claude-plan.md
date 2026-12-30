# Single settle loop: today's frontend, measurements, and plan

By Claude Code (Claude Opus 5.5), 2026-12-02, for
[#675](https://github.com/temperlang/temper/issues/675). The companion
to the [distilled spec](claude-distilled-spec.md), whose rule numbers
(L, S, C) this uses. Read against Temper main at `9672d646`;
refreshed against main `12cf4206a` on 2026-12-29 (the next section).
Suggestions only; nothing here is decided.

## Decided (Tom, 2026-12-29)

- **L2's `@mayDowncastTo(false)` error for branches:** dropped. Branches
  that share no type join to `AnyValue`, as on main.
- **Chunk 2 waits for checked-results to merge,** so its unused-values
  walk folds into the new typing walk once.
- **S3 (sorted diagnostics)** lands after checked-results, when-commas,
  and #714 merge.
- **Start:** not yet. Before starting, rewrite the steps as fewer,
  bigger replacements (one typing walk; declaration queries plus one
  loop; compile-time evaluation), each switched over with the old code
  deleted at once.

## Decided (Tom, 2026-12-30)

- **Typing in the first pass:** type each unit in round 1 as it
  expands, beside the untouched second pass, which checks the first's
  results (a disagreement fails tests); what the first pass can't type
  yet it defers, counted until zero; then the second pass goes. The
  stages are in [claude-first-pass-typing.md](claude-first-pass-typing.md),
  which supersedes "Current steps" 2 and 3 below, the typing half of
  step 5, and chunks 2 and 3 of the 2026-12-02 plan.

## Status on main (2026-12-29)

### Already true on main

- **Chunk 1, all but S3** (#710): `--timings` (C4) and linear forcing
  (S5), with `settling_time_grows_linearly` beside the driver's
  `building_time_grows_linearly` (#705). Also from that branch: alias
  chains ended once per round (`Scopes::end_aliases`, t1420) and
  lookups indexed by scope and name (t1421).
- **The library cache** (#710): every library, std's program included,
  settles once per command through `LibraryCache`, so "each importer
  settles its dependencies again" is gone, and the cross-library order
  the typing spec's O2 asks for exists.
- **L2, mostly** (#697): an `if` or `orelse` whose branches share no
  type, with nothing wanted, is `AnyValue` (`AnyValue?` with a null
  branch), as in Kotlin, and a use needing more is an error (settle
  `types.cases`, "if and orelse values whose branches have no common
  type are AnyValues"). Not done: L2's `@mayDowncastTo(false)` error for
  branches (open question 1). Generic calls already have it
  (`joined_apart`).
- **Typing holes closed** (#697): class against core nominal types
  decided (t1677), operators and members on `AnyValue` checked (t1675),
  a null-valued name rejected where non-null is wanted (t1669), and a
  guard: in a library with no other error, an expression typing
  couldn't work out is an error ("Temper couldn't work out the type
  of …", t1679, in `type_all_exprs`). That guard is chunk 2's safety
  net: a node `type_unit` forgets fails tests at once.
- **L1, partly** (#709): an untargeted function literal or reference is
  an error in an unannotated `let`; everywhere else is still t1381,
  and wants under explicit type arguments or named arguments are still
  t1378.

### What changed in the code

- `settle_round` now runs, between rounds: `drop_dead_branches`,
  `report_data_not_classes` (#695, `@data`), `end_aliases`, and
  `queue_typing`, which itself calls `find_flow_facts` and fills the
  parent table. After round 2: `check_types` (check walk, then fields
  first, definite assignment, exports, members, then `type_all_exprs`
  with the t1679 guard), then assert messages. Order and autoescaping
  follow in `settle()`; autoescaping now plans only a round's nodes.
- Typing grew from 12,667 to about 15,800 lines (fun interfaces,
  generic calls, object spread, members). `forced` and `Result<_,
  Fact>` are still threaded through about 60 functions each. The
  three cycle guards (`initializing`, `aliases`, `solving_for_lists`)
  are still there.
- The parent table now has about 28 readers in 7 files, 7 of them in
  `autoescape.rs` (`type_new_nodes` and `note_parents_under` re-type
  the nodes its plans make). Removing the table (chunk 2) has to give
  those a way to type new nodes.
- The frontend is about 52,000 lines (from 46,000): expansion 10,700,
  typing 15,800, interpreter 6,700, tmpl 6,700, REPL 2,300.

### Open branches to rebase over

The spec stays standalone against main; these are only where the
plan's code work must rebase.

- **checked-results** (RFC 698): adds `typing/unused.rs`, one more
  top-down walk after `type_all_exprs` (timed as "unused values") that
  passes each node where its value goes (used, dropped, or `Void`
  wanted). That's the same shape as `type_unit`, so chunk 2 should fold
  it in as part of the place each child is given, not keep a second
  walk. It also changes `expr_type` (assignments' values; loops that
  never end are `Never`, `never_ends`), makes `Library`'s diagnostics
  private behind `diagnostics()` and `push_diagnostic`, and keeps only
  the first of equal diagnostics, by hash. That accessor is the one
  place S3's sort and chunk 2's buffered diagnostics belong, and the
  dedup softens the "redone steps report twice" risk.
- **when-commas** (on top of checked-results): parser and `temper fmt`
  only in the frontend's sense (`grammar.rs`, `parse.rs`); it conflicts
  with a parser speed pass, not with the chunks, but it and
  checked-results change many expected diagnostics, which is what S3's
  timing turns on.
- **error-custom-kinds** (#714, RFC 164's S10): removes the
  fold leniency (`may_fold`) from typing, which the typing spec's T2
  needs; it also churns diagnostics.

### Obsolete or easier now

- Chunk 1 and the library cache are done; only S3 remains of chunk 1.
- Chunk 3 shrinks to L1 (t1381, t1378) and L2's open clause.
- The speed table's "settling dependencies per importer" row is done.
- The 2026-12-03 baselines are stale (typing changed a lot); each
  chunk measures main and the branch back to back with `--timings`.

### Risks, added

- **Chunk 2 is bigger than planned:** more typing, the parent table's
  autoescape readers, and the unused-values walk to fold in.
- **One loop (chunk 5) has more "after expansion" steps** to make per
  unit or per module: `end_aliases` (per round today),
  `report_data_not_classes` ("left once expansion settles"), and
  dead-branch dropping, which the typing spec's decision 5 wants gone
  anyway; removing it first makes chunk 5 easier.

### Current steps

*Steps 2 and 3, and step 5's typing, are superseded by
[claude-first-pass-typing.md](claude-first-pass-typing.md)
(2026-12-30); steps 1, 4, and 6 stand.*

Sizes: S under 300 lines changed, M under 1,000, L more. Each: tests
first (failing, or pinning today's output where the step must not
change it), then code, `libdiff.py`, frontend tests, every backend's
goldens, and `--timings` back to back with main.

1. **S3, sorted diagnostics** (S). As planned below, in
   `Library::diagnostics()` once checked-results lands. *Tests first:*
   a settle case with an expansion error after a type error in one
   file (fails on main); the fuzzer's check that output comes out
   sorted. *When:* after checked-results, when-commas, and
   error-custom-kinds merge, or just before the last of them.
2. **One typing walk** (S2), in three changes, after checked-results
   merges:
   - 2a (M): `type_unit` replaces the check walk and `type_all_exprs`,
     keeping the parent table and the t1679 guard. *Tests first:* a
     settle case pinning deeper-first error order inside nested calls
     and branches; the guard over settle cases, funtests, std, and the
     showcase libraries stays clean. *Gate:* identical output.
   - 2b (M to L): wants passed down; the parent table and
     `wanted_type`'s climbing go; object literals decided in the walk;
     autoescape types its new nodes with `type_unit`, given the
     replaced node's recorded type as the want. *Tests first:* an
     object literal in each want position (argument, field, `return`,
     branch, list element) and an autoescaped tag in a call argument,
     both pinned. *Gate:* identical output, lines removed net, settle
     at least 10% faster on Kelpto.
   - 2c (S to M): unused values (RFC 698) in the same walk; `unused.rs`
     goes. *Tests:* checked-results' cases unchanged.
3. **L1 everywhere** (S to M): t1381 and t1378 on 2b's wants. *Tests
   first:* L1's cases (each "nothing wanted" position, `ls.map<String>
   { … }`, named arguments, one error for an undeclared callee's
   literal), failing on main.
4. **Declaration queries** (M), as below. *Tests first:* new type-cycle
   shapes through list solving and initializers, pinned. *Gate:*
   identical output; the three cycle guards and `forced` go.
5. **One loop** (L), as below, plus per-module `end_aliases` and
   `report_data_not_classes`. *Tests first:* the engine runs once; S7's
   test macros; a REPL input and a cache round settle as before.
6. **Compile-time evaluation from the loop** (L), unchanged below.

Beside: dropping dead branches (typing spec, decision 5) before
chunk 5; a parser speed pass after when-commas merges.

### Open questions

1. **L2's `@mayDowncastTo(false)` clause for branches.** Main joins
   `Int` and `String` to `AnyValue` with no error at the `if`; a use
   that needs more is the error. The typing spec's decision 2
   (2026-12-10) also infers a unique least supertype even when it's
   `AnyValue`. Drop the clause from L2 and T10 (recommended: when in
   doubt, leave it out), or add it?
2. **Chunk 2 waits for checked-results?** Recommended: yes, so the
   unused-values walk is folded in once, not rebased.
3. **S3's timing:** after the three branches above, as recommended, or
   now, with each of them regenerating its goldens on merge?

## Today, step by step (main `9672d646`)

`run-temper` and `temper build` do the same for one library:

1. **Parse.** Each file is lexed, parsed, and built into the shared
   tree (`temper-syntax`), then `load_imports` adds every imported
   module's files, std's included, and parses those too. Each importer
   parses and settles its dependencies again.
2. **Set up.** `Settle::new` scans every node once for names that may
   be namespaces (`namespace_names`).
3. **Round 1: expansion** (`settle_round`, first `run`). Scheduler
   phases 0 and 1: read a block (expand each statement as far as needed
   to see what it declares), visit an expression (resolve names, expand
   macros, queue the parts), inherit (complete a class's scope). About
   one item per expression visited. Facts: scope complete, class scope
   complete.
4. **Dead branches** (`drop_dead_branches`): two walks of the tree,
   folding `missing != null` and dropping a constant `if`'s dead branch
   when it holds an error.
5. **Flow facts** (`find_flow_facts`): one walk of every function in
   evaluation order, recording narrowed uses.
6. **Queue typing** (`queue_typing`): one walk that fills a parent
   table for every node and queues an item for each `let` typed by its
   initializer, plus each object literal without `class:`.
7. **Round 2: typing** (second `run`). Phase 2: infer each queued
   declaration's type, waiting on others' (`Fact::Type`); decide object
   literals once the type their place wants is known
   (`Fact::ObjectLiteral`), rewriting them into constructor calls.
   Everything else is typed on demand and memoized.
8. **Checks** (`check_types`): a post-order walk of each file checking
   each node (calls, assignments, returns, conditions, classes), then
   separate walks for fields first, definite assignment, exports, and
   member access.
9. **Record** (`type_all_exprs`): a scan of all nodes for unreached
   empty `else`s, a walk typing every expression and resolving every
   call, and a scan of all nodes for classes' members' types.
10. **Assert messages**, then **module order** (`run_order`) and each
    module's **top-level order** (`sort_top_levels`) and tests.
11. **Contextual autoescaping** (`optimize_autoescaping`), only where
    tagged strings use it: the library's state is moved into a
    `Settled`, a compile-time `Session` runs every module's top level
    through the last one needed (again after any failed call), plans
    are applied, and the changed nodes are typed with `type_new_nodes`.
12. **Code generation** (`to_tmpl`, then a backend), or the
    interpreter for `run` and `test`.

So: two scheduler runs and about eleven whole-tree walks or node scans
after round 1, one of which (the parent table) exists mainly so typing
can climb back up to find a wanted type (`wanted_type`), which it does
again for each literal that asks.

### Where the interpreter runs

- **Run time:** `run` and `test` on the interpreter, lowering each
  function on its first call.
- **Compile time:** only configs (each config's top level, once) and
  contextual autoescaping (step 11), both through
  `interp::compile_time`'s allowlist and budgets. Both need a whole
  `Settled`, so neither can run mid-loop.
- **Not the interpreter:** constant folding is Rust code (dead
  branches' `known_bool`, the division checks' `fold_int` and
  `fold_float`). `doPure` is only typed while settling; tmpl erases the
  wrapper and keeps the block's code (`to_tmpl.rs`'s `do_pure`), so it
  runs at run time (`interp.rs` calls the block, and
  `compile_time.rs`'s allowlist admits it only inside a config or
  autoescaping run). Kotlin Temper also evaluates the block during
  partial interpretation, so macros see its value early (C6). No macros
  are written in Temper.

### Lines per phase (temper-frontend/src on main `9672d646`)

| Part | Files | Lines |
|---|---|---:|
| Scheduler | `engine.rs` | 394 |
| Expansion | `settle.rs`, `settle/incremental.rs`, `macros.rs`, `classes.rs`, `imports.rs`, `json.rs`, `extensions.rs`, `testing.rs`, `regex.rs`, `scope.rs`, `builtins.rs`, `core.rs` | 9,823 |
| Between rounds | `dead_branches.rs`, `flow.rs` | 475 |
| Typing and checks | `typing.rs`, `typing/` (21 files), `types.rs` | 12,667 |
| After the loop | `order.rs`, `autoescape.rs` | 1,389 |
| Interpreter | `interp.rs`, `interp/` | 6,644 |
| tmpl | `to_tmpl*.rs` | 6,370 |
| REPL | `repl.rs`, `repl/` | 2,301 |
| Other (library, project, config, docs, CLI tools) | | 5,918 |
| **All** | | **45,981** |

Typing threads `forced: bool` through 68 functions and returns
`Result<_, Fact>` from 65, so a step can stop and be redone.

## Measurements

There are no phase-timing flags (C4 proposes one). For this study, a
copy of main's `run-temper` was built with timers around each step
above and run seven times per input; medians in milliseconds, release
build, on a noisy shared machine (expect ±10%).

| Phase | std (all six modules) | kelpto-core | kelpto-html | kelpto-md | kelpto (all four) |
|---|---:|---:|---:|---:|---:|
| Parse and load | 12.2 | 15.3 | 52.5 | 79.3 | 120.1 |
| Round 1 (steps) | 2.9 (8.5k) | 2.9 (13k) | 14.7 (48k) | 27.7 (77k) | 46.7 (115k) |
| Dead branches, flow facts, parents | 1.0 | | 4.1 | 7.2 | |
| Round 2 (steps) | 8.2 (188) | 8.2 (273) | 8.8 (1.2k) | 11.4 (2.5k) | 14.5 (3.6k) |
| Check walk | 14.0 | 7.9 | 23.9 | 34.6 | 66.4 |
| Fields first, definite, exports, members | 2.6 | | 9.0 | 15.4 | |
| Record every type | 2.0 | 2.6 | 9.1 | 11.6 | 20.6 |
| Order, tests, autoescape | 0.3 | | 1.0 | 1.5 | |
| tmpl (to_tmpl, text, validate) | | 6.8 | 29.8 | 48.3 | 84.2 |
| **Total** | **43** | **47** | **153** | **237** | **393** |

(Nodes: std 15k, kelpto-md 111k, kelpto 169k. Empty cells weren't
broken out for that run.)

What stands out:

- **Parsing is a third of the frontend.** For kelpto-md's and
  kelpto-core's 536 KB: lexing 6 ms, parsing 45 ms, building the tree
  25 ms. It's the biggest single phase, and outside the settle loop.
- **Everything after round 1 is over 40% of settling**: about 80 ms
  of kelpto-md's 189 ms (parse included), mostly typing and checks.
  The check walk dominates; recording re-walks what checking typed.
- **Round 1 is cheap per item** (about 0.35 µs per step).
- **Round 2 has a fixed cost** of about 7 ms on any input using std,
  with only a few hundred steps, likely core's members read from core's
  source text on first use (to-do t951 plans a parsed index).
- **Re-settling dependencies:** a four-library Kelpto build settles
  kelpto-core four times, and kelpto-html and kelpto-md twice each;
  the per-library totals above add to 830 ms, where settling each once
  would be about 400 ms.
  `temper build -b js` of the four takes 1.3 s.
- **Forcing is quadratic.** `let aN = bN; let bN = aN;` repeated:
  500 pairs 125 ms, 1,000 410 ms, 2,000 1.3 s, 4,000 4.3 s, all in
  round 2, where the earliest stuck item is searched for among all
  items, walking each wait chain. Error-heavy editor input pays this.

## The target

### What's unified

- **Typing and checking and recording become one walk per unit (S2).**
  `type_unit(unit)` walks top-down, passing each child its wanted type
  (from the parent's own rule: a call's parameter, a `let`'s declared
  type, a branch's parent's want, a list's element), synthesizes the
  child's type bottom-up as `expr_type` does now (memoized), records it
  and the call's resolution, and checks fit at the site after the
  children, so errors stay deeper first. Replaces: the check walk, the
  record walk and its node scans, the parent table (its few other
  readers get their context from the walk), `wanted_type`'s
  climbing, and the separate object-literal items (an object literal is
  decided when the walk reaches it with its want). L1 and L2 fall out:
  every literal sees its want, or `None`, directly.
- **The two rounds become one run (S1).** A declaration's type item is
  queued when the declaration expands, not by a later walk. Each unit
  has a count of its outstanding expansion items; when it reaches zero,
  the unit publishes `Fact::Expanded(unit)` and its typing item becomes
  ready. Typing items keep phase 2, so they run only when no expansion
  item is ready, which keeps today's order wherever nothing waits.
  Reading another declaration's type or signature before its unit has
  expanded waits on that fact (S6), through one helper used by
  `decl_type`, `eval_type`, and member lookup.
- **The whole-tree passes become per-unit steps** at the start of the
  unit's typing item: null-check folding and dead branches, flow facts
  (already per function), then the walk, then definite assignment,
  fields first, and member access for that unit. Exports and sealed
  subtypes wait on the module's scope and its units.

### What stays separate

- **Parsing,** before the loop: it has no dependencies to wait on.
- **Module and top-level order,** after it: they need every unit.
- **Contextual autoescaping,** after order, as it runs modules' top
  levels in run order (open question 5).
- **tmpl and the backends.**

### Compile-time evaluation (C1 to C6)

- **The interpreter borrows a view** (tree, scopes, typing) instead of
  needing a `Settled`. Autoescaping then no longer moves the library's
  state out and back, and the loop can evaluate mid-run.
- **One entry point,** `Settle::value_of(node)`, returns a value or the
  fact to wait on (`Fact::Checked(unit)` for each function it would
  run), with its own fuel, under the same allowlist (C2) and keeping
  results only when immutable (C3). Configs and autoescaping call it;
  so do `doPure` (C6) and, later, Temper-written macros.
- **Lowered code is cached per library,** shared by compile-time uses
  and the run-time interpreter, so a function lowered for autoescaping
  isn't lowered again for `run`.
- **The Rust folders stay** for typing (L3): `known_bool`, `fold_int`,
  and `fold_float` define the syntactic constants typing may read.
  Unifying them with the evaluator would make typing depend on
  evaluation.
- **Stats (C4):** `run-temper --timings` and `temper build --timings`
  print per-phase (later per-kind) times, steps, forced items, and
  evaluations.

### Other simplifications found

- **Linear forcing (S5):** keep waiting items in an ordered set; when
  nothing is ready, every waiting item is stuck, so the earliest is the
  set's first and `can_end`'s chain walk goes (the settle loop's
  internals page already says so).
- **One evaluation-order walker:** flow facts, definite assignment, and
  fields first each walk bodies in evaluation order with their own
  copy of the branch, loop, and `orelse` rules. One walker with three
  small analyses would remove a few hundred lines and the risk of the
  copies disagreeing.
- **Declaration facts in one record:** the eight decorator sets on
  `Settle` (`exports`, `connected`, `sealed`, `json_decorated`, …)
  become one record per declaration, as the design notes ask; a natural
  part of S1, since items need them earlier.
- **Linear scans in hot paths** the internals page lists (builtins
  scope lookup, `passed` scanned on every `declare`, `unwait`'s
  `retain`): fix as they're touched.
- **Speed outside this RFC** (open question 6): a parser pass, profiled
  first (Linux `perf` is approved, not installed), and the library
  cache.

## Speed aspirations

Tom's goal (2026-12-03): a frontend several times faster than today,
without uglier code or much more memory, simplicity first. Estimates
from the phase timings above (Kelpto's four libraries, 393 ms), not
yet profiles:

| Where | Share today | Plausible gain | How |
|---|---|---|---|
| Parsing and loading | ~30% | 2× or better on this share | a focused parser pass (about 8 MB/s today) |
| Typing's extra walks | ~25% | most of it | chunk 2's single walk, with fewer lines as its gate |
| Settling dependencies per importer | ~2× extra work in multi-library builds | ~2× there | the library cache, settling each library once |
| tmpl | ~20% | unknown | not yet studied |
| Editor re-settling | whole library per edit | 10× or more | per-declaration queries (chunks 4 and 5), re-settling only what an edit touches |

So about 2× for one library, 3 to 4× for multi-library builds, and an
order of magnitude for editors, each by replacing or simplifying code
rather than adding layers. Every change reports lines and peak memory;
a speedup that grows code, memory, or complexity much isn't taken.
Profiles (perf or similar) should confirm the hot spots first.

## Compatibility

- L4 is the bar: identical settled trees, diagnostics (as a set),
  tmpl, and generated code for every settle case, golden, functional
  test, and showcase library, except L1, L2, C6's runaway errors, and
  S3's order. Each chunk
  runs `libdiff.py` on the six libraries and must show no output
  change it doesn't name.
- The REPL (`Incremental`), the language server, and the playground
  settle through the same `settle_round`; each chunk keeps their tests
  passing. Per-unit typing makes the REPL's "only what's new" simpler:
  new units are just units.
- Kotlin compatibility: L2 matches Kotlin's common supertype; L1 is
  already the direction of the fun-types RFC (667, F5).

## Risks

- **Missed waits (S1).** Typing today can read anything, since
  expansion is over. In one loop, each read of another unit's
  declarations must wait. Mitigations: one helper for those reads, the
  debug read-after-rewrite check extended to typing's reads, and the
  fuzzer; and typing items in a later phase, so most reads find their
  unit expanded anyway.
- **Redone steps reporting twice.** A unit's walk may stop on a fact
  and run again. Its diagnostics are buffered and committed when the
  step finishes, and its memoized types make the rerun cheap.
- **Diagnostic order churn.** S3 changes many goldens at once; do it
  alone first, so later chunks show no order noise.
- **Forced results.** Today forced types aren't memoized, so a forced
  chain is re-typed on each read; one walk per unit must keep that
  behavior (or publish "unknown" for good, which is a behavior change
  to test against every input).
- **Speed of one loop.** S1 adds a counter per unit and some waits,
  and removes nothing measurable by itself; its gate is "no slower".
- **Scope creep.** The issue pairs this with a general cleanup; keep
  each chunk to its theme, with the cleanup in its own changes.

## Plan: six chunks, plus two beside (2026-12-02)

Chunk 1 (but S3) and the library cache are done; *Current steps*
above supersede the order and sizes here, and
[claude-first-pass-typing.md](claude-first-pass-typing.md) supersedes
chunks 2 and 3.

Each chunk: tests first (golden expectations written in advance),
then code, then `libdiff.py`, the frontend tests, all backends'
goldens, and functional runs where output changes. Times are medians
of seven runs of `run-temper --timings --tmpl` on std, kelpto-md, and
kelpto, back to back with main.

1. **Measure and order** (C4, S3, S5). Add `--timings`; sort
   diagnostics at output; make forcing linear. *Tests:* the timings
   smoke test, the fuzzer's determinism, the type-cycles shape in the
   linear-growth test. *Gate:* goldens change only in diagnostic
   order (one regeneration commit); 4,000 cycle pairs settle in under
   100 ms (now 4.3 s); no input slower.
2. **One typing walk per unit** (S2, still two rounds). `type_unit`
   replaces the check walk, recording, the parent table, and
   `wanted_type`'s climbing; object literals decided in it. *Tests:*
   every types, flow, class-types, and fields-first case unchanged;
   `--untyped` counts no worse. *Gate:* identical output everywhere;
   settle (after parsing) at least 10% faster on kelpto-md and kelpto;
   at least 500 lines removed net from typing.
3. **Wanted types for everyone** (L1, L2). The rules, on top of chunk
   2's walk. *Tests:* those in L1 and L2, built and run on all
   backends. *Gate:* only the named new errors and the new `AnyValue`
   typings differ; libraries' output identical (or each difference
   explained).
4. **Declaration queries** (added 2026-12-02 by the
   [architecture comparison](claude-architecture.md)). A small generic
   memo (key, value, in-progress mark) for declarations' types and
   signatures, asked on demand: replaces `queue_typing`'s type items,
   typing's three cycle guards (`initializing`, `aliases`,
   `solving_for_lists`), and threading `forced` (it becomes the step's
   state). Still two rounds. Rules: S8 for types. *Tests:* the
   type-cycle cases, unchanged.
   *Gate:* identical output; no input more than 3% slower; lines
   removed net.
5. **One loop** (S1, S4, S6; Tom said yes, 2026-12-02).
   `Fact::Expanded(unit)`, units typed as they expand, expansion items
   may ask declaration queries (S7), decorator facts in one record. A
   receiver query for RFC 660's bare words, with L5, lands here or with
   660. *Tests:* the engine runs once; S7's test macros, one waiting on
   a later declaration's type and one asking into a type cycle;
   autoescaping, config, REPL, and language server tests unchanged. *Gate:* identical output; no input
   more than 3% slower; lines removed net reported (the second round,
   `queue_typing`, and `decide_object_literals_left` go).
6. **Compile-time evaluation from the loop** (L3, C1 to C3, C5, C6,
   and S8 for purity and `@imu`). Values, purity, and effectively
   `@imu` types as queries with their cycle answers; the interpreter's
   borrowed view and `value_of`; configs and autoescaping on it
   (autoescaping's state shuffle goes); `doPure` evaluated at compile
   time for macros, its code kept for run time, as Kotlin Temper does.
   *Tests:* L3's `take(find("one"))`; a function never asked for is
   never lowered; autoescaping and config cases unchanged; C5's pure and
   impure functions and classes, and S8's mutually recursive pair; C6's
   `doPure` read by a test macro, its generated code unchanged, and its
   runaway reported at the `doPure`; a runaway constant reported at its
   use with the rest built. *Gate:* identical output but C6's new
   runaway errors.

### Rules by chunk

| Chunk | Rules |
|---|---|
| Every chunk | L4 (its gate) |
| 1. Measure and order | S3, S5, C4 |
| 2. One typing walk | S2 |
| 3. Wanted types | L1, L2 |
| 4. Declaration queries | S8 (types) |
| 5. One loop | S1, S4, S6, S7; L5 here or with RFC 660 |
| 6. Compile-time evaluation | L3, C1, C2, C3, C5, C6, S8 (purity, `@imu`) |

Beside the RFC, each its own themed change, measured the same way:

- **Parser speed:** profile, then fix what shows. *Gate:* parsing
  kelpto-md at least 25% faster, identical trees on the whole test
  corpus.
- **Library cache:** settle each library once and give importers its
  interface (already planned in the internals notes). *Gate:* the
  four-library Kelpto build's frontend time about halved.

Order: 1, 2, 3 give Tom's motivating rules and most of the speed
within the loop; 4 to 6 follow in order, as the architecture comparison
recommends. The two beside can go in parallel with 2 and 3, in other
worktrees. Later, with the language server: recording queries' reads
and stable keys, for incremental re-settling.

## Chunk 1: results (2026-12-03)

Branch `single-settle-loop`, off main `9672d646`. S3 is planned below
and lands later, when the fewest branches that change expected
diagnostics are open.

- **C4:** `temper build|test|run --timings` and `run-temper --timings`
  print each library's phases to stderr when the command ends
  (`temper_frontend::timings`; docs/tools/cli.md, "Timings"). Rows are
  `load`, `set up`, `expand` and `type` (with steps and items forced),
  `between rounds`, `check`, `later checks`, `record types`,
  `assert messages`, `order`, `autoescape`, `tmpl`, `validate`, and per
  backend `interface` and `translate`, then a total.
- **S5:** the engine keeps waiting items in an ordered set and forces
  its first. It no longer walks wait chains, and a forced item stays in
  its fact's waiter list, which publishing skips, instead of being
  removed with a `retain`. Output is identical (all goldens, the settle
  cases, and `libdiff` on the six libraries). `let aN = bN; let bN = aN;`
  ×4,000: round 2 took 4.3 s before and takes 14 ms now; settling, load
  included, takes 86 ms (best of 5). Many items forced on one fact
  (engine alone) were quadratic through the `retain`: 5,000 items took
  0.3 s and 20,000 4.7 s in debug, and now take 27 and 84 ms.
  `settling_time_grows_linearly` (temper-frontend `tests/linear_time.rs`)
  pins both. When robustness-checks merges, its temper-driver
  `building_time_grows_linearly` should sit beside this test. The two
  can't merge into one: the driver test asserts no errors.
- **Other recovery and scaling costs found** (not forcing; filed as
  to-dos):
  - `Scopes::type_symbol` follows `let a = b` alias chains with a list
    of those passed, once per use of a name, so a long chain of value
    lets is checked in about cubic time. A cycle of 200 takes 1 s in the
    check walk, and one of 1,000 takes minutes. An acyclic chain is
    quadratic. This is t1420.
  - Round 1 grows faster than linearly in a module's top-level
    declarations: four times as many, at 8,000 and 32,000, take 6 to 12
    times as long. The likely cause is the passed-lookups scan in
    `declare`, which the internals page lists. This is t1421.
  - Forced types that aren't memoized (the plan's *Risks*) didn't show
    up as a cost here: a forced read returns unknown at once.

### Baselines, the gates for chunk 2

These are medians of 7 runs of a release
`temper build --timings -b js -o OUT` on the chunk 1 branch, with
ranges in brackets, in ms. The machine was shared with another agent's
C++ tests (load about 5), so absolute times run about 1.5 to 2 times
the quiet-machine figures in *Measurements*. Gate on ratios measured
back to back, not on these absolutes.

*Settle* is `set up` through `autoescape`, with parsing left out.
*Walks* is `check` + `later checks` + `record types`, which chunk 2's
`type_unit` replaces.

| Library (as built) | load | expand | type | walks | settle | tmpl + validate | translate js |
|---|---:|---:|---:|---:|---:|---:|---:|
| std (checkout, built alone) | 22 | 5.6 | 16.0 | 31 [27–39] | 55 | 15 | 26 |
| kelpto-core | 20 | 4.4 | 0.7 | 9.5 | 16 | 9 | 15 |
| kelpto-html | 79 | 25 | 3.2 | 66 [46–82] | 103 | 33 | 52 |
| kelpto-md | 120 | 45 | 6.9 | 94 [67–124] | 162 | 60 | 106 |
| kelpto (all four) | 202 | 69 | 24.2 | 179 [133–237] | 296 | 5 | 8 |

Steps are the same on every run: std 8,532 and 188, kelpto-core
12,938 and 273, kelpto-html 47,904 and 1,246, kelpto-md 76,518 and
2,476, and kelpto 115,306 and 3,606, with none forced.

Round 2's fixed cost of about 7 ms (*Measurements*) comes once per
process, in whichever library settles first: std built alone pays 16 ms
for 188 steps, but std after the Kelpto libraries pays 0.4 ms. So
compare `type` only between runs in the same order.

### S3: sorted diagnostics, the plan

**Where.** Sort once, where a settle ends. In `settle()`, after
autoescaping, which adds diagnostics, sort `lib.diagnostics`. For a
growing session (`Incremental`, the REPL), sort only the slice the round
added, from the length it had when the round began, since earlier
inputs' diagnostics are already printed. Config settling goes through
`settle()`, so it is covered. Every writer reads the sorted list:
`print::write_diagnostics`, `write_located_diagnostics`,
`log::write_json_diagnostics`, `Reported::new_diagnostics`, the
language server, and wasm. Nothing else changes. Sorting where the
diagnostics are made would tie the order to the scheduler again, which
S3 is meant to stop.

**Key.** Use a stable sort by `(span.start, span.end)`, so the original
order breaks ties. Spans are offsets into the library's files laid end
to end in the order they were added, so `start` orders by file and
then by position. For the same start, the shorter span is the deeper
node, so it comes first. Two diagnostics at the same span keep the
order they were reported in, which is today's order. A diagnostic with
no position (`Span::default()`) sorts first.

**Tests.** First, a settle case with an expansion error after a type
error in one file. It prints the type error first today and the
expansion error first after the change. Second, the fuzzer's "same
output twice" check, plus a new check that each case's diagnostics
come out sorted.

**Churn.** On main, 24 of the 133 cases that have two or more
diagnostics list them out of position order:

| File | Cases |
|---|---:|
| builtins | 8 |
| types | 6 |
| class-types | 3 |
| classes | 2 |
| autoescape, flow, run | 1 each |
| settle-std (json, namespaces) | 1 each |

Tests that compare whole diagnostic text may change too: library_tests,
the tempest CLI tests that use `assert_eq!` on stderr, LSP, wasm, REPL,
and the Kotlin funtests' expected diagnostics, if they compare in
order.

**Landing, and how other branches catch up.**

1. Commit the sort, with the one case above, on its own.
2. Regenerate expected outputs in a separate commit, made only by
   `UPDATE_SNAPSHOTS=1`, which settle, to_tmpl, and repl tests support:

   ```
   UPDATE_SNAPSHOTS=1 cargo test -p temper-frontend --test settle --test to_tmpl --test repl
   ```

   Check that the diff only moves lines: as sorted multisets of lines,
   each changed case's old and new outputs are equal. A small script in
   compat can check this.
3. A branch merging main afterwards resolves conflicts in `.cases` files
   by taking its own side, then reruns the same `UPDATE_SNAPSHOTS=1`
   command. The order comes from the code, so regenerating gives the
   right result whichever side's lines were kept. Then the same
   moved-lines-only check, run against the branch's own pre-merge
   outputs, shows the merge added no real change.
4. Fix inline expectations outside the snapshot files by hand. They are
   few, and most use `contains`.

**When.** S3 should land when error-custom-kinds, error-option-zero,
named-fun-types, and robustness-checks have merged, or right before the
next of them merges, so that each later branch pays only step 3.

## Library cache: design (2026-12-03)

The "beside" chunk, on branch `single-settle-loop`. Measured on Kelpto
main (ten libraries in one work root, `temper build -b js`): every test
library loads and settles all four Kelpto libraries again, so `load`
alone adds to about 1.3 s of the build's 4.6 s, and the four Kelpto
libraries settle seven times each. Peak RSS is 105 MiB.

**Today.** `temper build` and `temper test` loop over the work root's
libraries. For each, `project::load_library` makes a fresh `Library`
arena, parses its files, and `load_imports` parses every module it
imports, std's and other libraries', into the same arena; `settle`
settles all of it as one; then `to_tmpl` (build) or the interpreter
(test) reads the `Settled`, which is dropped before the next library.
std's own program is a separate settle (`stdlib::program`). Nothing is
shared but the `Sources` reader. `Reported` already prints each
diagnostic once, under the library whose file it's in, by file, span,
and message.

**Why not hand importers an `Arc`'d interface.** A settled library is
not separable from its importers' arena: names resolve to `NodeId`s,
symbols, and scopes of one tree, typing keys on them, and tmpl and the
interpreter follow them into imported modules' bodies. Sharing an
immutable settled library across arenas needs library-qualified ids in
scopes, typing, tmpl, and the interpreter: the right long-term shape
(and the hybrid's "interface is the exported declarations' query
results"), but a rewrite of every consumer, not a cache.

**What instead: one growing arena per build.** The REPL already settles
a library a round at a time (`settle::Incremental`): each round settles
only the modules added since the last, against those settled before,
because the loop's facts are monotonic. A build uses the same machinery
with modules instead of inputs:

1. A `LibraryCache` holds one `Incremental` per process (per `build` or
   `test` call).
2. For each library, in the order found, its own files that aren't
   loaded yet are added, then `load_imports` adds only modules not yet
   loaded, and one round settles what's new. Std's modules and other
   libraries' are parsed and settled once, in the round of the first
   library that needs them.
3. The library's view is its own modules and what they import,
   transitively, in the order today's `run_order` gives (a depth-first
   walk from its own modules in file order), lent as a `Settled`, as
   `Incremental::view` lends one to the REPL's interpreter. `to_tmpl`,
   the interpreter, and `Reported` read only that.
4. tmpl finds the library's own root by its name, not by the arena's
   first file.

**What's mutated after settling.** Checked each stage: `to_tmpl`,
`interface`, translation, `Reported`, and the interpreter take
`&Settled`; `test_library` only clears imported modules' `tests` in its
own copy of the module list. Inside a settle, autoescaping rewrites
nodes and `sort_top_levels` reorders a module's top levels: both stay
in the round, applied only to its new modules (a module's plans depend
only on modules before it in run order, which is why today's
per-importer copies agree). The REPL, the language server, wasm, and
`run` keep their own arenas and don't change.

**Not shared** (settled alone, as today): core and std when they are
the library being built (they set `core_root`/`std_dir`, which change
how std paths resolve), and a library whose module was loaded earlier
with a different file set than its own (an ignore file can leave a file
out of the library but not out of an import). Both are rare; they cost
time, never correctness.

**Key** (what a future watch compares; not stored now). A session's
settling depends on the work root's library list, std's and core's
roots, and the test server port: those are fixed per process, so one
session per build. Within it, a library's result depends on its config,
its files' text, and its dependencies' results; so its key is (name,
root, config hash, file hashes, dependency keys).

**Lifetime and memory.** Per process; dropped when the command ends.
The arena holds each module once: for Kelpto, about as much as today's
biggest single library (a test library holds all four Kelpto libraries
and std) plus the other test libraries' own modules. Parse trees are
kept as today (`File::parsed`, which diagnostics and source text read).
Peak RSS is measured below; a work root of many unrelated big libraries
could grow toward their sum, where today it's their maximum.

**Invalidation for a future `watch`.** The arena is append-only, so a
library can't be dropped from it alone. With rounds in dependency
order, a watch could rewind to a checkpoint before the first changed
library's round and settle that round and every later one again, or,
first, simply start a new session on any change (each library still
settled once per rebuild). The per-library key above says which
libraries changed; nothing in the cache prevents either.

### Library cache: results (2026-12-03)

Built as designed (`temper_frontend::library_cache`). Two things were
needed beyond the design above:

- **Configs aren't part of an imported root module.** `load_imports`
  loaded a library root's `config.temper.md` into its root module, so
  an importer saw the config's exports (`import("../a")` gave `name`),
  while the library itself didn't. Kotlin and `find_libraries` treat a
  config as a module of its own, so imports now skip it too. Without
  this, no library with files in its root could be shared.
- **Freeing finished rounds.** A one-shot settle drops its engine; a
  growing session kept every item and parse tree, which put Kelpto's
  peak at 155 MiB. A round that finishes now frees its items, and the
  cache keeps only each file's text, not its tokens and parse tree.

Medians of 3 to 5 runs, release `temper build --timings -b js`, back to
back with main; *frontend* is `load` through `autoescape`, summed over
libraries (std's own program included).

| Build | steps | frontend (ms) | process CPU (s) | peak RSS (MiB) |
|---|---:|---:|---:|---:|
| Kelpto, four libraries, before | 269,204 | 713 | 2.03 | 59 |
| Kelpto, four libraries, after | 127,825 | 358 | 1.70 | 50 |
| Kelpto main, ten libraries, before | 962,530 | 2,235 | 3.68 | 103 |
| Kelpto main, ten libraries, after | 327,044 | 685 | 2.17 | 101 |

The gate (the four-library frontend about halved) holds. The other
five showcase libraries have one library each that imports nothing
local, so the same steps and time; peak RSS moves by -2.4 to +2.5 MiB
(the session's tables live until translation). `libdiff` on all six:
identical. Code: `library_cache.rs` 185 lines (a third of them docs),
plus about 280 lines added and 60 removed elsewhere in `src`.

### Library cache: one path (2026-12-03)

Every library now goes through the cache, and so does std's own
program. Nothing settles alone with `settle(load_library(…))` any more,
except the language server.

- **std's program** (`stdlib::program_in`) is a round of the shared
  session (`LibraryCache::with_std`). Its view is std's six modules,
  in the order the old standalone settle gave, so the program is the
  same: `std_program_shares_the_cache` checks this, and so do the
  goldens. `stdlib::program` is that round in a fresh cache.
- **Core or std as the library built, and a library an ignore file
  splits**, each take a session of their own, keyed by the library's
  root, but through the same rounds. They can't share: core and std set
  `core_root`/`std_dir`, which changes how every std import in the
  arena resolves, and an import loads a whole directory, so a split
  module would be a different module under the same directory. Each
  gets the output it had alone (`core_and_std_settle_as_alone`,
  `ignored_files_settle_as_alone`).
- **`run`** settles its library through a fresh cache.
- **`build` drops the cache** once std's program is made, since
  translating needs only the programs.
- **Not moved:** the language server reads each file's comments, which
  the cache drops, and only gains from a cache that lives across
  edits, which needs the `watch` invalidation above. The playground
  compiles one input against std and would gain only the same way.

Medians of 3 to 5 runs, back to back with the cache commit, release
`temper build --timings -b js`, on a busy machine. Every build takes
703 fewer steps: std's `testing` module, which the libraries had
already settled, no longer settles again. Frontend time moved within
noise. Peak RSS:

| Build | before (MiB) | after (MiB) |
|---|---:|---:|
| Kelpto main, ten libraries | 101.5 | 101.3 |
| Argmas | 32.2 | 27.0 |
| Chromarite | 19.6 | 19.8 |
| Hrefine | 65.9 | 65.7 |
| Ordable | 19.7 | 19.6 |
| Wherewith | 41.5 | 34.8 |

Kelpto's peak comes while settling its test libraries, so dropping the
cache before translation doesn't lower it. `libdiff` on all six shows
only `.temper-manifest` changed, as for the cache. Code in `src`: 125
lines added and 106 removed. The dead `test_library`, `stdlib::library`,
and `program_of` are gone. Three new tests were added.
