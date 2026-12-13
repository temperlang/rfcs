# Proposal: Actors and isolated computation

Author(s): Mike S.

Last updated: 2026-12-11

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/665

## Abstract

Actors are critical for good support for BEAM runtime languages.

And JS, Dart, and other targets have mechanisms for workers that are similar in some ways.

This document will gather requirements around actors and actor isolation so we can identify a semantics that works well with languages with native support for isolated computation, and is translatable to most that don't.

## Background

### What an actor is

Actors are building blocks for larger systems.  An actor can:

- do work, by running code;
- read messages from its mailbox (its inbox);
- send results to other actors' mailboxes; and
- spawn new actors.

Sending to another actor means actors need to refer to one another.  In a
typical actor system that's a reference that can be passed around, so a
reference to an actor can itself arrive in a mailbox.

Spawning provisions an actor with some code to run and some initial state:
"I need an actor to compute primes for me, starting above *n*."  The actor
then typically loops over its mailbox, though the exact structure of that
loop doesn't matter much.  So actors have a life cycle like objects': an
actor is provisioned with initial state the way an object is constructed
from its constructor's inputs.  Web Workers and Swift's actors follow
this philosophy.

A mailbox can be seen as a method call.  A method call names an operation
and gives its arguments, and an object with many methods is equivalent to
an object with one method whose input says which method to call and with
what.  We can translate back and forth between those two views, and
Swift's actors make it explicit: you declare something much like a class,
and it runs independently of the others.

### Kinds of isolation

Actors are isolated: one can fail while the others carry on.  There are
different takes on how much isolation that needs.

- **Swift and goroutines** have no process isolation.  What lands in a
  mailbox is any value of the language; nothing needs to be able to cross
  a process boundary.  To send something to another process or over the
  network, you serialize it to bytes and deserialize it on the other side.
- **Web Workers** (JavaScript), **Dart isolates**, and, as I understand it,
  **BEAM** give each actor its own memory space.

In conversation, Carl Hewitt, who articulated and advocated for the actor
model early on, was fine with isolating actors as separate threads for
many uses.  But he spent much of his career arguing that the more process
isolation you can get, the better: systems of cooperating processes that
can fail separately are more reliable.  That's especially true of
optional, nice-to-have services, which shouldn't take down the bedrock
systems that need to keep running.

### Why actors make good building blocks

One way Hewitt explained it is still valuable: shared-memory concurrency
has real benefits and real drawbacks, and actors get many of the benefits
while avoiding many of the drawbacks.

Shared memory is fast and efficient: you read it and write it directly,
as long as you're careful not to step on each other's toes.  An actor has
direct access to the memory it sets up for its own work, and what it
really does is *mediate serialized access* to that memory on behalf of
everyone who needs it.  Rather than reading it yourself, you put a request
in the actor's mailbox, and it copies out the part you need and sends it
to you.  As long as the actor is a loop over its mailbox, there are no
races, and the exclusion of multiple readers or a single writer comes for
free.  The mediation costs some overhead, so you don't get all of shared
memory's benefits, but you get a lot of them.

You also get a measure of invariant preservation: whatever invariants the
actor's code preserves, everyone who asks it to do work benefits from the
effort that went into preserving them.

### Actors and Temper classes

Temper will put a lot of constraints on top-levels (see
[RFC 666](../666-top-level-safety/README.md)), but a class gets to set up
its own bookkeeping state however it likes: private properties that only
it manipulates, or temporaries closed over in a `do` block.  We have much
more freedom with local state than with globals, and serialized access to
local state is exactly what an actor provides.  So actors and classes fit
together naturally.

## Proposal

### Process isolation

I think process isolation is the direction we want to go, which differs
from the Swift and goroutine way.

- We want actors that map closely to what BEAM provides.
- We want to give JavaScript access to Web Worker facilities, and Dart
  access to isolates.
- For the semantics to work out, each actor probably needs to be in its
  own process: its own runtime with its own copy of global state.  If
  two actors depend on the same Temper libraries, each has its own memo
  tables and its own globals that accumulate state.  (See
  [top-level state under isolates](../666-top-level-safety/tom/claude-isolates.md).)

It might also be really nice if actors needn't be translated to the same
language.  Some actors could run in a web page via the JS backend, while
others are spawned as Web Workers running WASM produced by the Rust
backend.

### Actors are classes in an isolated memory space

