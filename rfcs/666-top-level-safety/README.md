# Proposal: Top level definitions

Author(s): Mike S.

Last updated: 2026-11-28

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/666

## Abstract

Top-level `var`s are something that maybe we want to support in the
REPL, but top-level mutable state (including reassignable `var`s and
mutable values on `const` declarations) allows race-conditions and
unsynchronized data corruption hazards in a way that mutable local
variables and mutable values available to a single thread do not.

Temper has `@imu` as the basis for some checks around thread-safety: no
writer exclusion needed when not writable. But there are valid use
cases for top-level declarations: atomic integer boxes, thread-safe
caches of immutable keys and values like memo-tables.

A developer who is used to JavaScript and Python style, where you
rarely if ever worry about locking, should be steered away from unsafe
top-level mutable state by useful compiler diagnostics.

## Background

Top-level mutable state is a problem in many programming languages.
It introduces the possibility of race conditions, pointer corruption, and a whole bunch of other problems.

- In **JavaScript**, it's less of a problem, because of event-loop concurrency.
- **Python**, with its GIL, has fewer problems.
- **Java** avoids pointer corruption by mandating atomic pointer writes for all class fields in its memory model, but there's still lots of potential for race conditions and indeterminism.

Our relevant goal: we want users who aren't familiar with using mutexes in C++ to protect critical sections to still be able to write libraries that work, that don't panic, and that don't suffer pointer corruption.

Top-level mutable lists that several threads can mutate at once, or functions that several threads can call at once and that mutate unexported globals, create a lot of potential for problems.
Unless we provide general multiple-reader, single-writer exclusion, we need to assume that several threads could be reading and writing the same top-level state at the same time.

Functional languages often deal with this in a principled way.
There's no need for multiple-reader, single-writer exclusion when there's no writing: without mutable values at the top level, or at all, the problem doesn't arise.

Unfortunately, Temper's target audience isn't just FP people.
If you're used to JavaScript, you might think "I need to declare something, and then have a function that edits it."
Our goal is to let programmers who haven't learned a particular discipline for managing top-level mutable state use patterns they're familiar with, and get guided toward safe ones.

The team's earlier design notes ([tom/claude-history.md](tom/claude-history.md)) went the same direction: globals are immutable, except for a small set of types that are safe as globals, such as caches of immutable keys and values, and registry lists.
They also noted that a top-level 64-bit integer that's assigned more than once, mapped to an atomic type, avoids torn writes.

----

Temper encourages a quasi-notebooking style for top-levels.  Like ObservableHQ, top-levels are reordered based on dependency analysis.  Anything that reads a top-level is ordered after its declaration, and anything that assigns a top-level is weakly ordered before reads.

## Proposal

Only things that it's OK for multiple threads to access at once, for both reading and writing, go at the top level.

### Use cases

- **Memo tables and caches.**
  A memo table maps something representing a function's inputs to its output.
  The function looks in the table; if it finds what it needs, it returns that, and otherwise computes it and puts it in the table.
  A thread-safe map from `@imu` keys to `@imu` values allows memoizing anything whose inputs can be converted to something `@imu`, and whose output can be made from something `@imu`.
  For effective memoization, those conversions need to be trivial, or at least computationally cheap.
- **Serial numbers and flags,** with atomics.
- **Registries,** such as a list of plugins.
  If you register each by a key, for easy lookup, a thread-safe map works.
  If you just want a list, a thread-safe list.
- **Work queues.**
  Work items are executed in the order received, and something occasionally checks in, removing and processing items.
  There may be several writers enqueuing things, and an enqueue can be concurrent with an attempt to pop, so it needs to be a thread-safe queue.

### Top-level safe types

We carve out a category of types that are *top-level safe*:

- **`@imu` types.**
  They don't need multiple-reader, single-writer exclusion, because they can't be written.
  We don't have to grandfather them in; we declare that `@imu` types are safe.
  `Boolean` and `Empty` are among them.
- **Thread-safe collections**, designed specifically to be safe at the top level:
  - a **concurrent map**, whose keys are `@imu`, since they need to be hashed, and whose values are top-level safe;
  - a **concurrent list**;
  - a **concurrent queue**.
  
  A separate set type isn't very important: a concurrent map from `@imu` keys to `Empty` represents a set.
  If we get requests for one down the road, we can add it.
