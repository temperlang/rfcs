# Review of the distilled spec

By Claude Code (Claude Opus 5.5), 2026-12-29: an independent review of
[claude-distilled-spec.md](claude-distilled-spec.md), read as a spec a
team would implement and test from, against Temper's `main`
(12cf4206a, read-only) and the
[study](claude-escape-study.md). Tom's decisions under "Decided" stand;
findings 3 and 4 say where two of them, as worded, break something.

Findings are ranked, most serious first. Each has an example and a
suggested fix.

## 1. A literal's parameter can escape into an enclosing function's local (soundness)

E4 lets a non-escaping value be "assigned to a local", and E3 then makes
that local non-escaping. But a local captured from an *enclosing*
function outlives the literal's call:

```temper
@fun interface Visit(cb: Consumer<Int>): Void;
let walk(v: Visit): Void { v { (i: Int): Void => console.log(i.toString()) } }

let leak(): Void {
  var saved: Consumer<Int>? = null;
  walk { cb => saved = cb };   // allowed by E4: assigned to a local
  saved?.apply(1);             // cb's call is over: in Rust and C++ a dangling borrow
}
```

`cb` is borrowed from `walk`'s frame (`&dyn Fn`, `FnRef` to a `[&]`
lambda), so the last call reads freed memory in C++ and doesn't compile
in Rust. The check is described as "local to one function body", which
doesn't say which body a nested literal's assignment counts in.

**Fix.** Give every non-escaping value an *owner*: the function (or
literal) whose call it can't outlive. It may be assigned only to locals
of its owner or of functions nested in it, and captured only by literals
nested in its owner. Say the check walks each top-level declaration once,
nested literals included, with each value tagged by its owner. Add the
settle case above.

**Resolution.** Applied. E3 gives each non-escaping value an owner, E4 allows assigning it only to locals of its owner or functions nested in it, and the check walks each top-level declaration once with nested literals. Test: "a literal's parameter can't be assigned to its caller's local". The sweep's checker caught the example.

## 2. E5 checks only marks, so implicit escape slips through references, conversions, and generator literals (soundness)

E5 compares `@mayEscape` marks. But E1 also makes type-parameter,
`AnyValue`, and constructor parameters escape with no mark, and E5 never
compares those:

```temper
@fun interface Visit(cb: Consumer<Int>): Void;
let kept = new ListBuilder<AnyValue>();
let keep<T>(x: T): Void { kept.add(x) }      // x: T may escape, unmarked

let run(v: Visit, f: Consumer<Int>): Void { v(f) }   // fine: cb doesn't escape
run(keep, myCallback);                               // keep as a Visit: f is kept
```

Two more places where a function value takes an interface aren't
covered at all:

- **Conversions.** `Visit(k)` converts any value that fits `Visit`'s
  `apply` (types.md, "Functional interface"). With
  `@fun interface Keep(@mayEscape cb: Consumer<Int>): Void`, `Visit(k)`
  for a `Keep` value `k` must be an error, and E5 doesn't say so. E3
  also doesn't say a conversion `Visit(f)` of a non-escaping `f` is
  non-escaping, so `this.v = Visit(f)` stores `f`.
- **Generator literals.** E1 says a generator function's parameters may
  always escape, and E2 says a literal's parameters take their marks
  from its target. A generator literal whose target's `apply` has a
  non-escaping function parameter gets both:
  `@fun interface Steps(cb: Consumer<Int>): SafeGenerator<Int>;` with
  `{ (cb): GeneratorResult<Int> extends GeneratorFn => yield 1; cb(2) }`
  keeps `cb` past the call.

**Fix.** Define once: a parameter *escapes* unless E1 makes it
non-escaping and it isn't marked. Then state E5 as "wherever a function
or function value stands for a declaration (an override, an
implementation, a function reference, a literal, or a conversion
`I(v)`), each of its parameters may escape only if the matching one
may", and add escape to types.md's "fits" rule (each parameter "takes at
least what *apply*'s does"). Tests: each of the three examples.

**Resolution.** Applied as one rule. E5 now covers every stand-in (override, implementation, reference, literal, conversion) by "may escape", which E1 and E2 define once, so `keep<T>` as a `Visit` and `Visit(k)` of a `Keep` are errors. E3 makes `I(f)` non-escaping. The generator-literal case goes away with finding 11's pausing-body rule. I didn't edit types.md's "fits" rule, since this RFC only proposes; the implementation notes don't need it either, because E5 states it.

