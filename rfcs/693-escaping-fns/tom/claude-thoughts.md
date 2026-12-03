# Thoughts on escaping function values

By Claude Code (Claude Opus 5.5), 2026-12-03, on the
[draft](../README.md). Suggestions only; nothing here is decided.

## What a "doesn't escape" guarantee buys

A callback *escapes* if it can run after the call that received it
returns. Most don't: `map`, `filter`, `sort`, `forEach`, a test's
`assert` message, a builder block. Knowing that helps in four places.

- **Backends with manual or counted memory.** Temper's Rust backend
  writes a function type as `Arc<dyn Fn(A) -> R + Send + Sync>`, and a
  captured local that something assigns as an `Arc<RwLock<T>>` cell
  (`assigned_captures` in tmpl decides which). A non-escaping callback
  could be `&dyn Fn(A) -> R`, or `&mut dyn FnMut` with plain local
  captures: no reference counts, no locks, and no `Send + Sync` bound,
  since a borrow can't leave the thread. The backend already does this
  for core's connected members (`fn_arg` passes `&dyn Fn`), so the
  pattern is proven; the guarantee would extend it to Temper-defined
  functions. C++ already takes `std::function` parameters by `const &`,
  but its lambdas capture by value and keep assigned captures in
  `std::shared_ptr` cells; a non-escaping lambda could capture by
  reference (`[&]`), the stack-only case that RFC 659's notes describe.
