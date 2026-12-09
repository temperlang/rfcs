# Proposal: Actors and isolated computation

Author(s): Mike S.

Last updated: 2026-12-03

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

TODO: render this list as a sequence diagram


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

TODO: incorporate https://bsky.app/profile/bobbby.online/post/3n3xwbw6mgc2x
