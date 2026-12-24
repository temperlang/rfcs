# Proposal: type associated operations that survive generics

Author(s): Mike S.

Last updated: 2026-12-09

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/670

## Abstract

Temper needs static dispatch for type dependent operations that can propagate through generics.

On Perl 5 and PHP, there is no clear distinction between ints and booleans.
But we need some generic operations like formatting to have consistent semantics.

```ts
let someInts = [0, 1];
let someBools = [false, true];
// Those two lists have the same representation on Perl 5 and PHP.

console.log("someInts=${ someInts }, someBools=${ someBools }");
//! logs "someInts=[0, 1], someBools=[false, true]"
```

On some target languages, it's not even obvious that `"1"` is distinct from 1 or true.

Allowing a generic operation like list formatting to depend on the statically known list element type would be good.

This proposal outlines an approach to trait-like dispatch of
operations that lowers to things we already know how to translate,
without the kind of code-size increases that implicit monomorphization
could lead to.

## Background

*Traits* are a way of dispatching method calls based on types.
Unlike virtual tables, there's no choosing which function body to execute
at runtime; the decision is made at compile time based on type information,
possibly including the actual types of type parameters.

Trait-based dispatch gets complicated when it happens from a generic function.
For example, a generic list formatting function has a type parameter
for the list element type, but formatting boolean elements requires dispatching differently than formatting integer elements even if both are represented as words.

Typically, that kind of dispatch based on an type parameters actual type binding requires *monomorphization*: making a copy of each generic function for each actual type parameterization in the program.  For example, if there were calls to format an int list and a boolean list in the program, the compiler generates instructions separately for two instantiations of the list formatting function.  One instantiation calls directly into an int formatting function to format elements and the other into a boolean formatting function.

This obviates the need for a virtual table associated with values: since the correct version of the function that knows the element types are ints directly calls int formatting, the int values do not need to point to a table that relates the abstract formatting operation to the int formatting function.

Monomorphization has downsides though: it can lead to large code sizes.  And some Temper targets (cough JavaScript) are shipped as source over the web so translated code size needs to be kept small.

There's another way to do trait-based dispatch though: reifying the groups of generic operations as needed as values.  This could be thought of as passing a virtual table around but separately from the values that would normally point to it, but as shown below, it lowers nicely to existing mechanisms: interfaces, classes, and statics.  It also, unlike splitting objects from vtables, only affects generic operations that need to do generic dispatch on traits.

----

Another nice property of traits is that they allow for well-typed, contingent behaviour.  For example, Java's approach to list formatting assumes that all values support formatting, but with Rust traits, you can specify that a List (Rust vector) is formattable when its element type is formattable.

Java's `java.lang.Object` type supports a few blessed generic operations: stringifying, equivalence testing, hashing, and async locking/signalling.  It does not support blessing an additional generic operation like comparison meaning there's no way to write a generic list comparison operator in Java that doesn't do potentially unsafe casts at runtime (to java.util.Comparable) or take another reifying input (java.util.Comparator).

Temper needs to allow for flexible type connections, which is much easier when most types do not inherit type requirements from a catchall abstract super-type like `java.lang.Object`.

Temper has extension functions and operations, functions that can be used as if they were methods but which are not defined by the type's author as part of the type.
This means you can define a function like `List.toString` separately from the List class and outside the scope of its `<T>` type parameter.

```ts
@extension("toString")
let formatList<T>(
  ls: List<T>,
  // elementFormatter reifies Formatting for the element type
  elementFormatter: Formatting<T> supports T,
): String {
  ...
}
```

It is a goal of this proposal to allow generic operations that benefit from trait-like dispatch and well-typed contingent behaviour.

----

Scala's implicits, `given` instances and `using` parameters in Scala 3, are the closest prior art, and this proposal borrows their shape.

```scala
// Scala 3
given Ordering[Int] = ...
given listOrdering[T](using el: Ordering[T]): Ordering[List[T]] = ...

def minimum[T](items: List[T])(using cmp: Ordering[T]): T = ...

minimum(List(List(1), List(0, 2)))  // the compiler passes listOrdering(using <Ordering[Int]>)
```

| Scala 3                                    | This proposal                                   |
|--------------------------------------------|-------------------------------------------------|
| type class, e.g. `Ordering[T]`             | meta interface, e.g. `Comparing<T>`             |
| `given` instance                           | supporter accessor without inputs               |
| `given` with `using` parameters            | supporter accessor with reifying inputs, for contingent support |
| `using` parameter                          | reifying input                                  |
| implicit scope: companions of the type class and of the types involved | accessors on the supported type or the meta interface |
| context bound `[T: Ordering]`              | none; see *Shorthand for reifying inputs on type parameters* |

The differences are deliberate restrictions:

- **Fewer places to look.**
  Scala also finds givens in lexical scope and through imports, so importing a given can change what a distant call receives.
  Here, a call gets a reifying input in scope or an accessor in one of two declarations it already depends on.
- **No overlap.**
  Scala ranks competing givens by specificity and priority.
  Here, overlapping accessors are an error where they're declared.
- **Only supporters.**
  Scala 2's implicits also did implicit conversions, which made code hard to read.
  Here, the only thing filled in is a reifying input, with a supporter.
- **Ordinary inputs.**
  `using` parameters are a separate parameter list.
  Reifying inputs are ordinary inputs in the signature, so Temper signatures correspond directly to translated ones, where hosts pass supporters like any other argument.


## Proposal

Allow declaring a kind of type dependent operation independent of any instance.

Here, we define three type-dependent operations: equivalence predicates, formatting, and unpacking a value from bytes.
The first two take instances; the dispatch is not dependent on instances, but the result is.
The third one is type-dependent and does not depend on an instance.  Instance-agnostic operations are useful when creating instances; you shouldn't need to have an instance of a type on hand to perform an operation that deserializes an instance from bytes received over the wire.

```ts
interface Equating<T> { equal(a: T, b: T): Boolean }

interface Formatting<T> { formatTo(a: T, out: StringBuilder): Void  }

// This is for example purposes. We would probably declare ByteEncoding with both pack and unpack operations.
interface ByteUnpacking<T> { unpackFromBytes(blobSlice: BlobSlice): T throws Bubble }
```

This proposal uses these terms:

- A *meta interface* is just an interface that is meant for use in `supports` clauses, like `Formatting<T>`.
  It is named with a gerund (see *Supported interfaces in core/std*).
- A *supporter* is a value that implements a meta interface for a type: a `Formatting<C>` is a supporter of *Formatting* for `C`.
- A *supporter accessor* is a `@supporter` static that returns a supporter, possibly contingent on supporters for other types.
- A *reifying input* is a function input like `fmt: Formatting<T> supports T` that the compiler fills in with a supporter when a call leaves it out.
- *Resolution* is how the compiler, given a *needed type* like `Formatting<List<Int32>>`, builds an expression that produces a supporter of that type, from reifying inputs in scope and supporter accessors.
- A type *supports* a meta interface when resolution can find a supporter for it.

