# Single settle loop: which architecture

By Claude Code (Claude Opus 5.5), 2026-12-02, for
[#675](https://github.com/temperlang/temper/issues/675). Compares three
ways to organize the frontend, and a hybrid, against what Tom wants from
it, with a prototype measurement. Read against Temper main at
`9672d646`. Builds on the [distilled spec](claude-distilled-spec.md) and
the [plan](claude-plan.md). Suggestions only; nothing here is decided.
Rechecked against main `12cf4206a` (2026-12-29): the comparison and
recommendation stand; what has landed since is in the
[plan's status](claude-plan.md#status-on-main-2026-12-29).

## Short answer

Keep the scheduler, and make the facts queries: **one worklist loop for
expansion, with declaration facts as memoized, on-demand queries that
can suspend on a fact.** Typing on main already works this way
(`decl_type` and `expr_type` memoize and return `Err(Fact)` to wait), so
this extends a shape that's proven, rather than adopting a new one.
Queries are keyed per declaration and per unit, never per expression.
A prototype of that table costs at most about 3% of time and 2.5% of
peak memory on Kelpto, and identical output; per-expression keys cost
up to 12% and 15%.

## What's wanted

From Tom's answers (2026-12-02), [RFC 660](../../660-what-is-this/README.md),
and the house rules:

1. **Macros that wait on types,** including Temper-written ones later.
2. **660's bare words:** in a block with an implicit `this`, a bare word
   resolves against the receiver's members, so name resolution needs
   the receiver's type, which comes from the block's place (a callee's
   signature, maybe solved generics).
3. **Compile-time evaluation** of compile-time-safe code once it's
   settled, its values available to macros and later settling (as
   Kotlin Temper's `doPure` makes its value available while keeping its
   code for run time), with inferred purity and effectively `@imu`
   types.
4. **Keep on trucking:** partial information still gives every error
   it can, and code past errors.
5. **Determinism** of diagnostics and output.
6. **Editors:** incremental re-settling in the language server, and a
   per-library cache.
7. **Speed, low peak memory, simplicity** (lines and concepts), and
   **robustness:** no hangs, cycles reported, step budgets.

## The candidates

### 1. Staged rounds (today's Rust frontend, and Kotlin Temper)

**Today's Rust:** one scheduler run for expansion, one for typing, and
about eleven whole-tree walks between and after
([plan, "Today, step by step"](claude-plan.md#today-step-by-step)).
**Kotlin Temper:** each module advances through fixed stages (Lex,
Parse, Import, DisAmbiguate, SyntaxMacro, Define, Type, FunctionMacro,
Export, Query, GenerateCode), and eight of them partially interpret the
whole module again (`interpretiveDanceStage`); a module waits for its
imports to reach Export.

Ordering limits, concretely:

- A macro gets types only if it runs in a stage after typing (Kotlin's
  FunctionMacro); in the Rust frontend, only the object literal, and
  only in round 2. A round-1 macro can't wait on a type at all.
- A macro that needs a type and also declares names other code reads
  fits no stage: its readers resolved names stages earlier.
- 660 needs typing inside resolution, which is a stage cycle.
- Compile-time evaluation needs a whole settled library (`Settled` in
  Rust, a finished stage in Kotlin), so its values can't feed settling.
- Rerunning whole-module passes is Kotlin's slowness; the Rust rounds
  are fast but every new need becomes another walk.

Strengths: easy to reason about, dump, and diff per stage; whole-tree
passes are cache-friendly with no bookkeeping.

### 2. One worklist loop (the plan's S1)

Every piece of work is an item waiting on at most one fact
(`engine.rs`); typing items are queued as soon as a unit expands.
Deterministic by construction (items ordered by phase, position,
creation; the earliest stuck item forced), budgeted, and ~0.35 µs per
step. It handles macros waiting on types (an item waits on
`Fact::Type`).

Its weak spot is that **facts must be pushed:** someone has to queue an
item that will publish each fact before anyone asks (today
`queue_typing` walks the tree to do so). That's awkward for facts whose
set isn't known up front: a lambda's receiver type for 660, a
function's purity, a type's `@imu`-ness, a constant's value. Each would
need its own item kind, queued speculatively for every candidate.

### 3. Demand-driven queries (rustc and salsa style)

Every fact is a memoized function of its key (`type_of(decl)`,
`receiver_of(lambda)`, `value_of(decl)`, `is_pure(fn)`), computed when
first asked, with the read edges recorded so an edit re-verifies only
what depends on it. Cycles are found by an in-progress mark.

- **Fits 2 and 3 best:** a bare word just asks `receiver_of(lambda)`; a
  macro asks `value_of(decl)`; purity asks `is_pure(callee)` for each
  call. Nothing is queued speculatively.
- **Doesn't fit Temper's expansion.** Queries must be pure functions of
  their inputs, but macros rewrite the tree in place, declare names,
  and change what scopes hold. Salsa-style expansion means immutable
  trees with a copy per expansion (as rustc's lowering makes new trees),
  costing memory and a large rewrite.
- **Order and errors:** queries run in demand order, so diagnostics
  must be collected per query and sorted (S3 does that anyway), and
  keep-on-trucking needs a rule for a cycle's members. The deterministic
  "force the earliest stuck item" has no direct equivalent.
- **Overhead** is the classic risk: a hash lookup and an edge per read.
  Measured below.
- A library such as salsa would be a new dependency, needing approval,
  and would own the cycle and revision policy.

### 4. Hybrid: the loop for expansion, queries for facts (recommended)

- **Expansion stays items in the loop,** rewriting in place under
  today's rules (outside in, no early publishing, facts only added).
- **Declaration facts become queries:** `type_of(decl)`,
  `signature_of(fn)`, `receiver_of(lambda)`, `value_of(decl)`,
  `is_pure(fn)`, `is_imu(type)`. Each is memoized in a dense table per
  key kind. A query that reads code not yet expanded returns
  `Err(Fact::Expanded(unit))`, and the asking item waits, as typing's
  functions return `Err(Fact::Type)` today.
- **A unit's check is the one item per unit** (the plan's S2 walk), run
  once the unit has expanded. Expression types stay a dense per-node
  vector filled by that walk (4 bytes a node), not queries.
- **Cycles:** one in-progress mark per query replaces typing's three
  hand-made guards (`initializing`, `aliases`, `solving_for_lists`). Each
  query kind states its cycle answer: types are unknown with an error at
  the earliest member; purity and `@imu` are assumed true within the
  cycle (a recursive function is pure if its body is, given itself),
  which is the usual fixed point for such properties.
- **Forcing stays the engine's:** when nothing is ready, the earliest
  stuck item runs forced, and queries it asks answer "unknown" rather
  than wait, as today. Forcing becomes the current step's state rather
  than a `forced: bool` threaded through 68 functions.
- **Edges later:** recording which queries each query read is what
  incremental re-settling needs. It's cheap (below), so it can be added
  with the language server work; nothing before needs it.

## Judged

| Need | Staged | One loop | Queries | Hybrid |
|---|---|---|---|---|
| Macros waiting on types | Only in a later stage | Yes | Yes | Yes |
| 660's bare words | Stage cycle | A new item kind per lambda | `receiver_of` | `receiver_of` |
| Comptime values, purity, `@imu` | After settling only | Speculative items | Natural | Natural |
| Keep on trucking | Per stage | Forcing, earliest first | Needs a cycle policy | Forcing plus per-kind cycle answers |
| Determinism | Yes | Yes | Needs sorting | Yes (sorted output, S3) |
| LSP incremental | Rerun all | Rerun all | Built in | Edges per declaration and unit, added later |
| Library cache | Orthogonal | Orthogonal | Orthogonal | Orthogonal |
| Speed | Fast, but rewalks | Fast | Lookup per read | Lookup per declaration read |
| Peak memory | Low | Low | Copies trees | About +2.5% |
| Simplicity | Simple, rigid | One mechanism | Two models clash with in-place macros | Two small mechanisms, ad hoc guards gone |
| Robustness | Bounded passes | Step budget, forcing | Cycle marks | Both, plus a query depth cap |

The library cache is the same for all four: settle a library once and
give importers its interface. It's the biggest speed lever for
multi-library builds, and in the hybrid its interface is just the
exported declarations' query results.

## Prototype measurement

A throwaway build of main's `run-temper` with a salsa-style memo table
beside typing: one slot per key, holding the value, revision stamps, an
in-progress mark, and the edges to the queries it read, with a hash
index from key to slot. Keys at two granularities:

- **Declaration level:** a query per declaration's type (wrapping
  `decl_type` and `infer_decl`), per unit's check (each top-level
  statement and function), and per declaration's constant value
  (folding with `fold_int`, keeping the value).
- **Expression level:** all that, plus a query per expression's type
  (wrapping `expr_type`).

Output (tree, tmpl, diagnostics) was byte-identical to main in every
mode. Eleven interleaved runs each, whole process (parse, settle, and
tmpl for Kelpto), medians with min to max, peak RSS from `wait4`:

| Input | main | Declaration level | Expression level |
|---|---:|---:|---:|
| std (tree), ms | 51.6 (48.9–53.1) | 52.3 (49.5–60.5) | 51.8 (50.3–63.5) |
| std, peak MB | 13.0 | 13.2 | 13.4 |
| kelpto-md (tmpl), ms | 216 (206–225) | 223 (206–229) | 241 (230–267) |
| kelpto-md, peak MB | 39.4 | 40.8 | 45.5 |
| kelpto (all four, tmpl), ms | 349 (337–373) | 356 (349–378) | 381 (362–406) |
| kelpto, peak MB | 59.5 | 61.1 | 67.6 |

Table sizes on all of Kelpto: 15k slots (5.6k declarations, 2.8k units,
6.7k constants, of which 516 folded), 35k reads, 27k edges, 1.4 MB at
declaration level; 91k slots, 160k edges, 9.1 MB at expression level.
Re-verifying every memo after an edit that changed nothing took 0.23 ms
at declaration level, 1.9 ms at expression level. None of these inputs
reached a query cycle.

So: **declaration-level queries are affordable** (time within noise to
+3%, about 1.5 MB), and **expression-level ones aren't worth it** (+7 to
12% of the whole build, 15 to 20% of settling, +15% memory). The
measurement covers memo overhead only; it doesn't cost the real
incremental work: keys stable across edits (node ids change when a file
is reparsed, so keys need a module and declaration path, as
rust-analyzer's item ids are) and re-expanding a changed unit.

## Risks

- **Two mechanisms.** Items and queries must agree on waiting: a query
  may only wait on facts the engine knows a producer for, or forcing
  can't find it. One helper for "read another unit's declaration"
  (already the plan's S6 mitigation) keeps that in one place.
- **Recursion depth.** A query chain runs on the Rust stack inside one
  step, so a long dependency chain could overflow it. A depth cap that
  turns into a wait on the deepest query (resumed as its own item)
  bounds it, and the step budget still counts items.
- **Cycle answers per kind** are a design decision each time: a wrong
  one (assuming a cycle's members pure when one isn't) gives macros a
  value run time wouldn't. Purity's optimistic answer is sound only
  if every member's own body is checked under it; tests should pin it.
- **Values and "facts are only added".** Values live in `value_of`'s
  memo, not in the tree: `doPure`'s code stays (C6), so nothing other
  items read is rewritten. Typing never reads values (L3), so only
  macros asking `value_of` see them. Any folding into output (C3, open question 4)
  can happen after the loop.
- **Diagnostic order** relies on S3's sort; any diagnostic emitted
  outside the collected set (a panic path, a debug print) would leak
  scheduling order.

## How it maps onto the plan

The plan's chunks 1 to 3 stand as they are. Its old chunk 4 (one
loop) splits in three, and [the plan](claude-plan.md#plan-six-chunks-plus-two-beside)
now lists them so:

1. **Measure and order** (C4, S3, S5): unchanged.
2. **One typing walk per unit** (S2): unchanged; the walk is the unit's
   check item.
3. **Wanted types for everyone** (L1, L2): unchanged.
4. **Declaration queries** (new; S8 for types): a small generic memo (key, value,
   in-progress mark) for `type_of` and `signature_of`, replacing
   `queue_typing`'s type items, the three cycle guards, and `forced`
   threading. Still two rounds. *Gate:* identical output, no input more
   than 3% slower, net lines removed.
5. **One loop** (S1, S4, S6, S7): `Fact::Expanded(unit)`,
   units typed as they expand, expansion items may ask queries;
   `receiver_of` for 660 (and L5) lands here or with 660. *Gate:* identical output, no input more
   than 3% slower.
6. **Compile-time evaluation from the loop** (L3, C1 to C3, C5, C6, S8
   for purity and `@imu`): `value_of`, `is_pure`, and `is_imu` as
   queries with their cycle answers, the interpreter's borrowed view,
   configs and autoescaping on it. *Gate:* autoescaping and config
   cases unchanged; `doPure` evaluated at compile time for macros, its
   code kept for run time, as Kotlin Temper does.

Beside, as before: the parser speed pass and the library cache. Later,
with the language server: query edges and stable keys for incremental
re-settling.

## Open questions for Tom

1. **The hybrid** rather than a full query system (or the salsa crate)?
2. **Edges now or later?** They cost about 1.5 MB and up to 3% on
   Kelpto. Recommendation: later, with incremental re-settling, since
   nothing reads them before.
3. **Purity and `@imu` cycles assumed true** within the cycle?
4. **Automatic evaluation:** evaluate any call of an inferred-pure
   function with constant arguments, or only where asked (`doPure`, a
   macro, a config)? Recommendation: only where asked, at first. Folding
   any value into generated code (even `doPure`'s, which Kotlin Temper
   keeps as run-time code) is a separate opt-in: it changes generated
   code and can inline big values.
5. **660 under partial information:** when a receiver's type can't be
   known (an error elsewhere), bare words in the block resolve lexically
   only, with no extra error? Recommendation: yes, as "nothing more is
   reported" in L1.
