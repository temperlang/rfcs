# Proposal: `@testOnly` declarations

*Claude's edited copy of Mike's [README](../README.md), for Tom
(Claude Code, Claude Opus 5.5, 2026-12-31). Mike's README is
unchanged.*

**Tom, 2026-12-31:** production versus test builds may not need to
be a thing at all. What matters is that production *use* doesn't run
or link test code, however that works best for each backend. Where
this copy says "non-test output" or "production output", read it as
"what production use runs and links".

Author(s): Mike S.

Last updated: 2026-12-31

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/685

## Abstract

Some code is useful for tests but harmful in production, like a PRNG with a
fixed seed that isn't cryptographically strong.  `@testOnly` lets its author
say so:

```temper
@testOnly("non-strong fixed-seed PRNG that allows for repeating test cases but which is not suitable for generating unpredictable secrets in production")
export class PrngForTest(seed: Int64) { … }
```

A static check then reports an error when production code uses a `@testOnly`
declaration, saying where:

```
PrngForTest is marked @testOnly but is used by production function main at
src/main.temper.md:41:15
```

`@testOnly` is an assertion: non-test code can't reach a test-only
declaration, and reaching it is an error.  Its one guaranteed effect is
that test-only declarations and their initializers are left out of
non-test output, so their init effects run only under test.  Test builds
behave the same with or without the mark, and non-test output differs
only by leaving out code the check already proves unreachable (see
[what it changes](#what-it-changes-in-output)).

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
- **Init:** a value only tests reach goes in the tests' init only if its
  initializer is simple (literals, names, function values, lists, and
  calls of core's pure functions; #741, not yet on `main`, adds the
  program's own simple constructors).  One built by any other call is a
  library root, so it stays in the library's init, runs in production,
  and is exported for the tests.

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

`@testOnly` adds no roots and keeps nothing; it only checks what the roots
reach.  They stay separate, and combine:

| Decorations           | Kept for host code?         | Production use allowed?                                      |
|-----------------------|-----------------------------|--------------------------------------------------------------|
| `@keep`               | yes, in production output   | yes                                                          |
| `@keepTest`           | yes, in test output         | yes; it becomes the library's                                |
| `@testOnly`           | no                          | no: an error                                                 |
| `@keepTest @testOnly` | yes, in test output         | no: the natural mark for a test fake that host code calls    |
| `@keep @testOnly`     | contradictory               | an error (see [conflicts](#conflicts))                       |

`@keepTest` doesn't imply `@testOnly`: it may mark production-quality code
that only tests' host code happens to call, which production code may later
use too.

## Proposal

### The decoration

`@testOnly` marks a declaration as meant only for tests.  It takes an
optional explanation, a string literal:

```temper
@testOnly let fixedClock(): Clock { … }

@testOnly("in-memory: loses everything when the process ends")
export class MemAccountStore extends AccountStore { … }
```

It may decorate:

- top-level declarations: functions, `let`s and `var`s, classes, and
  interfaces;
- members of classes and interfaces (see
  [members](#members));
- imports (see [imports](#imports)).

On any other declaration, such as a local variable or a parameter or a type member,
`@testOnly` is an error, since reachability doesn't track those.

A `@testOnly` declaration is recorded in the metadata that reaches TmpL, so
that the check (below), backends, and tools can see it.  In the Rust compiler
that's a new `Facts::TEST_ONLY` on the declaration, set the way
`Facts::KEEP_TEST` is (`keep_facts` in `crates/temper-frontend/src/to_tmpl.rs`),
with the explanation in a side table keyed by declaration.  TmpL's text format
writes it like `keepTest` (`testOnly fn fixedClock#…`), with the explanation.

### The check

After reachability, the compiler checks each *production use* of something
`@testOnly`.  A production use is a mention, of the kinds tracing follows,
that is:

1. in a unit that reachability marks `Reach::Library`, or in an init
   statement that is one of the library's roots; and
2. not itself inside something marked `@testOnly`.

The second condition lets `@testOnly` code use other `@testOnly` code
without more errors when production code wrongly reaches the first.  An
exported `@testOnly` declaration isn't a library root (see
[what it changes](#what-it-changes-in-output)), so being exported isn't
a production use.

Each production use is an error naming the `@testOnly` declaration, its
explanation if it has one, and the production code that uses it, with its
location:

```
PrngForTest is marked @testOnly ("non-strong fixed-seed PRNG that allows for
repeating test cases but which is not suitable for generating unpredictable
secrets in production") but is used by production function main at
src/main.temper.md:41:15
```

Uses that only tests reach (`Reach::Test`) and uses in unreached code
(`Reach::Unreached`) are fine.

### Why it's used in production

The use's location says *what* uses the `@testOnly` declaration, but often
not *why* that code counts as production code.  `main` is obviously
production code; an unexported helper three calls away from an export isn't.

So the tracer should keep enough to explain it.  When it first reaches a unit
from the library's roots, it records the unit and the mention it came from:
one parent link per unit, which costs little.  The error can then show the
chain back to a root:

```
PrngForTest is marked @testOnly but is used by production function
newSessionToken at src/tokens.temper.md:12:9
  newSessionToken is used by function signIn at src/auth.temper.md:88:20
  signIn is exported at src/auth.temper.md:80:5
```

Keeping that chain is the one change this proposal asks of the reachability
pass.

### What it changes in output

The check guarantees that production code reaches no `@testOnly`
declaration.  Output relies on that in one way: a `@testOnly` top-level
declaration and its initializer are left out of non-test output.

- **Not a library root:** a `@testOnly` declaration is never one of the
  library's roots, whether exported or initialized by a value that may
  do something.  So reach gives it `Reach::Test` or `Reach::Unreached`,
  and backends put it where the tests are, or drop it, as they already
  do for test-only code.
- **Its initializer runs in the tests' init,** after the whole library
  init, in source order, so its effects (a call that logs, registers,
  or reads a clock) happen only under test.
- **Nothing unmarked moves:** a value that only tests happen to reach
  stays where today's rules put it.  To move a helper, mark it too.

Mike hoped for no semantic impact.  It's close to that:

- **Test builds behave the same,** with or without the mark: the same
  declarations and initializers run.  The one difference is when: a
  marked value initializes in the tests' init, after the library's,
  rather than in its source position among the library's.  A program
  sees that only if that initializer and the library's init affect each
  other.
- **Non-test output differs only by leaving out code the check already
  proves unreachable.**  Leaving it out is observable only through its
  initializers' effects, which no longer run in production.  That's the
  point: a fixed-seed PRNG or a fake store isn't built in production.

### Imports

A library meant for testing, like a suite of extra assertions, might export
declarations that aren't `@testOnly`, because in *its* tests they're the code
under test.  A library that uses it only in tests can mark the import:

```temper
@testOnly let extraAssertions = import("extra-assertions");
@testOnly let { assertJsonEquals, assertEventually } = import("extra-assertions");
```

That marks the *local names* the import binds, the namespace or each
destructured alias, as `@testOnly` in this library.  A production use of
`extraAssertions.assertJsonEquals` or `assertJsonEquals` is then an error,
like a use of a declaration marked `@testOnly` where it's declared.

The marks belong to the importing library's references, not to the exporting
library's declarations, which other libraries may use in production.  Since
reach is per library and never traces another library's declarations, the
frontend must pass on which references go through a `@testOnly` import: for
example, a set of TmpL reference nodes with the import's explanation.

A declaration marked `@testOnly` in the library that declares it stays
`@testOnly` when another library imports it, so that library's production
uses are errors too.  The fact has to survive into the importing library's
view of the export.

### Members

Reachability treats a class or interface as one unit, members and all.  But
the check is about mentions, not units, so a `@testOnly` member works: a
production use of `Clock.setForTest(…)` is an error even though the class is
reached by production code.

A mention found only through dispatch isn't seen.  If production code calls
an interface method and a `@testOnly` class implements it, the check can't
tell.  So `@testOnly` on a member that overrides or implements a
non-`@testOnly` one is an error: mark the whole class instead, or neither.

Since a class is one unit, a `@testOnly` member stays in its class's
output for now: the check applies to it, but it isn't left out (see
[open issues](#open-issues)).

### Conflicts

- **`@keep` and `@testOnly`** on one declaration is an error.  `@keep` says
  host code uses it in production; `@keepTest` is the one to use.
- **`@testOnly` on an init statement's target**, as in
  `@testOnly let prng = new PrngForTest(42);`, works like any other
  declaration: a production use of `prng` is an error, and its
  initializer runs in the tests' init even though its value may do
  something (see [what it changes](#what-it-changes-in-output)).
  Init statements that set nothing, like a top-level `register(plugin);`,
  can't be marked; they stay library roots.

## Rationale

### A check first, and output only where it's proven safe

`@testOnly` could instead only make reachability treat marked
declarations as test roots, or refuse to trace into them from library
roots.  But then a mistake would silently change what's emitted:
production output would lack code it calls, and fail at link or run time
on some backends and not others.  The check comes first, so a mistake is
a compile error, the same on every backend; output leaves out only what
the check has proven production code doesn't reach.

A pure check, changing no output, would leave the main hazard in place:
a marked value built by a call, like the PRNG above, is a library root
today, so its initializer would still run in production.  Leaving
marked code out is what makes the mark worth having for init.  Marking,
not reach alone, decides it, so an unrelated edit can't move an
initializer in or out of the library.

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
  similar idea, but tooling checks it only weakly.  `@testOnly` is a
  check the compiler runs.

The first alternative is complementary.  The name indicates a
*\*ForTest* declaration's intended use and marking it `@testOnly` just
ensures the compiler double checks.

The second alternative works against literate-style Temper where tests
live alongside the code they test so that the document as a whole is more
readily understood.

The third works in Java because everything is a class, but that is not the
case in Temper.

## Compatibility

`@testOnly` is new, so no existing code uses it, and nothing changes for
code that doesn't.  Adding it to an existing declaration may break a
library whose production code already uses that declaration, which would
be good.  Adding it to an exported declaration also removes it from the
library's production output, a breaking change for host code that used
it.

Removing `@testOnly` never breaks Temper code.  It puts the declaration
back in production output, and its initializer back in the library's
init.

## Implementation

1. **Frontend:** recognize `@testOnly` and `@testOnly("…")`, recorded the
   way `@keepTest` is (`crates/temper-frontend/src/macros.rs`), and set
   `Facts::TEST_ONLY` and the explanation in `to_tmpl.rs`.  `Facts` is a
   `u16` with one bit left, so this may need widening.  Report errors for
   `@testOnly` on locals and parameters, with `@keep`, and on overriding
   members.
2. **Imports:** mark references made through a `@testOnly` import, and carry
   `TEST_ONLY` on another library's declarations into the importing
   library's program.
3. **Reachability:** keep, for each unit reached from the library's roots,
   the unit and mention it was first reached from.  A `TEST_ONLY`
   top-level declaration is never a library root, by export or by its
   initializer, so its init statement lands in `Split::test_init`.
4. **The check:** after `to_tmpl`, run `reach` once, find production uses
   of `@testOnly` declarations and references, and report each with its
   chain.
5. **TmpL's text format:** write `testOnly`, and its explanation.

TODO: who does this, and when.

### TODO: test dependencies

Reachability doesn't know which libraries are test dependencies and which
are production dependencies; library config doesn't say yet (see
[RFC 679](../../679-library-config/README.md)).  If it did, a production use of
anything from a test dependency could be treated like a use of something
`@testOnly`, without marking each import.  See whether reachability should
use that distinction.

### TODO: a `--prod` mode

See whether `temper build` and related CLI verbs should have a `--prod` mode
that leaves test output out: TmpL would hold declarations only for Temper IR
declarations that production code reaches, with no tests, no test items, and
no test init.  That would make it impossible for production builds to ship
test-only code at all, and would make `@testOnly` mistakes, if the check were
somehow bypassed, fail at build time.

Questions for that mode:

- Exported `@testOnly` declarations are already left out of production
  output (see [what it changes](#what-it-changes-in-output)); `--prod`
  would extend that to everything only tests reach.
- Does a `--prod` build of a library skip its test dependencies entirely?

## Testing

Tests would focus on the TmpL that's generated, the errors, and what `--prod`
mode leaves out.

- **TmpL:** `@testOnly` and `@testOnly("…")` on each kind of declaration
  give `TEST_ONLY` and the explanation, in the decls and in TmpL's text
  format, alone and with `@keepTest`, like the `@keep` and `@keepTest` test
  in `crates/temper-frontend/tests/to_tmpl.rs`.
- **Reach changes only for marked code:** a program's `Reached` and its
  partition are the same with and without `@testOnly` marks, but for the
  marked declarations and what only they reach, which move from
  `Reach::Library` to `Reach::Test` or `Reach::Unreached`, as a property
  test over the existing reach cases (`crates/temper-tmpl/tests/reach.rs`).
- **Init, on every backend:** a `@testOnly` value built by a call, one
  whose initializer logs, and one reading a `var` the library sets later
  all initialize in the tests' init, and none is in non-test output; an
  unmarked test-only value built by a call stays in the library's init.
- **Errors** (each with its message and location):
  - an export that calls a `@testOnly` function;
  - an unexported helper that production code reaches, with the chain back
    to the export;
  - a module init statement that uses one;
  - a production use of a `@testOnly` member;
  - production uses through `@testOnly` imports, both namespace and
    destructured;
  - a production use of another library's `@testOnly` export;
  - `@testOnly` on a local, a parameter, with `@keep`, and on an overriding
    member.
- **No errors:**
  - uses from `test` blocks, from `@keepTest`s, and from what only tests
    reach;
  - `@testOnly` code using other `@testOnly` code;
  - an exported `@testOnly` declaration that nothing in its library uses;
  - unreached code that uses a `@testOnly` declaration.
- **`--prod` mode,** if adopted: the TmpL has no tests, test items, or test
  init, and no declarations that only tests reach; and backends' output
  for it builds.

## Documentation

- `docs/language/builtins.md`: a `@testOnly` decorator section beside
  `@keep` and `@keepTest`, saying how they differ: `@keepTest` keeps
  something for tests' host code; `@testOnly` forbids production use.
- `notes/tmpl/analyses.md`: under "Reachability", the parent links and the
  check.
- `notes/tmpl/formats.md`: the `testOnly` fact in TmpL's text format.
- Std and libraries could mark their test helpers once this lands, like
  Vale's `PrngForTest`, `MemAccountStore`, and `FakeIdentityProvider`.

## Open Issues

- Where another library's tests get exported `@testOnly` declarations,
  now that they're left out of production output: a home users opt into
  on each backend (a Maven test-jar, a Rust feature, a separate npm
  entry, and so on), or no exporting them until there is one.
- Whether `@testOnly` members should be left out of output too.  A class
  is one unit, and some backends' tests can't add members to a library
  class (Java's and C#'s test projects), while Rust's `#[cfg(test)]` and
  C++'s `TEMPER_TESTS` could.
- Whether RFC 666 exempts `@testOnly` top-levels from its ban on
  top-level values of mutable types (`@testOnly let prng = new
  PrngForTest(42);`), since they never initialize in production.
- How the `TEST_ONLY` fact and its explanation reach other libraries:
  through the dependency's TmpL, its metadata, or something else.
- Whether to report every production use or only the first per
  declaration, since one wrong call can make many units production code.
- Whether `@testOnly` should be inferred for, or required on, declarations
  whose names end in `ForTest`.  Probably not, but a lint could suggest it.
- Whether a lint should suggest `@testOnly` for `@keepTest` declarations that
  production code doesn't reach, or whether that would be too noisy.
