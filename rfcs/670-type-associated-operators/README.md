# Proposal: type associated operations that survive generics

Author(s): Mike S.

Last updated: 2026-12-08

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/670

## Abstract

Temper needs static dispatch for type dependent operations that can propagate through generics.

On Perl 5 and PHP, there is no clear distinction between ints and booleans.
But we need some generic operations like stringification to have consistent semantics.

```ts
let someInts = [0, 1];
let someBools = [false, true];
// Those two lists have the same representation on Perl 5 and PHP.

console.log("someInts=${ someInts }, someBools=${ someBools }");
//! logs "someInts=[0, 1], someBools=[false, true]"
```

On some target languages, it's not even obvious that `"1"` is distinct from 1 or true.

Allowing a generic operation like list stringification to depend on the statically known list element type would be good.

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
For example, a generic list stringification function has a type parameter
for the list element type, but stringifying boolean elements requires dispatching differently than stringifying integer elements even if both are represented as words.

Typically, that kind of dispatch based on an type parameters actual type binding requires *monomorphization*: making a copy of each generic function for each actual type parameterization in the program.  For example, if there were calls to stringify an int list and a boolean list in the program, the compiler generates instructions separately for two instantiations of the list stringification function.  One instantiation calls directly into an int stringification function to stringify elements and the other into a boolean stringification function.

This obviates the need for a virtual table associated with values: since the correct version of the function that knows the element types are ints directly calls int stringification, the int values do not need to point to a table that relates the abstract stringification operation to the int stringification function.

Monomorphization has downsides though: it can lead to large code sizes.  And some Temper targets (cough JavaScript) are shipped as source over the web so translated code size needs to be kept small.

There's another way to do trait-based dispatch though: reifying the groups of generic operations as needed as values.  This could be thought of as passing a virtual table around but separately from the values that would normally point to it, but as shown below, it lowers nicely to existing mechanisms: interfaces, classes, and statics.  It also, unlike splitting objects from vtables, only affects generic operations that need to do generic dispatch on traits.

----

Another nice property of traits is that they allow for well-typed, contingent behaviour.  For example, Java's approach to list stringification assumes that all values support stringification, but with Rust traits, you can specify that a List (Rust vector) is stringifiable when its element type is stringifiable.

Java's `java.lang.Object` type supports a few blessed generic operations: stringifying, equivalence testing, hashing, and async locking/signalling.  It does not support blessing an additional generic operation like comparison meaning there's no way to write a generic list comparison operator in Java that doesn't do potentially unsafe casts at runtime (to java.util.Comparable) or take another reifying input (java.util.Comparator).

Temper needs to allow for flexible type connections, which is much easier when most types do not inherit type requirements from a catchall abstract super-type like `java.lang.Object`.

Temper has extension functions and operations, functions that can be used as if they were methods but which are not defined by the type's author as part of the type.
This means you can define a function like `List.toString` separately from the List class and outside the scope of its `<T>` type parameter with a type parameter that has additional bounds.

```ts
@operation("toString")
let listToString<T supports Stringification<T>>(
  ls: List<T>,
  // elementStringifier reifies the element trait
  elementStringifier: Stringification<T> supports T,
): String {
  ...
}
```

It is a goal of this proposal to allow generic operations that benefit from trait-like dispatch and well-typed contingent behaviour via extensions.


## Proposal

Allow declaring a kind of type dependent operation independent of any instance.

Here, we define three type-dependent operations: equivalence predicates, stringification, and getting an external identifier for the type.
The first two take instances; the dispatch is not dependent on instances, but the result is.
The third one is type-dependent and does not depend on an instance.  Instance-agnostic operations are useful when creating instances; you shouldn't need to have an instance of a type on hand to perform an operation that deserializes an instance from bytes received over the wire.

```ts
interface Equating<T> { equal(a: T, b: T): Boolean }

interface Formatting<T> { formatTo(a: T, out: StringBuilder): Void  }

// This is for example purposes. We would probably declare ByteEncoding with both pack and unpack operations.
interface ByteUnpacking<T> { unpackFromBytes(blobSlice: BlobSlice): T throws Bubble }
```

