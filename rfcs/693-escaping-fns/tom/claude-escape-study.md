# How often parameters escape: a corpus study

By Claude Code (Claude Opus 5.5), 2026-12-29, for the
[draft](../README.md) and [earlier thoughts](claude-thoughts.md).
Measurements and suggestions only; nothing here is decided.

## Question

How often are function parameters, of function type or of other
reference types, never kept past the call, in real Temper code? And
what would knowing that buy on each backend?

## Method

- **Corpus:** Temper's `lib/std` (main, 12cf4206a) and the main branches
  of Argmas, Celvet, Chromarite, Geodessa, Hrefine, Kelpto (all four
  libraries), Ordable, Rootling, and Wherewith. Library code only:
  `*-tests` files and `test` blocks are left out of the parameter counts,
  but their lambdas are counted. Core's members are host-implemented
  (`@connected`), so its 15 callback parameters were read by hand.
- **Mechanical:** each library's tmpl text (the frontend's output, all
  types resolved), walked by a small flow-insensitive checker. A value
  *escapes* if it's stored in a field, a module variable, or a core
  collection (`ListBuilder.add`, `MapBuilder.set`, `Pair`), returned
  (also from a closure), captured by a closure that escapes, or passed
  to a parameter that escapes. Assigning to a local, or wrapping in a
  list literal, makes the local or list hold it. A call that returns its
  argument passes the argument on to its result. Summaries are solved
  across each library to a fixpoint, and std's summaries feed the other
  libraries.
- **Unknown:** passed to a function value or an interface method. With
  the library as a closed world (interface methods take the worst of
  their implementations in it), almost none stay unknown: 88 open, 2
  closed. The figures below are closed-world.
- **Strict rule 1:** storing into a new object through its constructor
  counts as escaping. Relaxed figures, where that object only escapes if
  it's returned or stored, are given as well.
- **Spot checks:** 14 random results, read in the sources, all right
  (for example Argmas's `Command.subcommand(spec)` only reads `spec`;
  Hrefine's `UrlSearchParams.set(name, …)` stores `name` in a `Pair`).
- There are no generators or `async` functions in the libraries, so
  the rule for pausing bodies changes no figure here (Temper's own tests
  have some: see "Sweep under the spec's rules"). `List.forEach` blocks are
  inlined before tmpl, so they're not counted as lambdas.

## Parameters

Reference parameters of functions and methods, constructors apart.
*Exported* means host API: an exported function, or a public member of
an exported class. Primitives (`Boolean`, `Int`, `Float64`,
`StringIndex`) are counted but not classified.

| Library | Primitives | Never escape / escape | Exported | Internal | Relaxed |
|---|--:|--:|--:|--:|--:|
| std | 57 | 124 / 17 | 51 / 12 | 73 / 5 | 124 / 17 |
| Argmas | 68 | 220 / 48 | 39 / 16 | 181 / 32 | 227 / 41 |
| Celvet | 547 | 1079 / 249 | 21 / 26 | 1058 / 223 | 1157 / 171 |
| Chromarite | 92 | 139 / 37 | 12 / 16 | 127 / 21 | 157 / 19 |
| Geodessa | 371 | 101 / 17 | 53 / 16 | 48 / 1 | 104 / 14 |
| Hrefine | 170 | 252 / 37 | 45 / 13 | 207 / 24 | 252 / 37 |
| Kelpto | 529 | 479 / 256 | 77 / 84 | 402 / 172 | 539 / 196 |
| Ordable | 42 | 37 / 12 | 9 / 4 | 28 / 8 | 49 / 0 |
| Rootling | 51 | 63 / 41 | 0 / 4 | 63 / 37 | 66 / 38 |
| Wherewith | 195 | 274 / 54 | 21 / 26 | 253 / 28 | 278 / 50 |
| **Total** | 2122 | **2768 / 768** (78%) | 328 / 217 (60%) | 2440 / 551 (82%) | 2953 / 583 (84%) |

By kind of type (all libraries, never / escape): class and interface
objects 1240 / 400; `List`, `Map`, and builders 656 / 61; `String`
856 / 301; type parameters 0 / 3; functions 16 / 3.

- **Why the 768 escape:** 552 flow into a new object through a
  constructor, 100 are returned, 73 go into a core collection, and 41
  are stored in a field by a method or setter. The other 2 are unknown
  (passed to a function value), counted with the escaping ones.
- **Constructors:** 809 of their 815 reference parameters escape, by
  nature.

## Function parameters

36 in all, 29 of which never escape:

- **Core:** 15. The 13 callbacks of `map`, `filter`, `join`, `sort`,
  `sorted`, `reduce`, `reduceFrom`, `reduceFromIndex`, `forEach` (on
  lists, strings, and maps), and `toListWith`/`toListBuilderWith` are
  called before returning. The 2 generator wrappers' constructors store
  theirs.
- **std:** 6, none escaping (`Test.assert`, `assertHard`, `runTest`,
  `reportTestResults`, and both `replace` methods).
- **Libraries:** 15, of which 5 store theirs: Celvet's `AuthzValue`
  constructor and the `kubernetesAuthorizer` and
  `kubernetesRequestResource` functions that call it, and Kelpto's
  `RenderOptions` constructor and `withCodeHighlighter`. The rest are
  Chromarite's `map`s and row builders, Ordable's sort keys and
  comparators, and Rootling's `forEachMember`.
- **Exported:** 12 of the 19 non-constructor ones in std and the
  libraries (9 never escape); the 7 internal ones all never escape.

**Lambdas:** 3,380 in std's and the libraries' tmpl, 3,215 of them in
tests, and 3,111 passed to `Test.assert` (1,614 in Celvet). Only 15
escape: 11 are Celvet's host implementations put in a `MapBuilder` (4
of them in tests), 2 are its authorizers, and 2 are Kelpto's test
highlighters. Of the 165 outside tests, the main receivers are
`join` 44, `map` 37, Chromarite's `Matrix.map` 13 and `mapRows` 12,
`filter` 10, and `sorted` 9.