### Supporter accessors

A *supporter accessor* is a static method decorated with `@supporter`.
Its return type is a meta interface applied to the type that declares it.
It may have its own type parameters, the way an extension function does, and its only inputs are reifying inputs (below), so it can say "this type supports this operation whenever these other types support these operations."

```ts
export class List<T> { ... }

// In List's declaration
@supporter
public static formatting<E>(el: Formatting<E> supports E): Formatting<List<E>> {
  new ListFormattingSupport<E>(el)
}

// Not exported: the accessor's return type names only the interface.
class ListFormattingSupport<E>(private el: Formatting<E>) extends Formatting<List<E>> {
  public formatTo(ls: List<E>, out: StringBuilder): Void {
    out.append("[");
    var sawOne = false;
    for (let x of ls) {
      if (sawOne) { out.append(", ") } else { sawOne = true }
      el.formatTo(x, out);
    }
    out.append("]");
  }
}
```

That declares that `List<E>` supports `Formatting` contingent on `E` supporting it.
`List<List<Boolean>>` is then formattable because `List<Boolean>` is, because `Boolean` is.

The implementation class need not be exported; callers only ever see `Formatting<List<E>>`.

By convention, at least in std/core, a class that implements a meta interface for a type is named for the type and the interface with a *Support* suffix: `ListFormattingSupport` implements `Formatting<List<E>>`.
The class synthesized for a `supports` clause, which implements all the clause's interfaces, is named for the type alone: `CSupport`.

This List code, and `formatList` below, are illustrations of the mechanism, not the std/core design.
How core and std give *List* and other generic types contingent support for *Formatting* and the other core meta interfaces will be settled as part of the implementation.

The compiler checks each `@supporter` declaration:

1. Every input is a reifying input, so the compiler can always construct a call.
2. Every type parameter of the accessor appears in its return type, so matching the return type against a needed type determines them all.
3. The return type is `I<D<…>>` where `I` is an interface and `D` is the declaring type.
   (Or, for accessors declared on the interface itself, see *Where accessors live*.)
4. Each input's supported type is a proper subterm of the return type's supported type: `E` within `List<E>`.
   This guarantees that resolution terminates.

The accessor's name doesn't matter for resolution; only its `@supporter` decoration and its return type do.
The name matters to host code that calls it (see *Host callers*).

### Shorthand: `supports` clauses on types without type parameters

For a type with no type parameters, writing an accessor and an implementation class is boilerplate.
A type definition may instead declare that it supports a meta interface using an infix `supports` word that syntactically is similar to `extends`.

```ts
class C supports Equating<C> & Formatting<C> & ByteUnpacking<C> {
  public static equal(a: C, b: C): Boolean { true }
  public static formatTo(a: C, out: StringBuilder): Void { out.append("C") }
  public static unpackFromBytes(blobSlice: BlobSlice): C throws Bubble { new C() }
}
```

The compiler checks that the type has a `static` corresponding to each method of the meta interface that has no default body.
When that check passes, it synthesizes one supporter accessor per meta interface, named by lower-casing the interface name's first letter, backed by one hidden class, named with the *Support* suffix, that delegates to the statics.

```ts
class C supports Equating<C> & Formatting<C> & ByteUnpacking<C> {
  ...

  // Synthesized accessors
  @supporter public static equating(): Equating<C> { CSupport.instance }
  @supporter public static formatting(): Formatting<C> { CSupport.instance }
  @supporter public static byteUnpacking(): ByteUnpacking<C> { CSupport.instance }
}

// Synthesized class delegates to static methods; not exported.
class CSupport extends Equating<C> & Formatting<C> & ByteUnpacking<C> {
  public equal(a: C, b: C): Boolean { C.equal(a, b) }
  public formatTo(a: C, out: StringBuilder): Void { C.formatTo(a, out) }
  public unpackFromBytes(blobSlice: BlobSlice): C throws Bubble { C.unpackFromBytes(blobSlice) }
  public static instance = new CSupport();
}
```

If one interface in the clause extends another, as `Comparing` extends `Equating`, listing both is redundant: the `Comparing` accessor already satisfies needs for `Equating`.
The compiler warns and synthesizes only the more specific accessor, so the two don't overlap (see *Overlap*).

The shorthand is an error on a type with type parameters.
A generic type's support is generally contingent on its type arguments, which only an explicit accessor can say.

### Reifying inputs

A function input can declare that it reifies an operation for a type.
This example extension is an alternative to the `List.formatting` accessor above, to show a reifying input; with the accessor, `"${ls}"` would not need it (see *Operators*).

```ts
@extension("toString")
let formatList<T>(
  ls: List<T>,
  elementFormatter: Formatting<T> supports T,
): String {
  let sb = new StringBuilder();
  sb.append("[");
  var sawOne = false;
  for (let el of ls) {
    if (sawOne) { sb.append(", ") } else { sawOne = true }
    elementFormatter.formatTo(el, sb);
  }
  sb.append("]");
  sb.toString()
}
```

`elementFormatter: Formatting<T> supports T` says that `elementFormatter` reifies `Formatting` for `T`.
Callers may pass it explicitly.
If they don't, the compiler fills it in; see *Filling in reifying inputs*.

Inputs that reify supporters in this way are optional as far as the typer is concerned because we will fill them in later.  Real optional arguments need to be nullable, but these do not.

Each reifying input reifies one meta interface.
A function that needs two operations on `T` takes two inputs:

```ts
let dedupeAndFormat<T>(
  items: List<T>,
  hsh: Hashing<T> supports T,
  eq: Equating<T> supports T,
  fmt: Formatting<T> supports T,
): String { ... }
```

That avoids needing a type for "a value that implements both `Hashing<T>` and `Equating<T>`."
Most nominal type systems don't have one: Java has intersection types internally in its type inference engine, and allows them as type variable bounds, but there's no class or interface type for an input that says "both".

Type parameters do not themselves have `supports` clauses.
A reifying input for `T` already constrains which types `T` may bind to in calls that leave the input out, so a clause on `T` would be redundant.
In particular, a class's type parameters can't require support: `class Box<A supports Formatting<A>>` would force every `Box` to have formattable contents even when it's only compared, and would leave the instance methods of `Box` no supporter to use.
A class that needs an operation on its type parameter for its whole lifetime, like a sorted set's `Comparing<T>` supporter, takes it as an ordinary constructor input.

### Filling in reifying inputs

Here's a call to that extension, and how it gets rewritten.  Assume that `Int32 supports Formatting<Int32>` in the usual way.

```ts
//// Initial code

let ls: List<Int32> = [1, 2, 3];
console.log(ls.toString());

//// After typing and extension relinking

// After type information is available we infer type parameters and rewrite
// extensions to directly point to the extension.

let ls: List<Int32> = [1, 2, 3];
console.log(formatList<Int32>(ls));

//// After adding optional/implied parameters

// We still need to fill in the missing parameters.
// For real optional parameters, we fill in `null` but for reifying inputs,
// we wire in a supporter.
console.log(formatList<Int32>(ls, Int32.formatting()));
```

