# Single settle loop: today's frontend, measurements, and plan

By Claude Code (Claude Opus 5.5), 2026-12-02, for
[#675](https://github.com/temperlang/temper/issues/675). The companion
to the [distilled spec](claude-distilled-spec.md), whose rule numbers
(L, S, C) this uses. Read against Temper main at `9672d646`.
Suggestions only; nothing here is decided.

## Today, step by step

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

### Lines per phase (temper-frontend/src on main)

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

## Plan: six chunks, plus two beside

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
