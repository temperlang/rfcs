# Single settle loop: typing in the first pass

By Claude Code (Claude Opus 5.5), 2026-12-30, for
[#675](https://github.com/temperlang/temper/issues/675). The detailed
plan for Tom's approach (2026-12-30): add typing to the first pass
without touching the second, and remove the second once the first
types everything. Rule numbers are the
[distilled spec](claude-distilled-spec.md)'s; read against main
`12cf4206a`. This replaces the [plan](claude-plan.md)'s chunks 2 and 3
and much of 5 ("Current steps" 2 to 5 there).

## Decided (Tom, 2026-12-31)

- **One branch:** all stages go on one branch, `settle-loop` (off main
  `14df4ea28`), with main merged in as later stages need it. This
  answers "Merging stages" (below).
- **Types feed expansion choices:** extension resolution and overload
  choice need types, so typing interleaves through the primary settle
  (round 1), not after it.
- **Disagreement is an error:** wherever the first pass and the second
  disagree (types, overload or extension choices, anything else
  checked), it's an error in debug builds, to show where we went wrong.
  (Release: the `TEMPER_CHECK_FIRST_PASS=1` switch, as below.)

## Decided (Tom, 2026-12-30)

- **Release during the transition:** no always-on check. Tom: "we'll
  be on a separate branch while working, so no need, is there?" No
  need: debug builds, which every `cargo test` uses, always check.
  `TEMPER_CHECK_FIRST_PASS=1` stays only as a developer switch for
  sweeping the libraries with a release build (much faster than
  debug), and goes with the second pass.
- **When to start:** stage 1 now ("if we can do stage 1 then sure");
  stage 2 after checked-results merges, as decided 2026-12-29.
- **Units:** "i expect finer grained at whatever scope available is
  best. just when we have enough for typing of any particular thing,
  type it." So each fact names its own inputs and is published once
  they're final, and the first pass works per *root* (a declaration's
  head, a function body, or the rest of a top-level statement), not per
  statement ([Needs](#needs-typing-facts-during-round-1)). Stage 1
  tracks roots; stage 2 publishes `Fact::Signature` at a head's
  expansion, which answers the earlier "Signature's publish point".
- **Dead branches:** Tom is inclined to report errors in dead
  branches, and asked what most people expect, noting preprocessor
  switches beside runtime ones, and tree macros that might hide code
  before checking. Main already reports them (the typing spec's
  decision 5); the drop is only recovery. What people expect, and tree
  macros, are [below](#dead-branches-what-people-expect). Stage 5
  unchanged.
- **Rule names:** taken as proposed ("i haven't reviewed rule names,
  but i presume they're fine"), and added to the
  [spec](claude-distilled-spec.md) beside the numbers.
- **Chunks:** "new code in appropriate chunks is fine. then delete
  round 2. just choose appropriate-sized chunks. too small can add
  churn and winding, but too big can be unwieldy to work out." So
  stage 5 is one PR (two only if the tail is long), and switching over
  and removing the second pass are one PR (stage 6), so the old code
  goes when the new takes over, as 2026-12-29 asked.

### Dead branches: what people expect

A plain `if` is checked in both branches in nearly every typed
language, constant condition or not: Java, C#, Kotlin, TypeScript, Go,
and Rust (`if false { … }` and `if cfg!(…)` are still checked). Code
is skipped only under a separate compile-time construct: C's and C#'s
`#if`, Rust's `#[cfg]`, C++'s `if constexpr` (in templates). Zig is
the known exception: it skips analyzing a branch whose condition is
known at compile time, a common surprise there. Kotlin Temper's silent
folding is like Zig's, so main reporting the errors matches what most
people expect. A Temper macro that
works on trees, `cfg`-like, could hide code before checking, but it's
a language feature of its own (an RFC, with S7's macros as the
mechanism), not part of this work; recommended: park it until someone
needs it.

## The idea in one paragraph

Today round 1 (the scheduler's phases 0 and 1: reading blocks,
visiting expressions, inheriting) expands everything, the walks between
rounds run, and round 2 plus `check_types` type and check everything.
Instead, round 1 learns when each *root* (a declaration's head, a
function body, or the rest of a top-level statement) has finished
expanding, and then types it in a new item, into tables of its own,
as soon as what it reads is final. Round 2 and the checks run
as today and stay the only source of output, but where the first pass
recorded something, they compare instead of trusting it alone: any
disagreement fails tests. What the first pass can't type yet it
*defers*, and a counter says how much that is. Coverage grows PR by PR
until nothing is deferred; then the first pass's results become the
output, and the second pass is deleted.

## Terms

- **First pass:** per-root typing items in round 1 (phase `TYPES`,
  which today only round 2 uses), with their own `Typing`.
- **Second pass:** today's `queue_typing`, round 2 (`Work::Type`,
  `Work::ObjectLiteral`), `check_types` (check walk, fields first,
  definite assignment, exports, members, `type_all_exprs`), and
  `type_new_nodes` for autoescaping.
- **Root** (a unit, finer): a subtree the first pass types as one
  item. A function's or class's *head* (its name, type parameters,
  parameters, result type, supertypes, and marks; for a class, its
  members' heads), a function body (a literal's too), a declaration's
  initializer, or the rest of a top-level statement. Roots nest; each
  node belongs to its innermost root.
- **Deferred:** a node the first pass left for the second, with a
  reason. **Stale:** a root the tree changed in after the first pass
  typed it (dead branches, object literals, autoescaping), so its
  first-pass results aren't compared.

## How it works

### Knowing a root has expanded

Each work item gets its root, from the item that queued it: `head()`
starts one for a statement, and `enter_fn` (which already queues a
function's parameters, result type, and supertypes apart from its
body), a class's members, and a declaration's initializer start
theirs. A root counts its unfinished items; when the count reaches
zero, the engine publishes `Fact::Expanded(root)` and the root's
first-pass item is queued. Expansion goes callee first, outside-in
(nothing under a macro call is touched until it has expanded), so an
inner root may finish before the root around it. Forced items finish
too, so every root expands unless the step budget runs out (then its
first pass is never queued, counted as a reason, after the
out-of-steps error). Roots are found by position (`root_at(pos)`: a
binary search over a module's sorted root spans, then up a parent
link to the innermost), so a later rewrite, or a read of another
declaration, can find its root without a table per node.

### What the first pass does with a root

In its own step, with `Settle::first` (a second `Typing`, sharing the
type interner) swapped in for `Settle::typing`:

1. Notes parents under the root (`note_parents_under`, which exists
   for autoescaping), so today's `wanted_type` works unchanged until
   wants are passed down (stage 7).
2. Finds the flow facts of the statement it's in (`flow`, once per
   statement; narrowing reads only `let`s and parameters, so a
   statement's facts are its own).
3. Types the root's inferred declarations, in source order, then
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
| A node in a root not yet expanded | waits on `Fact::Expanded(root)` |
| A written type of a declaration whose head isn't expanded | waits on `Fact::Signature(d)` (see [Needs](#needs-typing-facts-during-round-1)) |
| `Fact::Type(d)`, an inferred type not known | waits on `Fact::Typed(d)`, from `d`'s root's first pass |
| A call's choice (`@overload`, instance extension) | waits on its other arguments' `Typed`, as today |
| `Fact::Typed` that its root deferred | defers (reason: *depends on deferred*) |
| `Fact::ObjectLiteral(n)` | defers until stage 4 |
| anything, when the item is forced | defers (reason: *cycle or stuck*) |

The first case needs one guard, `decl_ready(decl)`, where typing reads
another declaration: `decl_type`, type names through `eval_type` and
alias ends (`Scopes::type_symbol`, which must not cache an end found
through an unexpanded root), and member and signature reads. In the
second pass it always answers yes. It's S6's helper, which one loop
needs anyway. The debug read-after-rewrite check (`reads`, `rewrites`,
`check_reads`) is extended to the first pass's declaration reads, so a
read the guard misses fails in debug builds, not silently.

A deferred node takes its ancestors with it (their typing returns the
same `Err`), so deferral is per subtree. Each deferral records the node
and its reason; nothing else happens, and the second pass types it as
today. The step itself never fails, and other roots go on (S4).

### The agreement check

Where the second pass records a result, it compares it with the first
pass's, if the first pass has one for a root that isn't stale:

- **Types:** in `type_all_exprs`, `known_type(node)` against
  `first.exprs`; declarations' types against `first.decls`; the class
  member loop's types and generic signatures too.
- **Resolutions and side tables:** `resolved`, `type_args`,
  `trailing_blocks`, `unreachable`, `spread_copies`, `extension_calls`,
  `identity_eqs` (stage 2).
- **Object literals:** the class each one is decided to (stage 4).
- **Diagnostics:** per statement, as multisets of (level, span,
  message), since order differs until S3 lands (stage 5).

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

`--timings` (C4) gets a `first pass` row: roots, nodes typed, waits
by fact kind (`Expanded`, `Signature`, `Typed`), deferred, stale, and
disagreements, with deferrals broken out by reason.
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

### The principle

Tom (2026-12-30): "are we sure that facts need a *final* subtree?
like, can we infer param types in a callback block because we know
the intended type for it based on the callee the block is passed to,
which we're still working things in the block?" Yes. **A fact can be
published once everything it reads is final**, so each fact names its
own inputs, and a subtree's body is an input only to the facts that
read it. A callback block's parameter types read the callee's
`Signature` and which argument the block is, not the block's body, so
they can be typed while the body still expands; the type wanted for
the block's result likewise. The catch is a callee whose choice
depends on other arguments' types: an overloaded one (or an instance
extension) waits for the choice, and a generic one for the other
arguments' types that solve it.

An input is *final* once its own expansion items are done and no later
step rewrites it (below). Typing stays pull-based, as today: typing a
node asks for what it reads, and gets it or an `Err(Fact)` to wait on.
Roots are only where the first pass starts; inputs, not roots, decide
when it can finish.

### What rewrites nodes after or around expansion

On main:

- **Expansion itself**: macros, `class` and `new` lowering, imports,
  `@json`, regexes, test macros, static extensions. Counted by the
  root's items. It goes callee first: a call's own item resolves its
  callee and expands it if it's a macro before queuing its arguments
  (`settle.rs`, `expr`), so once that item is done and the callee is
  no macro, expansion won't change the call's callee or arguments. A
  block under a macro call (`test("…") { … }`) has no place until the
  macro has expanded. `Inherit` (`classes.rs`) adds an inherited
  `@auto("==")` member to a subclass once its supertypes'
  `ClassScope`s hold, so a class's shape isn't final until it has
  inherited.
- **Dead branches** (`drop_dead_branches`,
  `fold_undeclared_null_checks`): an `if` on a constant `let` whose
  dead branch has an error becomes its live branch, and a null check
  of an undeclared name folds. The constant is an input to the `if`'s
  facts; the `let` may be in another root.
- **Typing's own rewrites**, each of only the call being typed:
  - object literals become constructor calls (`object_literals.rs`),
    their values the constructor's arguments;
  - `@overload` calls get the chosen method's key (`overloads.rs`,
    which then unsets the callee's and list arguments' recorded types
    and types them again); positions don't move;
  - instance extension calls `x.name(…) { … }` become
    `f(x, …) { … }` (`instance_extensions.rs`): the callee changes,
    and every argument moves one along, the receiver now first;
  - `new T()` of a type parameter becomes an error (`builtin_uses.rs`).

  Until stage 6 the first pass records each decision instead and types
  the node as it would become. So a place is never read by its index
  among the call's children: it's the decided callee and the parameter
  the argument is placed at, with an extension's receiver as its first
  argument. The first pass decides an overload before recording the
  callee's type, so nothing is typed twice.
- **Not a rewrite**: a trailing block's placement. `placed_params`
  maps arguments to parameters (reading only the parameters, the
  argument count, and whether the last is a function literal), and
  `trailing_blocks` records it for the interpreter.
- **After typing**: `settle_assert_messages` turns an `assert`
  message into its plain form when a part has no `toString()` (still
  a `String`), `sort_top_levels` reorders a module's top levels (no
  type changes), and autoescaping adds nodes, typed by
  `type_new_nodes`. None of these changes a typed node's type.

