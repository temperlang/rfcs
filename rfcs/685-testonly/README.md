# Proposal: `@testonly` declarations

Author(s): Mike S.

Last updated: 2026-12-06

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/685

## Abstract

Some code is useful for tests but harmful in production, like a PRNG with a
fixed seed that isn't cryptographically strong.  `@testonly` lets its author
say so:

```temper
@testonly("non-strong fixed-seed PRNG that allows for repeating test cases but which is not suitable for generating unpredictable secrets in production")
export class PrngForTest(seed: Int64) { … }
```

A static check then reports an error when production code uses a `@testonly`
declaration, saying where:

```
PrngForTest is marked @testonly but is used by production function main at
src/main.temper.md:41:15
```

`@testonly` doesn't change what reachability decides, and so doesn't change
what any backend emits.  It is only a double check over what reachability
already computes.

## Background

### Reachability

The compiler already decides, for each of a library's own top-level
declarations, whether the library needs it, only its tests do, or nothing
does.  In the Rust compiler that's `temper_tmpl::reach`
(`crates/temper-tmpl/src/reach.rs`, and "Reachability" in
`notes/tmpl/analyses.md`), which follows Kotlin Temper's
`ReachabilityTracer` and its `@reach(\test)` and `@reach(\none)` metadata:

- **Roots:** the library's roots are exports, `@keep`s, and init statements
  that may do something.  The tests' roots are `test` blocks and
  `@keepTest`s.
- **Tracing** follows mentions, not flow: what a unit calls, refers to,
  reads, sets or constructs, and the types it names.  The library's roots go
  first, so what both reach is the library's (`Reach::Library`); what only
  the tests reach is `Reach::Test`; the rest is `Reach::Unreached`.
- **Backends partition** the program by reach (`reach::partition`): the
  library's items go in its output, what only tests reach goes where the
  tests are, and what nothing reaches is dropped.

So reachability already knows, for each declaration, whether production code
reaches it.  What it doesn't know is that some declarations *shouldn't* be
reached by production code.

### Why authors need to say so

Code written for tests is often a hazard in production because what
helps developers and testers interrogate a system, or that helps unit
tests get deterministic output can prevent production code from being
robust against interrogation from attackers or from producing
unpredictable cryptographic nonces:

- a PRNG with a fixed seed, which makes failing cases repeat, but would make
  "random" secrets predictable;
- a clock that stands still, or a fake identity provider that accepts any
  code;
- an in-memory store that loses everything on restart;
- helpers that skip checks to set up a state quickly.
- a LoginService that hard-codes user *admin*'s password to "password123"

Today, nothing stops such code from being called from production code,
as long as it compiles.  The author knows it's meant only for tests,
but has no way to tell the compiler, or the next developer.  IDE
autocompletion and eager LLM code generators might mistake a test stub
for something production-ready.

### `@keep` and `@keepTest` are different

`@keep` and `@keepTest` are existing decorations but do not cover this use case.

`@keepTest` is close but different.  `@keep` and `@keepTest` add roots:
`@keep` makes a declaration one of the library's roots, so it stays in the
production output for host code that reachability can't see, and `@keepTest`
makes it one of the tests' roots, so it stays in the test output for tests'
host code.  Neither restricts anything: if production code also reaches a
`@keepTest` declaration, reachability counts it as the library's, since the
library's roots are traced first, and nothing complains.

`@testonly` adds no roots and keeps nothing; it only checks what the roots
reach.  They stay separate, and combine:

