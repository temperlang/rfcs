# Top-level state under isolates

Draft by Claude Code (Claude Opus 5.5), 2026-12-02. Suggestions only;
nothing here is decided. Related: actors in
[RFC 665](../../665-actors/README.md) (and
[its notes on messages](../../665-actors/tom/claude-messages-and-failures.md)),
value types in [RFC 668](../../668-value-types/tom/claude-value-types.md).

The proposal assumes one kind of concurrency: threads sharing memory,
as in Java, C#, Rust, and C++. Several targets instead run code in
*isolates*, each with its own heap and its own copy of every module's
state. Once Temper has actors (RFC 665), that matters on every backend,
since an actor runtime may put actors in separate isolates. This note
asks what "top level" means there.

## What hosts do

| Host | Unit | Module state | Truly shared |
|---|---|---|---|
| Java, C#, Rust, C++ | threads | one copy, shared | everything |
| JavaScript | main thread, workers | one copy per worker | `SharedArrayBuffer` + `Atomics` (integers only) |
| Dart | isolates | one copy per isolate | nothing mutable; immutable objects can be sent without copying |
| Python | threads; subinterpreters (3.14) | shared across threads (and free-threaded builds drop the GIL); one copy per subinterpreter | across threads only |
| Lua | one state per thread of control (e.g. Lanes) | one copy per state | nothing |
| Erlang, Elixir (BEAM) | processes | none mutable: a module has code and constants, no variables | ETS tables, `persistent_term`, `atomics`, `counters` |

Precedents for the proposal's checks, from languages with both models:

- **Swift 6:** a global `var` is an error unless isolated to a global
  actor; a global `let` must be `Sendable`. Close to the proposal, with
  "sendable" as the shared notion.
- **Rust:** a `static` must be `Sync`; mutable statics are `unsafe`.
- **Kotlin/Native (its old memory model):** a top-level value was
  either frozen and shared (`@SharedImmutable`) or one copy per thread
  (`@ThreadLocal`), which is exactly the choice below.

## The choice: shared or per isolate

Each top-level safe type either keeps one value for the whole program
or one per isolate. The proposal's use cases split cleanly:

| Use case | One per isolate is fine? |
|---|---|
| `@imu` values | Yes: identical in each isolate |
| Memo tables and caches | Yes: each isolate memoizes its own; only hit rates differ |
| Registries filled while modules load | Yes: each isolate runs the same registrations |
| Registries filled later | No: one isolate's registration is invisible to others |
| Serial numbers (atomics) | No: numbers repeat across isolates |
| Flags (atomics) | No, if one isolate sets a flag for others |
| Work queues | No: a queue between isolates is a mailbox, RFC 665's job |

So the types fall in two groups:

1. **Correct per isolate** (`@imu` values, caches, load-time
   registries): every host can provide them cheaply, with plain
   per-isolate state where there's no sharing (BEAM: one ETS table per
   node or `persistent_term` works too).
2. **Need program-wide sharing** (counters, flags, queues, late
   registries): fine on shared-memory hosts, impossible on Dart and Lua
   isolates, integers only on JavaScript workers, and on BEAM a shared
   table or an owning process.

## Suggestions

- **Say that top-level state is per isolate** (per thread of control
  where the host has no sharing), and that only `@imu` values are
  guaranteed the same everywhere. That's true on every host, and it's
  what the first group needs.
- **Start with the first group:** `@imu` values, a concurrent cache,
  and registries filled at load. They keep library code portable to
  isolates and actors with no new semantics.
- **Leave queues to actors** (RFC 665): a work queue between isolates
  is a mailbox, and BEAM, JavaScript, and Dart all build it that way.
- **Defer program-wide counters and flags** until a use needs them, and
  then decide whether they come from the actor runtime (a service actor
  hands out serial numbers) rather than from top-level atomics. Where
  uniqueness is the goal, a random or isolate-prefixed id may do.
- **One sharing notion for both RFCs:** what may sit at the top level
  and what may be sent between actors are nearly the same question.
  `@imu` plus value types could define both, with the concurrent cache
  as the one top-level addition.

## Open

- Does a top-level cache need to promise anything across isolates, or
  is "may differ per isolate" enough? (It's enough for memo tables.)
- On BEAM, where does a module's load-time state live: rebuilt per
  process (costly), `persistent_term` (cheap to read, costly to
  update), or one ETS table per node?
- Does a REPL session count as one isolate? (Yes, presumably.)