## 3. An override's host type can't follow its own narrower escape (Decided: Rust `&dyn Fn`, C++ `FnRef`)

E5 lets an override drop `@mayEscape`, "which then doesn't escape", and
E7 gives each non-escaping parameter a borrowed host type. In Rust and
C++ an override must keep the overridden signature, so the two rules
conflict:

```temper
interface Bus { on(@mayEscape h: Handler): Void; }
class Quiet extends Bus { public on(h: Handler): Void { h() } }   // allowed by E5
```

E7 gives `Bus::on` an `Arc<dyn Fn() + Send + Sync>` and `Quiet`'s impl a
`&dyn Fn()`, so the trait impl doesn't compile. The same happens with
generic interfaces instantiated with a function type:
`interface Sink<T> { put(x: T): Void }` and
`class S extends Sink<Handler> { public put(x: Handler): Void {…} }`. By
its own declared type, `x` is non-escaping (E1), but the trait's `put`
takes `T = Arc<dyn Fn…>`.

**Fix.** Split the check from the representation. The checker may hold
an override to the narrower promise, but the host type, and whether a
parameter escapes for E1's purposes, come from the root declaration's
*declared, uninstantiated* type: a parameter declared `T` escapes even
where `T` is `Handler`. State it in E1 and E7. Tests: Rust and C++
goldens for both examples. Function references and conversions whose
escape differs need an adapter closure in Rust and C++
(`|x| helper(&*x)`); say so in the implementation notes.

**Resolution.** Applied. E1 says that outside an override's own body, its parameters escape as in the root declaration, as declared there (`T` escapes even where it's `Handler`), and E7 gives an override its root's host type. Adapters are in the implementation notes. The goldens for both examples are in the tests.

## 4. Implied setters of `var` properties can't be marked (Decided: no setter exception)

The decision covers explicit setters, where a mark can be written. A
`var` property of a function type has an implied setter whose parameter
nobody can mark:

```temper
class Button(public var onClick: Handler) {}
let b = new Button(fn () {});
b.onClick = fn () { console.log("hi") };   // implied setter's parameter: non-escaping by E1
```

By E1 the implied setter's parameter doesn't escape, so its own body (it
stores the value) fails E4, and E7 gives host code a setter
`set_on_click(&dyn Fn())` that can't store anything. The same goes for
an interface's abstract `var` property of a function type.

**Fix.** One line in E1, beside constructors: "a property's implied
setter takes its value as the property does, so it may escape". That
keeps "no exception" for setters people write. Test: the example, in
settle cases and in Rust and C++ goldens.

**Resolution.** Applied. E1 adds implied setters beside constructors. "No setter exception" now covers setters people write, and the Decided list says so. Tests are in the settle cases and the Rust and C++ goldens.

## 5. The migration count isn't measured under the spec's rules, and misses code with generators (evidence)

- **The corpus left out testkit programs, funtests, and docs examples**,
  and some do what E4 forbids. Testkit's `async-turns` exports
  `ticks(n: Int, each: Tick): SafeGenerator<Empty>`, whose generator
  literal captures `each`. Under E4 that's "captured by a generator
  function", so `ticks` needs `@mayEscape each`, and its Rust and C++
  host tests keep the owned type. The spec says "the corpus has no
  generators or `async` code yet", which holds for the libraries but not
  for Temper's own tests.
- **The study's checker is laxer than E4.** It let a list literal "hold"
  a function without escaping, and passed a value through "a call that
  returns its argument". E4 makes both errors, and passing to any
  type-parameter parameter (`identity(f)`, `Pair`, `ListBuilder.add`) an
  escape. So "29 of 36 never escape" and "3 marks" are measured under a
  different rule than the one proposed. They're probably right, but
  nobody has checked.

**Fix.** Rerun the study's script with E4's exact rules, plus findings 1
and 2, over the libraries, core and std, every funtest, every testkit
program, and every docs example. Publish the list of new errors, which
becomes the migration list. Make the same sweep a test (finding 9).

**Resolution.** Done. A new checker applies the revised rules with no inference. It covered std, the nine libraries with their tests, 26 of 28 testkit programs, and all 88 funtest cases, and I read the docs' examples, `modules`, and `jumps.tmpl` by hand. It found 9 parameters to mark: Celvet 2, Kelpto 1, testkit 4 (`ticks`, `twice`, `orNever`, `checkOf`), and funtests 2 (`makeHi`, `Hub.onAction`). It found no unknown uses and no literal that needs a change. Spec Migration, "Proposed tests" (Sweep), and the study are updated.

