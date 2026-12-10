# Bobby's reading notes, weighed for Temper

By Claude Code (Claude Opus 5.5), 2026-12-09, on Bobby's annotated
reading notes (2026-12-09) about the [draft](../README.md) of
2026-12-03. Suggestions only; nothing here is decided. Earlier notes:
[review](claude-review.md) and
[messages and failures](claude-messages-and-failures.md).

## 1. What's new

Compared with the draft and our earlier notes:

- **Actor and isolate as two units** (an actor owns state and fails
  alone; an isolate owns a heap and top-level state). *Adopt.* It names
  what our review called "as if isolated" and makes creating an isolate
  a separate, explicit act.
- **Mobile messages carry isolation inside one heap.** *Already ours*
  (messages note); the notes add that the backend may then copy, share,
  or move a message freely. Agreed.
- **Guarantee table** (what only an isolate adds: preemption, memory
  and native-crash containment, killing from outside, own globals,
  other language). *Adopt,* with one correction below: today every
  Temper runtime is cooperative, so the "threads preempt" cells don't
  hold yet.
- **Mailbox laws plus one conformance suite on every backend.**
  *Adopt;* cheap, and it turns "translatable to most" into a table.
- **Protocols (session types) separate from the message type.**
  *Defer;* keep the sealed interface simple and leave room.
- **Version skew: encode variants by name, never by position.**
  *Adopt the naming rule now;* defer fingerprints and skew checks.
- **References that name an incarnation (epochs) instead of signing.**
  *Partly.* A fresh reference per spawn already names one incarnation;
  epochs matter only once names or addresses outlive a restart.
- **Bounded mailboxes with a control lane** for death notices.
  *Adopt the control-lane rule;* defer bounds and policies.
- **Crash branches in protocols.** *Defer* (March itself says its proof
  doesn't cover them).
- **Placement outside code** (a deployment file). *Adopt the principle*
  that libraries define actors and the application places them; no file
  format in this RFC.
- **Deterministic test harness** (drain all mailboxes, crash on demand).
  *Adopt;* our review had only "spawning could be an effect".
- **March's warnings** (flat message namespace, call routed to tag 0,
  "permanent" meaning something else than in OTP, state dies with the
  actor, authenticated but unencrypted frames). *Adopt as lessons,*
  especially: use OTP's words with OTP's meanings, or other words.
- **The Elixir reading:** unlisted messages on BEAM, native-feeling
  Elixir calls (`GenServer.call`, plain terms, `child_spec/1`), tasks
  versus actors, backpressure, observability through OTP compliance,
  testing an actor class as a plain object, code upgrade.
  *Adopt all as questions;* code upgrade explicitly out of scope.
- **Proposed RFC text:** two units, failure and monitoring, waiting
  handlers, send guarantees, a rationale, a compatibility table, four
  test programs, and ten open issues. *Mostly adopt,* with fixes below
  (the send section contradicts itself; the table needs Temper's real
  runtimes; "reject at build time" must be each backend's own check, not
  a list in the compiler).

Not addressed by the notes, still open from our 2026-12-07 sketch
review: one `RESPONSE` type per actor versus a response type per
message, and promise- versus generator-based mailboxes.

## 2. What fits Temper

**Ground truth.** Every current backend (C++, C#, Java, JavaScript, Lua,
Python, and Rust) already runs `async` blocks the same way: one block at
a time, switching only at `await`, on one ready queue (an event loop in
JS, Lua coroutines, a single `temper-async` thread in C#, Java, and
Python, a runner in Rust, a single-threaded loop in C++). Generators are
native in JS, Python, C#, and Lua, and lowered to state machines by tmpl
for C++, Java, and Rust. The C#, Java, and Python runtimes already note
that the queue is swappable, "one queue per isolate or actor". So:

- An actor in a shared isolate is one generator-backed loop on that
  queue. That works on all seven backends today, in pure Temper, with
  `PromiseBuilder` for replies.
- It's cooperative everywhere, BEAM aside. Actors spread over many
  threads would need RFC 666's thread-safety rules first.