- **Creating an actor spawns a process,** which runs Temper code too.
- **An actor's inbox is a queue of a sealed interface.**  Since a class
  with many methods is equivalent to one with a single method that takes
  a descriptor, a sealed interface is a great way to specify the kinds of
  messages an actor handles.
- **Messages are mobile values:** a set of types we know how to send back
  and forth across process boundaries.  To create an actor, you specify
  the type of its inputs, what sits in its mailbox, along with an encoder
  of them to bytes, and likewise for its responses.  (See
  [messages and failures](tom/claude-messages-and-failures.md) and
  [value types](../668-value-types/README.md).)
- **Requests and responses feel like method calls.**  In the actor model
  a response is just another message, and responses don't always
  correspond one to one with requests.  But a one-to-one request and
  response is very common, so that should be easy.  Corresponding to an
  actor's class is an interface whose methods return promises for the
  responses, so sending a message feels like calling a method and
  getting back an async result.  When you don't care about a response,
  that should be easy too.

### Actor references are hard to forge

An actor should be able to assume that messages in its mailbox come from
someone who was given a reference to it, not someone who found it by
port scanning or enumerating process IDs.

So an actor reference should embed not just how to find the actor but
also how to sign a message so that the actor doesn't discard it on
arrival.  For example, when an actor is spawned, the spawner might
generate a key pair, or some other shared secret between spawner and
spawned, that becomes part of the reference, and the actor checks
signatures on its input.  The details need working out on paper.

An actor might also opt into accepting messages from the public at large.
That may be a way to bridge actors as agents in the actor model and actors
as publicly accessible members of a service-oriented architecture.  Either
way, actor references with trust built in would be good.

### Changes to core & std

Actor enables classes extend it to operate in an isolated memory-space;
they can fail independently of the runtime that spawned them and which
delegates tasks to them.

They have type parameters that describe things that can be sent
back and forth between client runtimes, and the actor's isolated runtime.
The *ByteCodec*s explain how messages and responses are translated back
and forth.  It supports encoding its initial *STATE* so that the state
can be unpacked by the isolated runtime support code before the *Actor*
is fully instantiated.

```ts
export interface Actor<
  /** Type for initial state; typically the constructor input */
  STATE,
  /** Type for messages enqueued on the mailbox. */
  MESSAGE extends AnyValue,
  /** Type for responses to messages that are not explicitly sent as messages themselves. */
  RESPONSE extends AnyValue,
> supports ByteEncoding<STATE> {
  public messageCodec: ByteCodec<MESSAGE>;
  public responseCodec: ByteCodec<RESPONSE>;

  /**
   * Introduces the actor to its mailbox which code in the isolated runtime
   * may enqueue as messages are received via IPC, TCP, named pipe, mmap, etc.
   */
  public useMailbox(mailbox: Mailbox<MESSAGE, RESPONSE>): Void;

  /**
   * Called in the isolated runtime to start the actor's main loop which typically
   * involves taking entries from the mailbox, and processing them, until both the
   * mailbox is empty and they have been closed.
   */
  public run();
}
```

Mailbox defines a store of messages send to an [Actor].

```ts
@connected
export class Mailbox<MESSAGE extends AnyValue, RESPONSE extends AnyValue> {
  public popBlocking(): Promise<MailboxEntry<MESSAGE, RESPONSE>>;

  public pop(): MailboxEntry<MESSAGE, RESPONSE>?;

  public isEmptyAndClosed(): Boolean;

  public isClosed(): Boolean;

  /** Switches the mailbox to a mode where nothing new can be enqueued. */
  public close(): Void;

  @connected
  public static new<MESSAGE extends AnyValue, RESPONSE extends AnyValue>():
    MailboxAndInbox<MESSAGE extends AnyValue, RESPONSE extends AnyValue>;
}
```

MailboxEntry bundles enough info for an [Actor] to respond to a message.

```ts
export class MailboxEntry<MESSAGE extends AnyValue, RESPONSE extends AnyValue>(
  public message: MESSAGE,
  public responsePromiseBuilder: PromiseBuilder<RESPONSE>,
) {}
```

MailboxAndInbox pairs together a mailbox with the inbox which allows adding
to its end.  The isolated runtime support code that starts an actor creates one
and keeps the inbox for itself while providing the mailbox to the newly created,
but not yet run, actor instance.