## 6. Borrowing a field's function across a call deadlocks in Rust and can use freed memory in C++ (backend)

The implementation notes say passing a field's `Arc` to a borrowed
parameter is `&*self.f`. Rust's backend keeps `var` fields in
`RwLock`s (`translate/classes.rs`), so borrowing one across the call
holds the read guard, and a callee that sets the field deadlocks. That's
the failure `callback-changes` exists to catch ("Rust once
deadlocked"):

```temper
class Ui(public var handler: Handler) {
  public fire(): Void { run(handler) }   // run(h: Handler) calls h, which may set ui.handler
}
```

In C++, a `FnRef` made from the field's `std::function` points at the
field. If the callee reassigns it, later calls of the parameter run the
new function, though Temper passed the old value. If the callee drops
the last `shared_ptr` to the object, that's a use after free.

**Fix.** Implementation note: a function value that isn't a local
(a field, a property's result, or a module variable) is copied into a
call-scoped temporary first (`let tmp = self.f.read().clone();
run(&*tmp)`, `auto tmp = this->handler; run(tmp);`), and only locals and
parameters are borrowed directly. Test: add the case above to
`callback-changes`, and run it under C++'s sanitizer build in CI.

**Resolution.** Applied in the implementation notes: fields and module variables go through a call-scoped temporary in Rust and C++. `callback-changes` gets the case, and C++'s sanitizer build runs it.

## 7. Non-escaping locals and local functions need lowering rules in Rust and C++ (backend)

E3 lets a local hold a non-escaping value, and lets a local function
capture one. The implementation notes cover only literals passed
straight to a parameter. The other shapes don't lower as written:

```temper
let pick(f: Mapper<Int, Int>, c: Boolean): Int {
  var g = f;
  if (c) { g = fn (x) { x + 1 } }   // Rust: `g = &|x| x + 1;` borrows a temporary (E0716)
  let walker(i: Int): Int { if (i > 0) { walker(i - 1) } else { g(i) } }
  walker(3)
}
```

- **Rust.** A borrowed local assigned a literal, an `if` value, or an
  owned call result borrows a temporary that's dropped at once. A local
  function that captures a `&dyn Fn` can't become the usual
  `Arc<dyn Fn + Send + Sync>`, which needs `'static` and `Sync`. A
  recursive group (`translate/groups.rs`) puts its captures in a struct,
  which then needs a lifetime parameter, `struct WalkerGroup<'a>`.
- **C++.** A `FnRef` local made from a lambda temporary dangles at the
  end of its statement, the well-known `function_ref` pitfall. A `FnRef`
  made from a `FnRef` of another signature also points at a temporary.

**Fix.** Implementation notes: every E3 value is lowered borrowed. Each
literal or owned value that a borrowed local may hold gets a named owner
local in the borrowed local's scope (`let lit1 = |x| x + 1; g = &lit1;`,
`auto lit1 = [&](…){…}; FnRef<…> g = lit1;`). Groups take a lifetime
when they capture a borrowed value. A `FnRef` is made only from a named
callable or as an argument. Tests: Rust and C++ goldens and runs for
each shape, under sanitizers for C++.

**Resolution.** Applied in the implementation notes: every E3 value lowers borrowed, with named owner locals, groups take a lifetime, and a `FnRef` is made only from a named callable or as an argument. Goldens cover each shape, and the testkit `escaping` program runs them.

## 8. The cell rule for assigned captures is stated too loosely (backend)

The note says `assigned_captures` "stops making cells for captures only
non-escaping literals assign". A local that a non-escaping literal
assigns but an escaping literal reads still needs its cell:

```temper
var count = 0;
let report: Supplier<Int> = fn () { count };   // stored: escapes, copies count
let ys = xs.map { x => count += 1; x };        // passed straight: borrowed, assigns count
this.report = report;                          // must see the new count
```

**Fix.** "A captured local needs a cell unless every literal that
captures it, at any depth, is lowered borrowed." Rust's `RefCell` cells
also must never hold a borrow across a call
(`*x.borrow_mut() = g(x.borrow().clone())` panics if `g` reads `x`).
Say both. Test: the example's output on every backend.

**Resolution.** Applied: the cell rule is "unless every literal that captures it, at any depth, is lowered borrowed", and a `RefCell` is never borrowed across a call. `callback-changes` gets the example.

## 9. The proposed tests don't cover the cross product of sources and sinks (testability)

The table has about forty hand-written cases. A checker that misses one
source in one sink (a `do { }` value into a constructor, say, or a
local function into a list literal) passes them all, and findings 1
to 4 would pass them too.

**Fix.**

- **Generate the matrix.** Sources: a parameter, a nullable one, a
  local, each branch form (`if`, `when`, `orelse`, `??`, `do`), a cast,
  a conversion `I(f)`, a capturing literal, a local function, and a
  literal nested in a literal. Sinks: a field, a property, a module
  variable, a list literal, an object literal, a constructor argument, a
  `T` parameter, an `AnyValue` parameter, a `@mayEscape` parameter, a
  return, a literal's return, a throw, a generator's capture, `async`'s
  capture, and an enclosing function's local. Expect an error at every
  pair, and none for the allowed uses. A small generator script writes
  the `.cases` file.
- **Make the bounded counterexample search a test,** not only vetting:
  random micro-language programs, translated to Temper, where any
  accepted program that leaks is a failure.
- **Add the sweep from finding 5** (no unexpected errors over funtests,
  testkit, docs, core, std, and the libraries).
- **Add the missing cases:** findings 1 to 4, 6, and 7; default values
  (`let run(f: Consumer<Int>, g: Consumer<Int> = fn (x) { f(x) })`);
  a `@fun` whose `apply` takes a function
  (`Arc<dyn Fn(&dyn Fn(i32)) + …>`, `std::function<void(FnRef<void(int32_t)>)>`);
  generic instantiation (`Consumer<Handler>` can't receive a
  non-escaping value); and nullable host signatures (finding 10).
- **Run the new testkit `escaping` program under C++'s sanitizers**,
  where a dangling `FnRef` shows up, and not only by comparing output.

**Resolution.** Mostly applied. The generated source-by-sink matrix, the sweep test, the sanitizer runs, and the missing cases (findings 1 to 4, 6, 7, default values, a `@fun` taking a function, `Consumer<Handler>`, nullable host types) are in "Proposed tests". The counterexample search stays under vetting until it exists, then becomes a test. I didn't propose it as a CI test before it's built.

## 10. Nullable parameters and aliased role names have no host type yet (completeness)

E7's table gives no host type for a nullable non-escaping parameter, and
`async-turns` exports one, `keptOr(items, test: Predicate<Int>?)`.
Rust's `Option<&dyn Fn(i32) -> bool>` is natural. C++ needs either an
empty `FnRef` or `std::optional<FnRef<…>>`. Library roles also reach
Rust and C++ as aliases of the owned type (`pub type IntOp =
Arc<dyn Fn(i32) -> i32 + Send + Sync>`, `using IntOp =
std::function<…>`, `fun_alias` in both backends). The spec doesn't say
how a borrowed parameter of that role is spelled. It can't reuse the
`dyn` part with `Send + Sync`, since borrowed closures that capture
`Cell`s or `&dyn Fn` aren't `Sync`.

**Fix.** Add rows: nullable as `Option<&dyn Fn…>` and C++'s choice, and
the borrowed spelling of an aliased role (spelled out, or a second alias
such as `IntOpRef<'a>` and `IntOpRef`). Add both to the goldens and to
`async-turns`'s host tests, which call `keptOr`, `passing`,
`orderedBy`, `mappedAll`, `guarded`, and `wideApplied(wideSum)` with
owned functions today and change in every Rust and C++ host test.

**Resolution.** Applied. A nullable parameter is the backend's nullable of the borrowed type (`Option<&dyn Fn…>`, `core::NullableParam<FnRef<…>>`, as C++ does nullables today). A role's borrowed parameter spells its type out, with no second alias for now (when in doubt, leave it out). `async-turns`'s host tests are in Migration and the tests.

## 11. Rules that can merge or drop (simplicity)

- **Replace the generator exception with one use rule.** Instead of
  "a generator function's parameters may always escape" (E1) plus
  "captured by a generator function" (E4), say: "a pausing body (a
  generator function's or an `async` block's) may not use a
  non-escaping value." Then generator parameters follow E1 like any
  other, finding 2's generator case falls out, and E2 loses an error
  case. It costs nothing in the corpus, since `ticks` needs its mark
  either way.