In general, for a call to a function whose reifying input `p: I<A> supports A` was left out, substitute the call's type arguments into `I<A>` to get the *needed type*, `I<G>`, and resolve it:

1. **In scope.**
   If exactly one reifying input in scope has type `I<G>`, use it.
   Otherwise, if exactly one has a sub-type of `I<G>`, as `cmp: Comparing<T> supports T` is for a need for `Equating<T>`, use it.
   If more than one does, it's an error: the call is ambiguous.
   The author can always resolve the ambiguity by passing the input explicitly, as with any reifying input.
   This comes first so that a supporter passed explicitly, like a custom `Formatting<C>`, flows through to the calls beneath it.
2. **Type parameters.**
   Otherwise, if `G` is a type parameter, it's an error: there is nothing to look up statics on.
   The message suggests adding an input `…: I<G> supports G`.
3. **Accessors.**
   Otherwise `G` is `D<G1, …, Gn>` for some type definition `D`.
   Collect the `@supporter` accessors that live in `D` or in `I` (see *Where accessors live*) and match each one's return type against `I<G>`.
   An accessor whose return type is a subtype of `I<G>` also matches, so an accessor returning `Comparing<D>` satisfies a need for `Equating<D>`.
   Matching binds the accessor's type parameters.
   - If none match, it's an error: `D<…>` does not support `I`.
   - If one matches, the result is a call to it, with type arguments from the match, and each of its reifying inputs filled in by resolving its needed type the same way, recursively.
     If any of those fails, the error names the accessor and the input that couldn't be filled.
   - Overlapping accessors are an error at declaration time (see *Overlap*), so more than one can't match.

Because accessors' inputs are always reifying inputs, and their supported types shrink with each step, this always terminates, and it never needs to backtrack.

Here are some cases.

A type parameter bound to a type parameter passes through the reifying input in scope.
Below, `<U>` in the delegating call binds to `<T>`, and `y: Foo<U> supports U` so the call needs `Foo<T>`, and `x: Foo<T> supports T` is in scope.

```ts
let delegates<T>(t: T, x: Foo<T> supports T): Void {
  delegatedTo(t);  // with inserted parameters, is delegatedTo<T>(t, x)
}

let delegatedTo<U>(u: U, y: Foo<U> supports U): Void {
  // uses u with y
}
```

A generic type wraps the one in scope.

```ts
export class Box<A>(public contents: A) {
  @supporter
  public static formatting<B>(inner: Formatting<B> supports B): Formatting<Box<B>> {
    new BoxFormattingSupport<B>(inner)
  }
}

export let f<T>(x: Box<T>, fmt: Formatting<Box<T>> supports Box<T>): Void { ... }

export let g<U>(box: Box<U>, ufmt: Formatting<U> supports U): Void {
  f(box);
}
```

- Type inference makes the call `f<U>(box)`, so the needed type is `Formatting<Box<U>>`.
- Nothing in scope has that type, and `Box<U>` is not a type parameter.
- `Box.formatting<B>` returns `Formatting<Box<B>>`, which matches with `B = U`.
  Its input `inner` needs `Formatting<U>`.
  - `ufmt` in scope has exactly that type.
- The call becomes `f<U>(box, Box.formatting<U>(ufmt))`.

Nested contingent support nests calls: a `List<List<Int32>>` gets `List.formatting<List<Int32>>(List.formatting<Int32>(Int32.formatting()))`.

### Where accessors live

A supporter accessor for `I<D<…>>` may be declared in exactly two places:

- in the definition of `D`, the supported type, or
- in the definition of `I`, the meta interface.

This is Rust's orphan rule for trait implementations.
It means resolution only looks in two places, both of which the code that mentions `I<D<…>>` must already depend on, so adding a library can't change which supporter a distant module gets.

Accessors on the interface are for supported types that can't have statics, or whose definitions we'd rather not touch: nullable types, function types, and connected host types.

```ts
export interface Formatting<T> {
  formatTo(x: T, out: StringBuilder): Void;

  @supporter
  public static nullable<E>(e: Formatting<E> supports E): Formatting<E?> { ... }
}
```

Accessors are not inherited: resolution does not look in `D`'s super-types.
With invariant generics, an accessor returning `Formatting<C>` doesn't satisfy a need for `Formatting<D>` even when `D extends C`; see *Open Issues*.

### Overlap

Two accessors that resolution would look at for the same needed type overlap if their return types could match a common type.

```ts
export class List<T> {
  @supporter public static formatting<E>(el: Formatting<E> supports E): Formatting<List<E>> { ... }
  @supporter public static formattingBytes(): Formatting<List<Byte>> { ... } // ERROR: overlaps with formatting
}
```

Overlap is an error when the second accessor is declared.
That keeps resolution deterministic and independent of declaration order.
Choosing the most specific accessor, as overload resolution would, could be added later without breaking anything; see *Open Issues*.

### Operators

`<=>`, `<`, `<=`, `>`, `>=`, `==`, `!=`, and string interpolation work on any type that supports the corresponding meta interface, using the same resolution as reifying inputs.

When an operand's static type `S` has no built-in meaning for the operator, the compiler resolves a needed type and lowers the operator to a call through it:

| Syntax           | Needed type     | Lowering                         |
|------------------|-----------------|----------------------------------|
| `a <=> b`        | `Comparing<S>`  | `cmp.compare(a, b)`              |
| `a < b`, etc.    | `Comparing<S>`  | `cmp.compare(a, b) < 0`, etc.    |
| `a == b`, `!=`   | `Equating<S>`   | `eq.equal(a, b)`, `!eq.equal(a, b)` |
| `"${a}"`         | `Formatting<S>` | `fmt.formatTo(a, sb)`            |

So a type that supports `Comparing` gets the comparison operators with no further declarations, and generic code with a reifying input in scope can use them too:

```ts
export let minimum<T>(items: List<T>, cmp: Comparing<T> supports T): T throws Bubble {
  ...
  if (item < minimumSoFar) {  // OK: cmp.compare(item, minimumSoFar) < 0
  ...
}
```

In generic code without one, the error is the one from step 2 above, and suggests adding the input.
That's where an IDE helps: a quick fix that adds `cmp: Comparing<T> supports T`.

When resolution finds an accessor that the shorthand synthesized, the compiler may call the static directly, `C.compare(a, b)`, instead of going through the supporter.
Built-in types like *Int32* and *String* keep their built-in operators; their supporters exist for generic code.

Enum types (RFC 50) would get `Equating` and `Comparing` supporters, by ordinal, in place of `@operation("_==_")` and `@operation("_<=>_")` methods.

### Host callers

For now, exported functions may not have reifying inputs, since each would become a parameter that host callers must fill in by hand, and whose name is API in some languages.
Fixing up existing APIs may show that exported functions don't need them; if they do, relaxing the restriction later won't break anything, where adding it later would.