## Call sites

Calls from library code to the same library's own functions and methods,
not counting constructors:

| | Calls | In a loop | Reference arguments | To parameters that never escape | Of those, in a loop |
|---|--:|--:|--:|--:|--:|
| Total | 11,251 | 2,833 | 10,944 | 7,939 (73%) | 1,924 |

"In a loop" means a `while` or `for` body, or a callback given to a
core walk like `map`. Kelpto (1,638 such arguments, 452 in loops),
Celvet (2,878, 489), and Wherewith (1,316, 386) have the most.
Constructor calls take another 31,116 reference arguments, mostly
Celvet's generated tables; they all escape.

## Payoff by backend

- **Rust.** Today every argument is owned: a local that isn't `Copy`
  is cloned, so each of the 7,939 arguments above costs an `Arc`
  increment and decrement (`is_in(name.clone(), allowed.clone())` in
  Argmas, in a loop), and strings take `impl ToArcString`, compiled once
  for each type it's called with. For objects, strings, and lists, though,
  the gain doesn't need escape facts: an internal function can borrow
  every parameter (`&T`, `&str`, `&[T]`, or `&Arc<T>`) and clone only
  where its body stores or returns one, as the backend already clones
  where a place wants its own value. Escape facts decide only whether
  `&T` will do, or `&Arc<T>` is needed for a later clone. Functions are
  different: `Arc::new(move |…| …)` allocates at each call, captures are
  cloned into it, assigned captures are `Arc<RwLock<…>>` cells, and the
  closure must be `Send + Sync`. A `&dyn Fn` (or `&mut dyn FnMut` with
  plain captures) saves all of that, but it can't be stored later, so it
  needs to know the callee doesn't keep it.
- **C++.** Objects and strings are already passed as `const &`,
  copied only where they're stored, so object parameters gain nothing
  at the call. Functions are where it pays: a `std::function` is built
  from a lambda at every call, a template instantiation and possibly a
  heap allocation each time, and `[=]` copies every captured
  `shared_ptr`. A non-owning function reference with `[&]` captures
  avoids both, and assigned captures need no cells. Celvet's test
  build is the measured case: about 1.5 GB less memory for its test
  translation unit with `Test.assert`'s callback taken without
  `std::function`. That's 1,614 lambdas, and 3,111 in the corpus. The
  experiment used a template, not `FnRef`, whose converting
  constructor is still a template per lambda, so the figure needs
  remeasuring with `FnRef`.