- **Shrink E4's error list to its allowlist.** E4 lists what's allowed,
  then every sink with its message. `ListBuilder.add`, `MapBuilder.set`,
  and `new` arguments are already "a parameter that may escape" (a `T`
  or a constructor's). "A function literal passed or used where it may
  escape" follows from E3 plus E4. Keep the allowlist and "every other
  use is an error, at the use, naming the value and how it escapes", and
  move the messages to the implementation notes.
- **Say "a `@fun` interface type, or its nullable", not "a function
  type".** Bare function types are an error on `main` (types.md,
  "Function Types"). `f is T` and comparing two function values are
  errors too (`@fun` values have no `==`, no `is`), so E4's "compared or
  tested" is just `f == null` and `f != null`.
- **Keep "returned, from a function literal too",** and say why: it's
  what makes a call's result ordinary. Without it, a literal could
  return the caller's non-escaping value through a `Supplier`.

**Resolution.** Applied all four. A pausing body may not use a non-escaping value, so generator functions lose their exception and E2 loses an error case. E4's sinks shrink to one sentence, with the messages moved to the implementation notes. "Function value" is defined as a `@fun` type or its nullable, and only `== null`/`!= null` stay (casts are gone too, since `as` isn't allowed on `@fun` types). "Returned, from a literal too" now says why.