- **Atomics**, as in Java's atomic booleans, ints, and longs.
  An atomic doesn't have a complicated internal structure; often it's just bits.
  Each offers operations that correspond to atomic CPU instructions: an atomic long might support increment, and increment-and-return, which is good for serial numbers; an atomic boolean might support "invert if false, and return true if inverted".

That's a suite of in-language mechanisms, and we can add to it.

### Checks

Some modules come from the REPL.
There, there will be lots of top-level declarations, which you want to use from one input to the next, and it's one user doing that.
It's possible that a REPL user sets up several threads of control and gets into a sticky situation, but the REPL is a playground: a learning tool and an investigatory tool, not for long-running programs, and there's a user behind the keyboard.
So **we don't check REPL modules**.

The question isn't "are we running the REPL?"
The REPL can import modules that aren't interactive, and those need checking.
It's whether the module being processed is an interactive REPL module, which each module should already indicate, not just by the `interactive#N` naming convention.

For every other module, we look at each top-level declaration:

1. **A named function** is fine.
2. **A top-level `var`** is an error; we probably shouldn't have them outside the REPL.
   If the value doesn't need to persist past the code that runs when the module loads, the fix is to make it a temporary inside a `do` block.
3. **Anything else** is fine if its type is top-level safe.
   Otherwise, it's an error, like a top-level `var`, and the message suggests an alternative:
   - for a type defined in the same library that would pass the `@imu` checker, or that's marked partially `@imu`, consider making it `@imu` if you want to share it at the top level;
   - otherwise, a mapping from common mutable types to their top-level safe alternatives: `MapBuilder` to the concurrent map, `ListBuilder` to the concurrent list, and a `Deque` used as a queue to the concurrent queue.
     For example, a `MapBuilder` at the top level gets "Does this fall into your use case?  If so, use a thread-safe cache."

## Rationale

Making the safe thing the easy thing, and explaining why with a suggested alternative, steers people toward safe patterns without first teaching them locking.

`@imu` already gives us a checkable notion of "can't be written", so top-level safety builds on it rather than inventing a parallel one.

General reader-writer locking around top-level state would need whole-module reasoning about which code touches what, and still leaves programmers to get it right.
A small set of blessed thread-safe types puts the synchronization in the library, where it's written once.

## Compatibility

Existing code with top-level `var`s, or top-level values of mutable types, will get errors outside the REPL.
`do` blocks and the top-level safe types give each a fix.

## Implementation

- Add the concurrent map, list, and queue, and the atomics, to core or std, with each backend connecting them to its host's thread-safe equivalents.
- A top-level safety check that skips interactive REPL modules.
- The suggestion heuristics: the `@imu` checker's verdict on same-library types, and the table from mutable types to safe alternatives.

## Testing and examples

The test cases focus on the error messages produced, or their absence.
We need to go through the cases and work through them:

- a top-level `var`: an error suggesting a `do` block;
- the same in a REPL module: no error;
- a non-interactive module imported into the REPL: checked;
- a top-level `MapBuilder`, `ListBuilder`, or `Deque`: an error suggesting the matching safe type;
- a top-level value of a same-library class that would pass the `@imu` checker: an error suggesting `@imu`;
- a concurrent map with non-`@imu` keys, or with values that aren't top-level safe: an error;
- top-level `@imu` values, named functions, atomics, and concurrent collections: no messages.

## Documentation

The documentation for declarations needs to say: if you're declaring something at the top level, you have these strategies available:

- use a top-level safe type;
- if its lifetime doesn't need to exceed module initialization, put it in a `do` block;
- consider computing it on demand.

The reference definition of a top-level safe type can probably go in the documentation for `let` declarations.

## Effect on Backends

Each backend connects the concurrent collections and atomics to its host's: `java.util.concurrent` and its atomics in Java, `System.Collections.Concurrent` and `Interlocked` in C#, `std::sync::atomic` and locks in Rust, `std::atomic` and mutexes in C++.
Single-threaded hosts, such as JavaScript and Lua, can use ordinary collections and values.

## Open Issues

### Names

What are the concurrent collections and atomics called, and do they belong in core or std?

### What does "top-level safe" require of a concurrent map's values?

Top-level safe, as above, or `@imu` only, as memo tables need?
