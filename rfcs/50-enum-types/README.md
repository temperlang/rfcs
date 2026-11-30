# Proposal: Enum types

Author(s): Mike S.

Last updated: 2026-11-28

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/50

## Status

Authored by Claude based on spoken notes from MVS.  Needs self-review.

## Abstract

Temper needs enum types: a closed set of named values, each a singleton.

The sweet spot for us is object-oriented enums from which it's easy to get an ordinal.
An enum declaration describes an abstract class, and each enum member is an instance of a subtype of it.
Ordinals are assigned in declaration order and can't be overridden, and equality and ordering follow them.
Backends are free to translate enums to their host's number-oriented enums, as long as they can get from a number back to the object.

## Background

An earlier write-up, [Comparison of `enum` mechanisms across languages](mike/enum-comparison.md), surveys C, C++, C#, Java, Lua, OCaml, Perl, PHP, Python, Ruby, Rust, Scala, and TypeScript.
Its main split is orientation:

- **Object-oriented enums**, like Java's, Scala's, and PHP's, are classes with a fixed set of instances, which can have fields and methods.
  Java and Scala give each an ordinal (`.ordinal()`); PHP doesn't, and its enum values are never `<` or `>` each other.
- **Number-oriented enums**, like C's, C++'s, C#'s, and TypeScript's, are named integers.
  C# uses them for bit fields too, with `[Flags]`.
- **Some languages have neither.**
  Lua, Perl, and Ruby use groups of named constants, idiomatically strings rather than numbers.
  OCaml uses sum types, and Rust's enums are sum types too, which is what Temper's sealed interfaces already cover.
- **Python has both**, and Ben's notes there are a warning: an `IntEnum` member IS-A `int` as well as a member of its enum, which drags in multiple inheritance and metaclasses.
  Sharp edges abound if you try to get clever; what's commonly available across languages is the safe and practical zone.

The survey compares languages along six dimensions:

| Dimension | Question |
| --- | --- |
| Orientation | Do enum members resolve to objects or numbers? |
| Ordered | Do members work with `<`, in declaration order? |
| Integral | Do members correspond to integers in user code? |
| Bitmasky | Is there an easy way to `\|` members into a bit set? |
| Exhaustivity | Does a `switch` with a case per member count as covering them all? |
| Closed | Is the set of members fixed at definition time? |