## 12. Smaller consistency points

- **Connected members with bodies.** E6 trusts connected declarations,
  which fits host code. But several of the core members it lists have
  Temper bodies (`Listed.reduce`, `List.forEach`, `Map.forEach`,
  `listedMap`, and `listedReduceFrom`), and pure Temper bodies come first
  in libraries. Say the checker checks every body it has, connected or
  not, and trusts only host code. E6 also calls `async`'s block a
  parameter that may escape, but `async` is a macro
  (`export let async;`). E4's capture rule is what covers it.
- **References not on `main`.** `@mayIgnoreResult` and
  `typing/unused.rs` are on `checked-results`, not `main`. The naming
  argument still holds, but a spec that's "complete against main"
  should cite `@mayDowncastTo` alone, or say the note's code location
  depends on that branch.
- **Kotlin differences.** Kotlin Temper accepts storing a parameter
  like this, so the change belongs in Temper's own Kotlin differences
  doc and the release notes, beside E7's host signature change.
- **Type parameters bounded by a role** (`<F extends Consumer<Int>>`, if
  that's allowed at all, since nothing may extend a `@fun`) escape under
  E1, as a `T`. Say so, or ban the bound.

**Resolution.** Applied. E4 checks every Temper body, connected or not, and E6 trusts only host code and no longer mentions `async`. `@mayIgnoreResult` and `typing/unused.rs` moved to the implementation notes as `checked-results`-only, and the check lands beside `typing/definite.rs` on main. The Kotlin difference goes in `docs/inconsistencies.md` and the release notes. Bounded type parameters escape "whatever its bound" (E1).

## 13. Evidence claims to tighten

- **C++ memory.** The 1.5 GB figure (t2428) came from an `assert_`
  experiment with a template, not with `FnRef`. `FnRef`'s converting
  constructor is still a template per lambda type, though a much smaller
  one than `std::function`'s about 20 functions. Remeasure with the real
  `FnRef` before the RFC quotes the figure.
- **"The cycle checker can skip 99.6% of lambdas."** Under E3, a literal
  that captures nothing non-escaping is an ordinary value even when it's
  passed to a non-escaping parameter. What the cycle checker needs is
  "this literal is passed straight to a non-escaping parameter", a fact
  tmpl can record (the implementation notes' "Literals" bullet), not
  E3's classification. Say which fact RFC 659 uses.

**Resolution.** Applied. The 1.5 GB figure is marked as an experiment without `std::function`, to be remeasured with `FnRef` (not measured now). The cycle-checker claim now names the fact RFC 659 uses: literals passed straight to a non-escaping parameter, which tmpl records. That's 5,154 of 5,212 (98.9%) in the libraries and std, by the sweep.

## What holds up

The direction is sound and small. A declared, flow-insensitive,
per-declaration check from signatures alone is easy to implement and
explain. The constructor exception matches the 809-of-815 data. Leaving
out objects and invocation counts is well argued. Keeping
`@inlineUnrealizedGoal` separate is consistent with its stricter rules
(one call site, no r-value use), which already imply not escaping.
