---
tags: [enums, research, analysis]
---

<!-- Copied from MVS's HackMD note, 2026-11-30. -->

# Comparison of `enum` mechanisms across language

## C

The [MS C docs](https://docs.microsoft.com/en-us/cpp/c-language/c-enumeration-declarations?view=msvc-170) say

> An enumeration consists of a set of named integer constants. 

## C++

The [reference](https://en.cppreference.com/w/c/language/enum) says

> Enumerated types are integer types, and as such can be used anywhere other integer types can

## C\#

The [C# reference](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum) says

> An enumeration type (or enum type) is a value type defined by a set of named constants of the underlying integral numeric type.

## Java

The [Oracle docs](https://docs.oracle.com/javase/tutorial/java/javaOO/enum.html) say

> The enum declaration defines a class (called an enum type). The enum class body can include methods and other fields. The compiler automatically adds some special methods when it creates an enum.

## Lua

Lua does not have enums.  It is idiomatic to create similarly named constants.  Typically, these hold strings instead of integers.

> _ is a useful function for mapping strings to C enums. (The usual convention in Lua libraries is to use strings instead of numbers to select options.)

## OCaml

OCaml does not have enums.  People just use sum types.

## Perl

There is no builtin `enum` though there are [many enum modules on CPAN](https://metacpan.org/search?q=module%3Aenum).

Like Lua, it is idiomatic to define similarly named groups of constants.

## PHP

PHP has [enum types](https://www.php.net/manual/en/language.enumerations.php)

"Basic enumerations" notes

> Enums are similar to classes, and share the same namespaces as classes, interfaces, and traits. ... An Enum defines a new type, which has a fixed, limited number of possible legal values.

> By default, cases are not intrinsically backed by a scalar value. That is, `Suit::Hearts` is not equal to "0". Instead, each case is backed by a singleton object of that name.

> It also means that enum values are never `<` or `>` each other, since those comparisons are not meaningful on objects. Those comparisons will always return `false` when working with enum values.

## Python

Python 3.4 adds an [officially blessed `enum` module](https://docs.python.org/3/library/enum.html).

> This module defines four enumeration classes that can be used to define unique sets of names and values: `Enum`, `IntEnum`, `Flag`, and `IntFlag`.

Ben's notes:

* Python enums and flags are closed by the consenting adults standard
    * `IntEnum('Foo', ['a', 'b']).__mapping__` is not assignable
    * bypass with `Foo = IntEnum('Foo', ['a', 'b']); Foo._member_map_['c'] = int.__new__(Foo, 5)`
* `isinstance(IntEnum('Foo', ['a', 'b']).a, int)` is true.
    * this establishes the convention that `Foo.a` IS-A `<enum foo>` **and** IS-A `int`
    * e.g. `json.dumps(IntEnum('foo', ['a', 'b']).a)` yields `'1'`
    * `IntEnum('Foo', ['a', 'b']).mro()` is `[<enum 'Foo'>, <enum 'IntEnum'>, int, <enum 'Enum'>, object]`
    * enums bring the full madness of multiple inheritance and metaclasses into the mix
* sharp edges abound if you try to get clever with enums
    * what's commonly available in other languages is probably the safe and practical zone

## Ruby

No language support but people variously use groups of symbols or strings.

RoR has a [widely used operator](https://api.rubyonrails.org/v5.1/classes/ActiveRecord/Enum.html) for defining a Ruby mapping for a SQL enum.

## Rust

The [Rust reference](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html) notes that Rust enums are like OCaml sum types:

> we can put data directly into each enum variant

> the name of each enum variant that we define also becomes a function that constructs an instance of the enum

## Scala

The [Scala3 reference](https://docs.scala-lang.org/scala3/reference/enums/enums.html) notes

> An enumeration is used to define a type consisting of a set of named values.

> The values of an enum correspond to unique integers. The integer associated with an enum value is returned by its ordinal method

## TypeScript

The [handbook](https://www.typescriptlang.org/docs/handbook/enums.html) says:

> enum types themselves effectively become a union of each enum member

It's a bit confusing

> Enums are real objects that exist at runtime.

That means that the enumeration itself is a JS object, not that each variant is an object.

> enums members also get a reverse mapping from enum values to enum names

Because of this, all enum values have to be usable as keys in JS objects so must be strings or numbers.  Typescript allows heterogenous (both numbers and strings), and enforces that any particular `enum` cannot have both `3` and `"3"` as values.

TypeScript also has [`const enum`](https://www.typescriptlang.org/docs/handbook/enums.html#const-enums); references are inlined as integer values when translating to JS.

# Dimensions

- Orientation: Is the enum type integer (or scalar) oriented or object oriented
- Ordered: Do enum values work with the idiomatic comparison operations (`<`) and does that comparison order depend on the declaration order of enum members?  For languages where it's idiomatic to treat enum values as strings, the answer is `~`
- Integral: Do enum values correspond to integers in user space
- Bitmasky: Is there a kind of `enum` tailored to defining bits?  Can you `|` them or otherwise easily compose bit strings.
- Exhaustivity: Does the language supports checking whether a group of patterns or cases covers all variants.  For example, does `switch (enumValue)` or an analogous construct produce fewer errors or warnings when there is a case for each variant.  Whether in the core tools or in widely used ancillary tools.
- Closed: Is the set of values fixed at definition time

| | Orientation | Ordered | Integral | Bitmasky | Exhaustivity | Closed |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| C | Int | &check; | &check; | &check; | &cross; | &check; |
| C++ | Int | &check; | &check; | &check; | &check; | &check; |
| C# | Int | &check; | &check; | &check; | &check; | &check; |
| JVM | Obj | &check; | &check; | &cross;/&check; | &check; | &check; |
| ~~Lua~~ | N/A | ~ | . | . | . | . |
| OCaml | Obj | &cross; | &cross; | &cross; | &check; | &cross; |
| ~~Perl~~ | N/A | . | . | . | . | . |
| Python | Int/Obj | &check;/&cross; | &check;/&cross; | &check; | &cross;/&check;&ddagger; | &check; |
| PHP | Obj | &cross; | &cross; | &cross; | &cross; | &check; |
| ~~Ruby~~ | N/A | ~ | . | . | . | . |
| Rust | Obj | &check;/&cross;&dagger; | &cross; | &cross;/&check;&dagger; | &check; | &cross; |
| Scala | Obj | &check; | &check; | &cross; | &check; | &check; |
| TypeScript | Int | &check; / ~ | &check;/&cross; | &check;/&cross; | &check; | &check; |

&dagger; - Rust enum variants can support traits.  So a variant can opt into the *Ord* trait to work with `<` operators, or another for masking.
&ddagger; - Python type systems can check enums [1](https://github.com/microsoft/pylance-release/issues/1380) [2](https://github.com/python/mypy/issues/5818)

## Translation strategy

The first major design decision is whether `enum`s are object-oriented or integer-oriented; do references to enum members resolve to object values or numbers?

Let's consider what target language code will do with `enum` values:
- Use an `enum` value as a key into a map or to match `switch` `case`s:
  ```java
  myHashMap[myEnumValue]

  switch (myEnumValue) {
      case EnumMemberName1: ...
      case EnumMemberName2: ...
  }
  ```
- Use an `enum` value to pick an overriden operation, as if as the subject in a method call.
  ```java
  myEnumValue.doTheThing(arg)
  ```
- Compare two `enum` values by order by using `<`, `.compareTo`:
  ```java
  if (anEnumValue < anotherEnumValue) {
      ...
  }
  ```
- Flatten to a bit-set, a series of enum values that correspond to bits
  ```java
  int bits = 0;
  for (myFlag : myFlags) { bits |= myFlag.bit }
  // Similarly for testing whether an enum value is in a flat bit-set
  ```
  Where bit-wise enums are not explicitly supported, they may be simulated
  ```java
  // Just works as long as you can force the integer values to be bits
  int bits = 0;
  for (myFlag : myFlags) { bits |= myFlag.bit }
  // If you can't control the integer value
  for (myFlag : myFlags) { bits |= (1 << myFlag.ordinal) }
  // Testing whether an enum is in a bit set is also straightforward
  if (bits & /* or 1 << */ MyEnum.SomeValue) { ... }
  ```


If a target language makes the same *Int* vs *Ordinal* choice as Temper, then the relationship between Temper idioms and target language idioms is probably straightforward.

Lets consider the other cases:

### Temper is Int-oriented, target language is Object-oriented

In this case, Temper would not define enum member related operators as members of the enum type.
Would backends like the JVM want to pull those into Java style enums?
If so, how would Temper authors express that?


### Temper is Object-oriented, target language is Int-oriented

Object oriented Temper enums can be translated to integral enum variants
as long as the OO enums as long as Temper `enum` types cannot override comparison to differ from ordering by related int value.

As long as user code can:
- retrive the backing utility object value from an array
- or has the ability to define extension methods for Int sub-types

then we can translate object oriented Temper enums to int oriented builtin enums.

### Target language has no `enum`

A backend may translate `enum` classes the same way we translate regular classes but a backend may also add bells and whistles.

If the target language has:
- ability to override natural sort order by overriding `<` or an idiomatic methods for ordered comparison
- or the ability to override coercion to numeric

then a target language can satisfy use cases while providing a common Temper OO-enum experience.

If the target language has a mechanism for declaring new integral types (à la Python) then a target language can provide a Temper Integral enum experience.
