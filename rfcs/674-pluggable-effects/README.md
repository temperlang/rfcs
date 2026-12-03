# Proposal: Externalities and sources of non-determinism

Author(s): Tom P., Mike S.

Last updated: 2026-11-28

Status: Proposed

Discussion at https://github.com/temperlang/temper/issues/674

## Abstract

Externalities are things made available by the programming language but which are not defined by the programming language.

For example:

- system time
- strong operating-system-provided sources of randomness
- environment variables
- network and file-system access
- the ability to spawn new processes

This proposes a way of providing service discovery using non-generic, non-sealed `interface` types which are uniquely
identifiable via their *qname* as a way to provide access to externalities which is readily met by host language
environments, provides for host-language customization, and might allow for substitution during testing.

tjp: I was just imagining that host code could use hooks we provide to init different implementations,
but standardizing things at the temper level, like how to provide test randoms, might encourage things
like what's in this rfc draft.

## Background

### Taming intrinsically non-deterministic externalities during testing

Often, good testing means needing to be able to substitute
externalities.  For example, having a clock that starts at a known
time and advances when the test harness says so avoids having to work
around differences in timestamps in diagnostics, or a deterministic
PRNG seeded to a known value allows for repeatable tests, and might
allow for fuzz/property based testing that dumps PRNG states allowing
reproducing problems seen during PRNG-driven testing.

```ts
// Define an interface with an API that allows interacting with the externality.
// Clock has no parameters, so the QName "//foo-library/type Clock" uniquely
// identifies it.
// tjp: What does `@imu` mean here when it's clearly not imu?
// tjp: What Clock is it forbidding?
export @imu interface Clock forbids Clock {
  getTime(): Int64;
}

//// ELSEWHERE

let { Clock } = import("foo-library");
// Importing the interface "discovers" and returns an instance of Clock.
let clock = import(Clock);

console.log("${ clock.getTime() }");

test("...") {
  // Importing it in a test environment gives you a clock suitable for testing
  let clock = import(Clock);
  ...
}
```

### Global externalities anti-pattern

Often `main` functions parse command-line arguments, and produce a configuration
object that gets passed around as needed.

Languages like Python and JavaScript which have no `main` function convention
instead make `argv` available globally (e.g. `from sys import argv` in Python).
This means that a maintainer for code that needs some configuration but which
wasn't passed it has a way to write duplicate argv parsing code, but that reparsing,
even if initially correct and taking defaults into account, is a maintenance hazard.

Furthermore, global argv is a hazard.  Programs that accept secrets (passwords, API keys)
on the command line often need to zero-out those secrets so they're not available to
other processes via `/proc` but having a global (possibly a copy) of argv in memory
defeats that.

This proposal should allow some externalities to be exposed globally but is not meant
to suggest that all should.  *argv* should not.  Some should be passed around as needed.

tjp: Not that we can block access to global argv in host code for languages that have it.


## Proposal

Temper's `import` mechanism allows linking to resources defined outside
the current library.  Normally that's via a module specifier string, but
also accepting an interface type would allow service discovery via dynamic
linking.

### Changes to `import`

Import syntax that is passed a type must check that the type is a
valid `interface` type and that the `interface` definition expects no
type arguments.  It is a static error if this condition does not hold
because in that case, there is no unique string key that identifies
the type that could be used in a backend-provided hash-map from QNames
to implementations.

### Changes to builtins

It is a goal for calls to the `import` builtin to not live in the IR
for long.  They bind early.

Such imports rewrite to a call to a new builtin operation:

```ts
let x = import(FooInterface);

// Assuming FooInterface is valid to import according to the above, that becomes


let x = linkToService<FooInterface>("//foo/FooInterface");
//                                  ^^^^^^^^^^^^^^^^^^^^ The QName for FooInterface
```

`linkToService` should not be available by name.  Calls to it only come from this
`import` desugaring.  If we cannot determine a QName for `FooInterface` early, perhaps
because the interface is defined in the same module, we can leave the string argument off,
and after QNames are assigned fill in the blank.  The fact that the call has an explicit
type actual allows us to type linkToService whose signature is `<T>(String): T throws Bubble`.

> [!IMPORTANT]
>
> Note that this is a dynamic linking mechanism but once linking happens
> it's done.  This is important for efficiency.  Using a clock object to get
> a timestamp should not involve re-resolving on every call.
>
> Running tests in a test harness might provide different default affordances,
> but Temper code that seeks to override resolution in a scope does not
> affect any previously performed resolutions outside that scope.