```ts
export class MailboxAndInbox<MESSAGE extends AnyValue, RESPONSE extends AnyValue>(
  public mailbox: Mailbox<MESSAGE, RESPONSE>,
  public inbox: Inbox<MESSAGE, RESPONSE>,
) {}

export @fun interface Inbox<MESSAGE extends AnyValue, RESPONSE extends AnyValue>(
  MailboxEntry<MESSAGE, RESPONSE>
): Void;
```

### Using an isolated actor step by step

These are the steps that a developer would go to to use an actor
to handle some part of a complex computation.

Let's imagine that a library wants to provide a facility for processing
large data files of a particular format, and this process might fail
(memory requirements are hard to predict).

*Written up from voice notes of 2026-12-11 (spawning, the large-file
processor, and messages and cancellation).  Where the notes stopped,
steps that follow from them are marked as such.*

#### Runtimes, not processes

The isolation might come from a separate process, from several virtual
machines in one process, from a container, or from another machine.  It
doesn't matter here, so these notes say *runtime*:

- the **main runtime**, where some code decides it needs an actor; and
- the **isolated runtime**, which runs the actor.

The participants, which are the columns of the diagram below, are:

| Participant | Runs in | What it is |
| ----------- | ------- | ---------- |
| User code | main runtime | the library code that wants work done |
| `std/actors` | main runtime | `spawn`, and the handle it returns |
| Support code | isolated runtime | starts the actor, moves bytes on and off the channel; mostly not specific to any actor |
| Actor instance | isolated runtime | an instance of the user's actor class |
| Work loop | isolated runtime | the actor's coroutine that takes entries from the mailbox |
| Mailbox | isolated runtime | the point of coordination between the support code and the work loop |

The work loop needn't be a coroutine; an actor's `run` can start any
code.  In this example it is one, which pauses until the mailbox has
something for it.

#### The actor class

An actor is a class, as in Swift: the class declares the state the actor
keeps and how it's constructed.  Code may also create instances of an
actor class and use them locally, without isolation; nothing needs to
prevent that.

To be spawned, a class:

- **Implements `Actor<C, I, O>`,** whose type parameters are its
  initial state (C), its message type (I), and its response type (O).
  The interface also carries the actor's life cycle: starting, ready,
  working, draining (finish what was accepted, but accept nothing new),
  and done.
- **Takes exactly one constructor parameter,** of type C.  An actor that
  needs several things can bundle them in a data class, which needn't
  be exported widely.  The initial state is separate from messages: it
  arrives before any loop runs, so the class's properties can be
  constant.
- **Has three byte codecs,** for C, I, and O.  The actor holds them as
  private properties and exposes them through getters on `Actor`.
  Codecs are policy objects: stateless, and with little authority, since
  anyone who reads the wire can see what's being sent.  So exposing them
  is fine, and it lets the spawning side encode with the very same
  codecs.  If the types support byte encoding (see
  [RFC 670](../670-type-associated-operators/README.md)), the codecs
  come from there; this is composition, so there's no need for a static
  method convention for decoding on the actor class itself.  This RFC
  doesn't choose a wire format: UTF-8 JSON is easy to debug and fine
  where isolation matters more than throughput, and a terser binary
  format may come later.  Whatever the format, each side runs a
  translation of the same Temper codec, possibly into different
  languages, and if encoding and decoding are inverses, the state and
  messages arrive by copy.
- **Has no type parameters, at first.**  A class without type
  parameters is identified by its qualified name, which is enough to
  tell the isolated runtime what to create.  Generic actors can come
  later, if we find a way to generate their support code on backends
  that don't erase types.

For the example:

```ts
// Sketch: names and syntax are not settled.
export sealed interface LfpMessage {}
export class Start() extends LfpMessage {}
export class Status() extends LfpMessage {}
export class Cancel() extends LfpMessage {}

export sealed interface LfpResponse {}
export class Started(public problem: Problem?) extends LfpResponse {}
export class Progress(public done: Int, public total: Int) extends LfpResponse {}

export class LargeFileProcessor(
  private path: FilePath,
) extends Actor<FilePath, LfpMessage, LfpResponse> { ... }
```

The processor is mostly busy processing its file, but it also answers
requests for status, so that a progress bar can be updated, perhaps
after the user has switched to another page that registered for
updates.  Not every response makes sense for every message: a `Status`
should get a `Progress`.  Temper isn't dependently typed, so the code
handling responses filters out nonsense, and reading the actor's code
is how we convince ourselves the pairs are sensible.