Exported functions may still take supporters as ordinary inputs, which every caller passes explicitly.
Host code calls accessors to build them, e.g. `formatList(ls, List.formatting(Int32.formatting()))` for a list of lists.
This is why accessor names should be stable.

Supporter accessors themselves are exempt: a contingent accessor like `List.formatting` must be exported, with its reifying inputs, for resolution to work across libraries, and its inputs are what host code chains.

## Rationale

Going back to the `[0, 1]` vs `[false, true]` motivating example above, any solution to this problem needs to either allow runtime checks to distinguish `0` from `false` or make the distinction at compile time.

Temper tried a "boxed" values approach where the int 1 is notionally a value that contains the representation of 1, and a type tag indicating it's an int, not a boolean.  That proved a huge barrier to accepting values from host code, and to connecting functions.  If a target language function needs to call into Temper code, it needs to either box things, or the Temper function it boxes needs to box things.  But inputs that need boxing can nest.  It might be obvious whether an int is boxed, but if that int is deep in a list of lists of structs, it's not.

This compile-time approach is readily translated since it lowers to things we already know how to translate, has a small, predictable runtime cost, and is not a barrier to connections.
A supporter is an extra argument, called through an interface, with no monomorphization.
An accessor without inputs returns one shared instance, as the synthesized ones do (`CSupport.instance` above).

The compile-time distinction needs a static type to work from.
A value whose static type is *AnyValue*, or a type parameter with no reifying input in scope, can't be formatted or compared this way; that's a compile-time error, not a fallback to runtime type checks.

Not allowing generic equality, `==` on values whose type has no known equality, is good for backend support.
OCaml, which aggressively erases types, has the same restriction: its `=` has type `'a -> 'a -> bool`, so both operands must have the same static type.
That avoids spurious equality between values of different types that happen to have the same structure in the OCaml runtime's uniform value representation, as `0`, `false`, `[]`, and `None` do.
Temper backends for Perl and PHP would have the same hazard, and requiring an `Equating` supporter avoids it the same way: equality is always chosen for a statically known type.

An earlier draft of this proposal declared all support in `supports` clauses on type definitions, backed by statics, with `supports` clauses on type parameters.
That couldn't express contingent support, since a generic type's statics can't match the interface's method signatures when they need supporters for type arguments, and an extension function like `List.toString` didn't make `List` support `Formatting`, so lists of lists couldn't be formatted.
It also needed a supporter class for each combination of type parameters' requirements, because a reifying input for `<T supports A<T> & B<T>>` would need an intersection type.
Accessors with their own type parameters and reifying inputs, and one reifying input per meta interface, avoid both.

### Why not type descriptors made by the runtime

A simpler alternative ([tom/claude-simpler-alternatives.md](tom/claude-simpler-alternatives.md),
section 2, P1) suggests a backend lowering with no language change: a
backend whose values can't tell their types apart passes a *type
descriptor* beside each generic value, from a small closed set the
runtime makes (`int32`, `boolean`, `list(d)`, one per user class).

That exposes some unstated assumptions, each of which fails:

- **Each host type stands for one Temper type.**  Connected types can
  collapse distinct Temper types into one host type.  A calendaring
  library like std/temporal defines `Date`, which formats like
  `20261224`, and `DateTime`, which formats like `20261224T000000`.  Some
  backends connect both to one host type, with a zero time component for
  a `Date`.  Given a midnight `DateTime` and a `Date`, only the static
  type says which form to produce.
- **The runtime knows how every type does each operation.**  How a
  `Date` formats is std/temporal's decision, made in library code, so a
  descriptor for `Date` has to call into that library.
- **The set of operations is fixed:** formatting, equating, and
  comparing.  It isn't.  Actors (RFC 665) need a `ByteEncoding` for
  state and messages that cross into an isolated runtime, and `@json`
  types already need JSON adapters.
- **Values from hosts carry their types reliably.**  Recent Perl 5
  versions have `builtin::is_bool`, to help with JSON serialization, but
  it's still idiomatic Perl to write `1` for true.  Booleans, or lists of
  them, passed in from host code needn't pass the check, and no runtime
  check can recover what the caller meant.  Only something passed with
  the value, saying what type it has, can.

A descriptor that carries library-defined behavior, for an open set of
operations, and that host callers pass to say what their values are, is
a supporter.  So both problems, built-in operations on hosts without
self-describing values and contingent support, need the same mechanism,
and this proposal uses supporters for both.

Temper already works this way in one place: a `@json` type's adapter
getter takes a `JsonAdapter` for each type parameter, passed explicitly.
What remains open is whether the compiler fills supporters in, or
callers pass them explicitly at first; see *Open Issues*.

## Compatibility

This approach will require changes to std and core which might break existing code.  Those changes will mostly be caught by compiler messages, so it will largely be a matter of making manual changes to std and core to add interfaces for comparison, equality, and formatting, the major ones, and then getting rid of super types like Equatable.

Generic operations that do `==` or `<` or formatting might change but probably not a source of frequent breakage.  Once operations like List joining are rephrased in terms of interfaces, auto-wiring should handle most pre-existing uses automatically.

## Implementation

This requires changes to a number of parts of the compiler:

