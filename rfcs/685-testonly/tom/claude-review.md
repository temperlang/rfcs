By Claude Code (Claude Opus 5.5), 2026-12-07, for Tom.

# Review of the `@testOnly` draft

**What changed:** Mike drafted the whole RFC: a `@testOnly("why")`
decoration, a check after reachability that errors on production uses
with a chain back to a root, `@testOnly` imports and members, and TODOs
for test dependencies and a `--prod` build. He also added the RFC to
`summary/2-Dec-2026.md`.

## Points, most important first

1. **The init-statement example clashes with RFC 666.**
   `@testOnly let prng = new PrngForTest(42);` (README.md:235) is a
   top-level value of a mutable type, which 666 makes an error outside
   the REPL. Either 666 exempts `@testOnly` top-levels (they never run
   in production), or the example becomes a function. The open issue at
   line 389 could be decided by that.
2. **Exported `@testOnly` code still ships to host users.** It's a
   library root, so every backend emits it in production output, where
   host code can call the fixed-seed PRNG freely. The check covers only
   Temper callers. Cheap host-side marks would help: Rust
   `#[doc(hidden)]` or a `test-support` feature, C#
   `[EditorBrowsable(Never)]`, Java and Python doc notes, a JSDoc
   `@internal`. The `--prod` TODO (line 328) is the stronger version.
   (tom says: in some backends, i presume we'll just filter to different files. we did that in ktemper before on at least some backends, and i hope we're still doing that in tempest where appropriate)
   *Claude, in reply:* the compiler already does this, for every
   backend tried, by reach rather than by mark: what only tests reach
   goes into the test output (Python's, JS's, and Lua's tests files,
   Java's and C#'s test classes, Rust's `#[cfg(test)]`; C++ unchecked),
   and a build without tests leaves it out. So a non-exported helper
   that only tests use needs no `@testOnly`. The gap is exported
   helpers: they're library roots, so they ship. `@testOnly` on one
   could simply move it into the test partition. What's left to settle
   is helpers meant for *other* libraries' tests, which need a home
   users opt into: a Maven test-jar, a Rust feature, npm
   `devDependencies`, and so on per backend.
3. **Spelling.** Core's decorators are camelCase (`@keepTest`,
   `@mayDowncastTo`, `@partialImu`), so `@testOnly` would match.
   (Decided: `@testOnly`, Tom, 2026-12-31.)
4. **A lighter v1.** The core check on top-level declarations is small
   and clearly useful. `@testOnly` imports and members add a frontend
   side channel and an override rule (line 228). Imports could wait for
   RFC 679's test dependencies, which would cover them without marks
   (line 319). When in doubt, leave it out.
5. **Doc paths.** Lines 381 and 383 point at `notes/tmpl/`, which the
   compiler repo is moving into `docs/internals/` (`05-tmpl.md` exists
   there now); new text should go there.
6. **Public-safety check:** lines 268-269 and 385 name Vale and its test
   helpers. If Vale isn't meant to be public yet, use generic examples.
7. **Broken link:** `../679-library-config/README.md` (line 323); 679
   has only a `tom/` folder so far.

## The summary file

`summary/2-Dec-2026.md`'s new link line is labeled `[681]` but points to
685, so the `[685]` row has no link target (and `[681]` is defined
twice). The row's *Importance* cell is empty.

## What looks good

Keeping it a check that never changes what's emitted is the right call:
output is the same on all seven backends, and a mistake can't silently
drop code. The parent-link chain in errors is cheap and answers "why is
this production code?", and the `@keep`/`@keepTest`/`@testOnly` table is
clear.

## Questions for Mike

- Should 666 exempt `@testOnly` top-levels?
- Should exported `@testOnly` declarations be marked or hidden in host
  output, or left to `--prod`?
- Ship members and imports in v1, or the core check first?