#### The mailbox

Every mailbox entry pairs a message with a promise builder for its
response (`MailboxEntry` above), so the actor has a place to put the
response when it has one.  The model doesn't require one response per
message, but it's convenient for most uses, and an actor can still
respond in other ways, by sending to another actor's handle.

The mailbox must be thread-safe.  It also takes part in the life cycle:
closing the actor closes its mailbox, so it accepts nothing new, and a
pending promise for the next entry is broken when the mailbox is closed
while empty.  That wakes a work loop that checks for closing, so it can
clean up.  The loop is roughly: take the next entry; if that fails
because the mailbox is closed and empty, leave the loop; otherwise,
process the entry and send a response.

Privileged support code creates the mailbox and hands it to the actor
through `useMailbox`.  The actor keeps it in a private `var` property,
initially `null`.  Constructing the actor with its mailbox wouldn't
simplify cycle checking, since the mailbox is mutable anyway.  The
alternative, an actor that creates its own mailbox and exposes it with a
getter, means anyone who gets a reference to the actor instance also
gets its mailbox.  Little other code is likely to run in an isolated
runtime, but handing the mailbox in is the principle-of-least-authority
choice.  An actor that is handed a second mailbox can ignore it or
panic; `useMailbox` is documented as being for the support code only.

#### The steps

```mermaid
sequenceDiagram
    participant U as User code<br/>(main runtime)
    participant S as std/actors<br/>(main runtime)
    participant R as Support code<br/>(isolated runtime)
    participant A as Actor instance
    participant W as Work loop
    participant M as Mailbox

    U->>S: spawn a LargeFileProcessor with path
    S->>S: encode path with C's codec; make keys
    S->>R: start runtime (actor's name, state bytes, channel)
    R->>R: load module defining the actor
    R->>A: decode state; construct
    R->>M: create mailbox, keep its inbox
    R->>A: useMailbox(mailbox)
    R->>A: run()
    A->>W: start async block
    W->>M: await next entry
    A-->>R: run returns
    R-->>S: ready, with the isolated runtime's public key
    S-->>U: controls: send function, cancel switch
    U->>S: send(Start())
    S->>S: encode, sign, record serial number and promise builder
    S->>R: signed bytes
    R->>R: check signature, then decode
    R->>M: enqueue entry (message, promise builder, serial)
    M-->>W: wake with entry
    W->>W: start processing the file
    W->>M: complete promise builder with Started(null)
    M-->>R: response ready
    R->>S: signed, encoded response with serial
    S->>S: check signature, decode, find promise builder
    S-->>U: promise for Start completes
    Note over U,M: TODO: asking for status (step 15)
    Note over U,M: TODO: the processing fails (step 16)
    U->>S: cancel()
    S->>R: cancel (control message)
    R->>A: cancel; close mailbox
    W->>W: drain entries, respond, leave loop
    R->>S: all done (control message)
    S->>S: break promises still pending
```

1. **User code calls `spawn`.**  `std/actors` exports a `spawn` function
   with type parameters C, I, O, and `A extends Actor<C, I, O>`.  The
   user code passes the initial state, the file's path.  How the caller
   says *which* actor class to spawn isn't settled: perhaps the actor
   class supports spawning through a static factory method (see below).

   *TODO:* How does the caller name the actor class: a type argument, a
   descriptor value, or the class's static factory?  What is the
   factory's signature?
2. **`spawn` prepares to start a runtime.**  It encodes the initial state
   with C's codec, and makes the secrets that will sign messages: the
   private key the handle uses to sign what it sends.

   *TODO:* The key scheme.  The isolated runtime needs the matching
   public key, or a shared secret, to check the handle's signatures.
   How does it get it: in the environment, on standard input, or in the
   first message?  And when does the isolated runtime make its own key
   pair, whose public half comes back in step 7?
3. **`spawn` starts the isolated runtime** through an affordance the
   backend provides, such as a process spawn.  It's like a `temper run`
   of the module that defines the actor, with an environment that says
   which actor to create (its qualified name), how to get the
   initial state's bytes (for example, on standard input), and which
   channel to use: IPC, TCP, a named pipe, and so on.  We control the
   environment of a process we spawn.  Exactly how is left to backends.

   *TODO:* What does `spawn`'s caller see if the runtime can't start, or
   the module fails to load, or no factory matches the actor's name?
   Does `spawn`'s promise break, and is there a timeout?