- **Garbage-collected backends** (C#, Java, JavaScript, Lua, Python):
  nothing for parameters. Java still needs cells for assigned captures
  unless a block is inlined.
- **Cycles (RFC 659).** A closure that can't outlive its call can't
  close a cycle, and 99.6% of lambdas qualify, so the cycle checker can
  skip almost all of them. What it can use is whether a literal is
  passed straight to a non-escaping parameter: 98.9% are, by the sweep
  below. Objects close cycles only by being stored,
  which the checker sees anyway.

## Called once, called many times

- **`@called`** (definite assignment, null narrowing): no case in the
  corpus would use it. Only 3 lambdas assign a captured variable at
  all: 2 in Rootling (a counter `count += 1` and a flag `equal = false`,
  both set beforehand) and 1 in an Ordable test. The corpus's 48
  `var x: T? = null` locals are never assigned in a lambda. Assignments
  in `forEach` blocks are inlined, and the block can run zero times, so
  `@called` couldn't apply there anyway.
- **`@calledMany`:** nearly every function parameter that's called is
  called in a loop (`checkOrder`'s comparator 8 times out of 10, the
  row builders, `forEachMember`, `reportTestResults`'s `writeLine`).
  The one called just once, `Test.assert`'s message, is called
  conditionally. The mark would only tell Rust's `FnOnce` from `FnMut`,
  and a borrowed `&mut dyn FnMut` already covers both.

## Sweep under the spec's rules

The [distilled spec](claude-distilled-spec.md)'s rules, applied
mechanically with nothing inferred, as a check from declarations alone
(spec review, finding 5). A function-valued parameter doesn't escape
unless it's a constructor's. Every use E4 doesn't allow is an error,
including putting a value in a list literal, passing it to a `T` or
`AnyValue` parameter, and using it in a pausing body. Each value has an
owner, and it can't be assigned to a local outside that owner.

- **Corpus:** tmpl from std, the nine libraries' `main` with their
  `*-tests` files this time, 26 of the 28 testkit programs, and all 88
  funtest cases, at Temper's `main` (12cf4206a), dumped with the same
  tool as above. That tool reports type errors on some `Bubble` uses
  but still lowers the code. `modules`, which the dump tool couldn't build, and
  `jumps.tmpl` were read by hand, as were the docs' examples. They have
  nothing to mark.
- **Errors:** 9 parameters, no literal, and no use left unknown.
  - Libraries (3), all exported: Celvet's `kubernetesAuthorizer` and
    `kubernetesRequestResource`, which pass `authorizer` to a
    constructor, and Kelpto's `withCodeHighlighter`.
  - Testkit (4): `ticks`, whose generator captures `each`, and
    `functions`'s `twice`, `orNever`, and `checkOf`, which return the
    parameter or a literal capturing it.
  - Funtests (2): `makeHi`, which passes `ha` to a constructor, and
    `Hub.onAction`, which adds `handler` to a `ListBuilder`.
- **Core:** none in `lib/core`. Generator lowering's synthesized
  `safeAdaptGeneratorFn` keeps its step, so lowering flags that step as
  escaping. Users never write it.
- **Literals:** 5,212 in std and the libraries, with Kelpto's
  `kelpto` bundle left out since it repeats `kelpto-md`. Of those,
  5,154 (98.9%) are passed straight to a non-escaping parameter. In the
  testkit programs and funtests the count is 226 of 366, and 24 of those
  366 are generator literals.

## What the numbers suggest for the RFC

1. **Make function parameters non-escaping by default, with `@escaping`
   to opt in.** 29 of 36 never escape. The 7 that do all store the
   function in a field or map, which a check local to one body finds, so
   the migration is 7 marks (5 outside core). (Tom chose `@mayEscape`.
   The sweep below, under the spec's exact rules and a wider corpus,
   finds 9 marks and none in core.) Inference would cover
   the internal ones (all 7 never escape) but not exported ones: 12 of
   19 are host API, so the mark has to be declared and checked.
2. **Leave other object types out of the RFC.** They never escape often
   (78%, and 82% in internal functions), but the payoff is Rust only, and
   Rust can get it without new facts by borrowing internal parameters
   and cloning where a value is stored or returned. Declared marks
   across 3,536 parameters would add much syntax for little. When in
   doubt, leave it out. If it's wanted later, infer it for internal
   functions only.
3. **Constructor parameters always escape** (809 of 815), so whatever
   the default, it shouldn't apply to them. A function-typed constructor
   parameter is a field.
4. **Keep rule 1 strict.** Relaxing it for objects made inside the call
   moves about 6% of parameters (78% to 84%), mostly into "returned",
   and changes no function parameter.
5. **Drop `@called` and `@calledMany`.** Nothing in the corpus needs
   either.
6. **What matters most:** `Test.assert` and the core list callbacks
   (C++ compile memory, Rust allocations), then internal callbacks in
   loops (Chromarite's matrices, Ordable's sorting, Rootling's
   selectors). Pausing bodies and isolates don't come up yet.