### Fact kinds

Three, each published once its inputs are final:

- **`Fact::Expanded(root)`**: a root's expansion items are done.
- **`Fact::Signature(decl)`**: a function's parameter and return
  types, type parameters and bounds, and `throws`, as written; a
  `let`'s written type; a type alias's end. For a class, its *shape*:
  type parameters, supertypes, members with their kinds, visibility,
  and written types, inherited members (today's `ClassScope`), and
  its marks (`@fun`, `@sealed`, `@connected`, `@overload`,
  `@extension`, `@json`, `@imu`). Inputs: the head's `Expanded` (for
  a class, its members' heads and `ClassScope`), and the names in the
  written types resolved. Not the body. An unwritten type in it stays
  unknown, as today.
- **`Fact::Typed(x)`**: an inferred type, today's `Fact::Type`, of a
  declaration (an unannotated `let` or field with a non-function
  value, or an untyped parameter of a function literal) or an
  expression another root reads. Inputs: whatever its typing reads,
  per case below.

Scope facts (`ScopeComplete`, `ClassScope`) stay as they are, as
expansion's.

### Cases

From typing's code on main:

- **A function literal's parameters, trailing blocks included.** An
  untyped parameter's type is `untyped_param_type`, through
  `literal_wanted` and `wanted_type` to its call's `wanted_arg`: the
  callee's parameters (`arg_params`), with the block placed. The
  literal's own body is never read. `Typed(param)`'s inputs:
  - the call's head final (its item done, its callee no macro);
  - the callee's `Signature`, or for a method `xs.each { … }`, the
    receiver's `Typed` and its class's shape;
  - for an `@overload` or instance extension, the choice
    (`resolve_overload`, `resolve_extension`), which types every
    other argument;
  - for a generic callee (`wanted_literal_arg`), the solution: from
    the type arguments, the other arguments' types, and, without type
    arguments, the call's own want (its parent's place); and where a
    parameter's type names a type parameter only another literal's
    result binds (`bind_literal_results`: `T` in `<T>(f: fn (): T, g:
    fn (x: T): Void)`), that other literal's body;
  - where the call is an object literal, its class
    (`literal_undecided`), stage 4.

  So for a known callee that's neither generic nor overloaded, a
  block's parameters read only the callee's signature and the block's
  placement, and its body can be typed as soon as the body has
  expanded, without waiting for the rest of the statement.