4. **Loading the module creates the actor.**  The isolated runtime loads
   the module defining the actor class, and, as a side effect of
   loading, support code notices the environment and calls the class's
   static factory.  This needn't burden backends:
   - In Java, support code can load the class by name and invoke its
     static method reflectively.
   - In C, a module that defines actors can include generated code that
     checks the environment variable: create the first actor type
     defined here if it names that one, the second if it names that
     one, and otherwise do nothing, since this either isn't an isolated
     runtime or it's running an actor from another module.

   This is starting a new runtime that loads Temper code, not forking.
   The isolated runtime may be a different translation of the same
   Temper libraries.
5. **The support code sets up the actor.**  It gets C's codec from the
   actor class, decodes the initial state, constructs the instance,
   creates a mailbox, keeps its inbox, and hands the actor the mailbox
   with `useMailbox`.

   *TODO:* The actor's codec getters are on the instance, but C's codec
   is needed before there is an instance.  Does it come from the static
   factory, from C's own support for byte encoding, or from elsewhere?
6. **The support code calls `run`.**  That transfers control to the
   actor, which starts its work loop in an async block and returns.
   Starting a coroutine doesn't block for long, so `run` returns quickly.
   The work loop doesn't process the file yet; it waits for a `Start`.
7. **The isolated runtime reports that it's ready.**  The support code
   starts watching its channel and sends back a ready message with the
   public key that will check signatures on what the isolated runtime
   sends.

   *TODO:* How are control messages encoded, and are they signed?
   Could a forged ready, cancel, or all-done message do harm?
8. **`spawn` returns the actor's controls.**  It has what it needs:
   whatever conveys the bytes (to be connected by the runtime to a
   real channel), the private key to sign messages, and the isolated
   runtime's public key to check responses.  It returns them as two
   separate authorities, because whoever spawns an actor may want to
   keep the power to end it while handing out the power to message it:
   - a **send function,** best a functional interface from a message to a
     promise for its response; and
   - a **cancel switch.**
9. **User code sends `Start`.**  It constructs the `Start` variant of
   `LfpMessage` and passes it to the send function, then perhaps logs
   whether starting succeeded when the promise completes or breaks.
   There's no need to wait for the actor first: messages are enqueued.
10. **The handle sends the message.**  It encodes the message with the
    actor's message codec, signs the bytes with its private key, writes
    them to the channel, looping until all are written, and creates a
    promise builder for the response.  Responses may come back out of
    order, so it records the promise builder in a table under a serial
    number that travels with the message.  Backends can choose how,
    though a sketch would help; on BEAM, we may not need our own
    protocol at all.

    *TODO:* Sketch the framing: what goes with each message (serial
    number, signature, length) and how the two kinds of message are told
    apart on the channel.
11. **The support code receives the message.**  It checks the signature
    *before* decoding: you don't unpack bytes and look inside them for
    a signature.  If the check fails, it logs and drops the message.
    Otherwise, it decodes the bytes with the actor's message codec,
    creates a promise builder on its side for the response, and
    enqueues the message, the promise builder, and the serial number on
    the mailbox through its inbox.

    *TODO:* What watches that promise builder, so that the support code
    knows to send a response (step 14)?  Does the support code await
    each entry's promise, or does completing it enqueue something?
12. **The mailbox wakes the work loop.**  The mailbox is no longer
    empty, so the work loop's await completes.

    *The notes stop here.  Steps 13, 14, 17, and 18 follow from earlier
    parts of them; steps 15 and 16 are gaps.*

    *TODO:* Confirm or correct steps 13, 14, 17, and 18.
13. **The work loop handles `Start`.**  It matches on the message with
    `when`.  For `Start`, it checks that it hasn't started already, and
    starts a second async block to process the file, while the outer
    block keeps answering messages such as `Status`.  The two might
    communicate through a pair of atomic integers: chunks done, and
    chunks in all, which the processor updates by occasionally checking
    the file's size.  The loop completes `Start`'s promise builder with
    `Started(null)`, or with a problem if it couldn't find or read the
    file.
14. **The response goes back.**  The support code encodes the response
    with the actor's response codec, signs it, and sends it with the
    serial number.  The handle checks the signature, decodes the
    response, finds the promise builder by serial number, and completes
    it.  The user code's promise completes.

    *TODO:* What happens to a response that fails its signature check,
    or whose serial number matches no pending promise?