- Each runtime already has a "drain all async work" hook for tests (JS
  `finishAsyncWork`, Rust's test work), which is most of a
  deterministic harness.

Fit per proposal. "Shared heap" means C++, C#, Java, Rust, Go, Swift, and
C; "event loop" means JS, Dart, Lua, Python, and PHP.

| Proposal | BEAM / Elixir | Shared heap | Event loop | Cost |
|---|---|---|---|---|
| Actor/isolate split | process / node; exact fit | actor = queue + task; isolate = OS process (or classloader, `AssemblyLoadContext`, WASM instance) | actor on the loop; isolate = Worker, Dart isolate, OS process, subinterpreter | cheap for actors; isolates hard everywhere but JS, Dart, WASM |
| Mobile messages as the rule | terms are immutable already | needs RFC 666/668's `@imu` or value types | same; JS can't send functions anyway | cheap once 666/668 settle; blocked until then |
| Monitors, no links | `Process.monitor` | library code | library code | cheap; but see ownership below |
| Run-to-completion handlers | `GenServer.call` blocks the caller | falls out of one generator per actor; Swift's own actors are reentrant, so don't map to them | falls out of the loop | cheap; deadlocks bounded by timeouts |
| Send guarantees, bounds, control lane | order per pair; no native bounds | queue choice | queue choice | order and control lane cheap; bounds on BEAM need a proxy or `max_heap_size` |
| Epoch vs signed references | pid has a creation counter | object reference | object reference; `MessagePort` across Workers | references unforgeable in-isolate for free; crypto only at network edges |
| Protocol/session types | Elixir has none | — | — | language weight; defer |
| Deployment-file placement | releases, `sys.config` | host config | host config | out of scope; principle only |
| Deterministic harness | ExUnit plus a manual scheduler | drain hook exists | drain hook exists | cheap |
| Tasks first | `Task` | thread pool | Worker, `Isolate.run` | same-isolate task is just `async`; off-thread task needs an isolate |
| Smallest core | — | — | — | see section 3 |

Cheap versus hard:

- **Cheap:** actors in one isolate on all backends; per-sender order;
  timeouts; monitor notices; "a panic ends one actor" where a runtime
  already wraps each step (the JS runtime does, to keep failures for
  tests; others need a small connection).
- **Hard: preemption.** Only BEAM preempts (by reductions). Elsewhere a
  looping handler stalls its isolate, and Temper's single turn makes
  that true even on threaded hosts. Say so plainly; don't promise it.
- **Hard: killing from outside.** Only isolates can be killed: Worker
  `terminate()`, Dart `Isolate.kill`, OS processes, BEAM `exit/2`. Java
  and .NET can't safely kill a thread, and Python can't at all. An
  actor in a shared isolate can only be stopped between messages.
- **Hard: per-isolate globals on JS, Lua, and Python.** JS gets them
  from Workers at a module reload each. Pure Lua can't make a new
  state; Lanes or similar need C. Python needs subinterpreters (3.12 C
  API, 3.14 module) or processes, and Temper targets 3.11. So isolates
  are an opt-in host connection, never a semantic every backend owes.
- **Hard: OTP-compliant processes on BEAM.** A pure-Temper loop
  translated to Elixir would be a custom `receive` loop and lose
  supervision trees, `:sys` and `observer`, and hot upgrade. A future
  BEAM backend should connect actors to `GenServer` (with `handle_info`
  for unlisted messages and a `child_spec/1`), and keep message terms
  plain inside a node. The API in section 3 is shaped so that mapping
  is direct.
- **Ownership without links.** OTP uses links so children die with
  their supervisor. With monitors only, Temper needs another rule
  against orphans, such as "an actor ends when its owner ends" (Akka's
  parent-child rule), or every library leaks on failure.

Potential backends: Go (goroutine plus channel, shared heap; a good fit
for actors, isolates are processes), Swift (custom mailbox, not native
reentrant `actor`; `Sendable` matches mobility), Dart (the event-loop
row, with real isolates), PHP (fibers on one loop; isolates by
process), C (needs its own scheduler over tmpl's state machines; opt
out first), WASM (an instance is a natural isolate, hosted by a
Worker).

## 3. Recommended first version

All in `std/actors`, no new syntax, beta like every library:

1. **One isolate only.** Spawn places an actor in the current isolate
   and returns a typed reference to that incarnation.
2. **Request and reply, and one-way send,** with per-sender order.
   Replies are promises; a request times out or fails with "target
   lost" as a `BrokenPromise` cause, never a panic.
3. **Run to completion:** a handler waiting on a reply takes only that
   reply; other messages stay queued in order.
4. **Failure:** a panic ends the actor; pending requests fail. The pure
   fallback may treat a panic as losing the isolate (every actor in it),
   which is consistent with the two-sizes rule. Runtimes that can catch
   per step connect the finer behavior.
5. **Monitors** with exactly one notice, on a lane no bound can drop,
   and an owner rule so children end with their owner.
6. **Mobile messages** from day one, so moving an actor into an isolate
   later never changes type checking. If RFC 666/668 haven't settled
   `@imu`, v1 waits on that rather than inventing its own notion.
7. **Deterministic test scheduler** (drain, crash on demand), and actor
   classes usable as plain objects in tests.
8. **Mailbox laws as a Temper conformance suite,** run on every backend;
   each backend reports what it keeps. Backends opt in through their own
   connections; the compiler lists none.

Defer, each additive later: isolates and encoders; bounded mailboxes
and policies; registries, names, and epochs; signed references and
public actors; cross-language isolates; links and supervisors (library
code on monitors); protocols and crash branches; deployment files;
hot upgrade. When in doubt, leave it out.

Fixes for the proposed RFC text:

- **Send guarantees contradict themselves:** "a send never blocks" and
  a "block the sender" policy can't both hold. Pick "never blocks" for
  v1; bounds come later with drop policies only.
- **Rationale "no per-reference cryptography":** agree, but "authenticated
  by the transport" must then be a stated requirement on any isolate
  transport, not an assumption.
- **Compatibility table:** replace Java/C# "virtual thread" and Python
  "thread" with Temper's single turn, until RFC 666 allows more.

## 4. Claims to verify

March (all **unverified**; from Bobby's notes, which in turn cite
March's documentation and say nothing was run): the mailbox laws and
proofs, two backends, endpoints protocols and generated linear types,
fingerprints and `VersionSkew`, epoch capabilities and `send_checked`,
mailbox policies with an exempt control lane, crash branches,
`topology.toml`, `run_until_idle` and `t.crash`, and every item in
"Where March is a warning". Check before the RFC cites any of them.

Erlang, Elixir, and others, **from my knowledge, not re-checked**:

- A BEAM process starts at roughly 2–3 KB; binaries over 64 bytes are
  shared by reference count. *Agrees with the notes.*
- Order is kept per sender and receiver pair; local sends never block
  and never fail, even to a dead pid. *Agrees.*
- **Late replies:** since OTP 24, `gen_server:call` uses process
  aliases, so a reply after a timeout is dropped, not delivered to
  `handle_info`. *The notes' example is out of date;* monitor notices,
  exit signals, and stray sends still land there.
- Elixir's default `handle_info` logs and drops. *Agrees.*
- BEAM has no bounded mailbox; `max_heap_size` can kill a process that
  grows too much. *Not in the notes; matters for bounds.*
- OTP supervisors link to their children. Akka never had Erlang-style
  links; it uses death watch plus parent-child stopping. *"Akka dropped
  links" is loose wording.*
- Swift actors are reentrant at `await`. *Not in the notes; matters for
  run-to-completion.*
- Gleam's `Subject` is a typed reply channel on BEAM, a precedent for
  typed references there. *Not in the notes.*
- `code_change`, `:sys.get_state`, `observer`, `child_spec/1`, `Task`,
  `Registry`, and `DynamicSupervisor` are as described. *Agrees.*
- Dart `Isolate.kill` and Worker `terminate()` kill from outside; Java's
  `Thread.stop` and .NET's `Thread.Abort` no longer work. *Agrees with
  the guarantee table.*

The Elixir reading is Bobby's reconstruction; nobody on the Elixir team
has reviewed it, and it should be labeled that way if quoted.
