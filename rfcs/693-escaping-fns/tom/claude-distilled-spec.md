# Non-escaping function parameters: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-29, for
[#693](https://github.com/temperlang/temper/issues/693). A draft for
Tom, complete against Temper's `main` (12cf4206a); nothing is built yet.
Tom chose the direction on 2026-12-29: function parameters don't escape
unless marked. The numbers behind it are in
[claude-escape-study.md](claude-escape-study.md),
[claude-thoughts.md](claude-thoughts.md) describes the options, and
[claude-spec-review.md](claude-spec-review.md) is the review this
revision answers.

Code and tests cite a rule by its name, as `escape-uses`, not its
number. "Proposed tests" at the end lists each rule's tests.

A value *escapes* a call if anything can still reach it after the call
returns. A *function value* is a value of a `@fun` interface type or its
nullable (bare function types are an error on `main`).

## Rules

- **E1. `non-escaping-default`: function parameters don't escape.** A
  function-valued parameter doesn't escape the call unless it's marked
  (E2). That holds for every function's and method's, exported or not:
  an interface method's, a `@fun` interface's `apply`'s, a function
  literal's, a generator function's, and a `@connected` declaration's
  (E6). Two kinds of parameter store what they get, so they may escape
  with no mark:
  - a **constructor's** (the short form `class C(f: Mapper)` too);
  - a `var` property's **implied setter's**, which takes its value as
    the property does (a setter someone writes follows E1 like any
    method).

  A parameter of any other type may escape, as today: an object, a
  `List`, `AnyValue`, or a type parameter whatever its bound. A field,
  module variable, or local of a function type holds an ordinary value.
  Outside an overriding method's own body, its parameters escape as
  they do in the root declaration it overrides, as declared there: a
  parameter declared `T` escapes even where `T` is `Handler`.
- **E2. `may-escape-mark`: `@mayEscape` lets a parameter escape.**
  `let on(@mayEscape handler: Handler): Void { handlers.add(handler) }`.
  The mark is the parameter's declaration, so it's checked for E5 and
  is part of the host signature (E7), whether or not the body keeps the
  value. It's an error on anything E1 doesn't make non-escaping, and on
  a function literal's parameter, which takes its escape from its
  target's `apply`. A parameter can't be both `@mayEscape` and
  `@inlineUnrealizedGoal`, whose inlining needs a block that can't
  escape.
- **E3. `non-escaping-values`: what's non-escaping, and its owner.** A
  value is non-escaping if it is:
  - a non-escaping parameter, *owned* by its function or literal;
  - a local that may hold one, by any assignment or initializer;
  - an `if`, `when`, `orelse`, `do { }`, or `??` that may give one, or a
    conversion `I(f)` of one;
  - a function literal or local function that captures one.

  A value made from others is owned by the innermost owner among them.
  A function literal that captures none is an ordinary value, even when
  it's passed to a non-escaping parameter.
- **E4. `escape-uses`: a non-escaping value may only be used in place.**
  It may be:
  - called, or compared with null (`f == null`, `f != null`);
  - passed to a parameter that doesn't escape, through a function value
    too, as its interface's `apply` declares;
  - assigned to a local of its owner or of a function nested in it, or
    captured by a literal or local function nested in its owner (E3);
  - a branch's value or a conversion's operand (E3), used as this rule
    allows.

  Every other use is an error, at the use, naming the value and how it
  would escape: stored in a field, property, or module variable; put in
  a list or object literal; passed to a parameter that may escape (a
  constructor's, a `T` one as `ListBuilder.add`'s, a marked one); thrown;
  returned, from a literal too, which keeps every call's result
  ordinary; or used in a *pausing body* (a generator function's or
  literal's, or an `async` block), which runs after the call that makes
  it. Assigning one to a local outside its owner is an error too, so
  `walk { cb => saved = cb }` is.

  The check walks each top-level declaration once, nested literals
  included, from declarations alone, and checks every Temper body,
  connected or not. It's flow-insensitive: a local that may hold a
  non-escaping value anywhere in its scope is non-escaping everywhere.
- **E5. `escape-variance`: a stand-in may escape no more than what it
  stands for.** Wherever a function stands for a declaration (an
  override or implementation for the method, a function reference or
  literal for a `@fun` interface's `apply`, or a function value `v` in a
  conversion `I(v)` for `I`'s `apply`), each of its parameters may
  escape only if the matching one may. So an override can't add
  `@mayEscape`, but may drop it, and its own body is then checked as
  not escaping; overriding several methods, a parameter may escape only
  if it may in each. `keep<T>(x: T)` can't be a `Visit` whose `cb`
  doesn't escape, nor a `Keep` that marks `cb` be converted to `Visit`.
- **E6. `connected-declarations`: host code keeps the declared
  promise.** A `@connected` declaration's parameters follow E1 and E2,
  core's, std's, and a library's own. Temper can't check host code, so
  each connected implementation must not keep a parameter its
  declaration says doesn't escape, nor may host code that implements an
  exported interface. Rust's types enforce this (E7); in C++, keeping
  one is undefined behavior, as keeping any borrowed reference is.
  Core's connected callbacks (`map`, `filter`, `join`, `sort`,
  `sorted`, `reduce`, `reduceFrom`, `reduceFromIndex`, `forEach`,
  `toListWith`, and `toListBuilderWith`) all don't escape.
- **E7. `host-escape-signatures`: the mark is part of the host
  signature.** Each parameter that doesn't escape (by its root
  declaration, E1), exported or not, reaches the host as a borrowed
  function where the host has one (table below), and each other
  function-valued one as an owned function. An override takes its root
  declaration's host type. Adding or removing the mark on an exported
  function's or interface method's parameter is a breaking change: it
  changes the Rust and C++ types, and in Temper adding it breaks callers
  that pass non-escaping values, while removing it from an interface's
  parameter breaks implementations that keep it. `temper.keep` records
  each exported function-valued parameter's escape (RFC 677), keyed by
  its qname, so a change is reported.

  | Backend | Non-escaping parameter | Its argument | Escaping parameter, field, or local (today) |
  |---|---|---|---|
  | C++ | `temper::core::FnRef<R(A…)>` by value: a function pointer and a context pointer, as C++26's `std::function_ref` | a lambda capturing by reference, `[&]`, its assigned captures plain locals | `std::function<R(A…)>`, a `const &` parameter; a lambda capturing by value, `[=]`, its assigned captures `std::shared_ptr` cells |
  | C# | as today | as today | a `Func` or `Action` |
  | Java | as today | as today | the role's interface |
  | JavaScript | as today | as today | a function |
  | Lua | as today | as today | a function |
  | Python | as today | as today | a `Callable` |
  | Rust | `&dyn Fn(A…) -> R` | `&\|…\| …`, borrowing its captures, assigned ones in `Cell` or `RefCell` locals | `Arc<dyn Fn(A…) -> R + Send + Sync>`; `Arc::new(move \|…\| …)`, assigned captures `Arc<RwLock<…>>` cells |

  A nullable non-escaping parameter is the backend's nullable of the
  borrowed type: Rust's `Option<&dyn Fn…>`, C++'s
  `core::NullableParam<FnRef<…>>`. Garbage-collected backends change
  nothing: there, the rules only make Temper code mean the same on every
  backend. A backend may still use them to inline a block or skip a
  closure's allocation.

## Could be simpler

Seven rules, most of them short. Where they could shrink:

- **No setter exception for written setters** (Tom, 2026-12-29): no
  corpus code has a function-valued setter, so one that keeps a
  function is marked like any method. Implied setters can't be marked,
  so E1 lets them escape.
- **Treat every non-function parameter as escaping,** and never infer
  more for type parameters or `AnyValue`. This keeps generic helpers
  (`identity(f)`) out of reach, but no corpus code needs them.
- **Ban captures instead of E3's capturing literals.** Simpler to
  check, but a literal that wraps a callback (`xs.map { x => f(x) }`
  inside a function taking `f`) is common, so it stays.

## Why

- **Strict defaults.** Temper already picks the safe default and makes
  the unusual case say so: `let` is constant, fields are private. A
  stored callback is the unusual case: checked with these rules, std,
  the nine showcase libraries, Temper's testkit programs and funtests,
  and its docs need 9 marks in all (Migration).
- **What it buys.** A closure that can't outlive its call can't close a
  reference cycle (RFC 659); what the cycle checker needs is whether a
  literal is passed straight to a non-escaping parameter, which tmpl
  records, and 5,154 of the libraries' and std's 5,212 literals
  (98.9%) are. In Rust it saves an `Arc` allocation, captured clones,
  lock cells, and the `Send + Sync` bound at each call; in C++ a
  `std::function` per call and the template instantiations behind it.
  Celvet's test unit, with 1,614 `Test.assert` lambdas, took about
  1.5 GB less compiler memory in an experiment without `std::function`,
  but not with `FnRef`, whose converting constructor is still a
  template per lambda: remeasure with `FnRef` before the RFC quotes a
  figure.
- **On the parameter, not the interface.** The same `Mapper` doesn't
  escape `list.map(f)` but escapes a lazy iterator's `map` that keeps
  `f`, so escaping is a use's property, as in Swift.
- **Declared, not inferred.** 12 of the libraries' and std's 19
  non-constructor function parameters are host API, where the mark
  changes types and must be stable, so it's declared. Inferring it for
  internal functions would save no edits: all 7 internal ones never
  escape.
- **Strict storing.** Storing in any object, even one made in the call
  that never leaves it, counts as escaping. Relaxing that changes no
  function parameter in the corpus, and relaxing later breaks nothing.
- **No invocation counts.** No corpus code would use `@called` or
  `@calledMany` (3 lambdas assign a capture at all, each set
  beforehand), `@called` needs real flow analysis that Kotlin left
  unchecked, and Rust's borrowed `&dyn Fn` covers `FnOnce` and `FnMut`
  alike. When in doubt, leave it out.
- **Functions only.** Other parameters never escape often (78%), but
  only Rust would gain, and it can gain without marks: an internal
  function can borrow every object, string, and list parameter and
  clone only where its body keeps one. That's backend work, not part
  of this RFC.
- **Pausing bodies.** A generator's body, and an `async` block's, runs
  after the call that makes it, and Temper lowers them to state
  machines with heap-held locals on some backends, so borrowing across
  a pause would need lifetimes. One use rule covers both, and generator
  functions' parameters need no exception. The libraries have no
  generators; of the 24 generator literals in Temper's tests, one
  (`ticks`) captures a callback.
- **The name** follows `@mayDowncastTo`: the mark grants the callee
  leave to keep the value, and a marked parameter needn't escape (E5),
  so `@escaping`, Swift's name, would claim more than it means.

## Implementation notes

- **Where it lands:** a typing check after calls are resolved, beside
  `typing/definite.rs`, walking each top-level declaration once with
  the callee signatures typing recorded and each value tagged with its
  owner (on the `checked-results` branch, it sits beside
  `typing/unused.rs`, and the name also follows that branch's
  `@mayIgnoreResult`). tmpl's function signatures carry one escape flag
  per parameter, taken from the root declaration, so backends needn't
  redo the analysis. The declarations lowering synthesizes, as
  `safeAdaptGeneratorFn`'s step, are flagged escaping.
- **Messages** name the value and how it would escape, with the fix
  where there is one: "`f` can't escape this call, so it can't be
  stored; mark the parameter `@mayEscape`", "…can't be passed to `on`'s
  `handler`, which may escape", "…can't be used after a `yield`", "…can't
  be assigned to `leak`'s `saved`, which outlives this literal's call".
  The mark is suggested only for the checked function's own parameter.
  `@mayEscape()` is "Write `@mayEscape` without parentheses", and still
  marks.
- **Rust:** `fn_arg` and `takes_fn` already pass `&dyn Fn` to core's
  connected members; they'd extend to every non-escaping parameter,
  and a parameter's own type becomes `&dyn Fn`. A role's alias is the
  owned type (`pub type IntOp = Arc<…>`), so a borrowed parameter spells
  its type out (a second alias can come later if hosts want one).
  - **Every E3 value lowers borrowed.** Each literal or owned value a
    borrowed local may hold gets a named owner local in that local's
    scope (`let lit1 = |x| x + 1; g = &lit1;`), since `g = &|x| x + 1`
    borrows a dropped temporary. A recursive group that captures a
    borrowed value takes a lifetime, `struct WalkerGroup<'a>`.
  - **Captured cells:** a captured local needs a cell unless every
    literal that captures it, at any depth, is lowered borrowed; then
    it's a `Cell` (for `Copy` types) or `RefCell` local, since two
    literals assigning it can be live at once (`f(fn { x += 1 }, fn { x
    += 2 })`). A `RefCell` is never borrowed across a call.
  - **Fields and module variables** are copied into a call-scoped
    temporary before they're borrowed (`let tmp =
    self.handler.read().clone(); run(&*tmp)`): holding the `RwLock`
    guard across the call deadlocks a callee that sets the field.
  - **Adapters:** a function reference or conversion whose host type
    differs from its target's (owned for borrowed, or the reverse) is
    wrapped in a closure (`|x| helper(&*x)`), as an override taking its
    root's type passes a borrowed parameter on as owned.
- **C++:** the output keeps to C++14, which has no `function_ref`, so
  core's runtime adds `FnRef`, a non-owning callable reference
  constructible from any callable (header only). A `FnRef` is made only
  from a named callable or as an argument, never from a temporary it
  outlives: each literal a borrowed local holds gets a named `auto`
  local first. Fields and module variables are copied into a temporary
  first (`auto tmp = this->handler; run(tmp);`), so a callee that
  reassigns or frees them doesn't change the call. The cell rule is
  Rust's: `assigned_captures` makes no cell for a capture only borrowed
  literals reach.
- **Literals** passed straight to a non-escaping parameter become
  borrowed host functions whether or not they capture a non-escaping
  value; a literal passed elsewhere stays owned. tmpl records this per
  literal, and it's the fact RFC 659's cycle checker uses.
- **Kotlin differences:** Kotlin Temper accepts what E4 rejects, so the
  change goes in Temper's own Kotlin differences doc
  (`docs/inconsistencies.md`) and in the release notes, beside E7's
  host signature change.
- **Vetting:** the README's micro language, with one more instruction,
  a call whose effect comes from the callee's marks, models E4; a
  bounded counterexample search, then a Lean proof as RFC 659's model
  did, would show the checks hold for callers too. The search stays as
  a test once it exists.

## Migration

Checked mechanically with these rules, over tmpl from std, the nine
showcase libraries (with their tests), 26 of the 28 testkit programs
(`modules` and `jumps.tmpl` read by hand), and all 88 funtest cases,
plus the docs' examples read by hand, 9 parameters need `@mayEscape`; no literal needs a change,
and core needs none:

- **Libraries (3):** Celvet's `kubernetesAuthorizer` and
  `kubernetesRequestResource` (`authorizer`), and Kelpto's
  `MarkdownRenderer.withCodeHighlighter`. All are exported.
- **Testkit (4):** `async-turns`'s exported `ticks` (`each`, captured by
  its generator), and `functions`'s `twice` (returns a literal capturing
  `f`), `orNever` (returns `maybe ?? …`), and `checkOf` (returns
  `IntCheck(maybe ?? …)`).
- **Funtests (2):** `functions/constructor-callbacks`'s `makeHi` (passes
  `ha` to `new Hi`) and `functions/locals`'s `Hub.onAction` (adds
  `handler` to a `ListBuilder`).

The Rust and C++ host signatures of every exported non-escaping
parameter change once (E7), which goes in the release notes;
`async-turns`'s host tests, which pass owned functions to `keptOr`,
`passing`, `orderedBy`, `mappedAll`, `guarded`, and `wideApplied`, change
with them.

## Decided (Tom, 2026-12-29)

- **Owners are tracked** (E3/E4), so `@mayEscape` stays rare; the
  owner cases (locals in nested literals, reassignment, recursion) get
  thorough tests.
- **Overrides match their root declaration;** implied setters may
  always escape.
- **Name:** `@mayEscape`.
- **Rust:** `&dyn Fn`.
- **C++:** core's own `FnRef`, a small type accepting any callable (a
  host's `std::function` too). Other libraries may want to alias it.
- **`@connected` (E6):** trusted: a connected declaration's marks are
  taken as true.
- **Setters:** no exception for setters people write.
- **Isolates and actors:** a separate property, out of scope; one line
  in the RFC says so.
- **`@inlineUnrealizedGoal`:** stays a separate, explicit core marker
  (like Kotlin's `inline`): inlining and not escaping aren't the same
  thing. E2 only checks it isn't combined with `@mayEscape`.

## Open questions

None.

## Proposed tests

Settle cases in a new `crates/temper-frontend/tests/settle/escaping.cases`
unless another file is named, testkit programs, and the backends' host
tests. A name starting "…" shares the start of the name before it.

- **Generated matrix.** A small script writes the `.cases` file: every
  E3 source (a parameter, a nullable one, a local, each branch form, a
  conversion, a capturing literal, a local function, a literal nested in
  a literal) against every sink E4 names (a field, a property, a module
  variable, a list literal, an object literal, a constructor argument, a
  `T` parameter, an `AnyValue` parameter, a `@mayEscape` parameter, a
  return, a literal's return, a throw, a pausing body, an enclosing
  function's local), expecting an error at each pair and none for the
  allowed uses.
- **Sweep.** With the check on and Migration's 6 testkit and funtest marks added, every
  funtest, testkit program, docs example, and core and std build with no
  escape error (a test of its own, since the harness translates past
  errors); the libraries get the same from their own CI.
- **Sanitizers.** C++'s sanitizer build runs the `escaping` and
  `callback-changes` testkit programs, where a dangling `FnRef` shows.

| Rule | Proposed tests |
|---|---|
| `non-escaping-default` | "a function-valued parameter can't be stored without a mark", "…nullable too", "…of an interface method, a `@fun` interface's `apply`, a function literal, and a generator function", "a constructor's function parameter may be stored with no mark, the short form too", "a `var` property of a function type may be set, abstract too" (and its Rust and C++ goldens), "a written setter's function parameter needs the mark to be stored", "a field or module variable of a function type is an ordinary value", "an object, list, or type-parameter parameter may be stored, as today", "an override's parameter declared `T` in its root escapes where `T` is a role", "a default value's literal may capture an earlier non-escaping parameter" |
| `may-escape-mark` | "`@mayEscape` lets a parameter be stored, returned, and passed on", "a marked parameter that isn't kept is fine", "`@mayEscape` on a constructor's or non-function parameter is an error", "…on a function literal's parameter is an error", "`@mayEscape()` is an error that still marks", "`@mayEscape` with `@inlineUnrealizedGoal` is an error" |
| `non-escaping-values` | "a local assigned a non-escaping parameter is non-escaping, wherever it's assigned", "an `if`, `when`, `orelse`, `do`, or `??` that may give one is non-escaping", "a conversion `I(f)` of one is non-escaping", "a literal capturing a non-escaping parameter is non-escaping", "…a local function too", "a literal capturing none may be stored after it's passed to a non-escaping parameter" |
| `escape-uses` | "a non-escaping parameter may be called, compared to null, and passed to a non-escaping parameter", "…passed through a `@fun` value whose `apply` doesn't let it escape", "storing one in a field, property, or module variable is an error that suggests the mark", "putting one in a list or object literal, a `new` argument, or a builder is an error", "returning one, from a literal too, is an error", "passing one to a marked, constructor, `T`, or `AnyValue` parameter is an error", "`Consumer<Handler>` can't receive one", "a literal's parameter can't be assigned to its caller's local", "a literal capturing one may be passed to a non-escaping parameter but not stored", "a generator or `async` block using one is an error", "a local's escape is decided over its whole scope", "an escaping value that isn't this function's parameter gets no mark suggestion"; testkit `escaping` (new): non-escaping callbacks passed on, held in locals assigned from literals and branches, wrapped in literals that assign captures, captured by recursive local functions, and called in loops, with output the same on every backend |
| `escape-variance` | "an override may drop `@mayEscape`, but not add it", "overriding two methods, a parameter may escape only if it may in both", "a generic function `keep<T>(x: T)` can't be a `@fun` value whose `apply` doesn't let `x` escape", "a `@fun` value marking its parameter can't be converted to one that doesn't", "…but a reference or conversion may keep less" |
| `connected-declarations` | "core's list, string, and map callbacks don't escape, and accept non-escaping values" (`builtins.cases`), "a connected member with a Temper body is checked", "a library's `@connected` function parameter follows the default"; the Rust host test `interop.rs` passes a borrowed closure to a connected callback |
| `host-escape-signatures` | Rust goldens: a non-escaping parameter as `&dyn Fn`, its literal as `&\|…\|` with no `Arc` or `RwLock`, a marked one as `Arc<dyn Fn … + Send + Sync>`, a nullable one as `Option<&dyn Fn…>`, a role's borrowed parameter spelled out, an override dropping the mark keeping its root's type, a `Sink<Handler>` implementation, a `@fun` whose `apply` takes a function, a field passed through a temporary, a borrowed local holding a literal through a named owner, and a recursive group with a lifetime; C++ goldens: `FnRef` with `[&]` captures and no cells, a marked one as `std::function` with `[=]`, a nullable one as `NullableParam<FnRef<…>>`, and the same override, field, local, and group shapes; host tests `interop.rs` and `interop.cpp` calling an exported non-escaping function with a host lambda, and a marked one with a stored one; `async-turns`'s host tests with borrowed functions; other backends' goldens unchanged; testkit `callback-changes` keeps its output, with a case where a borrowed field's callee sets the field, and one where a borrowed literal assigns a capture an escaping literal reads; a `temper.keep` record of an exported parameter's escape, and a reported change when the mark is added |