A "meta" interface is just an interface that is meant for use in `supports` clauses.

Allow a type definition to declare that it supports an operation using an infix `supports` word that syntactically is similar to `extends`.

```ts
class C supports Equating<C> & Formatting<C> & ByteUnpacking<T> {
  ...
}
```

Add checks that a type definition does support it by having a `static` corresponding to each method in the meta interface.

```ts
class C supports Equating<C> & Formatting<C> & ByteUnpacking<C> {
  public static equal(a: C, b: C): Boolean { true }
  public static formatTo(a: C, out: StringBuilder): Void { out.append("C") }
  public static unpackFromBytes(blobSlice: BlobSlice): C throws Bubble { new C() }
}
```

When that check unpasses, the compiler can auto-create a support shim that `extends` the interfaces, and allow retrieving a supporter via a synthesized static method.

```ts
class C supports Equating<C> & Formatting<C> & ByteUnpacking<C> {
  ...

  // Synthesized method
  public static supporter(): CSupporter { new CSupporter() }
}

// Synthesized class delegates to static methods
class CSupporter extends Equating<C> & Formatting<C> & ByteUnpacking<C> {
  public equals(a: C, b: C): Boolean { C.equals(a, b) }
  public formatTo(a: C, out: StringBuilder): Void { C.formatTo(a, out) }
  public unpackFromBytes(blobSlice: BlobSlice): C throws Bubble { C.unpackFromBytes(blobSlice) }
}
```

Once there's a way to retrieve a supporter instance, we can allow extension functions to support generic behaviour.

```ts
@extension("toString")
let stringifyList<T supports Formatting<T>>(
  ls: List<T>,
  elementFormatter: Formatting<T> supports T,
): String {
  let sb = new StringBuilder();
  var sawOne = false;

  sb.append("[");
  for (let el of ls) {
    if (sawOne) {
      sb.append(", ");
    } else {
      sawOne = true;
    }
    elementFormatter.formatTo(el, sb);
  }
  sb.append("]");

  sb.toString()
}
```

The noteworthy piece here is that the type parameter `<T>` is declared as supporting `Formatting<T>`, and the `elementFormatter` of that supported type also declares that it `supports T`, effectively reifying the supported operations of its type bindings.

Inputs that reify supporters in this way are optional as far as the typer is concerned because we will fill them in later.  Real optional arguments need to be nullable, but these do not.

Here's a call to that extension, and how it gets rewritten.  Assume that `Int32 supports Formatting<Int32>` in the usual way.

```ts
//// Initial code

let ls: List<Int32> = [1, 2, 3];
console.log(ls.toString());

//// After typing and extension relinking

// After type information is available we infer type parameters and rewrite
// extensions to directly point to the extension.

let ls: List<Int32> = [1, 2, 3];
console.log(stringifyList<Int32>(ls));

//// After adding optional/implied parameters

// We still need to fill in the missing parameters.
// For real optional parameters, we fill in `null` but for supporting params,
// we wire in the supporter.
console.log(stringifyList<Int32>(ls, Int32.supporter()));
```

If the supported type parameter binds to a concrete type, like *Int32*, we just
get the supporter from the type.

If it's a reference to a type parameter, there needs to be an input in scope
that reifies the type parameter so we can just pass it through.
Below, we have one function with a type parameter that supports some `Foo` meta interface
and another that it calls into.  Because `<U>` in the delegating call binds to `<T>`, and `y supports U` and in the scope where we need an input for `y` we have `x supports T`, we can just pass `x` as the input for `y`.

```ts
let delegates<T supports Foo>(t: T, x: Foo supports T): Void {
  delegatedTo(t);  // with inserted parameters, is delegatedTo<T>(t, x)
}

let delegatedTo<U supports Foo>(u: U, y: Foo supports U): Void {
  // uses u with y
}
```

### Nesting supports requirements

Some use cases might require supporters to delegate to other supporters.
For example, an unpacker might depend on the type unpacked, and might
delegate unpacking a field whose type depends on a generic parameter to an
unpacker for that type.