1. Allow `supports` clause syntax on type definitions, `@supporter` on statics, and `input: I<T> supports T` on inputs, in a way that's just ignored.
1. Add interfaces to std/core for common operations that types can support: Formatting, Hashing, Equating, Comparing.
1. Add supporter accessors, explicit or via `supports` clauses, to existing types in std/core, including contingent ones for List, Map, and other generic types.
1. Check `@supporter` declarations: inputs are all reifying, type parameters all appear in the return type, the return type is `I<D<…>>` for the declaring type or interface, inputs' supported types are proper subterms, and no two accessors overlap.
1. Check `supports` clauses: the type has no type parameters, and has a static for each method of the interface without a default body.
   Test two supported interfaces that require the same method name.  (If this conflict proves a problem we could introduce
   a way of allowing static methods to coexist by marking them with the interface type's method they support instead of relying solely on a naming convention.)
1. Synthesize accessors and the hidden supporter class for `supports` clauses.
1. Record accessors in library metadata, indexed by (meta interface, supported type definition), so resolution works across libraries.
1. Change optional input processing in calls to distinguish between call inputs that are optional and missing because they have a default expression (`null` substituted) and reifying inputs, and fill in the latter by resolution, issuing an error message explaining why no strategy works when none does.
1. Lower operators on types without built-in meanings through resolution.
1. Get rid of redundant super types like interface Equatable.
1. Publish a change note about breaking changes and fixup existing libraries.

The steps can be staged.
A first step could bless only the operations behind `==`, `<`, and string interpolation, without user-defined meta interfaces.
Leaving out filling in reifying inputs, so callers pass supporters explicitly as JSON adapters are passed today, is also a viable first step; see *Open Issues*.

## Supported interfaces in core/std

Java supports `.toString()`, `.hashCode()`, `.equals(other)` in `java.lang.Object` and `.compareTo(other)` in `java.util.Comparable`.

Starting with meta interfaces corresponding to those in std/core should let us cover the most common bases.

Names of other meta interfaces in this proposal, like `ByteUnpacking`, are illustrative, not authoritative.
How binary encoding is named is up to the RFCs that design it: 663 (blobs), 664 (structs), and 665 (actors).

Below we follow the style convention that a gerund names an interface meant for *supports* clauses; "supports Formatting" seems natural English.

| Temper interface name | Java method         |
|-----------------------|---------------------|
| *Formatting*          | `.toString()`       |
| *Hashing*             | `.hashCode()`       |
| *Equating*            | `.equals()`         |
| *Comparing*           | `.compareTo(other)` |

----

*Formatting* supports appending a string form of a value to a buffer.  A common pattern is
to declare that a type `C` `supports Formatting<C>` and then to define
`public toString(): String { Formatting.formatToString(this) }` which
uses the static helper to allocate the buffer.

*Formatting* should attempt to output the natural string form if there
is one.  It is meant for programmatic use, not generating a localizable
form for end-users.

    export interface Formatting<T> {
      formatTo(x: T, out: StringBuilder): Void;

      public static formatToString<T>(x: T, fmt: Formatting<T> supports T): String {
        let sb = new StringBuilder();
        fmt.formatTo(x, sb);
        sb.toString()
      }
    }

----

*Hashing* supports efficiently producing bytes for a value that are
unlikely to overlap with other values, making it suitable for repeatedly
identifying where a value resides within a hash table.

When a type supports both `Hashing` and `Equating` then two values
that equate to one another must have the same hash code.

Hash codes must be reproducible: while a value is used as a key, hashing
it again must give the same hash code.

    export interface Hashing<T> {
      hashCodeOf(x: T): HashCode; // See open issues, HashCode
    }

----

*Equating* allows checking equality of values of a type.  When a type
supports `Equating` then `equal` must specify a valid
equivalence predicate; it must have the usual properties: reflexivity (a
== a), transitivity (a == b && b == c -> a == c) and symmetry (a == b)
== (b == a).  This must be the case even when the value is or contains
an IEEE-754 floating point number like a *Float64* which sometimes are
used with pseudo-equality predicates that treat *NaN* (not a number)
as not identical and differently signed zeroes (+0 vs -0) as
equivalent for numerical methods reasons.
Equivalence checks should not have side-effects, and must be
reproducible: while values are used as keys, whether they equate must
not change.

    export interface Equating<T> {
      equal(a: T, b: T): Boolean;
    }

----

*Comparing* allows ordering values as less-than, equivalent-to, or
greater-than.  When a type supports `Comparing` then `compare`
must specify a valid total order; it must have the usual properties:
reflexivity (a <=> a == 0, so a <= a and !(a < a)),
transitivity (a <=> b < 0 && b <=> c < 0 -> a <=> c < 0, etc.),
anti-symmetry (a <= b && b <= a -> a <=> b == 0),
and converse consistency (a < b == b > a, a <= b == b >= a).

    export interface Comparing<T> extends Equating<T> {

*compare* has the same return contract as the `<=>` operator which
supports the other comparison operators; it returns a negative value
when *a* < *b*, zero when *a* == *b*, and a positive value when *a* > *b*.
It should not have side-effects.

      compare(a: T, b: T): Int32;

*equal* by default just compares its inputs and is true when the compare result is zero.

      equal(a: T, b: T): Boolean { compare(a, b) == 0 }
    }


## User types as map keys

**Goal:** identify what would stop user types from working consistently
as map keys on every backend, so that this proposal doesn't rule it out.
The std and core changes that would allow such keys are deferred.  This
proposal can be considered implemented without them, but if its design
can't support user-type keys, that's a problem with the design.

Today `MapKey` is sealed: only `Int32` and `String` are keys.  A key type
needs equality and hashing that agree with each other on every backend,
and that host maps actually use.

### Gaps in this proposal

1. **Supporters don't reach host maps.**  `class C supports Equating<C>`
   gives `C` statics and a generated supporter class, which generic
   Temper code uses.  But Temper maps translate to host maps, and host
   maps call host methods: `equals` and `hashCode` in Java, `Equals` and
   `GetHashCode` in C#, `__eq__` and `__hash__` in Python, `PartialEq`,
   `Eq` and `Hash` in Rust.  Without those, a host map keyed by `C`
   compares by identity, or in Rust doesn't compile.  *Effect on
   Backends* now has backends generate those methods for classes whose
   support stands alone.  Contingent keys, like `Box<C>`, still don't
   get them; see below.
2. **`HashCode` is undecided** (see *Open Issues*).  Temper maps iterate
   in insertion order, so hash values are never observable in Temper.
   That lets `HashCode` be opaque, with a width each backend chooses:
   `int` in Java, `u64` in Rust, `size_t` in C++.
3. **Reproducible hashes, not immutable keys.**  A key whose hash code
   or equality changes while it's in a map strands its entry.  What maps
   need is reproducibility: the same key gives the same hash code and
   equates to the same keys for as long as it's in the map.  The
   *Hashing* and *Equating* contracts above say so.

   Key immutability is neither necessary nor sufficient for that.  An
   `@imu` key could still have a hash code drawn from a PRNG.  But most
   violations in practice come from mutating a key after inserting it,
   not from doing something silly on purpose.  Java's experience is that
   developers who debug that once learn not to do it again, so the lack
   of compiler support doesn't lead to many bugs in practice.

   So nothing here needs to change.  Temper already has `@imu`, and the
   toolchain could later bound map key types as `<@imu K>`, alongside
   the supporters they need, as a separate decision from *Hashing*.

### Deferred changes outside this proposal

- **Opening `MapKey`** in core to types that support `Equating` and
  `Hashing` of themselves.
- **JS and Lua runtimes.**  Their maps compare objects by identity, with
  no hook for custom equality.  Their runtimes would need either an
  injective encoding of keys, as strings, or buckets keyed by `Hashing`.
- **The C++ runtime** uses `std::map`, which orders keys, so it would
  need `Comparing` from keys where other backends need only `Equating`
  and `Hashing`.  To ask the same of keys everywhere, it would move to a
  hash map with hash and equality functors.
- **Contingent keys** like `List<C>`, or a user's `Box<C>`: contingent
  support covers the Temper side, but not host maps.  A user's generic
  class gets no host equality methods, since they couldn't receive the
  supporter for `C`, and host lists aren't all usable as keys: Python
  lists aren't hashable, and JS arrays compare by identity.
- **Maps with custom equality,** like case-insensitive string keys.  A
  map taking supporters in its constructor, as a sorted set takes its
  `Comparing<T>`, fits natively only in C# (`IEqualityComparer`) and C++
  (functors).  Java, Python and Rust would need wrapper keys, and then a
  Temper `Map<K, V>` is no longer a host `Map<K, V>`.  Normalizing the
  key, as storing the lower-cased string, usually serves instead.

## Testing and examples

### Simple Test

```ts
class C(public s: String) supports Formatting<C> {
  public static formatTo(x: C, out: StringBuilder): Void {
    out.append("C(");
    out.append(x.s);
    out.append(")");
  }

  public toString(): String { Formatting.formatToString(this) }
}

do {
  // The toString above gets C.formatting() for its fmt input.
  console.log(new C("Hello").toString()); //!logs "C(Hello)"

  // This generic function gets a supporter.
  let f<T>(x: T, fmt: Formatting<T> supports T) {
    let sb = new StringBuilder();
    sb.append("f: ");
    fmt.formatTo(x, sb);
    console.log(sb.toString());
  }
  f(new C("World"));  //!logs "f: C(World)"

  // But I can explicitly pass in a supporter.
  class MyCustomFormatting extends Formatting<C> {
    public formatTo(x: C, out: StringBuilder): Void {
      out.append("<<");
      out.append(x.s);
      out.append(">>");
    }
  }

  f<C>(new C("!"), new MyCustomFormatting());
  //!logs "f: <<!>>"
}
```

### Contingent support

```ts
do {
  let lists: List<List<Boolean>> = [[false], [true, false]];
  // Gets List.formatting(List.formatting(Boolean.formatting()))
  console.log("${lists}"); //!logs "[[false], [true, false]]"
}
```

```ts
class NoSupports {}

do {
  let lists: List<List<NoSupports>> = [[new NoSupports()]];
  console.log("${lists}");
  // ERROR: List<List<NoSupports>> does not support Formatting:
  //   List.formatting needs Formatting<List<NoSupports>> for its input el:
  //   List.formatting needs Formatting<NoSupports> for its input el:
  //   NoSupports does not support Formatting.
}
```

### Callee needs a supporter: not supported, not in scope, in scope

Here is a case where a class that does not support Formatting is used where it is needed.

```ts
class NoSupports /* DOES NOT SUPPORT Formatting */ {

  // It has the static method but not the `supports` clause.
  public static formatTo(x: NoSupports, out: StringBuilder): Void {
    out.append("O hai");
  }
}

let f<T>(x: T, fmt: Formatting<T> supports T): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

do {
  f(new NoSupports());  // ERROR: NoSupports does not support Formatting.
}
```

Here is a case where a supporter is needed but none is available.

```ts
export let f<T>(x: T, fmt: Formatting<T> supports T): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

// f can be called without an explicit `fmt` argument, but only if there
// is a strategy for finding one.

export let g<U>(x: U): Void {
  // g takes no input that reifies Formatting for its U.
  // The call to `f` below is a call to f<U> based on type inference using `x` passed as a <T>,
  // But `f` needs a second argument.  Since its second argument `supports T` which binds to U
  // we look for something that supports U here, but there is nothing in scope,
  // and U is a type parameter so there are no accessors to look for.
  f(x);  // ERROR: No Formatting<U> in scope for f's input fmt.  Add an input `…: Formatting<U> supports U` to g.
}
```

And here's a small difference to that where it is provided.

```ts
export let f<T>(x: T, fmt: Formatting<T> supports T): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

// NOW, we have fmt in scope vvvv
export let g<U>(x: U, ufmt: Formatting<U> supports U): Void {
  f(x);  // OK: The argument list gets `ufmt` as the second actual expression.
}
```

And here's a variation on that case, but it isn't an exact match.
We need Box's accessor, with the in-scope supporter for its input.

```ts
export class Box<A>(public contents: A) {
  @supporter
  public static formatting<B>(inner: Formatting<B> supports B): Formatting<Box<B>> {
    new BoxFormattingSupport<B>(inner)
  }
}

class BoxFormattingSupport<B>(private inner: Formatting<B>) extends Formatting<Box<B>> {
  public formatTo(x: Box<B>, out: StringBuilder): Void {
    out.append("📦");
    inner.formatTo(x.contents, out);
  }
}

export let f<T>(x: Box<T>, fmt: Formatting<Box<T>> supports Box<T>): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

export let g<U>(x: U, ufmt: Formatting<U> supports U): Void {
  f(new Box(x));  // OK: The argument list gets `Box.formatting<U>(ufmt)` as the second actual expression.
}
```

### Supporter is in scope but not marked as reifying

```ts
export let f<T>(x: T, fmt: Formatting<T> supports T): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

export let g<U>(x: U, ufmt: Formatting<U> /* MISSING: supports U */): Void {
  f(x);  // ERROR: ufmt is exactly what is needed for f's fmt but it is not marked as `supports U`
}
```

### Ambiguous supporters in scope

```ts
export let g<U>(x: U, a: Formatting<U> supports U, b: Formatting<U> supports U): Void {
  f(x);  // ERROR: Both a and b could be f's fmt.  Pass one explicitly.
}
```

### Class supporting multiple interfaces

Checks that a function needing two operations takes two reifying inputs, and that an accessor returning a sub-interface satisfies needs for its super-interfaces.

```ts
interface Inting<T> {
  intIt(x: T): Int32;
}

interface Stringing<T> {
  stringIt(x: T): String;
}

interface StringingAndInting<T> extends Stringing<T> & Inting<T> {}

class C(public i: Int32, public s: String) supports StringingAndInting<C> {
  public static intIt(x: C): Int32 { x.i + 1 }

  public static stringIt(x: C): String { "(${x.s})" }
}

let usesInting<X>(x: X, sp: Inting<X> supports X): Int32 { sp.intIt(x) }

let usesStringing<X>(x: X, sp: Stringing<X> supports X): String { sp.stringIt(x) }

let usesBoth<X>(x: X, i: Inting<X> supports X, s: Stringing<X> supports X): String {
  "int ${i.intIt(x)}, string ${s.stringIt(x)}"
}

do {
  let c = new C(1, "one");
  console.log(usesInting(c).toString()); //!logs "2"
  console.log(usesStringing(c)); //!logs "(one)"
  // Both inputs get C.stringingAndInting()
  console.log(usesBoth(c)); //!logs "int 2, string (one)"
}
```

`C` can be used where any super-interface of a supported interface is needed.
It works with `usesInting` even though its support clause does not include `Inting<C>`;
its support clause includes something that is a subtype of `Inting<C>`.

### Accessor declaration checks

```ts
export class Pair<A, B>(public a: A, public b: B) {
  // ERROR: input label is not a reifying input.
  @supporter public static formatting1<X, Y>(label: String): Formatting<Pair<X, Y>> { ... }

  // ERROR: type parameter Z does not appear in the return type.
  @supporter public static formatting2<X, Y, Z>(
    x: Formatting<X> supports X, y: Formatting<Y> supports Y, z: Formatting<Z> supports Z,
  ): Formatting<Pair<X, Y>> { ... }

  // ERROR: input p's supported type Pair<Y, X> is not a proper subterm of Pair<X, Y>.
  @supporter public static formatting3<X, Y>(p: Formatting<Pair<Y, X>> supports Pair<Y, X>): Formatting<Pair<X, Y>> { ... }

  // ERROR: an accessor in Pair must return an interface applied to Pair<…>.
  @supporter public static formatting4(): Formatting<String> { ... }

  // ERROR: `supports` clauses may not appear on types with type parameters.
}
```

### Operators

```ts
class Version(public major: Int32, public minor: Int32) supports Comparing<Version> & Formatting<Version> {
  public static compare(a: Version, b: Version): Int32 {
    var delta = a.major <=> b.major;
    if (delta == 0) { delta = a.minor <=> b.minor }
    delta
  }
  public static formatTo(x: Version, out: StringBuilder): Void {
    out.append("${x.major}.${x.minor}");
  }
}

do {
  let v1 = new Version(1, 2);
  let v2 = new Version(1, 10);
  console.log((v1 < v2).toString()); //!logs "true"
  console.log((v1 == new Version(1, 2)).toString()); //!logs "true"  via Comparing's default equal
  console.log("${v1} < ${v2}"); //!logs "1.2 < 1.10"
}

export let largest<T>(items: List<T>): T throws Bubble {
  ...
  if (item > largestSoFar) { // ERROR: No Comparing<T> in scope.  Add an input `…: Comparing<T> supports T` to largest.
  ...
}
```

## Documentation

See above for documentation for core meta interfaces like Formatting, Hashing, Equating, and Comparing.

### `supports`

Here is a new section on supports clauses.  Documentation for `==`, `<=>`, and string interpolation should point to it with examples of how
to declare that something supports the std/core interfaces like Formatting, Equating, and Comparing.

----

`supports` for *Comparing*, *Formatting* and other cross-cutting operation
==========================================================================

Comparing, Equating, Formatting, and Hashing are operations that many data
types need to support.

Temper is opinionated about how this happens so that code has consistent
semantics: *String*s are compared lexicographically by code-point.
*Float64* ordering is a valid ordering. *Boolean*s do not format as
integers, regardless of whether the runtime distinguishes between
booleans and numbers.

When a runtime uses the same thing to represent multiple notional types (e.g.
Perl's scalar type represents strings, booleans, integers, and floats),
virtual tables and RTTI can't drive decisions about which semantics to use.

The `supports` mechanism allows turning operations that depend on the
type of thing being operated upon into calls to the right operation.
It provides trait like dispatch but without monomorphization.

When Temper knows the full type, this is trivial.  For example, if you're
equating two strings, the Temper compiler just turns that into a call to a string equality
operation.

```ts
export let isMinimumString(s: String): Boolean { s == "" }
```

But if you wanted to find the minimum value as a generic operation, that would be harder.

```temper inert
export let minimum<T>(items: List<T>): T throws Bubble {
  if (items.isEmpty) { bubble() }
  var minimumSoFar = items[0];
  let n = items.length;
  for (var i = 1; i < n; ++i) {
    let item = items[i];
    if (item < minimumSoFar) {  // ERROR: How do we compare?
      minimumSoFar = item;
    }
  }
  minimumSoFar
}
```

Languages like Java build comparison into a super-type, *Comparable*, equivalent to
having the value's vtable drive how comparison works.  This doesn't extend to use
cases, like deserialization where there is not a value of a generic type yet.
It also doesn't allow Temper to specify consistent semantics.  And common super
types complicate `@connection`.

Adding a reifying input to *minimum* fixes this.

```patch
-export let minimum<T>(items: List<T>): T throws Bubble {
+export let minimum<T>(items: List<T>, cmp: Comparing<T> supports T): T throws Bubble {
   if (items.isEmpty) { bubble() }
   var minimumSoFar = items[0];
   let n = items.length;
   for (var i = 1; i < n; ++i) {
     let item = items[i];
     if (item < minimumSoFar) {
       minimumSoFar = item;
     }
   }
   minimumSoFar
 }
```

The only change is the extra input, `cmp`.
Its `supports T` says that it reifies comparison for whatever type `T` is in a call.
Because it's in scope, `item < minimumSoFar` compares using it.
You can only call *minimum* with types that support comparison: you can pass in a `List<String>` because the *String* type supports comparison
but a list of promises would not.

But using *minimum* is just the same as before.

```ts
console.log(minimum(["foo", "bar", "baz"])); //!logs "bar"
```

The `minimum` function now takes two arguments, but because `cmp` has a `supports` clause, it's optional
and will be auto-filled using the actual type for *T*'s comparison.  Temper's compiler injects
String's `Comparing` supporter, allowing generic operations to proceed according to the actual type's semantics,
trait-like.

To define support for cross-cutting operations for a type without type parameters, you can add `supports` clauses to your
`class` or `interface` type, with statics that implement the interface's methods.

```ts
// Here's a type, a pair of strings.
export class TwoStrings(
  public first: String,
  public second: String,
) supports Comparing<TwoStrings> & Formatting<TwoStrings> {
  // TwoStrings needs statics to support its interfaces.

  // It compares by the first, tie-breaking by the second in reverse order.
  public static compare(a: TwoStrings, b: TwoStrings): Int32 {
    var delta = a.first <=> b.first;
    if (delta == 0) { delta = b.second <=> a.second }
    delta
  }

  // TwoStrings also supports Formatting
  public static formatTo(x: TwoStrings, out: StringBuilder): Void {
    out.append("TwoStrings(first=");
    out.append(x.first);
    out.append(", second=");
    out.append(x.second);
    out.append(")");
  }
}
```

Now `<`, `==`, and `"${…}"` work on *TwoStrings*.

The `supports` clause is shorthand.
For each meta interface it lists, Temper generates a *supporter accessor*, a static marked `@supporter` that returns a value implementing the interface by calling your statics.
For *TwoStrings*, that's as if you had written:

```ts
  @supporter public static comparing(): Comparing<TwoStrings> { ... }
  @supporter public static formatting(): Formatting<TwoStrings> { ... }
```

The shorthand only works for types without type parameters.
For a type with type parameters, support usually depends on its type arguments' support, so you write the accessor yourself.
Its inputs say what it depends on, and Temper fills them in the same way it fills in `cmp` above.

```ts
export class Pair<A, B>(public a: A, public b: B) {
  // A Pair can be formatted when both its parts can.
  @supporter
  public static formatting<X, Y>(
    x: Formatting<X> supports X,
    y: Formatting<Y> supports Y,
  ): Formatting<Pair<X, Y>> {
    new PairFormattingSupport<X, Y>(x, y)
  }
}

// Not exported: users of Pair only see Formatting<Pair<X, Y>>.
class PairFormattingSupport<X, Y>(
  private x: Formatting<X>,
  private y: Formatting<Y>,
) extends Formatting<Pair<X, Y>> {
  public formatTo(p: Pair<X, Y>, out: StringBuilder): Void {
    out.append("(");
    x.formatTo(p.a, out);
    out.append(", ");
    y.formatTo(p.b, out);
    out.append(")");
  }
}
```

Now `"${new Pair(1, "one")}"` is `"(1, one)"`, and `"${new Pair(1, new NoSupports())}"` is a compile-time error because *NoSupports* doesn't support *Formatting*.


## Effect on Backends

This proposal has low backend requirements since it lowers to just classes and interfaces that we already have translation paths for.
Some existing connection code, especially Listed and Mapped support, might break and need spot fixing.

Backends should connect supported operations to their host's idioms by
generating extra methods, so host code that uses those idioms just works.
There's a precedent: for a `@json` type whose JSON adapter stands alone,
needing no adapter for a type parameter, the JS backend generates a
`toJSON` method, so `JSON.stringify(x)` works on it.

The same condition applies here.  A class whose support stands alone,
like `class C supports Equating<C>`, gets host methods delegating to its
statics.  Contingent support, like a `Box<T>` that can be formatted only
when its `T` can, doesn't: a host method has no way to receive the
supporter for `T`.

| Backend | Formatting | Equating and Hashing | Comparing |
|---|---|---|---|
| Java | `toString` | `equals`, `hashCode` | `implements Comparable<C>`, `compareTo` |
| C# | `ToString` | `Equals`, `GetHashCode`, `IEquatable<C>` | `IComparable<C>`, `CompareTo` |
| Python | `__str__` | `__eq__`, `__hash__` | `__lt__` and the other rich comparisons |
| Rust | `Display` | `PartialEq`, `Eq`, `Hash` | `PartialOrd`, `Ord` |
| C++ | `operator<<` | `operator==`, a `std::hash` specialization | `operator<=>` or `operator<` |
| JS | `toString` | none: no host hook | none |
| Lua | `__tostring` | `__eq` (table keys ignore it) | `__lt`, `__le` |

Equality and hashing matter most, since host maps and sets use them:
without them, a host map keyed by `C` compares by identity, or in Rust
doesn't compile.  See *User types as map keys*.

Supporters lower to an interface object passed along, but Rust readers
expect trait bounds like `T: Display`, and C++ readers templates.  Rust
and C++ could later lower supporters to their native traits or
templates.  The difficulty is that a caller can always pass a custom
supporter to a function it can call, so a trait bound alone isn't
enough.  But Rust optimizes well when an input only ever receives one
known value, so a monomorphizing lowering may allow delegation and still
optimize well when a program never passes a custom supporter.

## Open Issues

### Meta keyword or no meta keyword

MVS decision: No.  Let's just skip the `meta` keyword.

---

Do we even need to mark interfaces used in supports clauses with a `meta` keyword or should we just allow any interface type in a supports clause?

### Overlapping accessors

Decided for now: overlap is an error (see *Overlap*).

Should we later allow overlapping accessors and pick the most specific, the way overload resolution does?
That's Rust's unstable "specialization."
It would allow, e.g., a compact formatting for `List<Byte>`, but it makes which supporter a call gets depend on more of the program, and in Rust it has raised soundness questions.

### Accessors on super-types and variance

Decided: accessors are only found on the supported type and on the interface.
Temper dropped variance annotations
([#697](https://github.com/temperlang/temper/pull/697)), so type parameters
are invariant, and a sub-type needs its own accessor.

---

With declaration-site variance, `Formatting<in T>`, an accessor returning `Formatting<C>` would satisfy a need for `Formatting<D>` when `D extends C`, and resolution could look in super-types.
Without it, a sub-type needs its own accessor.
Does Temper have, or plan, variance annotations?

### Generic functions used as values

`let h = formatList; h(ls)` leaves no call at which to fill in `elementFormatter`.
One rule: fill in reifying inputs where the function is referenced, if its type arguments are known there, as a partial application; otherwise it's an error.

### `==` on types without `Equating`

Should `==` on a type with no built-in equality and no `Equating` supporter be an error, or keep whatever meaning it has today?
Making it an error avoids generic equality, which the *Rationale* argues is good for backend support.

### Alternative for `X supports T` where supports means reifies

`supports` is overloaded:

1. `class C supports X<C>` and for `interface`s means "C provides statics corresponding to `X<C>`'s methods so we can autogenerate a supporter accessor for `X<C>` backed by `C`'s statics.
2. `(x: X<T> supports T)` means `x`'s value reifies the *X* operation so in calls where `x` is not explicitly passed and once we know the actual type of `<T>` we can infer an expression to pass `x` through

(An earlier draft also had `<T supports X<T>>` on type parameters; reifying inputs replace it.  See *Shorthand for reifying inputs on type parameters*.)

Using "supports" for both might be confusing. Let's bikeshed alternate terms for 2.

### Shorthand for reifying inputs on type parameters

Decided for now: no.  Type parameters do not take `supports` clauses, and every reifying input is declared explicitly.

A possible nice-to-have, which we could add later without breaking anything:
`<T supports Comparing<T>>` would declare a hidden, unnamed reifying input `Comparing<T> supports T`, one per interface listed.
Operators and calls to other generic functions would find it in scope, so a body that only uses `<` on `T` wouldn't need to name an input.

```ts
// HYPOTHETICAL
export let minimum<T supports Comparing<T>>(items: List<T>): T throws Bubble {
  ...
  if (item < minimumSoFar) { ... }  // uses the hidden Comparing<T> input
}
```

Reasons to punt:

- Fewer moving pieces.
- Explicit inputs keep a Temper signature and its translations' signatures in direct correspondence.
  Hidden inputs would need rules for their names and positions in host signatures.
- Readability doesn't need it.
  Documentation tools can derive, from the reifying inputs, a note on what operations each type parameter must support.

### Abstract out HashCode for backends

Java uses `int` (32b) for hash codes.  Rust often uses `u64`s.  C++'s `std::hash` uses `size_t` which is often 64b in practice, sometimes 32, but can be as low as 16b.

More bits are often better for hash-table implementations.

Maybe define an integral *HashCode* type whose exact size is not defined but which can be constructed from an Int64.

### Should interface naming conventions allow "nominalizations" as an alternative to gerunds?

Decision: No.  Gerunds only.  A simple style rule followed consistently
helps readers form a clearer mental model than a more complex rule that
makes some code read as slightly more idiomatic English.

---

Some nominalizations like *Equivalence* / *Comparison* might be more natural than equivalent gerunds: equating, comparing
when following "supports."

`Int32 supports Comparison<Int32>` vs `Int32 supports Comparing<Int32>`.

`Int32 supports Equivalence<Int32>` vs `Int32 supports Equating<Int32>`.

### Filling in supporters automatically, or explicitly at first

The simpler alternative's P2 suggests keeping meta interfaces and
contingent accessors but passing supporters explicitly, as JSON adapters
are passed today, and deferring the compiler filling them in.

- **For:** no `supports` clauses on inputs, `@supporter` checks, orphan
  or overlap rules, or library metadata index.  Temper callers write what
  host callers write.  Filling in can be added later without breaking
  anything, since explicitly passed supporters stay valid and host
  signatures don't change.
- **Against:** `"${x}"`, `==`, and `<` on a type parameter don't work in
  generic code; its author calls `fmt.formatTo(x, sb)` or
  `cmp.compare(a, b)`, and every caller builds the supporter chain.
