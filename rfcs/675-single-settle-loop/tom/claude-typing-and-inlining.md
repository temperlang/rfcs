# Typing and inlining in the settle loop: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-10, for
[#675](https://github.com/temperlang/temper/issues/675); a draft for Tom.

Builds on the [distilled spec for the loop](claude-distilled-spec.md)
(2026-12-02; rules L, S, and C), its [architecture](claude-architecture.md),
and [plan](claude-plan.md). Related: [RFC 662](../../662-clear-call-inlining/README.md)
(when calls are inlined), [RFC 164](../../164-exceptions/README.md#specification)
(S9 to S11: jumps, values, and panics in typing),
[RFC 667](../../667-fun-types/README.md) (F1 to F7: `@fun` interfaces),
[RFC 666](../../666-top-level-safety/README.md), and
[RFC 668](../../668-value-types/tom/claude-value-types.md).

## Goal and scope

Tom's direction (2026-12-10): plan how typing ought to work in itself,
apart from today's implementation, and how inlining and compile-time
evaluation fit the full settle loop, so that what the loop work builds
is solid. Rules must make sense on their own; a few carry a short
*historical note* where context helps.

In scope: what typing decides and how it reports, what compile-time
evaluation, folding, and inlining may do and when, how macros and test
blocks fit, the order of these per library and across libraries, and
the tmpl validator's role. Out of scope: syntax, the solver's
algorithm, and backends' translations.

The earlier spec's rules stand. This one replaces its L3 ("evaluation
never changes typing") with T2 and E1 to E3, and makes L1 and L2 part
of T9 and T10.

## Principles

1. **Sound by construction.** A type check either decides (fits or
   doesn't) or reports an error. "Can't tell" is never a pass.
2. **Unknown only after a reported error.** An unknown type is the
   trace of an error already reported, so it may silence follow-on
   errors, and nothing else.
3. **Typing is the single source of truth.** Every later stage reads
   typing's results; the tmpl validator only confirms them. A validator
   failure on a program typing accepted is a compiler bug.
4. **General rules, no special cases.** No rule depends on what an
   evaluator happens to work out, on a particular backend, or on what
   another compiler would do.
5. **Simple and fast.** One top-down walk per unit (the earlier spec's
   S2), facts per declaration, and no rule that needs a whole-program
   fixed point.
6. **Errors or nothing.** Each rule gives an error or nothing; softer
   advice belongs to editor hints.

*Historical note:* Kotlin Temper partially interpreted each module
before and during typing, so a constant's value could decide whether
code typed (a nullable `let` holding `1` passed as an `Int`). The Rust
frontend reproduced those outcomes with leniencies keyed to "might
fold", and with "unknown is never an error". Both made gaps silent; the
evidence is under [What changes](#what-changes-from-today).

## Specification

### Typing

- **T1. One static type per expression** (`one-type`). Each expression
  in a unit has one static type, computed once by the unit's walk from
  declarations, the wanted type (T9), and flow facts (T8). Later stages
  read it and never compute another. Types: classes and interfaces
  (nominal), `@fun` interfaces (T12), type parameters with bounds,
  `T?`, `AnyValue` (non-null top), `AnyValue?` (top), `Never` and
  `Never<T>` (T5), and `Void`, which is no value's type.
  *Tests:* every settle and funtest case has every expression typed
  (`run-temper --untyped` reports none); the recorded type equals what
  tmpl's validator derives.

- **T2. Types, never values** (`types-not-values`). Typing reads
  declarations and syntax, never what an expression evaluates to. A
  `let` of a constant has its declared (or inferred) type, not its
  value's; `is` and `as` are judged by static types; a call's type is
  its signature's result, whatever it would return. Constant
  conditions don't change what's checked: both branches of `if (false)`
  are typed and checked. RFC 164's S10 says the same for nullable
  values and checks. *Tests:* `let c: Int? = 1; c + 1` and `take(c)`
  are errors; `let s: AnyValue = "a"; s as String` is a checked downcast
  that may fail; `let g(): Int? { null }; let k: Int = g()` is an error
  (by type, not by value); an undeclared name in an `if (false)` branch
  is an error.

- **T3. Checks decide** (`checks-decide`). "Does `S` fit `T`" has an
  answer for any two known types: the subtype relation is total over
  every type the compiler can name, core's and builtins' included. A
  check skips only when a side is unknown under T4. *Tests:* `class Z
  {}; let q: Console = new Z();` is an error; each pairing of a user
  class, a core class, a core interface, a builtin final type, a `@fun`
  interface, and a type parameter, both ways, with a decided answer.

- **T4. Unknown only after an error** (`unknown-after-error`). Typing
  gives an expression an unknown type only if it is an error node, names
  a declaration whose type has a reported error, depends on such an
  expression, or is in a reported cycle. Anywhere else that typing can't
  work out a type, that's an error at the expression ("couldn't work out
  the type of this; declare it, as in …"). Unknown may then silence
  errors that depend on it, never others. *Tests:* a test-build
  assertion that an error-free library leaves no expression unknown, run
  over all settle cases, funtests, std, and the showcase libraries; one
  error in a function gives one diagnostic, not a cascade; each former
  hole (the table below) errs once.

- **T5. `Never` is the bottom, not a wildcard** (`never-is-bottom`). A
  `Never` expression (`panic()`, `return`, `break`, `continue`,
  `throw`) never yields, so it fits any wanted type and takes it. A
  `Never<T>` fits wherever a `T` does (*pending Q1*). An unknown type is
  not `Never` and passes nothing (T4). *Tests:* `let n = parse(s) orelse
  return null` types `n` from `parse`; a `Never<Int>` where a `String`
  is wanted is an error (if Q1 says so); `panic()` as an argument of any
  type.

- **T6. Every call and member resolves, or is an error**
  (`resolve-or-report`). An operator, call, member read, or assignment
  resolves to exactly one declaration or builtin variant, by the static
  types of its operands (T2); otherwise it's an error naming what was
  looked for. `AnyValue` has only `AnyValue`'s members. *Tests:* `1 + f`
  for `f` a function value, `x * 2` and `x.length` for `x: AnyValue`,
  and `y++` for `y: String`, each an error; overloads resolved by static
  types only.

- **T7. Null by type and flow only** (`null-by-flow`). `T?` fits where
  a `T` is wanted only where flow narrows it (T8). `T?` never fits
  `AnyValue`, at any site; it fits `AnyValue?`. `null` alone takes the
  wanted type, made nullable, and is an error where that isn't nullable.
  *Tests:* `let f(q: Int?): AnyValue { q }` is an error; the same with a
  null check before it passes; `let maybe: Int? = null; let k: Int =
  maybe` is an error by T7 alone (no "known to be null" rule needed).

- **T8. Narrowing is syntactic** (`flow-narrowing`). A use is narrowed
  by a dominating null check or `is` check (through `&&`, `||`, `!`,
  `??`, early exits, and calls of `Never` result) of a local that
  nothing can assign between the check and the use: a `let`, or a `var`
  not assigned in between nor in any function that captures it. Nothing
  else narrows. *Tests:* each narrowing form; a `var` assigned between
  the check and the use isn't narrowed; a `var` a nested function
  assigns isn't narrowed after the check.

- **T9. Wanted types flow down** (`wanted-type`). Each expression is
  typed with the type its place wants, or none, as the earlier spec's
  L1 lists the places. Literals with no type of their own (`null`,
  `[]`, an object literal, a function literal, a function reference)
  take it; with none wanted, they're an error that suggests a type
  (RFC 667 F5). *Tests:* the earlier spec's L1 tests; RFC 667's F5
  tests.

- **T10. Branches join, or fit what's wanted** (`joins`). Where a type
  is wanted, each branch of an `if`, `when`, `orelse`, `catch`, or `??`
  is checked against it, and the value has that type. Where none is,
  the value has the branches' least common supertype, ignoring `Never`
  branches and made nullable if any branch is. If the join loses a
  `@mayDowncastTo(false)` type, it's an error asking for a declared type
  (as Tom answered for the earlier L2). Generic calls and list literals
  join their bindings by the same rule. *Tests:* `if (c) { dog } else {
  cat }` is an `Animal`; `let k = if (c) { 1 } else { "a" }` is an
  error; the same with `let k: AnyValue` passes; a join of two classes
  sharing two unrelated interfaces (*pending Q2*).

- **T11. Generics are solved per call, bounds always checked**
  (`generics`). Type parameters are invariant. A call's type arguments
  come from those given (binding as written), then arguments, then the
  wanted type; one left unsolved is an error. Every argument is checked
  against the solved signature, function literals included. Bounds are
  read as declared and checked at every instantiation (calls, `new`,
  type annotations); a bound needed before it's known waits, or is a
  reported cycle, never `AnyValue` by default. *Tests:* `pick<Int>(1,
  "s")` reports `"s"`; `U extends T` checked against what `T` binds; `T
  extends Ord<T>` used inside its own bound; a generic call whose
  arguments mix literals and names checks all of them.

- **T12. Function values are `@fun` interfaces** (`fun-values`). A
  function value's type is the `@fun` interface its place wants (T9),
  and it fits only soundly (RFC 667 F4 and F5). A block parameter that
  lets `break`, `continue`, and `return` reach past the call (as a `for
  … of` body does) says so in the callee's declaration, and typing reads
  that from the declaration, not from how the call is later translated
  (E6). *Tests:* RFC 667's tests; `return` in a `for … of` body returns
  from the enclosing function, typed against its result.

- **T13. Declarations are typed from themselves** (`decl-types`). A
  declaration's type is its annotation; else its initializer's type with
  nothing wanted; else the join (T10) of its first assignments. A named
  function's signature is declared in full (parameters and result). No
  declaration's type depends on a use of it. A cycle among inferred
  types is an error at its earliest member (the earlier spec's S8).
  *Tests:* `let x = y; let y = x;` gives one error; an unannotated
  function result is an error; a `var` declared without a value and
  assigned on both branches has their join.

### Compile-time evaluation, folding, and inlining

Words: *evaluation* runs checked code at compile time for a value;
*folding* replaces code with a value in the output; *inlining*
replaces a call with its callee's body; a *lowering* rewrites typed
code into equivalent typed code for a backend.

- **E1. Typing first** (`typing-first`). Typing runs on each unit as
  written, once its macros have expanded, before anything in it is
  evaluated, folded, or inlined. Code is evaluated at compile time only
  once it, and everything it calls, has been checked with no error.
  *Tests:* a `doPure` block calling a function with a type error isn't
  evaluated, and gives only that error; a macro asking for the value of
  an unchecked declaration waits (the earlier spec's S7).

- **E2. Rewrites preserve types** (`type-preserving`). Every rewrite
  after typing (folding, inlining, `doPure`'s erasure, a lowering) takes
  typed code to typed code: the replacement has the replaced node's
  type, the same evaluation order and effects, and the same failures.
  Nothing is typed a second time by other rules; the validator confirms
  (V1). *Tests:* the validator runs after each rewrite in test builds;
  an inlined `forEach` gives the same output as the call on every
  backend.

- **E3. Evaluation is invisible to typing** (`fold-invisible`).
  Diagnostics and recorded types are the same with compile-time
  evaluation on or off, and whatever its budgets. *Tests:* a test flag
  that turns evaluation off, run over all settle cases and the showcase
  libraries, gives identical diagnostics; a runaway `doPure` changes
  only its own diagnostic.

- **E4. Evaluation runs only where asked** (`evaluate-on-request`).
  `doPure`, a macro, a config, or contextual autoescaping may ask;
  nothing is evaluated because it could be. What may run and its
  budgets are the earlier spec's C2 and C5. *Tests:* the earlier spec's
  C1, C2, and C5 tests.

- **E5. Folding into output is opt-in** (`fold-opt-in`). Generated code
  keeps the code written, so it runs on every backend. A value replaces
  code only where a feature asks for it (autoescaping's plans today), and
  only if it's immutable, has no identity a program could observe
  (RFC 668), and is what run time would give (the earlier spec's C3).
  A lowering may choose an equivalent operation from syntactic constants
  alone (as `/` by a nonzero literal becoming a division that can't
  fail), the same way on every backend. *Tests:* `doPure { 1 + 2 }`
  keeps its addition in every backend's output; `x / 2` lowers the same
  way on all backends.

- **E6. Inlining is a declared translation** (`inline-declared`). A call
  is inlined only where its callee's declaration asks for it (today, core's
  `forEach` with a jump-transparent block, T12), and inlining is a
  lowering under E2: arguments evaluated once, in order, into locals;
  the body's result becomes the call's value; jumps in the block reach
  what the declaration says. Whether a call is inlined never changes
  what typing accepted or what the program does; backends may inline
  further as their own optimization. *Tests:* `forEach` with `break`,
  `continue`, and `return` in its block, on every backend; a
  receiver with a side effect evaluated once.

### Macros and tests

- **M1. Macros produce code, typed like code written by hand**
  (`macros-then-typing`). A macro sees syntax and may wait on facts
  (types, signatures, and checked values: the earlier spec's S7). Its
  output is typed and checked by T1 to T13 like any other code, in the
  unit it lands in. A macro never changes another unit's typing except
  through the declarations it makes. *Tests:* a test macro that reads a
  declaration's type and expands to code with a type error reports the
  error at the expansion; the object literal's macro still decides by
  the wanted type.

- **M2. Test blocks run as written** (`tests-as-written`). A test
  block's body is a function body: typed, checked, and translated like
  any other, with nothing folded (E5). An assertion is a call evaluated
  at run time on each backend, so `assert(1 + 1 == 2)` adds on every
  backend. RFC 662's concern, tests that fold to `assert(true)`, can't
  arise. *Tests:* a test of `1 + 1` with a constant operand; its
  generated code contains the addition on all backends.

### Order

- **O1. Per unit: expand, type, check, then evaluate** (`unit-order`).
  In the single loop (the earlier spec's S1), a unit is typed and
  checked once it has expanded; evaluation of its code waits for that
  (`Fact::Checked`). Whole-module work (module and top-level order,
  autoescaping) and code generation come after the loop. *Tests:* a
  macro that asks for a later declaration's value while an earlier unit
  is still expanding.

- **O2. Across libraries: signatures, not values** (`library-order`). An
  importer reads a library's exported declarations' types and
  signatures, after that library has settled once (the library cache).
  Compile-time evaluation may run an imported function only if its
  library settled with no errors. No value from another library is ever
  typing's input (T2). *Tests:* an importer's diagnostics are the same
  whether the dependency's functions are evaluable or not.

- **O3. Diagnostics are sorted** (`sorted-diagnostics`): by file, then
  position, deeper first (the earlier spec's S3), so no rule here leaks
  scheduling order.

### The tmpl validator

- **V1. The validator confirms** (`validator-confirms`). The validator
  checks tmpl against the types typing recorded. On a program typing
  accepted, a validator failure is a compiler bug: an internal error
  naming the rule and the node, and tests fail on it. On a program with
  errors, only error nodes may be untyped. *Tests:* every error-free
  settle case, funtest, and showcase library through the validator,
  with no failure (#697's branch has this for settle cases).

- **V2. tmpl never refuses typed code** (`no-not-yet`). `to_tmpl`
  translates everything typing accepted; a construct it can't translate
  is a typing error first (T4, T6) or a compiler bug, never a silent
  "not yet" exit. *Tests:* a corpus scan that no "not yet in tmpl"
  failure occurs on an error-free library.

## What changes from today

"Today" was main on 2026-12-10; #697 is `instantiated-argument-checks`,
164's branch `error-custom-kinds` (#714). *Now* gives main `12cf4206a`
(2026-12-29), where #697 has merged and #714 hasn't.

| Today | Rule | Cost and risk |
|---|---|---|
| An unknown type passes every check; gaps are silent ("unknown is never an error", `docs/internals/detail/03-typing.md`) | T4 | Finding every hole; a test-build assertion first, then the error. *Now:* in a library with no other error, an untyped expression is an error (t1679); with errors, unknown still passes |
| `is_subtype` may answer "can't tell", which passes (t1677: a class as `Console`) | T3 | *Now:* done (#697) |
| Fold leniency: a nullable constant fits non-null; `as` on a foldable value doesn't fail; `is` judged by the folded literal; a division a fold might fix isn't reported | T2 | Removed on 164's branch (its S10); t1678 then needs nothing. *Now:* still on main, until #714 |
| A null-valued name passes where non-null is wanted (t1669) | T7 | Fixed on #697 by a "folds to null" rule that T2 and T7 make unnecessary. *Now:* on main |
| A nullable value fits `AnyValue` at every site (t1674); Rust panics on it | T7 | A few new errors in user code. *Now:* still open |
| Operators and members on `AnyValue` or functions unchecked, then tmpl fails with no diagnostic (t1675) | T6, V2 | *Now:* done (#697) |
| Unjoined branches with nothing wanted are unknown, then backends stop (t1676) | T10 | Tom's L2 answer; small. *Now:* an `AnyValue` join (#697); the `@mayDowncastTo(false)` clause isn't (plan, open question 1) |
| A type parameter's bound read before it's set counts as `AnyValue` | T11 | Waits instead; may expose cycles |
| Generic arguments unchecked beside function literals | T11 | *Now:* done (#697) |
| The validator catches what typing missed | V1, V2 | Backstop tests, then fixes in typing |
| `if (DEBUG)` with an error in the dead branch: branch dropped as recovery | T2 (errors stay) | Q5: the drop may be unneeded |
| Float division of literals folded in tmpl | E5 | Q4: keep as a lowering or drop |
| `forEach` inlined in tmpl, jump semantics from a core flag | E6, T12 | None: named as a declared property |

**User code.** Newly errors, each with a fix the message names: a
nullable constant used as non-null (add `?? 0` or a check), a nullable
value as `AnyValue` (declare `AnyValue?`), operators or members on
`AnyValue` (cast first), branches with no useful join and nothing wanted
(declare a type), and code typing can't yet work out (T4; declare a
type). Most of these already fail today, later and worse: in tmpl, a
backend's compiler, or at run time. Nothing newly passes. The showcase
libraries need checking per step (libdiff); expected changes are few.

## Staged plan

Each step is its own change with its tests; none changes generated
code for an error-free program.

*Status, 2026-12-29:* step 1's guard is on main for error-free
libraries, as the error itself (t1679), not an assertion; its
validator backstop wasn't rechecked; step 2 waits on #714 and t1674;
step 3's operators, members, and joins are done; step 4's subtype half
is done, bounds not rechecked; steps 5 to 7 aren't started.

1. **See the holes** (T4, V1). A test-build assertion that an
   error-free library leaves no expression unknown, and the validator
   backstop over funtests and showcase libraries; both report, not
   fail, at first. Lists what's left.
2. **Types, never values** (T2, T7). Land 164's S10; then remove the
   nullable-`AnyValue` leniency and the folds-to-null rule.
3. **Close resolution and joins** (T6, T10, V2). Operators and members
   on `AnyValue`, unjoined branches, and "not yet" paths become errors.
4. **Decided checks and bounds** (T3, T11). A total subtype relation;
   bounds wait instead of defaulting.
5. **Unknown means error** (T4). The step-1 assertion becomes the error
   and fails tests.
6. **With the loop** (E1 to E4, M1, O1, O2). As the earlier plan's
   chunks 5 and 6 land, evaluation runs only on checked units, and the
   "evaluation off" flag guards E3.
7. **Inlining declared** (E6, T12), with RFC 662's decorations if the
   team wants more than the jump-transparent block.

## Decisions (Tom, 2026-12-10)

Tom accepted the recommendations below for now, with two directions
for later work.

1. **`Never<T>`** (T5): a `Never<A>` where a `B` is wanted is an error;
   it fits only where `T` fits. Make it an error now.
2. **Joins with several best supertypes** (T10): an error asking for a
   declared type. A unique least supertype is still inferred, even when
   it's `AnyValue`; only a tie between unrelated best supertypes is an
   error.
3. **T4's error:** a test-build assertion until the corpora are clean,
   then the error.
4. **Float folding in tmpl** (`1.0 / 2.4`): it exists only to show a
   division can't fail; once RFC 164 makes division by zero a panic,
   drop it, and the division stays in the output.
5. **Dead-branch dropping** (`drop_dead_branches`): errors in dead
   branches are always reported. The pass is recovery that reads a
   value to decide what code exists; remove it once every backend
   compiles error nodes in branches. *Direction:* general pruning of
   checked dead branches, independent of errors, like the pruning of
   unused top-level members, may come in a later effort.
6. **Declared inlining** (T12, E6): the jump-transparent block is
   enough for now. *Direction:* Temper leans toward inlining by default,
   with ways to say when inlining isn't wanted, and needs a path to
   general macros; E5 and E6 are to be revisited with RFC 662 then.
7. **Tests' assertions on backends:** M2 is a consequence of E5, not a
   rule about tests; state it that way so nothing is test-specific
   (open for Mike: whether "nothing folds unless asked" generalizes to
   his cases). A per-test report of assertions reached on each backend
   ([662's note](../../662-clear-call-inlining/tom/claude-tests-on-backends.md))
   is parked, outside this work.