### Define some discoverable interfaces in std

```ts
interface Random forbids Random {
  TODO
}

interface Clock forbids Clock {
  TODO
}
```

A DiscoveryService affordance might allow for Temper code to
assist the host environment in providing implementations

```ts
class DiscoveryService {
  public static provide<T>(type: Type, impl: T): Void;

  // Allows running test code with an alternate service.
  // Only affects linkToService calls that happen during the body, not
  // top-level imports.
  @reach(\Test)
  public static runProviding<T>(type: Type, impl: T, body: () => Void throws Bubble): Void throws Bubble;
}
```

tjp: Details of how to provide or implement a DiscoveryService are unclear to me right now.

Type inputs to calls cannot survive translation so we might need to special case
these calls to check that the type argument is compatible with the type parameter and
replace the type argument with the QName for that interface type.  Similar constraints
to those on import apply for the type input.

The DiscoveryService API might also allow a *provideForTest*
mechanism, thought that might complicate reachability analysis, and
having multiple implementations of, e.g. Clock, loaded might defeat
important single-interface-implementation JIT optimizations.

### Changes to the interpreter

The interpreter should define default bindings for the std discoverable interfaces above.

An interpreter session needs to have its own set of additions/overrides based on the
provider registry.

### Changes to error reporting

The compiler should warn on likely-impossible `import`s.

Based on *DiscoveryService* calls, and the interpreter's map of
default discoverable interface bindings, we should be able to tell
which types are provided by the module and/dependencies.

Any `import` outside of an `orelse` that tries to import one not
in that group deserves a warning.

### Changes to TmpL

TmpL should define a linking expression corresponding to the `linkToService` builtin.

Java might want to use Java `Class` objects as keys.  Other backends might want to
use the QName as strings.  Having TmpL provide both gives them options.

### Non-goals

It might seem like Temper's *Console* type could be provided via service discovery.
For example, allowing test to introspect on console output.

But the `console` name is currently a *Console* instance provided by the `getConsole`
builtin which lets logging close over `__FILE__` and `__LINE__`.  That is a logging
specific concern and not something that should be made generally available to
service discovery.

## Compatibility

Existing backends will need to recognize a new TmpL construct, a load
of a resource and will have both the interface type and the qname string available.

They will probably need to create implementations of some externalities available
in qname.

Existing backends might benefit from connecting *DiscoveryService*.
For example, Java has significant infrastructure around
*java.util.ServiceLoader*, but most backends will need to flesh out
their own thread-safe String (or type token) hash-map.  Backends that
do not erase generic types or allow unsafe generic casts, might need
to rewrite linking calls to include a casting mechanism, for example,
a `linkToService<Foo>(...)`  call could translate to a call to a
generic registry that also passes a lambda that performs an unsafe
non-generic down-cast.  Having both the type and the string available
in TmpL facilitates this.

## Testing and examples

A functional test that simply tests that a clock can be fetched and used without panicking is fine.
It doesn't need to deeply probe almost-monotonicity.

```ts
do {
  let clock = import(Clock);
  let time = clock.getTime();
  // TODO: exact regex replace syntax
  let message = rgx"\d+".replace("The time is ${time}-ish.", "1234");
}

` ` `logs
The time is 1234-ish.
` ` `
```

Similarly for other std provided importable externalities.

Testing that a completely made up interface issues an error message when imported outside `orelse` would be good.

```ts
interface Undiscoverable {
  f(): Int32;
}

let x = import(Undiscoverable);
```

Though it'd be nice to have a way to gracefully failover.

```ts
interface Undiscoverable {
  f(): Int32;
}

let x = import(Undiscoverable) orelse do {
  console.log("404: Not found");
  null  // Could provide a fallback implementation here
}

` ` `logs
404: Not found
` ` `
```

User code should be able to define an interface that host environments could override
and then provide a default implementation.

```ts
export interface Printer forbids Printer {
  printOnRealPaper(text: String) Void throws Bubble;
}

class FallbackPrinter extends Printer {
  public printOnRealPaper(text: String) Void throws Bubble {
    bubble();
  }
}

DiscoveryService.register<Printer>(Printer, FallbackPrinter);
```


## Documentation

TODO: Documentation for `import` should mention discovery

TODO: Documentation for discoverable interfaces in std with runnable code
samples that demonstrate how to import them and have an aside pointing to
the discoverable imports section.