- **Garbage-collected backends** (Java, C#, JavaScript, Python, Lua)
  change little. Java still needs cells for assigned captures, since its
  lambdas only see effectively final locals. A backend could at most
  skip an allocation by inlining.
- **Inlining and control flow.** Core's `forEach` already carries
  `@inlineUnrealizedGoal`, which lets `break` and `return` in its block
  reach the enclosing loop and function. That's only sound because the
  block can't outlive the call, so it's a special case of this RFC.
- **Structured concurrency and tests.** A scope that waits for its
  children can promise that a block passed to it finishes inside the
  scope. Test helpers (`assert(ok) { message }`, `assertPanics { … }`)
  are non-escaping blocks that could be inlined with no closure at all.

## Prior art

- **Swift:** closure parameters are non-escaping by default;
  `@escaping` opts in. Non-escaping closures can't be stored, returned,
  or captured by escaping closures, and Swift allocates their context
  on the stack. Swift's `async` functions keep this rule: a
  non-escaping closure may be called across an `await` because the
  caller's frame waits too.
- **Kotlin:** lambdas passed to `inline` functions can't escape unless
  marked `noinline`; `crossinline` forbids non-local `return`.
  Contracts (`callsInPlace(f, InvocationKind.EXACTLY_ONCE)`) let `val`s
  be assigned in a lambda, but the compiler *trusts* them without
  checking.
- **Rust:** `Fn`, `FnMut`, and `FnOnce` say how often and how a closure
  may be called; lifetimes say how long. `&dyn Fn` is non-escaping in
  effect; `std::thread::scope` shows that "escapes the call but not the
  scope" needs real lifetimes.
- **Scala 3** (capture checking, experimental) and research on
  second-class values (cited in RFC 659's notes) get most of the benefit
  with checks local to one function.

## Where the marker lives

RFC 667 makes every function type a named `@fun interface` and lists
markers as decorators on the interface under "Later". Escaping,
though, is mostly a property of a *use*, not of a role: the same
`Mapper` is non-escaping in `list.map(f)` and escaping in a lazy
iterator's `map` that stores `f`. So:

- **On the interface** suits markers about what a function *is*
  (purity, a generator factory as `GeneratorFn` is today).
- **On the parameter** (Swift style) suits escaping. Fields, globals,
  and returns are always escaping, so only parameters (and locals bound
  from them, inferred) need it.
- **Inferred** works for private functions. Exported functions are
  different: see [below](#exported-functions-and-host-compatibility).

Following the README's strict defaults (`let` is `const`, fields are
`private`), parameters of fun interface type would be non-escaping
unless marked `@escaping`, as a rule Temper checks inside the library;
what that may change in host signatures is limited, as the next section
says. The migration is small. Counting, by grep,
function-typed parameters (`name: fn (…)` and `@fun interface` types)
in core, std, Argmas, Chromarite, Hrefine, Kelpto, Ordable, and
Wherewith on today's sources, and reading each body: about 38
parameters, of which 4 store the function. They're core's two
generator wrappers' constructors and Kelpto's `RenderOptions`
constructor and `withCodeHighlighter`. All the rest call the
function before returning. The checker would flag each of the 4, so
the migration is mechanical, and the roughly 400 block lambdas callers
write don't change.

## How it's checked

All checks are local to one function body, from declarations alone.
A non-escaping value may be called, passed to another non-escaping
parameter, or captured by a non-escaping literal. It may not be:

1. stored in a field, a module-level variable, or a collection;
2. returned, or made part of a returned value;
3. captured by a literal that can escape (one passed to an escaping
   parameter, stored, or returned);
4. passed to an escaping parameter, including anything that sends to
   another actor or isolate;
5. captured by a generator or `async` literal, because its value is a
   factory whose generator outlives the call.

**Suspension.** Calling a non-escaping callback inside a function that
pauses is fine in Swift's sense, since the callee's frame lives on.
But Temper lowers pausing bodies to state machines on some backends,
with locals hoisted into a heap closure, so in Rust a borrowed `&dyn
Fn` would need a lifetime on that state. The minimal rule: a pausing
body treats its non-escaping parameters as escaping (rule 5 already
covers literals).

**Sending across isolates** is a third property, not this one. JS
workers can't send functions at all, Dart and BEAM can send some, and
RFCs 665 and 666 lean toward messages being `@imu` or value types.
Escaping functions shouldn't thereby become sendable.

## Exported functions and host compatibility

Temper can't impose borrows on host code. An exported function's
host signature is API: a Rust signature taking `&dyn Fn` instead of
`Arc<dyn Fn + Send + Sync>`, or a C++ parameter a caller must keep
alive, changes what host code can pass, store, and keep compatible,
and it would change again whenever a library adds or drops a marker.
So:

- **Exported and public functions keep host-escaping signatures**
  (`Arc<dyn Fn …>` in Rust, `std::function` by value in C++), whatever
  their markers say. Non-escaping is then a promise Temper checks
  inside the library (the function doesn't store, return, or send the
  callback), not a different host type, so host code sees no change
  and the marker can change without breaking it.
- **The payoff lands inside the library:** private and internal
  functions, inferred or marked, can take borrows (`&dyn Fn`, `[&]`
  captures), and an exported function can forward to an internal one
  that does.
- A host-facing borrow could come later as an explicit, separate
  opt-in for performance-critical APIs, recorded as API (RFC 677), not
  as a consequence of the default.

## Toward general borrows

Non-escaping closures are the simplest case of limited borrows. Swift
went on from them to `borrowing` and `consuming` parameter modifiers,
non-copyable types, and exclusivity checks; Nim has `lent` and `sink`
parameters with moves under its ARC memory model, and experimental view
types. For Temper, a non-escaping parameter of any type would be a
borrow, which is RFC 659's territory. This RFC can stay with closures,
where the payoff is clearest, and keep its rules general enough
(stored, returned, captured, sent, paused across) that RFC 659 could
reuse them for other types later.

## Keeping it light

The README lists three markers: `@fnEscapes`, `@called`, and
`@calledMany`. The minimal useful version is just one: **non-escaping
by default for parameters, `@escaping` to opt in**, checked inside the
library and never changing exported host signatures. It's checked
locally, its migration is at most 4 edits, and it pays off in Rust and
C++ for internal calls.

`@called` (at least once) is harder. Proving that every path calls
the function, with no failure first, is real flow analysis, and Kotlin
gave up and trusts contracts unchecked. The README's motivating case
(`x` assigned in a block, then used) can be written with a returned
value instead. When in doubt, leave it out: defer invocation counts
until a library shows a need that a returned value can't meet.

`@calledMany` mostly matters for Rust's `FnOnce` against `FnMut`; with
non-escaping `&mut dyn FnMut` it adds little.

## Open questions

1. Is a block parameter's default non-escaping for *all* parameters of
   fun interface type, or only trailing-block positions?
2. Should `@inlineUnrealizedGoal` become "non-escaping plus inlined",
   or stay a separate core-only marker?
3. In Rust, do non-escaping parameters become `&dyn Fn` or generic
   `impl Fn` (faster, but monomorphizes and changes the host API more)?
4. Does a pausing body's non-escaping parameter count as escaping, as
   suggested, or is it worth threading lifetimes through Rust's state
   machines?
5. Is invocation counting wanted at all, or does a returned value cover
   the README's guarding example?
6. Does exported API record the marker for compatibility checks (RFC
   667's F10), since removing it breaks Rust and C++ callers?
