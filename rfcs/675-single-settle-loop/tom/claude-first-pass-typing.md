# Single settle loop: typing in the first pass

By Claude Code (Claude Opus 5.5), 2026-12-30, for
[#675](https://github.com/temperlang/temper/issues/675). The detailed
plan for Tom's approach (2026-12-30): add typing to the first pass
without touching the second, and remove the second once the first
types everything. Rule numbers are the
[distilled spec](claude-distilled-spec.md)'s; read against main
`12cf4206a`. This replaces the [plan](claude-plan.md)'s chunks 2 and 3
and much of 5 ("Current steps" 2 to 5 there).

## The idea in one paragraph

Today round 1 (the scheduler's phases 0 and 1: reading blocks,
visiting expressions, inheriting) expands everything, the walks between
rounds run, and round 2 plus `check_types` type and check everything.
Instead, round 1 learns when each *unit* (a top-level statement, with
all that's nested in it) has finished expanding, and then types that
unit in a new item, into tables of its own. Round 2 and the checks run
as today and stay the only source of output, but where the first pass
recorded something, they compare instead of trusting it alone: any
disagreement fails tests. What the first pass can't type yet it
*defers*, and a counter says how much that is. Coverage grows PR by PR
until nothing is deferred; then the first pass's results become the
output, and the second pass is deleted.

## Terms

- **First pass:** per-unit typing items in round 1 (phase `TYPES`,
  which today only round 2 uses), with their own `Typing`.
- **Second pass:** today's `queue_typing`, round 2 (`Work::Type`,
  `Work::ObjectLiteral`), `check_types` (check walk, fields first,
  definite assignment, exports, members, `type_all_exprs`), and
  `type_new_nodes` for autoescaping.
- **Unit:** what `head()` visits as a statement of a module's block.
  A class is one unit with its members; finer units can come later, if
  macros that wait on members (S7) need them.
- **Deferred:** a node the first pass left for the second, with a
  reason. **Stale:** a unit the tree changed in after the first pass
  typed it (dead branches, object literals, autoescaping), so its
  first-pass results aren't compared.

## How it works

### Knowing a unit has expanded

Each work item gets its unit, from the item that queued it (`head()`
starts a new one). A unit counts its unfinished items; when the count
reaches zero, the engine publishes `Fact::Expanded(unit)` and the
unit's first-pass item is queued. Forced items finish too, so every
unit expands unless the step budget runs out (then its first pass is
never queued, counted as a reason, after the out-of-steps error).
Units are found by position (`unit_at(pos)`: a binary search over the
module's top-level spans), so a later rewrite, or a read of another
declaration, can find its unit without a table per node.

### What the first pass does with a unit

In its own step, with `Settle::first` (a second `Typing`, sharing the
type interner) swapped in for `Settle::typing`:

1. Notes parents under the unit (`note_parents_under`, which exists
   for autoescaping), so today's `wanted_type` works unchanged until
   wants are passed down (stage 8).
2. Finds the unit's flow facts (`flow` on the unit; narrowing reads
   only `let`s and parameters, so a unit's facts are its own).
3. Types the unit's inferred declarations, in source order, then
   every expression the way `type_all_exprs` does (`Exprs::under`,
   `known_type`, `resolve_call`), and from stage 3 on, checks each node
   in the same post-order walk.

Nothing it does reaches the second pass: types go to `first`'s
tables, diagnostics to a buffer, and until stage 6 a debug assertion
checks that no first-pass step rewrites the tree.

### Waiting and deferring

Typing code returns `Err(Fact)` where it would wait today. The
first-pass item maps those, in one place in its step, not in typing's
shared code:

| Typing asks for | First pass |
|---|---|
| A declaration in a unit not yet expanded | waits on `Fact::Expanded(unit)` |
| A written type of a declaration in such a unit | waits on `Fact::Signature(d)` (see [Needs](#needs-typing-facts-during-round-1)) |
| `Fact::Type(d)`, an inferred type not known | waits on `Fact::Typed(unit_at(d))`, that unit's first pass |
| `Fact::Typed` of a unit that deferred `d` | defers (reason: *depends on deferred*) |
| `Fact::ObjectLiteral(n)` | defers until stage 4 |
| anything, when the item is forced | defers (reason: *cycle or stuck*) |

The first case needs one guard, `decl_ready(decl)`, where typing reads
another declaration: `decl_type`, type names through `eval_type` and
alias ends (`Scopes::type_symbol`, which must not cache an end found
through an unexpanded unit), and member and signature reads. In the
second pass it always answers yes. It's S6's helper, which one loop
needs anyway. The debug read-after-rewrite check (`reads`, `rewrites`,
`check_reads`) is extended to the first pass's declaration reads, so a
read the guard misses fails in debug builds, not silently.

A deferred node takes its ancestors with it (their typing returns the
same `Err`), so deferral is per subtree. Each deferral records the node
and its reason; nothing else happens, and the second pass types it as
today. The step itself never fails, and other units go on (S4).

### The agreement check

Where the second pass records a result, it compares it with the first
pass's, if the first pass has one for a unit that isn't stale:

- **Types:** in `type_all_exprs`, `known_type(node)` against
  `first.exprs`; declarations' types against `first.decls`; the class
  member loop's types and generic signatures too.
- **Resolutions and side tables:** `resolved`, `type_args`,
  `trailing_blocks`, `unreachable`, `spread_copies`, `extension_calls`,
  `identity_eqs` (stage 2).
- **Object literals:** the class each one is decided to (stage 4).
- **Diagnostics:** per unit, as multisets of (level, span, message),
  since order differs until S3 lands (stage 5).

The second pass never reads the first pass's tables: it computes as
today and checks. A disagreement is collected with its span and both
answers, and at the end of `settle` they're all reported at once:

- **Debug builds** (every `cargo test`: settle cases, to_tmpl, repl,
  library tests, the testkit's goldens, the fuzzer, and funtests run
  in-process): a panic listing every disagreement. The first pass is
  always on in debug builds.
- **Release builds:** off unless `TEMPER_CHECK_FIRST_PASS=1`; then
  each disagreement is an error diagnostic ("compiler bug: typing's
  passes disagree at …"), so a library sweep lists them all. No
  warnings, ever.

So release output and speed are today's until stage 6, and every test
runs both passes.

### Measuring deferral

`--timings` (C4) gets a `first pass` row: units, nodes typed, deferred,
stale, and disagreements, with deferrals broken out by reason.
`run-temper --deferred` lists each deferred node (as `--untyped` lists
untyped ones). A script in claude-work runs it, with
`TEMPER_CHECK_FIRST_PASS=1`, over the testkit programs, the settle
cases, the Kotlin funtests' cases, std, the showcase libraries, and
Rootling and Celvet, and prints one table of counts by reason and
corpus. Every PR's description carries that table, before and after;
switching over (stage 6) needs every count at zero.

## Needs: typing facts during round 1

Tom approved (2026-12-30) working out which facts the first pass
needs, and when it may type something. Checked against main
`12cf4206a`.

### Typing before expansion has finished

Yes, in part. The real unit isn't "an item whose expansion is done"
but a *final* subtree: one no later step will rewrite, whose own needs
(the declarations it reads, the type its place wants) are known.
Statement units, typed once `Fact::Expanded(unit)` holds, are a
coarse, safe start, since nothing between rounds rewrites a unit but
the cases below.

What rewrites nodes after or around expansion, on main:

- **The unit's own expansion**: macros, `class` and `new` lowering,
  imports, `@json`, regexes, test macros, static extensions. Counted
  by the unit's items. `Inherit` (in `classes.rs`) adds an inherited
  `@auto("==")` member to a subclass once its supertypes'
  `ClassScope`s hold, so a class isn't final until it has inherited.
- **Dead branches** (`drop_dead_branches`,
  `fold_undeclared_null_checks`): an `if` on a constant `let` whose
  dead branch has an error becomes its live branch, and a null check
  of an undeclared name folds. The `let` may be in another unit, so
  such a unit is final only once that `let`'s unit has expanded.
- **Typing's own rewrites**: object literals become constructor
  calls (`object_literals.rs`), `@overload` calls get the chosen
  method's key (`overloads.rs`, which then unsets the callee's and
  list arguments' recorded types and types them again), instance
  extension calls become plain calls (`instance_extensions.rs`), and
  `new T()` of a type parameter becomes an error (`builtin_uses.rs`).
  Each rewrites only the call being typed, so it doesn't end
  finality; until stage 6 the first pass records the decision instead
  and types the node as it would become. The first pass decides an
  overload before recording the callee's type, so nothing is typed
  twice.
- **After typing**: `settle_assert_messages` turns an `assert`
  message into its plain form when a part has no `toString()` (still
  a `String`), `sort_top_levels` reorders a module's top levels (no
  type changes), and autoescaping adds nodes, typed by
  `type_new_nodes`. None of these changes a typed node's type.

So a subtree is final when its items are done, it isn't under a
dead-branch `if` still waiting on its constant, and the type its place
wants is fixed. Until stage 8 passes wants down, a want comes from
climbing parents, so a finer unit must be one whose want doesn't
depend on unfinished parents: a function body (its want is the
written return type) or a class member. That's the spec's finer unit,
and it's where finer units should stop.

### Signatures as separate needs

Typing another declaration usually needs its written types, not its
body. So a declaration gets one more fact, separate from `Typed`:

- **`Fact::Signature(decl)`**: a function's parameter and return
  types, type parameters and bounds, and `throws`, as written; a
  `let`'s written type; a type alias's end. For a class, its *shape*:
  type parameters, supertypes, members with their kinds, visibility,
  and written types, inherited members (today's `ClassScope`), and
  its marks (`@fun`, `@sealed`, `@connected`, `@overload`,
  `@extension`, `@json`, `@imu`). Published once the names in those
  written types resolve; an unwritten type in it stays unknown, as
  today.
- **`Fact::Typed(decl)`**: a declaration's inferred type, today's
  `Fact::Type`. Only an unannotated `let` or field with a value that
  isn't a function has one.

Cases, from typing's code on main:

- **A call of a function with a written signature**: `Signature`
  only, so calls between units don't wait on bodies.
- **Inferred return types**: main has none for named functions. A
  function without a return type has an unknown result
  (`fn_signature`), so its calls need only its `Signature`. A
  literal's result comes from its place's want (`literal_type`), and
  `doPure { … }`'s from its body, both in the same unit. If return
  inference ever comes, it's a `Typed` need on the body.
- **An unannotated `let`** (`let x = f(1)`): readers need `Typed(x)`,
  which needs `Signature(f)`. A field the same way (`wait_for_field`),
  per declaration, not per class, so a member access waits on one
  field, not the class's bodies.
- **Locals typed from later assignments** (`initializers.rs`) and an
  untyped literal parameter typed from its call's callee
  (`untyped_param_type`): needs inside the unit, plus the callee's
  `Signature`.
- **Member access**: the receiver's class `Signature` (shape), plus
  `Typed` for an inferred field.
- **Overloads and instance extensions**: every candidate's
  `Signature`, so the receiver's shape (inherited members included)
  and every `@extension` visible there: the scope's declarations all
  known (`ScopeComplete`) and each extension's `Signature`.
- **Object literals**: the target class's shape (constructor and
  properties) and its inferred fields' `Typed`; a spread's class also
  needs the spread value's type.
- **Generic calls** (`solve_call`): the callee's `Signature` and the
  arguments' types, in the unit. Wants passed into arguments are
  stage 8.
- **Type names**: the named class's or interface's `Signature`, and
  an alias's end (`type_symbol`, `alias_type`). Alias cycles already
  name no type.
- **Exports** (`exports.rs`): per module, every exported
  declaration's `Signature`, and `Typed` for an inferred one.
- **Inferred cycles** (`let a = b; let b = a`, or between fields):
  no annotation to break them. Today the forced item leaves the type
  it entered unknown, and the rest follow from it, so with branches
  (`let a = if (c) { b } else { 1 }`) the answer can depend on where
  the cycle was entered. The first pass gives every declaration in
  the cycle unknown, whichever is entered first.
- **Macros that inspect types** (S7, none on main): the reverse
  direction, expansion waiting on typing. Fine while each node's
  needs are acyclic; a macro needing the type of something its own
  expansion makes is a cycle (S8).

### Principles

- Needs are facts, only ever added (S6). A fact, once published, is
  never retracted; typing that would change one (overloads' retyping
  today) decides first and records once.
- Written types beat inferred ones: a written signature is a fact as
  soon as its names resolve, and never waits on a body.
- Few fact kinds: `Expanded` (a unit or a final subtree), `Signature`
  (a declaration, a class's shape), and `Typed` (an expression or a
  declaration). Scope facts (`ScopeComplete`, `ClassScope`) stay as
  they are, as expansion's.
- A cycle in needs is an error or a fixed fallback (unknown for the
  whole cycle), never something that depends on order (S8).
- Let the deferral counter drive finer needs: start coarse, count
  where the first pass waits and on which fact, and split a fact only
  where the counts show it matters.

### What this changes in the plan

- **Stage 2** adds `Fact::Signature(decl)` as the first need apart
  from `Expanded`. To start, it's published when the declaration's
  unit has expanded (no new bookkeeping), so it changes what the first
  pass asks for, not yet when it gets it. Reads of written types
  (`decl_type` with a type, `eval_type`, `fn_signature`, member
  types, candidates' signatures) ask for `Signature`; inferred types
  ask for `Typed`. Publishing it earlier, when a declaration's head
  (name, decorators, written types) has expanded, waits for counts
  that show units waiting on bodies, and for S7's macros, which need
  it.
- **The wait table** gets a row: a written type of a declaration in
  an unexpanded unit waits on `Fact::Signature(decl)`.
- **The deferral counter** also counts waits, by fact kind
  (`Expanded`, `Signature`, `Typed`), and deferrals for inferred
  cycles get their own reason.
- **Stage 5's forced cycles**: unknown for every declaration in the
  cycle, not just where it was entered.
- **Cost**: one fact per declaration with a written type, a set
  entry each; publishing at expansion adds no items. Finer publishing
  later costs a head count per declaration.
- **Open questions**: "Units" is now easier to answer: with
  `Signature` needs, statement units can stay coarse longer, and
  finer units should stop at function bodies and class members.

**Cycle errors.** S8 says an inferred cycle is an error asking for an
annotation, but today it's silent (unknown type; a top-level cycle
only gets definite assignment's "not initialized"), and L4 says
nothing else changes. Give the whole cycle unknown now, with no new
error, and add the error later as its own change (recommended)?

**Overloads' retyping.** Deciding an `@overload` before recording
the callee's type removes today's unset-and-retype. If the second
pass's answer differs for some call, that's a bug in one or the
other; fix the second pass too, or only note it until stage 7
removes it (recommended: note only, unless it changes output)?

**Signature's publish point.** Start with it published at the unit's
expansion (recommended: no new bookkeeping, and the counter shows
whether earlier is worth it), or publish at the head's expansion from
stage 2?

## Stages

Each is one PR, themed, with tests first. Every PR's gate includes L4:
release output identical (`libdiff.py` on the six libraries, every
backend's goldens), and output identical with the check on and off.
Sizes: S under 300 lines changed, M under 1,000, L more.

1. **Units** (S). `Fact::Expanded(unit)`, the per-unit counts,
   `unit_at`, and the `--timings` count of units. *Files:*
   `settle.rs` (`add`, `run`, `head`, `read_block`), a new
   `settle/units.rs`, `settle/incremental.rs` (a round's units only).
   *Tests first:* a unit test on `settle` that each top-level
   statement's unit expands exactly once, before round 2, including
   statements a macro or destructuring splices in, `@json` siblings, a
   forced lookup, and a REPL session's later inputs. *Second pass:*
   unchanged. Can land before checked-results.
2. **The first pass types and resolves** (M). `Work::FirstPass`,
   `Settle::first` and the swap, `decl_ready`, `Fact::Signature`
   (published at its unit's expansion, to start), the fact mapping, the
   deferral records, the agreement check for types, declarations,
   resolutions, and the side tables, the counters, `--deferred`, and
   the environment variable. *Files:* `settle.rs` (`Work`, `Fact`,
   `run`), new `typing/first_pass.rs` and `typing/agreement.rs`,
   `typing.rs` (`decl_type`, `eval_type`), `scope.rs`
   (`type_symbol`), `typing/exprs.rs` (`type_all_exprs` compares),
   `bin/run-temper.rs`. *Tests first:* a test-only hook that changes
   one first-pass type and must make the check fail (proving it
   checks); settle cases that read a declaration before and after its
   unit (both orders), an inferred-`let` cycle (deferred, no
   disagreement), a macro-made unit, a generic call, a trailing block,
   a sealed `else`, a spread; the linear-growth test with an alias
   cycle and the type-cycle shape, the check on (S5). *Gate:* zero
   disagreements everywhere; the deferral table recorded as the
   baseline. *Second pass:* unchanged; it compares.
3. **Checks in the first pass** (M to L). `check_node` in the first
   pass's post-order walk, so recording and checking are one walk per
   unit; per unit, fields first, definite assignment, and members'
   existence and access; exports once a module's units are all typed;
   RFC 698's unused values, if checked-results has merged. Diagnostics
   buffered and compared. *Files:* `typing.rs` (`check_types` split
   into per-unit and per-module parts, which the second pass calls in
   a loop as before), `typing/fields_first.rs`, `typing/definite.rs`,
   `typing/exports.rs`, `typing/members.rs`, `typing/first_pass.rs`,
   `typing/agreement.rs`. *Tests first:* the hook adds one extra
   first-pass diagnostic and the check must fail; the types, flow,
   class-types, fields-first, and definite-assignment cases agree.
   *Gate:* zero disagreements; the second pass's diagnostics as before.
   The per-unit split is a restructuring of `check_types` with no
   change in what it reports, so it goes first as its own commit.
4. **Object literals in the first pass** (M). The first pass decides
   each object literal's class when typing reaches it, into its own
   table, without rewriting, and types it as the constructor call it
   becomes. Round 2 decides as today and compares; a node rewritten by
   a decision that matches isn't stale. Removes the largest deferral
   reason. *Files:* `typing/object_literals.rs`, `typing/targets.rs`,
   `typing/first_pass.rs`. *Tests first:* a literal in each want
   position (argument, field, `return`, branch, list element, a
   spread's temporary), pinned, and a wrong decision through the hook.
5. **What's left** (S to M, maybe several small PRs): whatever the
   deferral table still shows. Expected: dead branches and folded null
   checks (units with an error under a constant `if`; the typing
   spec's decision 5 removes the pass, else the first pass runs it per
   unit at its start), forced cycles (the first pass gives what today's
   forced read gives: unknown, with the cycle's error, S8), and
   autoescaping's new nodes (typed after the loop either way; the
   first pass types them through `type_new_nodes`' list). *Gate:*
   every count zero on every corpus.
6. **Switch over** (M). The first pass's tables become
   `Settle::typing` when the loop ends, its diagnostics are committed,
   and its step may rewrite the tree (object literals). The second pass
   runs only where checking is on, now checking the first; release
   runs it no more. *Tests:* all of them, unchanged. *Gate:* L4 against
   main; the check on, zero disagreements; `--timings` back to back
   with main.
7. **Remove the second pass** (M, net removal). Gone: round 2's run,
   `Work::Type`, `Work::ObjectLiteral`, `queue_typing`'s items,
   `decide_object_literals_left`, `type_all_exprs` and its node scans,
   `check_types`' library walks, the swap, the agreement code, and the
   environment variable. The parent table and `wanted_type` stay.
   *Gate:* L4; lines removed net; settle no slower than main.
8. **Wants passed down** (M to L; the plan's 2b). The first pass's
   walk passes each child its wanted type; the parent table and
   `wanted_type`'s climbing go; autoescaping types its new nodes with
   the same walk, given the replaced node's recorded type as the want.
   *Tests first:* as 2b's (an object literal in each want position, an
   autoescaped tag in a call argument). *Gate:* L4; lines removed net;
   settle at least 10% faster than main on Kelpto. L1 everywhere (the
   plan's step 3) follows on top.

Stages 1 and 2 are the riskiest to get right and the smallest to
review; 3 to 5 each shrink a column of the deferral table; 6 and 7 are
mechanical once the table is empty.

## What the second pass does, stage by stage

| After stage | Second pass |
|---|---|
| 1 | Everything, as today |
| 2 | Everything; compares types and resolutions |
| 3 | Everything; also compares diagnostics |
| 4 | Everything; also compares object literals' classes |
| 5 | Everything; nothing is deferred to it |
| 6 | Only where checking is on, checking the first pass |
| 7, 8 | Gone |

## The spec's rules

| Rule | Where |
|---|---|
| L1 | after stage 8, on its wants (the plan's step 3) |
| L2 | already on main; unchanged |
| L4 | every stage's gate |
| S1 | partly: typing per unit in round 1 (stage 2), round 2 gone (7); the between-round steps left are the plan's step 5 |
| S2 | one walk per unit (3), wants passed down (8) |
| S3 | beside, after the merges, as decided; the multiset comparison doesn't care |
| S4 | deferral never stops other units (2) |
| S5 | the linear-growth test with the check on (2) |
| S6 | `decl_ready` and the extended read check (2) |
| S8 | for types: forced cycles (5); purity and `@imu` later |
| S7, C1 to C6, L3, L5 | later; one loop and evaluation, as planned |

The spec's rules have numbers only. Code and tests cite them by name,
so they need names: proposed `wanted-or-none` (L1), `branches-join`
(L2), `nothing-else-changes` (L4), `one-loop` (S1), `typed-once` (S2),
`sorted-diagnostics` (S3), `keep-on-trucking` (S4), `linear-recovery`
(S5), `facts-only-added` (S6), `macros-wait` (S7), and
`cycle-is-error` (S8).

## Compile-time cost

From the plan's baselines (kelpto-md, busy machine), typing and its
walks are about 60% of settling (round 2 7 ms, walks 94 ms, of 162).

- **Stages 1 to 5, release:** unchanged; the unit counts cost a word
  per item. **Debug, or with the check on:** the first pass repeats
  typing, so settling takes up to about 1.6 times as long; test suites
  slow by less, since settling is a part of them.
- **Stage 6:** release runs only the first pass, so roughly today's
  time, maybe a little less (one walk per unit for checks and
  recording, no round 2).
- **Stages 7 and 8:** faster than today; 8's gate is at least 10%.
- **Memory:** the first pass's `Typing` is a word per node plus its
  maps, only while checking (a few MiB at most for all of Kelpto).

Each PR reports `--timings` back to back with main, release, check off
and on.

## Risks

- **Leaks between the passes.** A typing helper that writes outside
  `Typing` (the tree, `Settle`'s own sets, diagnostics) would let the
  first pass change the second's input. Guards: the no-rewrite
  assertion, the diagnostics buffer, and output identical with the
  check on and off.
- **A shared interner.** The first pass interns types the second then
  finds already made, so `TypeId`s differ from today. Anything ordered
  by `TypeId` would change output; the on-and-off comparison catches
  it.
- **Reads the guard misses.** Typing reads declarations in many
  places. The extended read-after-rewrite check, the fuzzer in debug,
  and the agreement check each catch a missed one.
- **Steps.** First-pass items are engine steps. They're counted apart
  and left out of `steps` and the budget, so pinned step counts and
  out-of-steps behavior don't move.
- **Alias chains.** `type_symbol` follows chains not yet ended
  (t1420's cubic case) when it runs before `end_aliases`. The first
  pass ends a unit's aliases once, after `decl_ready` holds for them.
- **A long tail of deferrals.** Some reasons may be hard. The table
  makes the tail visible; stage 5 can be several PRs, and nothing ships
  to users until the table is empty.
- **Rebases.** checked-results, when-commas, and #714 change typing
  and diagnostics. The first pass reuses typing's code rather than
  copying it, so those branches change both passes alike, and the
  agreement check tests them for free.

## Open questions for Tom

**Release during the transition.** Off unless
`TEMPER_CHECK_FIRST_PASS=1` (recommended: users pay nothing, and every
cargo test checks), or always on so libraries' pinned builds exercise
it too?

**When to start.** Stage 1 is independent and could land now. Stage 2
reuses `expr_type` and the diagnostics accessor that checked-results
changes, so starting it after checked-results merges keeps the
2026-12-29 decision (recommended).

**Units.** (Easier now: see [Needs](#needs-typing-facts-during-round-1).)
A top-level statement, with a class and its members as one
unit (recommended to start), or the spec's finer "a class member, or a
function body" from the start?

**Dead branches.** Remove `drop_dead_branches` first, per the typing
spec's decision 5 (it needs every backend compiling error nodes in
branches), or have the first pass run it per unit until then
(recommended: whichever is ready at stage 5; it only matters with
errors)?

**Rule names.** Take the proposed names above, and add them to the
spec beside the numbers?

**The 2026-12-29 decision** asked for fewer, bigger replacements, each
switched over with the old code deleted at once. This plan grows the
new code beside the old in small PRs and deletes the old at once in
stage 7. Does that still meet what you wanted?