```ts
interface Unpacker<T> {
  unpackFromBytes(offsetBefore: Int32, blob: Blob): UnpackedAndOffsetAfter<T>;
}
```

Unpacking a List might require unpacking elements, so a supporter for a `List<Foo>` might benefit from being passed a supporter for `Foo`.

Here's a type with two type parameters, each with its own supports clause.

```ts
class C<T supports Formatting<T>, U supports Comparison<U>>
    supports Formatting<C<T, U>> & Comparison<C<T, U>> {
  public t: T; // Stringifying a C stringifies its t
  public u: U; // Comparing two Cs compares their u's
  ...
}
```

Stringifying a `C` needs a stringifier for whatever `T` binds to, and comparing two `C`s needs a comparator for whatever `U` binds to.
That's reasonable and straightforward.

The problem is that no one static supporter method can return a supporter that extends both meta interfaces.
That supporter has to delegate to supporters for `T` and `U`, so it needs both as inputs.
But a context that only stringifies may have threaded through a stringifier for `T` and no comparator for `U`, or vice versa.

### Supporters and intersection types

Reifying supports clauses would be a lot easier if there were a translatable way to write a type that is the intersection of interface types.
Most nominal type systems don't allow that.
Java has intersection types internally in its type inference engine, but every type that you can mention in Java source, by writing characters that specify it, is a class type, an interface type, a primitive type, or `void`.
There's no way to say "a value of abstract type *A* that is also of abstract type *B*, so you can use all the API elements of both."

Supports clauses are basically intersections.
An input like `elementFormatter: Formatting<T> supports T` says that at runtime the value is effectively the intersection of the interfaces in `<T>`'s supports clauses.
They're meta interfaces, but when reifying, the distinction between meta interfaces and interfaces doesn't matter: the value can be used as any of them.
That works because there is a single name to hang the hat on: the type parameter that has the supports clauses.

Synthesized supporter methods for a generic type have no such name.
So we explode out the combinations of delegate supporters a caller might have on hand.
For `C` above, there are three supporter classes:

- one that `extends Formatting<C<T, U>>` and takes a `Formatting<T>` delegate,
- one that `extends Comparison<C<T, U>>` and takes a `Comparison<U>` delegate,
- and one that extends both and takes both delegates.

Each has a corresponding static supporter method.
These classes are cheap: no state beyond their delegates, just behavior.
Naming them is annoying, but in practice, the explosion probably doesn't lead to a huge number of types.

To generate supporters for a type declaration:

1. Filter its type parameters down to those with supports clauses.
   The others need corresponding type parameters on the supporter methods, but no corresponding inputs.
2. For each combination of filtered type parameters, generate a supporter class and a supporter method that takes delegate supporters for that combination.
   The supporter extends those of the type's meta interfaces whose requirements the delegates satisfy.

When generating a call to a supporter method, the compiler picks the method for the combination of delegates the call needs, as in the third case under *Testing and examples*.

It would be nice to keep supporter classes close to the vest; they feel like implementation details, and exporting them blows up the namespace of whatever exports `C`.
Intersection types would allow that, but we don't have them.
The overexport is probably not a big problem though: the supporters only need to be visible to code that can mention `C`.

Supporter method names need to not collide and need to be stable across builds.
Kotlin's approach to optional parameters, generating overloads, doesn't help since overloads don't have distinct names.
Instead, mangle the supporter name with the indices of the type parameters it expects delegate supporters for, e.g. `supporter_0` and `supporter_1` for the single delegate cases above and `supporter_0_1` for both.
There's a basic presumption that additive changes don't break things.
Type parameters are always kind of awkward there, but this is stable as long as type parameters aren't deleted.
Adding one at the end keeps existing names; inserting one before others shifts their indices like a deletion would.

## Rationale

Going back to the `[0, 1]` vs `[false, true]` motivating example above, any solution to this problem needs to either allow runtime checks to distinguish `0` from `false` or make the distinction at compile time.