15. **Asking for status.**  *TODO:* The user code sends `Status` while
    the file is processing, and gets `Progress`.  How does the outer
    async block read the processing block's progress safely?  And how
    does a page that registered for updates get them pushed, since those
    aren't one response to one message?  Perhaps the actor holds a send
    function for the subscriber, which means handles must be able to
    travel in messages.
16. **The processing fails.**  *TODO:* This is why the example uses an
    actor.  The processing runs out of memory, or panics, and the
    isolated runtime dies.  What does the main runtime notice (the
    channel closing, the process exiting, a missed heartbeat), and what
    then?  Presumably every pending promise breaks, and sending fails
    from then on.  Is anything like a supervisor told, and can user code
    tell a crash from a cancel?
17. **Cancelling.**  The cancel switch sends a control message.  The
    support code calls the actor's cancel method and closes the mailbox,
    so nothing new is accepted.  In the happy case, the actor works
    through the entries already enqueued, sends their responses, and
    leaves its loop.  If the actor manages its work with async blocks,
    Temper's normal mechanisms for exiting once all work is done take
    care of the rest.

    *TODO:* The unhappy case: an actor that doesn't drain, or takes too
    long.  Is there a deadline after which the runtime is killed from
    outside?  And how does the processing block learn that it should
    stop, rather than finish the whole file?
18. **All done.**  When the isolated runtime has been cancelled and has
    finished its work, it sends an all-done message.  The main runtime
    then knows no more responses will come, breaks any promise builders
    still pending for that runtime, and can reclaim its resources.

    *TODO:* Who reclaims what: the process, the channel, and the keys.
    And what happens to copies of the send function that were handed to
    others, once the actor is gone?

#### Two kinds of message

So two kinds of message cross the channel:

- **actor-specific messages,** whose types are the actor's type
  parameters, encoded with its codecs and signed; and
- **control messages,** the same for every actor: ready, cancel, and
  all done.

This matches the control lane in
[the reading notes](tom/claude-notes-review.md).

#### What this adds to the `std/actors` sketch

A sketch only, with the names and syntax still open:

```ts
/** Spawns an isolated runtime running an instance of A. */
export let spawn<C, I extends AnyValue, O extends AnyValue, A extends Actor<C, I, O>>(
  initial: C,
): Promise<ActorControls<I, O>>;

/**
 * What spawning an actor gives its spawner, as separable authorities:
 * messaging the actor, and ending it.
 */
export class ActorControls<I extends AnyValue, O extends AnyValue>(
  public send: ActorSend<I, O>,
  public cancel: ActorCancel,
) {}

export @fun interface ActorSend<I extends AnyValue, O extends AnyValue>(message: I): Promise<O>;

export @fun interface ActorCancel(): Void;
```

`Actor` would also gain:

- getters for its three codecs, in place of the `messageCodec` and
  `responseCodec` properties;
- a `cancel` method; and
- perhaps a getter for its life cycle state.  On the spawning side, that
  would need a promise, and inside the actor it wouldn't be useful, so
  it may belong only on the controls.


## Rationale


## Compatibility


## Implementation



## Testing and examples



## Documentation


## Effect on Backends

Backends that want to support actors need to provide:

- **a process-spawning primitive;** and
- **support for actor references,** in a `std` actor module, that bundle
  whatever process spawning yields (a process ID or a proxy for one) with
  cryptographically strong secrets that allow signature checking.

Core needs:

- **constraints on actors** so that what crosses a process boundary is
  mobile; and
- **encoders** for each actor's inputs and responses, and a way to
  enqueue responses.

## Open Issues

- How exactly references are signed and checked: who holds which part of
  a key pair, and what an actor does with a message that fails the check.
- How an actor opts into messages from the public, and what its reference
  looks like then.
- What makes a value mobile, and whether encoders are derived or written
  by hand.
- How actors translated to different languages (JS and Rust-built WASM)
  agree on encodings.
- How `spawn`'s caller names the actor class: a type argument needs
  something at run time to find the class's static factory, and generic
  actor classes need more than a qualified name.
- Whether the support code can be written in Temper, so that backends
  provide less.
- How serial numbers match responses to promises, and whether BEAM's
  own mechanisms make that unnecessary there.
- Where the life cycle state can be read, and whether sending waits for
  the ready message or queues until it arrives.

TODO: incorporate https://bsky.app/profile/bobbby.online/post/3n3xwbw6mgc2x