This proposal answers: object-oriented, ordered, integral through the ordinal, maybe bitmasky (see [Bit fields](#bit-fields)), exhaustive, and closed.

The survey also lists what host code does with enum values, which any translation has to support:

- use one as a map key, or to match a `switch` case;
- call an overridden method on one;
- compare two by order, with `<` or `.compareTo`;
- flatten several into a bit set, and test membership in one.

Tom's [initial thoughts](tom/claude-initial-thoughts.md) cover where Temper is now: sealed interfaces with exhaustive `when`, `@data` classes, and value equality through `@auto("==")`.
Variants with data, like Rust's enums, are already expressible as a sealed interface plus `@data` classes.
What Temper lacks is a concise way to declare plain enumerations, list their values, and map them to each host's native enum.
His notes also survey how each backend's host would represent them.

## Proposal

### Object-oriented enums

An enum declaration describes an abstract class in the object-oriented model, and each enum member is a subtype of that, with exactly one instance.

### Ordinals

It's easy to get an ordinal from an enum member.

- The ordinal is not overridable.
  Many languages don't allow explicitly overriding the ordinal.
- Ordinals are zero-indexed: the first member declared has ordinal 0, the next 1, and so on, in declaration order.
- Comparison by ordinal works: members compare in declaration order.
- Temper code must see the same ordinals on every backend.
  If the ordinal is an `Int`, rather than an opaque int-like type like `StringIndex`, Temper code can do arithmetic on it and use it as a list index, so it can't vary by host.
  A backend whose host numbers enum members differently, as Lua might count from one, adjusts when translating.

### Equality

Every enum gets an equality operator that isn't overridable.
You always get it, and you better not declare your own `==`.
It's equivalent to asking whether two members have the same ordinal.

That also says what it means to use an enum in a `when`: each case compares with that equality.

### Bit fields

Do we want to facilitate using enums in bit fields?

If so, an enum with 32 or fewer members is categorically different from one with between 33 and 64.
We could provide an auto-generated `|` operator, for all enum declarations or for those that opt in, that combines two members of the same enum, or a member and an integer of the right size.
Its semantics: take one, in whichever integer type we're talking about, left shift it by the ordinal, and do a bitwise or.

That would satisfy some of the use cases for C#'s bit field enums.
It's the same `1 << ordinal` simulation the survey shows for hosts whose enum values can't be forced to be bits; testing membership is `bits & (1 << member.ordinal)`.
It seems like an easy win, without many downsides.
The obvious one: if an enum has 32 members and you add another, that's potentially a breaking change.

It's also something we could punt on for the initial implementation, and add as gravy afterwards, or make opt-in.

### No generic enums

We ban parameterized enum classes.

Since the enum declaration is an abstract class and each member a subtype, you could imagine a generic enum class whose members choose specific type arguments for their supertype.
That seems likely to complicate translation.
If you want to do that, a sealed interface is your best bet.

### Enums are `@imu`

A backend without object-oriented enums can always go from a number to a member with a list lookup.
That means a global list of members, so enums should be `@imu`.
Otherwise, they bring all the shared mutable state problems that the [top-level safety RFC](../666-top-level-safety/README.md) is trying to address.

## Rationale

Object-oriented enums are the more general of the two: they can carry fields and methods, and a number is always available from the ordinal.
Going the other way, from numbers to objects, takes a lookup, which any backend can do.

The survey works through the mismatches.
If Temper enums were number-oriented and a host's object-oriented, Temper couldn't define operations as members of the enum type, and it's unclear how a Temper author would say which functions a JVM backend should pull into a Java enum.
If Temper enums are object-oriented and a host's number-oriented, translation works as long as Temper code can't override comparison to differ from ordinal order, and the backend can get from a number back to the object: by an array lookup, or with extension methods on an integer subtype.
That second mismatch has an answer and the first doesn't, so Temper's enums are object-oriented and comparison isn't overridable.

Fixing ordinals and equality, rather than letting them be overridden, means `when` over an enum, comparison, and translation to a host's number-oriented enum always agree.

## Compatibility

`enum` would become a keyword, or the syntax for enums otherwise reserved.
Code using `enum` as a name would need to change.

## Implementation

- Syntax for enum declarations and their members.
- Generate each member's singleton, the ordinal, non-overridable `==`, comparison by ordinal, and a way to list the members and look one up by ordinal.
- Reject a user-declared `==` on an enum, and type parameters on an enum declaration.
- Mark enums `@imu`.
- In tmpl, note when a `when`'s cases are all matches against members of the same enum, apart from any `else` case, and which enum it is.

## Testing and examples

- Ordinals start at 0 and follow declaration order, and comparison follows ordinals.
- The same ordinals on every backend, including any whose host counts from one.
- Declaring `==` on an enum is an error.
- A generic enum declaration is an error.
- A `when` covering every member is exhaustive, on every backend.
- Going from an ordinal to a member, and back, on every backend.
- If bit fields are in: `|` on 32 members gives a 32-bit result, and on 33 a 64-bit one.

## Documentation

- A reference section on enum declarations: members, ordinals, equality, comparison, and why there are no generic enums, pointing to sealed interfaces for that case.
- A tutorial example, such as card suits.

## Effect on Backends

Advice to backend implementers: do what you can to translate enum classes to types that don't allow creating members besides the ones specified.

Backends are free to use a number-oriented enum scheme in their target language, as long as they provide a way to go from the type corresponding to the enum declaration to an object instance for an ordinal.
Object-oriented enums tend to provide the number, like Java's `.ordinal()`; you can just go the other way from the number.
If your language doesn't have object-oriented enums, you can always do a list lookup.
Where the host has extension methods on integer types, those can carry an enum's methods instead.

A host with no enums can translate an enum class the way it translates any other class, and add what it can:

- overriding `<`, or the idiomatic ordered comparison, so members sort by ordinal;
- overriding numeric coercion, so a member can stand in for its ordinal.

Some host-specific notes from the survey:

- **Lua** libraries idiomatically select options with strings, not numbers.
  A Lua backend might expose each member's name for that convention, but ordinals Temper code sees still start at 0.
- **Python**: stick to plain `Enum`.
  `IntEnum` members are also `int`s, which makes them easy to confuse with numbers, for example in `json.dumps`.
- **TypeScript**: numeric enums get a reverse mapping from values to names, and `const enum`s are inlined as integers.
  Either can work with an array lookup for the objects.

Some backends need extra help with `when`.
Even if you cover all of an enum's ordinal values when switching on it, the host compiler might not recognize that, and require a default case that panics.
The tmpl translator can help, if it's a burden: it can record that every case of a `when` is either the `else` case or a match against a member of the same enum, and which enum class they're matching against.

## Open Issues

### Bit fields

In from the start, later, or opt-in per enum?

### The ordinal's type

`Int`, or an opaque int-like type like `StringIndex`?
Either way, ordinals are zero-indexed and the same on every backend.
An `Int` is simpler, and makes the bit-field shift natural.

### Methods and fields

Object-oriented enums suggest members can have fields and methods.
Tom's notes point out that methods rule out C#'s and C++'s integer enums as the host form; with the number-to-object lookup above, those backends could still use integer enums for the ordinal and a lookup for the object.

### Syntax

An `enum` keyword, or `@enum` on a sealed interface, as Tom's notes ask?
Either way, reserving the syntax now is cheap.
