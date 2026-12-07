# Review of the actors draft

By Claude Code (Claude Opus 5.5), 2026-12-04, on the
[draft](../README.md) as of 2026-12-03. Suggestions only; nothing here
is decided. A new note, since it reviews the whole draft;
[messages and failures](claude-messages-and-failures.md) keeps its
narrower topic.

## What's new

The draft now has a design, not just a goal:

- **Actors are classes in an isolated memory space.** Spawning one
  starts a process with its own runtime and its own copy of every
  library's globals. Its inbox is a queue of a sealed interface's
  values, and callers see an interface whose methods return promises,
  with fire-and-forget also easy.
- **Messages are mobile values,** with encoders to bytes, so actors may
  even be translated to different languages (a page in JS, a worker
  running Rust-built WASM).
- **References are hard to forge:** they carry a secret, and actors
  check signatures on what arrives; an actor may opt into public
  messages.
- **Backends opt in** with a spawning primitive and a `std` actor
  module; core adds only mobility constraints and encoders.

## How it relates to other RFCs

- **RFC 666, top-level state.** "Each actor has its own globals" is
  [top-level state under isolates](../../666-top-level-safety/tom/claude-isolates.md)'s
  suggestion: state is per isolate, and only `@imu` values are the same
  everywhere. That note's second group (program-wide counters, flags,
  late registries) can't exist across actors, so a service actor
  provides them. There's also a payoff: if RFC 666 limits top-level
  state to `@imu` values, caches, and load-time registries, then two
  actors sharing one isolate can't observe each other through it,
  except through cache hit rates. So the semantics can be *as if*
  isolated, and a host is free to run many actors in one isolate. That
  matters, because a real copy of globals per actor means a classloader
  or OS process per actor on the JVM and .NET, and a worker per actor
  in JS.
- **RFC 674, effects as library values.** Under
  [effect slots](../../674-pluggable-effects/tom/claude-effect-slots.md),
  each isolate has its own `Effect<T>` values, so a spawned actor starts
  with defaults, not its spawner's overrides, and a test's `using` block
  doesn't reach actors it spawns. Effects an actor needs should be in
  its initial state, or reachable through references it's given.
  Spawning could itself be an effect, so tests can run actors in one
  isolate with a deterministic scheduler.