- **A literal's result.** Its want is the same function type's result
  (`fn_result`), with the same inputs, so the body can be typed toward
  it then. The other way round, a generic call's own type can read a
  literal's body (`literal_result` binds `R` in `xs.map { x => x + 1
  }`): the call waits on the body, but the block's parameters don't.
  `doPure { … }`'s type is its body's result, so it waits on the body.
- **A call of a function with a written signature**: `Signature`
  only, so calls between roots don't wait on bodies.
- **Inferred return types**: main has none for named functions. A
  function without a return type has an unknown result
  (`fn_signature`), so its calls need only its `Signature`. If return
  inference ever comes, it's a `Typed` need on the body.
- **An unannotated `let`** (`let x = f(1)`): readers need `Typed(x)`,
  which needs `Signature(f)`. A field the same way (`wait_for_field`),
  per declaration, not per class, so a member access waits on one
  field, not the class's bodies.
- **Locals typed from later assignments** (`initializers.rs`): needs
  inside the root.
- **Member access**: the receiver's class shape, plus `Typed` for an
  inferred field.
- **Overloads and instance extensions**: every candidate's
  `Signature`, so the receiver's shape (inherited members included)
  and every `@extension` visible there: the scope's declarations all
  known (`ScopeComplete`) and each extension's `Signature`; plus the
  arguments' types.
- **Object literals**: the target class's shape (constructor and
  properties) and its inferred fields' `Typed`; a spread's class also
  needs the spread value's type.
- **Generic calls** (`solve_call`): the callee's `Signature` and the
  arguments' types. Wants passed into arguments are stage 7.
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
  expansion makes is a cycle (S8). These are what finer facts are
  most for: on main nothing asks for types during expansion, so
  publishing earlier changes when typing happens, not what it finds.

### Principles

- A fact is published once everything it reads is final, and names
  its inputs; a body is an input only to facts that read it.
- Needs are facts, only ever added (S6). A fact, once published, is
  never retracted; typing that would change one (overloads' retyping
  today) decides first and records once.
- Places are read through recorded decisions (callee, placed
  parameter), never by position among children, so typing's own
  rewrites don't change an input.
- Written types beat inferred ones: a written signature is a fact as
  soon as its head has expanded and its names resolve, and never
  waits on a body.
- Few fact kinds: `Expanded`, `Signature`, and `Typed`.
- A cycle in needs is an error or a fixed fallback (unknown for the
  whole cycle), never something that depends on order (S8).
- Let the counter steer: count waits by fact kind, and split a root
  or a fact further only where the counts show it matters.

### What this changes in the plan

- **Stage 1** tracks roots, not statements: heads, function bodies,
  initializers, and statements' rest, with `Fact::Expanded(root)`.
- **Stage 2** adds `Signature` and `Typed` with their inputs:
  `Signature(decl)` at its head's expansion (with roots, no more
  bookkeeping than statement units), and `Typed(param)` for literal
  parameters with the inputs above. Overload and extension choices
  are recorded and read by place, not index. Reads of written types
  (`decl_type` with a type, `eval_type`, `fn_signature`, member
  types, candidates' signatures) ask for `Signature`; inferred types
  ask for `Typed`.
- **The wait table** gets rows for `Signature` and for a call's
  choice.
- **The deferral counter** also counts waits, by fact kind; inferred
  cycles get their own deferral reason, and a literal under a forced,
  unexpanded macro call has *no place* as its reason.
- **Stage 5's forced cycles**: unknown for every declaration in the
  cycle, not just where it was entered.
- **Cost**: a root per head, body, and initializer instead of per
  statement: more first-pass items, each smaller, and a count word
  per root (stage 1 reports how many per corpus, so the cost is known
  before stage 2 relies on it). Each item's typing is no more work in
  total; a wait costs what an engine wait costs today. One fact per
  declaration with a written type, a set entry each.

**Cycle errors.** S8 says an inferred cycle is an error asking for an
annotation, but today it's silent (unknown type; a top-level cycle
only gets definite assignment's "not initialized"), and L4 says
nothing else changes. Give the whole cycle unknown now, with no new
error, and add the error later as its own change (recommended)?

**Overloads' retyping.** Deciding an `@overload` before recording
the callee's type removes today's unset-and-retype. If the second
pass's answer differs for some call, that's a bug in one or the
other; fix the second pass too, or only note it until stage 6
removes it (recommended: note only, unless it changes output)?

## Stages

Each is one PR, themed, with tests first. Every PR's gate includes L4:
release output identical (`libdiff.py` on the six libraries, every
backend's goldens), and output identical with the check on and off.
Sizes: S under 300 lines changed, M under 1,000, L more.

1. **Roots** (S to M). `Fact::Expanded(root)`, the per-root counts,
   `root_at`, and the `--timings` count of roots. *Files:*
   `settle.rs` (`add`, `run`, `head`, `read_block`, `enter_fn`), a
   new `settle/roots.rs`, `classes.rs` (members' heads),
   `settle/incremental.rs` (a round's roots only). *Tests first:* a
   unit test on `settle` that each root expands exactly once, before
   round 2: statements a macro or destructuring splices in, `@json`
   siblings, a function's head before its body, a trailing block's
   body before the rest of its statement (a later argument waiting on
   a declaration further down), a block under a macro call only after
   the macro has expanded, a forced lookup, and a REPL session's later
   inputs. *Second pass:* unchanged. Can land before checked-results
   (decided: now).

   *Done on `settle-loop` (2026-12-31), against main `14df4ea28`*
   (whose frontend matches `12cf4206a`'s; the 12 commits between are
   docs, CLI, and logging). Differences from the above:
   - **No `root_at` by position.** Spans don't nest for lowered code:
     a `for … of` loop's function spans the list it loops over, a
     test's function's parameter spans the whole test, and a
     constructor's body block doesn't span its statements. So a node's
     root is the one its visit was queued in, recorded only while the
     check is on. For stage 2's `decl_ready`, record each declaration's
     roots (statement, head) as it's declared, a table per declaration,
     not per node.
   - **The agreement check started here**, in `typing/agreement.rs`,
     with the environment variable: its first check is that expansion
     never rewrites a node of a root after the root has expanded (zero
     disagreements on every test and on the libraries in release with
     the check on). The rewrite log it reads is kept whenever the check
     is on, not only in debug builds.
   - **Classes have no head root of their own:** a class's statement
     root is its head (supertypes, type parameters, members' written
     types, inheriting). Initializer roots are only for top-level and
     member declarations whose initializer isn't a function; a local's
     stays in its body's root.
   - **Root counts** (`--timings`' `expand` row; roots, expansion
     steps):

     | Corpus | Roots | Steps | Roots per step |
     |---|---:|---:|---:|
     | std | 648 | 8,669 | 0.075 |
     | Kotlin funtests | 3,747 | 32,433 | 0.116 |
     | testkit programs | 3,111 | 26,604 | 0.117 |
     | settle cases | 8,350 | 46,464 | 0.180 |
     | argmas | 3,217 | 45,960 | 0.070 |
     | chromarite | 1,229 | 20,071 | 0.061 |
     | hrefine | 2,046 | 111,968 | 0.018 |
     | kelpto | 5,196 | 105,515 | 0.049 |
     | ordable | 721 | 21,919 | 0.033 |
     | wherewith | 3,996 | 72,570 | 0.055 |
     | rootling | 1,812 | 53,544 | 0.034 |
     | celvet | 10,295 | 220,327 | 0.047 |

     So a first-pass item per root adds at most about a fifth to the
     engine's items (settle cases, all small), and 2 to 7% on the
     libraries.
2. **The first pass types and resolves** (M). `Work::FirstPass`,
   `Settle::first` and the swap, `decl_ready`, `Fact::Signature`
   (published at its head's expansion), `Typed` for literal
   parameters, overload and extension choices recorded and read by
   place, the fact mapping, the
   deferral records, the agreement check for types, declarations,
   resolutions, and the side tables, the counters, `--deferred`, and
   the environment variable. *Files:* `settle.rs` (`Work`, `Fact`,
   `run`), new `typing/first_pass.rs` and `typing/agreement.rs`,
   `typing.rs` (`decl_type`, `eval_type`), `scope.rs`
   (`type_symbol`), `typing/exprs.rs` (`type_all_exprs` compares),
   `bin/run-temper.rs`. *Tests first:* a test-only hook that changes
   one first-pass type and must make the check fail (proving it
   checks); settle cases that read a declaration before and after its
   root (both orders), an inferred-`let` cycle (deferred, no
   disagreement), a macro-made root, a generic call, a trailing block
   on a plain callee (its body typed before its statement's later
   arguments), on an instance extension (the receiver moves it one
   along), on an `@overload` (it waits for the choice), and on a
   generic call whose parameter another literal's result binds, a
   sealed `else`, a spread; the linear-growth test with an alias
   cycle and the type-cycle shape, the check on (S5). *Gate:* zero
   disagreements everywhere; the deferral table recorded as the
   baseline. *Second pass:* unchanged; it compares.
3. **Checks in the first pass** (M to L). `check_node` in the first
   pass's post-order walk, so recording and checking are one walk per
   root; per statement, fields first and definite assignment; per
   root, members' existence and access; exports once a module's roots
   are all typed; RFC 698's unused values, if checked-results has
   merged. Diagnostics buffered and compared. *Files:* `typing.rs`
   (`check_types` split into per-statement and per-module parts, which
   the second pass calls in a loop as before),
   `typing/fields_first.rs`, `typing/definite.rs`, `typing/exports.rs`,
   `typing/members.rs`, `typing/first_pass.rs`, `typing/agreement.rs`.
   *Tests first:* the hook adds one extra first-pass diagnostic and the
   check must fail; the types, flow, class-types, fields-first, and
   definite-assignment cases agree.
   *Gate:* zero disagreements; the second pass's diagnostics as before.
   The per-statement split is a restructuring of `check_types` with no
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
5. **What's left** (S to M, one PR, or two if the tail is long):
   whatever the deferral table still shows. Expected: dead branches
   and folded null checks (an error under a constant `if`; the typing
   spec's decision 5 removes the pass, else the first pass runs it on
   the `if` once its constant is final, before typing its branches),
   forced cycles (unknown for the whole cycle, S8; any error per
   "Cycle errors" in Needs), and autoescaping's new nodes (typed after
   the loop either way; the first pass types them through
   `type_new_nodes`' list). *Gate:*
   every count zero on every corpus.
6. **Switch over and remove the second pass** (M to L, net removal;
   one PR, as decided). The first pass's tables become
   `Settle::typing` when the loop ends, its diagnostics are committed,
   and its step rewrites the tree as it decides (object literals,
   overloads, extensions). Gone: round 2's run, `Work::Type`,
   `Work::ObjectLiteral`, `queue_typing`'s items,
   `decide_object_literals_left`, `type_all_exprs` and its node scans,
   `check_types`' library walks, the swap, the agreement code, and the
   environment variable. The parent table and `wanted_type` stay.
   *Tests:* all of them, unchanged. *Gate:* before the removal commit,
   the check on, zero disagreements on every corpus; then L4 against
   main; lines removed net; `--timings` back to back with main, settle
   no slower.
7. **Wants passed down** (M to L; the plan's 2b). The first pass's
   walk passes each child its wanted type; the parent table and
   `wanted_type`'s climbing go; autoescaping types its new nodes with
   the same walk, given the replaced node's recorded type as the want.
   *Tests first:* as 2b's (an object literal in each want position, an
   autoescaped tag in a call argument). *Gate:* L4; lines removed net;
   settle at least 10% faster than main on Kelpto. L1 everywhere (the
   plan's step 3) follows on top.

Stages 1 and 2 are the riskiest to get right and the smallest to
review; 3 to 5 each shrink a column of the deferral table; 6 is
mechanical once the table is empty.

## What the second pass does, stage by stage

| After stage | Second pass |
|---|---|
| 1 | Everything, as today |
| 2 | Everything; compares types and resolutions |
| 3 | Everything; also compares diagnostics |
| 4 | Everything; also compares object literals' classes |
| 5 | Everything; nothing is deferred to it |
| 6, 7 | Gone |

## The spec's rules

| Rule | Where |
|---|---|
| L1 | after stage 7, on its wants (the plan's step 3) |
| L2 | already on main; unchanged |
| L4 | every stage's gate |
| S1 | partly: typing per root in round 1 (stage 2), round 2 gone (6); the between-round steps left are the plan's step 5 |
| S2 | one walk per root (3), wants passed down (7) |
| S3 | beside, after the merges, as decided; the multiset comparison doesn't care |
| S4 | deferral never stops other roots (2) |
| S5 | the linear-growth test with the check on (2) |
| S6 | `decl_ready` and the extended read check (2) |
| S8 | for types: forced cycles (5); purity and `@imu` later |
| S7, C1 to C6, L3, L5 | later; one loop and evaluation, as planned |

Code and tests cite rules by name (decided; the spec now gives them
beside the numbers): `wanted-or-none` (L1), `branches-join` (L2),
`nothing-else-changes` (L4), `one-loop` (S1), `typed-once` (S2),
`sorted-diagnostics` (S3), `keep-on-trucking` (S4), `linear-recovery`
(S5), `facts-only-added` (S6), `macros-wait` (S7), and
`cycle-is-error` (S8). L3, L5, and C1 to C6 get names when code first
cites them.

## Compile-time cost

From the plan's baselines (kelpto-md, busy machine), typing and its
walks are about 60% of settling (round 2 7 ms, walks 94 ms, of 162).

- **Stages 1 to 5, release:** unchanged; the root counts cost a word
  per item and per root. **Debug, or with the check on:** the first
  pass repeats typing, so settling takes up to about 1.6 times as
  long; test suites slow by less, since settling is a part of them.
- **Stage 6:** release runs only the first pass, so roughly today's
  time or a little less (one walk per root for checks and recording,
  no round 2), and no second pass to keep. Finer roots mean more
  items, each smaller; stage 1's root counts show whether the engine's
  per-item cost matters.
- **Stage 7:** faster than today; its gate is at least 10%.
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
  pass ends a root's aliases once, after `decl_ready` holds for them.
- **A long tail of deferrals.** Some reasons may be hard. The table
  makes the tail visible; stage 5 can take a second PR, and nothing
  ships to users until the table is empty.
- **A missed input.** A fact published before something it reads is
  final would type from a tree that later changes. The
  read-after-rewrite check covers declarations; for places, reading
  through recorded decisions, never child indexes, keeps typing's
  rewrites out, and the agreement check catches the rest.
- **Rebases.** checked-results, when-commas, and #714 change typing
  and diagnostics. The first pass reuses typing's code rather than
  copying it, so those branches change both passes alike, and the
  agreement check tests them for free.

## Open questions for Tom

Answered 2026-12-30 (release, start, units, dead branches, rule names,
chunks): see [Decided](#decided-tom-2026-12-30); 2026-12-31 (merging
stages: all on one branch): see [Decided](#decided-tom-2026-12-31).
Still open: **Cycle errors** and **Overloads' retyping**, in
[Needs](#needs-typing-facts-during-round-1).
