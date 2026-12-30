By Claude Code (Claude Opus 5.5), 2026-12-28, revised 2026-12-29 for Tom.

# `@testonly` values initialize in the test init

## The rule

A module-level value declared `@testonly` is left out of the library's
output and initialized in the tests' own init, which runs after the
whole library init, in source order.

Nothing else moves by this rule. A value that only tests happen to reach
but isn't marked stays in the library init, as now, and so do the
helpers that `@testonly` code uses: marking a helper `@testonly` too is
the way to move it. Init statements (a top-level `register(plugin);`)
are roots and stay in the library init.

## Why marked, not reached

An earlier draft moved every value only tests reach. That makes an
initializer's timing depend on what else the program reaches, so
unrelated edits could move it in or out of the library, a surprise
nobody wrote. Moving only what's marked:

- **is predictable:** what's in the test init is exactly what the source
  marks;
- **is checked:** this RFC's check already guarantees production code
  doesn't reach a `@testonly` declaration, so leaving it out of the
  library is safe by construction, with no effect analysis;
- **changes nothing unmarked:** today's behavior stays for everything
  else.

The compiler may still move unmarked test-only values whose initializers
can't be observed (literals, names, lists, and the program's own simple
constructors, as #741 does), since that's an optimization no program can
see.

## How it fits this RFC

- **It answers the first open issue** ("whether an initializer of a
  `@testonly` module `let` whose value may do something should be a
  tests' root, stay a library root, or be an error"): it's the tests',
  initialized in the test init.
- **"A check, not a change to reachability" still holds.** Reach decides
  the same things; only where a marked value's initializer runs changes.
- **Point 1 of [claude-review.md](claude-review.md)** (RFC 666 and the
  mutable `@testonly let prng`) gets easier: a `@testonly` top-level
  never runs in production, so 666 could exempt it.

## Scope and plan

Small for the RFC: one rule in the proposal, a sentence in Rationale,
the open issue closed, and tests on every backend: a `@testonly` value
built by a call, one that logs, one reading a `var` the library sets
later, and an unmarked test-only value built by a call, which stays in
the library init.

The implementation goes with `@testonly`'s check, since it needs the
mark. #741's move of simple values is independent and unchanged.