Temper tried a "boxed" values approach where the int 1 is notionally a value that contains the representation of 1, and a type tag indicating it's an int, not a boolean.  That proved a huge barrier to accepting values from host code, and to connecting functions.  If a target language function needs to call into Temper code, it needs to either box things, or the Temper function it boxes needs to box things.  But inputs that need boxing can nest.  It might be obvious whether an int is boxed, but if that int is deep in a list of lists of structs, it's not.

This compile-time approach is readily translated since it lowers to things we already know how to translate, has no additional runtime cost, and is not a barrier to connections.

## Compatibility

This approach will require changes to std and core which might break existing code.  Those changes will mostly be caught by compiler messages, so it will largely be a matter of making manual changes to std and core to add interfaces for comparison, equality, and stringification, the major ones, and then getting rid of super types like Equatable.

Generic operations that do `==` or `<` or stringification might change but probably not a source of frequent breakage.  Once operations like List joining are rephrased in terms of interfaces, auto-wiring should handle most pre-existing uses automatically.

## Implementation

This requires changes to a number of parts of the compiler:

1. Allow `supports` clause syntax but in a way that's just ignored
1. Add interfaces to std/core for common operations that types can support: Equating, Comparison, Stringification
1. Add `supports` clauses to existing types in std/core which are ignored.
1. Change type declaration processing to store supports clauses in both class/interface types and type formal declarations
1. Add syntax for `input supports T`, supports clauses on function/method inputs and make sure those supports clauses are available as metadata.
1. Add static checks for supports clause requirements: a type has to have static methods corresponding to supported interface methods.
   Test conflicting supports clauses like two supported types require the same method name.  (If this conflict proves a problem we could introduce
   a way of allowing static methods to coexist by marking them with the interface type's method they support instead of relying solely on a naming convention.)
1. Add class generation for supporter classes based on supports clauses and make sure there's metadata linking a class/interface declaration with a `supports` clause to its supporter classes.
1. Change optional input processing in calls to distinguish between call inputs that are optional and missing because they have a default expression (`null` substituted) and ones that require auto-wiring of a supporting helper.  Do auto-wiring by constructing an expression that reuses a supporter in scope or falls back to fetching the type actual's appropriate supporter instance or that falls back to issuing an error message explaining why neither strategy works.
1. Get rid of redundant super types like interface Equatable.
1. Publish a change note about breaking changes and fixup existing libraries.

## Supported interfaces in core/std

Java supports `.toString()`, `.hashCode()`, `.equals(other)` in `java.lang.Object` and `.compareTo(other)` in `java.util.Comparable`.

Starting with meta interfaces corresponding to those in std/core should let us cover the most common bases.

Below we follow the style convention that a gerund names an interface meant for *supports* clauses; "supports Formatting" seems natural English.

| Temper interface name using gerund | Java method         | Alternative Name (TODO: pick one) |
|------------------------------------|---------------------|-----------------------------------|
| *Formatting*                       | `.toString()`       |                                   |
| *Hashing*                          | `.hashCode()`       |                                   |
| *Equating*                         | `.equals()`         | *Equivalence*                     |
| *Comparing*                        | `.compareTo(other)` | *Comparison*                      |

----

*Formatting* supports appending bytes to a buffer.  A common pattern is
to declare that a type `supports Formatting<SELF>` and then to define
`public toString(): String { Formatting.formatToString(this) }` which
uses the static helper to allocate the buffer.

*Formatting* should attempt to output the natural string form if there
is one.  It is meant for programmatic use, not generating a localizable
form for end-users.

    export interface Formatting<T> {
      formatTo(x: T, out: StringBuilder): Void;

      public static formatToString<T supports Formatting<T>>(x: T, fmt: Formatting<T> supports T): String {
        let sb = new StringBuilder();
        fmt.formatTo(x, sb);
        sb.toString()
      }
    }

----

*Hashing* supports efficiently producing bytes for a value that are
unlikely to overlap with other values, making it suitable for repeatedly
identifying where a value resides within a hash table.

When a type `supports Hashing<SELF> & Equating<SELF>` then two values
that equate to one another must have the same hash code.

    export interface Hashing<T> {
      hashCodeOf(x: T): HashCode; // See open issues, HashCode
    }

----

*Equating* allows checking equality of values of a type.  When a type
`supports Equating<SELF>` then `areEqual` must specify a valid
equivalence predicate; it must have the usual properties: identity (a
== a), transitivity (a == b && b == c -> a == c) and symmetry (a == b)
== (b == a).  This must be the case even when the value is or contains
an IEEE-754 floating point number like a *Float64* which sometimes are
used with pseudo-equality predicates that treat *NaN* (not a number)
as not identical and differently signed zeroes (+0 vs -0) as
equivalent for numerical methods reasons.
Equivalence checks should not have side-effects.

    export interface Equating<T> {
      equal(a: T, b: T): Boolean;
    }

----

*Comparing* allows ordering values as less-than, equivalent-to, or
greater-than.  When a type `supports Equating<SELF>` then `compare`
must specify a valid order; it must have the usual properties:
identity (a <=> a == 0), strict anti-reflexivity and non-strict
reflexivity (!(a < a), a <= a, etc.), transitivity (a <=> b < 0 && b
<=> c < 0 = -> a <=> c < 0, etc.), and anti-symmetry (a < b == b > a,
a <= b == b >= a).

    export interface Comparing<T> extends Equating<T> {

*compare* has the same return contract as the `<=>` operator which
supports the other comparison operators; it returns a negative value
when *a* < *b*, zero when *a* == *b*, and a positive value when *a* > *b*.
It should not have side-effects.

      compare(a: T, b: T): Int32;

*equal* by default just compares its inputs and is true when the compare result is zero.

      equal(a: T, b: T): Boolean { compare(a, b) == 0 }
    }


## Testing and examples

### Simple Test

```ts
class C(public s: String) supports Formatting<C> {
  public static formatTo(x: C, out: StringBuilder): Void {
    out.append("C(");
    out.append(s);
    out.append(")");
  }

  public toString(): String { Formatting.formatToString(this) }
}

do {
  // The toString above threads through the required Formatting supporter.
  console.log(new C("Hello").toString()); //!logs "C(Hello)"

  // This generic function gets a supporter.
  let f<T supports Formatting<T>>(x: T, fmt: Formatting<T> supports T) {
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
      out.append(c.s);
      out.append(">>");
    }
  }

  f<C>(new C("!"), new MyCustomFormatting());
  //!logs "f: <<!>>"
}
```

### Callee needs a supporter two ways: in scope, not in scope

Here is a case where a class that does not support Formatting is used where it is needed.

```ts
class NoSupports /* DOES NOT SUPPORT Formatting */ {

  // It has the static method but not the `supports` clause.
  public static formatTo(x: NoSupports, out: StringBuilder): Void {
    out.append("O hai");
  }
}

let f<T supports Formatting<T>>(x: T, fmt: Formatting<T> supports T): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

do {
  f(new NoSupports());  // ERROR: Disallowed use of generic <T supports Formatting>; NoSupports does not support Formatting<NoSupports>.
}
```

Here is a case where a supporter is needed but none is available.

```ts
export let f<T supports Formatting<T>>(x: T, fmt: Formatting<T> supports T): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

// f can be called without an explicit `fmt` argument, but only if there
// is a strategy in scope for finding one.

export let g<U supports Formatting<U>>(x: U): Void {
  // g takes no parameter that supports its U.
  // The call to `f` below is a all to f<U> based on type inference using `x` passed as a <T>,
  // But `f` needs a second argument.  Since its second argument `supports T` which binds to U
  // we look for something that supports U here, but there is nothing in scope.
  f(x);
}
```

And here's a small difference to that where it is provided.

```ts
export let f<T supports Formatting<T>>(x: T, fmt: Formatting<T> supports T): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

// NOW, we have fmt in scope                 vvvv
export let g<U supports Formatting<U>>(x: U, ufmt: Formatting<T> supports T): Void {
  f(x);  // OK: The argument list gets `ufmt` as the second actual expression.
}
```

And here's a variation on that case, but it isn't an exact match.  We need to use U with Box's supporter static factory taking the in-scope one.
TODO: Update strategies to support reifications that are not plain type parameter references, e.g. as below, getting a box supporter for uFmt.

```ts
export class Box<A supports Formatting<A>>(public contents: A) supports Formatting<Box<A>> {
  public static formatTo<A supports Formatting<A>>(x: Box<A>, out: StringBuilder, contentFmt: Formatting<A>): Void {
    out.append("📦");
    contentFmt.formatTo(x.contents, out);
  }
}

export let f<T supports Formatting<T>>(x: Box<T>, fmt: Formatting<Box<T>> supports Box<T>): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

export let g<U supports Formatting<U>>(box: Box<U>, ufmt: Formatting<T> supports T): Void {
  f(new Box(x));  // OK: The argument list gets `Box.supporter(ufmt)` as the second actual expression.
}
```

### Supporter is in scope but not marked as supporting

```ts
export let f<T supports Formatting<T>>(x: T, fmt: Formatting<T> supports T): Void {
  let sb = new StringBuilder();
  fmt.formatTo(x, sb);
  console.log(sb.toString());
}

export let g<U supports Formatting<U>>(x: U, ufmt: Formatting<T> /* MISSING: supports T */): Void {
  f(x);  // ERROR: ufmt is exactly what is needed for f's fmt bot it is not marked as `supports T`
}
```

### Class supporting multiple interfaces

Checks the case where a class supports two meta interfaces and has two type parameters each used by one and there are three calls that need to create supporters with supporting delegates and one needs to forward a supporter that delegates to the first type parameter's actual binding, another that delegates to the second's, and another that delegates to both.

```ts
interface Inting<T> {
  intIt(x: T): Int32;
}

interface Stringing<T> {
  stringIt(x: T): String;
}

interface StringingAndInting<T> extends Stringing<T> & Inting<T> {}

class C(public i: Int32, public s: String) supports StringingAndInting<T> {
  public static intIt(x: C): Int32 { x.i + 1 }

  public static stringIt(x: C): String { "(${x.s})" }
}

let usesInting<X supports Inting<X>>(x: X, sp: Inting<X> supports X): Int { sp.intIt(x) }

let usesStringing<X supports Stringing<X>>(x: X, sp: Stringing<X> supports X): String { sp.stringIt(x) }

let usesBoth<X supports StringingAndInting<X>>(x: X, sp: StringingAndInting<X> supports X): String {
  "int ${sp.intIt(x), string ${sp.stringIt(x)}"
}
```

This example highlights how *supports* differs from *extends*.  `C`
can't just support `Inting<C> & Stringing<C>` and work with usesBoth;
it has to support a named intersection of those types, because
otherwise usesBoth would not have a valid type for its `sp` input.

It also highlights that `C` can be used where it supports by extension.
It works with `useInting` even though its support clause does not include `Inting<C>`;
its support clause includes something that is a subtype of `Intint<C>`.

## Documentation

See above for documentation for core meta interfaces like Formatting, Equatable

### `supports`

Here is a new section on supports clauses.  Documentation for `==`, `<=>`, and string interpolation should point to it with examples of how
to declare that something supports the std/core interfaces like Formatting, Equating, and Comparing, and to use `@operation` metadata to
get infix operator support.

----

`supports` for *Comparing*, *Formatting* and other cross-cutting operation
==========================================================================

Comparison, Equating, Formatting, and Hashing are operations that many data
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
  if (ls.isEmpty) { bubble() }
  var minimumSoFar = ls[0];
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

Adding `supports` clauses to *minimum* helps with this.

```patch
-export let minimum<T>(items: List<T>): T throws Bubble {
+export let minimum<T supports Comparing<T>>(items: List<T>, cmp: Comparing<T> supports T): T throws Bubble {
   if (ls.isEmpty) { bubble() }
   var minimumSoFar = ls[0];
   let n = items.length;
   for (var i = 1; i < n; ++i) {
     let item = items[i];
-    if (item < minimumSoFar) {
+    if (cmp.compar(item, minimumSoFar) < 0) {
       minimumSoFar = item;
     }
   }
   minimumSoFar
 }
```

There are three changes here:

1. The type parameter `<T>` now "supports" `Comparing<T>` which means it can only be used with types
   that also support that.  You can pass in a `List<String>` because the *String* type supports comparison
   but a list of promises would not.
2. There is an extra argumetn, `cmp` which also has a `supports` clause.
   That argument reifies the comparison operator for the actual `T` used during the call.
3. Instead of just saying `<` inside the loop to compare, it uses `cmp` to do the comparison.

But using *minimum* is just the same as before.

```ts
console.log(minumum(["foo", "bar", "baz"])); //!logs "bar"
```

The `minimum` funtion now takes to arguments, but because `cmp` has a `supports` clause, it's optional
and will be auto-filled using the actual type for *T*'s comparison.  Temper's compiler injects
the String comparer, allowing generic operations to proceed according to the actual type's semantics,
trait-like.

To define support for cross-cutting operations, you can add `supports` clauses to your
`class` or `interface` type.

```ts
// Here's a type, a pair of strings.
export class TwoStrings(
  public first: String,
  public second: String,
) supports Comparison<TwoStrings> & Formatting<TwoStrings> {
  // TwoStrings needs statics to support its formatters.

  // It compares by the first, tie-breaking by the second in reverse order.
  public static compare(a: TwoStrings, b: TwoString): Int32 {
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


## Effect on Backends

This proposal has low backend requirements since it lowers to just classes and interfaces that we already have translation paths for.
Some existing connection code, especially Listed and Mapped support, might break and need spot fixing.

## Open Issues

### Meta keyword or no meta keyword

MVS decision: No.  Let's just skip the `meta` keyword.

---

Do we even need to mark interfaces used in supports clauses with a `meta` keyword or should we just allow any interface type in a supports clause?

### Parameterized supporter accessors

Can we have the `static supporter` method take supporters for type parameters that have support requirements and auto-wire those too?
See *Supporters and intersection types* above for one way: a supporter method per combination of delegate supporters.

TODO: is this already written in based on spoken notes above?

### Require named intersections

Do we need to be able to give names to groups of meta interfaces?
`interface EquatingAndFormatting<T> extends Equating<T> & Formatting<T>`
That would allow `static supporter` to receive a single argument at most that supports all of a type parameters's supports requirements.  Is that helpful?
A named group is a way to give an intersection a name, which might also give some synthesized supporters a type to return besides an exploded-out supporter class.

### Alternative for `X supports T` where supports means reifies

`supports` is overloaded:

1. `class C supports X<C>` and for `interface`s means "C provides statics corresponding to `X<C>`'s methods so we can autogenerate a supporter subclass of `X<C>` backed by `C`'s static
2. `<T supports X<T>>` means `T` must only bind to types for which we can find a supporter instance for `X<T>`.
3. `(x: X<T> supports T)` means `x`'s value reifies the *X* operation so in calls where `x` is not explicitly passed and once we know the actual type of `<T>` we can infer an expression to pass `x` through

Using "supports" for all three might be confusing. Let's bikeshed alternate terms for 3.

### Abstract out HashCode for backends

Java uses `int` (32b) for hash codes.  Rust often uses `u64`s.  C++'s `std::hash` uses `size_t` which is often 64b in practice, sometimes 32, but can be as low as 16b.

More bits are often better for hash-table implementations.

Maybe define an integral *HashCode* type whose exact size is not defined but which can be constructed from an Int64.

### Should interface naming conventions allow "nominalizations" as an alternative to gerunds?

Some nominalizations like *Equivalence* / *Comparison* might be more natural than equivalent gerunds: equating, comparing
when following "supports."

`Int32 supports Comparison<Int32>` vs `Int32 supports Comparing<Int32>`.

`Int32 supports Equivalence<Int32>` vs `Int32 supports Equating<Int32>`.
