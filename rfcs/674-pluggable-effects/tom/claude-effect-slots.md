# Effects as library values

By Claude Code (Claude Opus 5.5), 2026-12-03, on the
[draft](../README.md) as of 2026-11-28. Suggestions only; nothing here
is decided. Earlier notes: [claude-initial-thoughts.md](claude-initial-thoughts.md).

## Two shapes on the table

- **Host hooks (Tom's starting point):** std defines a few effect
  interfaces (a clock, randomness, the network client), and each
  backend's runtime lets host code install an implementation, with a
  host default. Small, what host developers expect, no language change.
- **Discovery (the draft):** `import(Clock)` looks up any interface by
  its qualified name, with a `DiscoveryService` to provide or override
  implementations, a `linkToService` builtin, and a tmpl node. General,
  and tests can swap implementations from Temper, but it's a lot of
  language: a new form of `import`, a hidden builtin, a registry in
  every backend, and reachability rules. It also meets open questions
  elsewhere: a process-wide registry is the top-level mutable state
  RFC 666 limits (and isolates complicate), `linkToService` throws
  `Bubble` (RFC 164), "the compiler should warn" conflicts with
  errors-or-nothing, and discovery keys become host API (RFC 676).

The draft's best parts are its warning about global `argv` and letting
Temper tests swap an effect (a fixed clock, a seeded random).

## Suggestion: an effect is a library value

std provides one small type that any library, std included, uses to
declare a pluggable effect:

```temper
// In a library:
export let clock: Effect<Clock> = new Effect(systemClock); // the default

let stamp(): Int64 { clock.get().now() }

// In Temper tests:
clock.using(fixedClock(1234)) { assert(stamp() == 1234) }
```

- **Each backend maps `Effect<T>` to one small runtime class:** a
  thread-safe reference to the current implementation, with `get`,
  `set`, and `using`. Host code calls `set` through the library's
  exported value (`MyLib.clock.set(…)` in Java), named like any export.
- **Userspace connected code plugs in through the default:** a
  library's default can be pure Temper or `@connected` to the host's own
  facility (`java.time.Clock`, `Date.now`), and hosts and tests can
  still replace it. std's clock, randomness, and network client use the
  same type, so host hooks and userspace effects are one mechanism.
- **No new syntax or registry:** each effect is a named, typed, exported
  value owned by its library, so it's explicit and discoverable, with
  its host-facing name following RFC 676.
- **Top-level safe:** `Effect<T>` is the kind of thread-safe type RFC
  666 allows at the top level; under isolates there's one per isolate,
  which suits effects.

## The hard part: `using` and async code

Scoping an override across `await` needs async-local storage, which
hosts offer unevenly (C#'s `AsyncLocal`, Python's `contextvars`, JS's
`AsyncLocalStorage`, none built into Lua). A first version can set and
restore around the block, documented as not isolating tasks that run
concurrently; tests run serially anyway.

## Order

1. `Effect<T>` in std, with each backend's small runtime class, and
   std's existing effects (the clock, the network client) moved onto it.
2. `using` for tests, set-and-restore first.
3. Discovery by type only if real uses need what a named value can't
   give; when in doubt, leave it out.
