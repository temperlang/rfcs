# Proposal: Opaque diagnostics

Author(s): Mike S.

Last updated: 2026-12-11

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/712

## Abstract

Many runtimes have good tools for looking at values while debugging, like
the object inspector in a browser's web console.  Temper code can't use
them, because the only way it can log is to turn everything into a
string first.

This proposal adds an *opaque diagnostic*: a snapshot of a value, made
for debugging, that Temper code can create but can't look inside.  Since
it has no meaning in Temper, each backend is free to show it however its
runtime and tools do best.  The same values would let `std/testing`'s
assertions show the values involved in a failure, and would let the
compiler and its console draw diagrams of complex values.
[Spytial](https://www.siddharthaprasad.com/papers/ptkns-spytial.pdf)
could provide a good default way to show them.

## Background

### Printf debugging today

One way to debug Temper is `console.log` with a string, often built with
interpolation:

```temper
console.log("tree is ${tree}");
```

`Console` has one method, `log(message: String)` (see
`lib/core/console.temper.md`), so every value is converted to a string
before the console sees it.

Some runtimes do much more with values than print them.  In a browser,
`console.log` accepts strings and values.  You can expand a value that's
an object in the object inspector, then expand its properties, and so on.
That's good developer experience, and it's lost when debugging a
JavaScript translation of Temper, because the console only ever gets a
string.  Other runtimes and languages have different facilities, and the
trick to using any of them is the same: get raw values to whatever the
console is connected to, instead of converting everything to a string in
advance.

### Why `toString` can't be the answer

A value's string form has semantics: it has to be the same on every
backend.  Tests compare it, and programs use it to externalize values,
for example in CSV files.  The string form of a `Float64` or an `Int32`
has to be one particular string; no variation from backend to backend is
allowed, because it's part of the language's semantics.  Many functional
tests are of the form "do this, it logs that, check standard output", so
logging a string is significant too: `console.log("...${x}...")` means
concatenation and the usual string conversions.

For debugging, we explicitly *don't* want the same semantics everywhere.
We want each backend to connect to its runtime's and target language's
own debugging facilities.

### Spytial

[Spytial](https://www.siddharthaprasad.com/papers/ptkns-spytial.pdf) is a
system for drawing and visualizing object graphs.  It can be customized:
a tree data type can be drawn as a tree.  From a conversation with
Siddhartha Prasad, its designer, it's organized in four parts:

1. **Language integrations** present values as
2. **a graph** of *atoms* (proxies for values) and *relationships*, such
   as "is referenced through property `.left`", with aesthetic metadata.
   The graph feeds
3. **a constraint generator.**  It filters and coalesces relationships
   based on aesthetic hints, and produces relative positions, such as
   *above* and *to the left of*, rather than pixel positions.  These can
   be rendered by
4. **a rendering engine,** based on JavaScript in a web page, which
   allows display and interaction.

Part 1 is very language-specific.  It uses runtime introspection in
dynamic languages and metaprogramming in Rust.  Parts 2 and 3 could
perhaps be ported to Temper.  Part 4 might benefit from other ways to
render, such as SVG, or rendering to an image and showing it in a
terminal with [viuer](https://github.com/atanunq/viuer).

Spytial takes care that if part 1 represents a value faithfully, parts 2
and 3 may simplify and declutter, but don't lie about the value.

A language's integration only needs two things:

- **Dealiasing:** a way to tell whether two values, reached by different
  paths of property reads, are the same value, and so the same atom.
- **Enumerating:** a way to list a value's outgoing relationships.

Spytial also has a system of hints, exposed in Python as decorators on
types: a property that stands for the whole value, a direction for a
relationship, and the styling and grouping of elements.  See section 3
of the paper.

## Proposal

### An opaque diagnostic type

Add a type, `OpaqueDiagnostic`, with essentially no API surface in
Temper.  It's a representation of a value that Temper code can't assign
any meaning to: you can make one from a value, but you can't ask Temper
questions about it.  It's opaque in the sense that you can't look inside
it.  It's derived from a value, but it isn't the value.

Each backend decides what an `OpaqueDiagnostic` holds and how it's shown.
In JavaScript it might hold the value, for the object inspector.  On
another backend it might be a string, or a Spytial graph.

### Making a diagnostic is when to snapshot

An operation makes an `OpaqueDiagnostic` from any value.  That conversion
is the place to take a snapshot.  You might log a value, change it, and
log it again.  If the value were passed through as it is, taking a
snapshot would be up to whatever receives it, and often it wouldn't.  On
many backends, converting it to a string might be the best way to take a
snapshot.  Having one clear place where the snapshot happens means
`console.log` doesn't have to do it.

Diagnostics compose, and making them is driven by types, not only by the
console:

- A list's diagnostic is made from its elements' diagnostics, a
  diagnostic that says "here's a list of these things".  The conversion
  is recursive.
- A type can say what a good debugging representation of it is.  For
  example, a tree type might say: draw me as a tree, whose nodes' values
  are themselves shown by their own types' means, perhaps as graphs
  grouped inside graph nodes.  Ultimately it has to bottom out on
  strings.  Exactly how isn't critical.

### A good default: Spytial graphs

Temper can provide a reasonably good default by producing Spytial's
graph (part 2), and perhaps running its constraint generator (part 3).
That needs Spytial's two integration pieces:

- **Enumerating** is already solved: `@json`'s automatic encoders and
  decoders list a type's properties, as name and value pairs, and then do
  type-specific work for each property's type.
- **Dealiasing** can use a conservative `couldBeIdentical` predicate.
  That's the predicate planned for fast paths in automatically generated
  equality functions; it doesn't exist yet.  Backends don't all need to give opaque diagnostics the same
  quality of service: a backend that can't tell that two values are the
  same object shows them as two atoms.  When types can opt in to reference
  identity, as `===` is reserved for, that check would serve here too.

Hints can come later.  If Temper offers a basic version, widely used,
high-effort libraries might ask for Spytial's hints.  Adopting the names
of Spytial's Python decorators as Temper decorators would let people
carry over what they know.

### No information hiding

Diagnostics have no meaning in Temper, so they needn't respect
visibility or information hiding: a diagnostic may show private
properties.  It's used in only two ways:

- interactively, by someone debugging; and
- in a test report, explaining why a test failed.

Production code doesn't render diagrams of object graphs, so looking
inside the box has no consequences.

### Uses

- **`std/testing`.** When an assertion fails, the report can show the
  actual values, beside the expected ones, to help the person debugging
  the test understand why.  A test runner that connects `assert` to
  something smart could use them.
- **Logging.** `Console` needs to be richer than "convert everything to
  a string":
  - a way to log one value, as a diagnostic;
  - a way to log a formatted message: text with diagnostics embedded in
    it.  This could be `console` used as a string tag, which turns each
    hole into an opaque diagnostic.

  An implementation can always turn such a message into one string and
  log that.  It could also do something richer.  The JavaScript web
  console, for example, could keep the text between holes as strings,
  unpack each diagnostic that holds a value, and pass them all to the
  browser's `console.log`, so the object inspector works while debugging
  Temper translated to JavaScript.

  `console.log(String)` has to keep its meaning, since tests depend on
  what it prints.  So this has to extend `Console` compatibly.  Overload
  resolution might help, or it might be simplest to add a separate
  method, such as `console.debug`, for interactive debugging.
- **The compiler and its console.**
  - Temper's compiler diagnostics and its built-in console could include
    a block of Spytial graph (part 2), and a reference to Spytial's DSL.
  - The block can be rendered as text, for low-vision users and for
    complete CI/CD logs, or drawn as a diagram, where that's supported
    and wanted.
  - Temper would probably use a viuer-based Spytial frontend for the
    terminal, if there is one.

## Rationale

**Strings.**  Logging strings works on every backend, but gives up every
runtime's richer tools.  Changing what `toString` produces for debugging
would break its cross-backend semantics.

**Raw values.**  Passing raw values to the console gets the web console's
object inspector, but leaves taking a snapshot to the receiver, so a
value logged and then changed may show its later state.  It also gives
types no way to say how they should be shown, and it puts no limit on
what code may do with what it receives.

**Opaque diagnostics** have a clear point at which a snapshot is taken.
They compose by type, leave each backend free to show values its own
way, and, because Temper can't look inside them, add nothing to the
language's semantics that backends must agree on.

**Spytial as the default.**  Most of what it needs, Temper already has
for `@json`.  Spytial's design takes care not to misrepresent values.
Porting parts 2 and 3 to Temper might also help Spytial reach more
languages.  Later, a translation mixing JavaScript and Wasm might be
useful to Spytial, especially if parts get faster: the constraint
solver's loop might be a candidate.

## Compatibility

`OpaqueDiagnostic` and the operation that makes one are additions.
`Console.log(String)` keeps its meaning, and tests that check what it
prints are unaffected.  New logging goes through new overloads or a new
method.

## Implementation

1. **Port enough of Spytial to Temper:** the graph (part 2), and perhaps
   the constraint generator (part 3), with the help of Spytial's authors.
2. **Define `OpaqueDiagnostic`,** which connects to something on each
   backend but has almost no API surface.
3. **Add the operation that makes a diagnostic from any value,** using
   the same machinery that `@json` uses to list properties, and
   `couldBeIdentical` for dealiasing.
4. **Use diagnostics in `std/testing`,** for failed assertions.
5. **Extend `Console`.** Work out the overloads, or a new method, for
   logging values and formatted messages with embedded diagnostics.
   Then give the JavaScript backend's console a richer implementation.
6. **Research each supported language's opportunities for better
   debugger integration.** For example, does VS Code offer anything
   richer than logging a string?  Its debug adapter protocol may.
7. **Add a Spytial block to compiler diagnostics and the built-in
   console,** rendered as text or as a diagram.

## Testing

- **Composition:** a value's diagnostic is made from its parts'
  diagnostics, for lists, maps, and classes, including private
  properties.
- **Snapshots:** a value logged, changed, and logged again shows two
  different states.
- **Dealiasing:** two paths to one object give one atom where the
  backend can tell, and never give one atom for two different objects.
- **Compatibility:** functional tests of `console.log(String)` are
  unchanged.
- **Test reports:** a failed assertion's report shows the values
  involved.

## Documentation

- `Console`'s documentation, on when to log strings and when to log
  values.
- A section in the debugging documentation on what each backend does
  with diagnostics.
- If hints are adopted, how a type says how it should be shown.

## Open issues

- **Where things live.** Should `OpaqueDiagnostic` and the operation
  that makes one be in `core` or `std`?  What are their names, and
  would RFC 670's `supports` be the way for a type to customize its
  diagnostic?
- **The logging API.** Overloads of `log`, a separate `debug` method,
  `console` as a tag, or several of these?
- **Size.** How deep does a diagnostic go, and how are large or cyclic
  graphs cut off?  Dealiasing handles cycles only where the backend can
  tell two references point to the same object.
- **Which parts of Spytial to port,** and how to keep them in step with
  Spytial.
- **Debugger integration** on each backend.