| Decorations           | Kept for host code?         | Production use allowed?                                      |
|-----------------------|-----------------------------|--------------------------------------------------------------|
| `@keep`               | yes, in production output   | yes                                                          |
| `@keepTest`           | yes, in test output         | yes; it becomes the library's                                |
| `@testonly`           | no                          | no: an error                                                 |
| `@keepTest @testonly` | yes, in test output         | no: the natural mark for a test fake that host code calls    |
| `@keep @testonly`     | contradictory               | an error (see [conflicts](#conflicts))                       |

`@keepTest` doesn't imply `@testonly`: it may mark production-quality code
that only tests' host code happens to call, which production code may later
use too.

## Proposal

### The decoration

`@testonly` marks a declaration as meant only for tests.  It takes an
optional explanation, a string literal:

```temper
@testonly let fixedClock(): Clock { … }

@testonly("in-memory: loses everything when the process ends")
export class MemAccountStore extends AccountStore { … }
```

It may decorate:

- top-level declarations: functions, `let`s and `var`s, classes, and
  interfaces;
- members of classes and interfaces (see
  [members](#members));
- imports (see [imports](#imports)).

On any other declaration, such as a local variable or a parameter or a type member,
`@testonly` is an error, since reachability doesn't track those.

A `@testonly` declaration is recorded in the metadata that reaches TmpL, so
that the check (below), backends, and tools can see it.  In the Rust compiler
that's a new `Facts::TEST_ONLY` on the declaration, set the way
`Facts::KEEP_TEST` is (`keep_facts` in `crates/temper-frontend/src/to_tmpl.rs`),
with the explanation in a side table keyed by declaration.  TmpL's text format
writes it like `keepTest` (`testonly fn fixedClock#…`), with the explanation.

### The check

After reachability, the compiler checks each *production use* of something
`@testonly`.  A production use is a mention, of the kinds tracing follows,
that is:

1. in a unit that reachability marks `Reach::Library`, or in an init
   statement that is one of the library's roots; and
2. not itself inside something marked `@testonly`.

The second condition lets `@testonly` code use other `@testonly` code, and
lets a test-support library *export* `@testonly` declarations.  An export is a
library root, so without it, every exported `@testonly` declaration would be
"used by production code" just by being exported.

Each production use is an error naming the `@testonly` declaration, its
explanation if it has one, and the production code that uses it, with its
location:

```
PrngForTest is marked @testonly ("non-strong fixed-seed PRNG that allows for
repeating test cases but which is not suitable for generating unpredictable
secrets in production") but is used by production function main at
src/main.temper.md:41:15
```

Uses that only tests reach (`Reach::Test`) and uses in unreached code
(`Reach::Unreached`) are fine.

### Why it's used in production

The use's location says *what* uses the `@testonly` declaration, but often
not *why* that code counts as production code.  `main` is obviously
production code; an unexported helper three calls away from an export isn't.

So the tracer should keep enough to explain it.  When it first reaches a unit
from the library's roots, it records the unit and the mention it came from:
one parent link per unit, which costs little.  The error can then show the
chain back to a root:

```
PrngForTest is marked @testonly but is used by production function
newSessionToken at src/tokens.temper.md:12:9
  newSessionToken is used by function signIn at src/auth.temper.md:88:20
  signIn is exported at src/auth.temper.md:80:5
```

Keeping that chain is the one change this proposal asks of the reachability
pass.

### Imports

A library meant for testing, like a suite of extra assertions, might export
declarations that aren't `@testonly`, because in *its* tests they're the code
under test.  A library that uses it only in tests can mark the import:

```temper
@testonly let extraAssertions = import("extra-assertions");
@testonly let { assertJsonEquals, assertEventually } = import("extra-assertions");
```

That marks the *local names* the import binds, the namespace or each
destructured alias, as `@testonly` in this library.  A production use of
`extraAssertions.assertJsonEquals` or `assertJsonEquals` is then an error,
like a use of a declaration marked `@testonly` where it's declared.

The marks belong to the importing library's references, not to the exporting
library's declarations, which other libraries may use in production.  Since
reach is per library and never traces another library's declarations, the
frontend must pass on which references go through a `@testonly` import: for
example, a set of TmpL reference nodes with the import's explanation.

A declaration marked `@testonly` in the library that declares it stays
`@testonly` when another library imports it, so that library's production
uses are errors too.  The fact has to survive into the importing library's
view of the export.

### Members

Reachability treats a class or interface as one unit, members and all.  But
the check is about mentions, not units, so a `@testonly` member works: a
production use of `Clock.setForTest(…)` is an error even though the class is
reached by production code.

A mention found only through dispatch isn't seen.  If production code calls
an interface method and a `@testonly` class implements it, the check can't
tell.  So `@testonly` on a member that overrides or implements a
non-`@testonly` one is an error: mark the whole class instead, or neither.

### Conflicts

- **`@keep` and `@testonly`** on one declaration is an error.  `@keep` says
  host code uses it in production; `@keepTest` is the one to use.
- **`@testonly` on an init statement's target**, as in
  `@testonly let prng = new PrngForTest(42);`, works like any other
  declaration: a production use of `prng` is an error, but the initializer
  itself is still an init statement.  If its value may do something, it is a
  library root, as now.  TODO: decide whether such an initializer should be a
  tests' root instead, or an error.

## Rationale

### A check, not a change to reachability

`@testonly` could instead make reachability treat marked declarations as
test roots, or refuse to trace into them from library roots.  But then a
mistake would silently change what's emitted: production output would lack
code it calls, and fail at link or run time on some backends and not others.
As a check, `@testonly` never changes output; it only reports, at compile
time, the same way on every backend.

### Run once, not per backend

Each backend runs reachability after its own lowerings, with the std members
it connects (`reach_for`).  The check should run once, with backend-neutral
`reach`, so its errors don't depend on which backends are built.  A backend's
connected members can only reduce what's reached, and only within std, so
the neutral run is the conservative one.

### Errors, not warnings

A production use of test-only code is a bug the author asked to hear about.
As with other declared intents, like `@keep`, an error is the clear signal.
Code that really means it can drop the mark, or move the use into a test.

### Alternatives

- **Naming conventions** like `ForTest` suffixes (Vale's `PrngForTest`,
  `localValeServerForTest`) document intent but check nothing.
- **Test-only files or directories**, as in Go's `_test.go` or Rust's
  `#[cfg(test)]`, separate test code by where it lives.  That works for code
  only one library's tests use.
- **Visibility** like Java's `@VisibleForTesting` (Guava) marks a
  declaration as more visible than it'd otherwise be, for tests.  It's a
  similar idea, but tooling checks it only weakly.  `@testonly` is a
  check the compiler runs.

The first alternative is complementary.  The name indicates a
*\*ForTest* declaration's intended use and marking it `@testonly` just
ensures the compiler double checks.

The second alternative works against literate-style Temper where tests
live alongside the code they test so that the document as a whole is more
readily understood.

The third works in Java because everything is a class, but that is not the
case in Temper.

## Compatibility

`@testonly` is new, so no existing code uses it, and nothing changes for code
that doesn't because it does not affect reachability analysis.
Adding it to an existing declaration may break a library whose
production code already uses that declaration, which would be good.

Removing `@testonly` never breaks anything.

## Implementation

1. **Frontend:** recognize `@testonly` and `@testonly("…")`, recorded the
   way `@keepTest` is (`crates/temper-frontend/src/macros.rs`), and set
   `Facts::TEST_ONLY` and the explanation in `to_tmpl.rs`.  `Facts` is a
   `u16` with two bits left, so this may need widening.  Report errors for
   `@testonly` on locals and parameters, with `@keep`, and on overriding
   members.
2. **Imports:** mark references made through a `@testonly` import, and carry
   `TEST_ONLY` on another library's declarations into the importing
   library's program.
3. **Reachability:** keep, for each unit reached from the library's roots,
   the unit and mention it was first reached from, without changing what's
   reached.
4. **The check:** after `to_tmpl`, run `reach` once, find production uses
   of `@testonly` declarations and references, and report each with its
   chain.
5. **TmpL's text format:** write `testonly`, and its explanation.

TODO: who does this, and when.

### TODO: test dependencies

Reachability doesn't know which libraries are test dependencies and which
are production dependencies; library config doesn't say yet (see
[RFC 679](../679-library-config/README.md)).  If it did, a production use of
anything from a test dependency could be treated like a use of something
`@testonly`, without marking each import.  See whether reachability should
use that distinction.

### TODO: a `--prod` mode

See whether `temper build` and related CLI verbs should have a `--prod` mode
that leaves test output out: TmpL would hold declarations only for Temper IR
declarations that production code reaches, with no tests, no test items, and
no test init.  That would make it impossible for production builds to ship
test-only code at all, and would make `@testonly` mistakes, if the check were
somehow bypassed, fail at build time.

Questions for that mode:

- Are exported `@testonly` declarations left out too?  They are library
  roots, but only other libraries' tests should use them.
- Does a `--prod` build of a library skip its test dependencies entirely?

## Testing

Tests would focus on the TmpL that's generated, the errors, and what `--prod`
mode leaves out.

- **TmpL:** `@testonly` and `@testonly("…")` on each kind of declaration
  give `TEST_ONLY` and the explanation, in the decls and in TmpL's text
  format, alone and with `@keepTest`, like the `@keep` and `@keepTest` test
  in `crates/temper-frontend/tests/to_tmpl.rs`.
- **Reach is unchanged:** a program's `Reached` and its partition are the
  same with and without `@testonly` marks, as a property test over the
  existing reach cases (`crates/temper-tmpl/tests/reach.rs`).
- **Errors** (each with its message and location):
  - an export that calls a `@testonly` function;
  - an unexported helper that production code reaches, with the chain back
    to the export;
  - a module init statement that uses one;
  - a production use of a `@testonly` member;
  - production uses through `@testonly` imports, both namespace and
    destructured;
  - a production use of another library's `@testonly` export;
  - `@testonly` on a local, a parameter, with `@keep`, and on an overriding
    member.
- **No errors:**
  - uses from `test` blocks, from `@keepTest`s, and from what only tests
    reach;
  - `@testonly` code using other `@testonly` code;
  - an exported `@testonly` declaration that nothing in its library uses;
  - unreached code that uses a `@testonly` declaration.
- **`--prod` mode,** if adopted: the TmpL has no tests, test items, or test
  init, and no declarations that only tests reach; and backends' output
  for it builds.

## Documentation

- `docs/language/builtins.md`: a `@testonly` decorator section beside
  `@keep` and `@keepTest`, saying how they differ: `@keepTest` keeps
  something for tests' host code; `@testonly` forbids production use.
- `notes/tmpl/analyses.md`: under "Reachability", the parent links and the
  check.
- `notes/tmpl/formats.md`: the `testonly` fact in TmpL's text format.
- Std and libraries could mark their test helpers once this lands, like
  Vale's `PrngForTest`, `MemAccountStore`, and `FakeIdentityProvider`.

## Open Issues

- Whether an initializer of a `@testonly` module `let` whose value may do
  something should be a tests' root, stay a library root, or be an error.
- How the `TEST_ONLY` fact and its explanation reach other libraries:
  through the dependency's TmpL, its metadata, or something else.
- Whether to report every production use or only the first per
  declaration, since one wrong call can make many units production code.
- Whether `@testonly` should be inferred for, or required on, declarations
  whose names end in `ForTest`.  Probably not, but a lint could suggest it.
- Whether a lint should suggest `@testonly` for `@keepTest` declarations that
  production code doesn't reach, or whether that would be too noisy.