- **RFC 693, escaping functions.** Sending counts as escaping
  ([rule 4](../../693-escaping-fns/tom/claude-thoughts.md#how-its-checked)),
  so a non-escaping callback can never reach a mailbox. Mobility is a
  separate, stricter property: functions aren't mobile at all if
  messages are bytes (JS workers can't send them either), and the draft
  should say so.
- **RFC 164, failures.** A panic in an actor fits BEAM's "let it
  crash", with supervision in the actor runtime, not in Temper handlers.
  A declared failure in a request should fail the caller's promise with
  that failure type, so the interface method's `throws` must be mobile
  too, with encoders for errors (Mike's
  [new 164 notes](../../164-exceptions/tom/mike-thoughts.md) already
  flag that keeping message text exact may be hard on some backends).
  A dead or unreachable actor is expected in a distributed system, so
  it should be a declared failure on the promise, not a panic.

## BEAM and staying actor-neutral

The draft's split suits Temper's aim to be useful on BEAM and Elixir
while the compiler stays actor-neutral: the compiler needs only
"mobile" and sealed interfaces, and everything else is `std` plus each
backend's runtime. On BEAM the mapping is natural: an actor is a
process looping over its state, a promise-returning method is
`GenServer.call`, and fire-and-forget is `cast`. Keeping spawning and
references in `std` leaves room for other models (structured
concurrency, plain async) without a language change.

## Strengths

- The rationale is grounded: actors as mediators of serialized access
  to local state, and isolation so optional services can fail alone.
- Actors as classes reuse what Temper has (constructors as initial
  state, sealed interfaces as message sets) instead of new syntax.
- Unforgeable references are object capabilities, which fits Temper's
  security story and makes "who can talk to me" explicit.
- Opt-in backends: a backend without actors loses nothing.

## Risks

- **Keep Temper light.** Encoders, signing, spawning, promise
  interfaces, and cross-language encodings together are a large surface.
  Most belongs in `std` or later RFCs; the language part should stay
  "what is mobile" and nothing more.
- **Signing every message is costly where references are already
  unforgeable.** BEAM pids, JS `MessagePort`s, and in-process object
  references can't be guessed from inside the program. Cryptography
  could be needed only where references cross a boundary that permits
  forging (sockets, OS process IDs), with the reference type hiding
  which kind it is.
- **Host mapping is uneven:**

  | Host | Natural actor | Cost of an isolate |
  |---|---|---|
  | BEAM | process | tiny; millions are normal |
  | JS | Web Worker, `worker_threads` | megabytes and milliseconds each |
  | Python | thread, subinterpreter (3.14), process | threads share globals; others heavy |
  | Lua | coroutine in one state; Lanes for states | separate states need a C library |
  | Java, C#, Rust, C++ | thread or task | globals shared unless a classloader or process |

  Taken literally, one process per actor rules out BEAM-style many small
  actors everywhere but BEAM, hence the "as if isolated" suggestion
  above.
- **Cross-language actors** need a shared encoding with a schema story,
  which is a project of its own; the draft's open issue is right to
  defer it.

## Open questions

For Mike and Tom:

1. Is isolation a guarantee about observable behavior ("as if each
   actor had its own globals"), letting hosts share isolates, or a
   promise of separate processes for fault containment?
2. Which values are mobile: `@imu` and value types (RFC 668) only, and
   are encoders derived by the compiler or written in `std`?
3. Are signatures needed for host-unforgeable references, or only at
   network and OS boundaries?
4. What does a caller's promise see when the actor dies, and do
   supervisors live in `std` or only in host runtimes?
5. Is a response always one per request, with other patterns built on
   plain messages, or does the interface allow streams?
6. How do actors get effects (RFC 674): initial state, references, or
   a per-actor default?
7. Which backends go first? BEAM has no Temper backend yet, so JS
   workers and Java threads may be where the semantics get tested.

## 2026-12-07: the `std/actors` sketch

By Claude Code (Claude Opus 5.5), 2026-12-07, for Tom.

**What changed:** Mike sketched `Actor<STATE, MESSAGE, RESPONSE>`, a
`@connected Mailbox`, `MailboxEntry`, `MailboxAndInbox`, and an `Inbox`
fun interface (README.md:161-246), and started a step-by-step section
that's still a TODO (line 257).

**Points, most important first:**

1. **One `RESPONSE` type per actor loses "requests feel like method
   calls".** The draft promised an interface whose methods return
   promises (lines 134-141); with a single `RESPONSE`, every request answers
   with one type, so callers need a union and a cast. A sealed message
   interface whose cases each name their response type would keep the
   promise.
2. **`supports ByteEncoding<STATE>` (line 182) depends on RFC 670, and
   reads wrong there.** In 670, `X supports M<X>` says X itself
   supports M; here it's STATE's encoding. 670's form would be
   `STATE supports ByteEncoding<STATE>` on the type parameter. Also,
   `ByteCodec`, `ByteEncoding`, 664's `BinaryCodec`, and 670's
   `ByteUnpacking` are four names for one idea; RFC 663 settled on
   `Bytes`.
3. **`popBlocking(): Promise<…>` (line 206).** The name says blocking,
   the type says async. The earlier notes above favored plain
   generators to avoid async poisoning; worth deciding which.
4. **`isEmptyAndClosed()` beside `pop()` invites check-then-act races**
   once several threads touch a mailbox. One call that returns an
   entry, "empty for now", or "closed" is safer.
5. **Syntax slips:** `run()` has no return type (line 197); line 219
   writes bounds inside type arguments; `static new` (line 218) uses a
   keyword as a name. Typos: "Actor enables classes extend it" (line
   163), "messages send to" (line 201).
6. **Keep it light.** This puts six public types into `std`. The review
   above suggested the language part be only "what is mobile"; this
   sketch fits that if it stays in `std/actors` and backends opt in.

**Translation:** `Mailbox` maps well to Java's `BlockingQueue`, C#'s
`Channel<T>`, Python's `queue.Queue`, and a JS worker's `onmessage`; Lua
has no threads in the standard library, so it would opt out.

**Good:** the mailbox/inbox split keeps enqueueing out of the actor's
hands, and codecs on the actor answer open question 2 (encoders are
written, not derived) for now.

**Questions for Mike:** per-message response types or one per actor?
Promise-based or generator-based mailbox?
