# Proposal: Enum types

Author(s): Mike S.

Last updated: 2026-11-30

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/50

## Status

Some initial experiments in syntax for `enum` types were implemented but dedicated translation paths
to target langauges' enum types did not work well because we had not at the time hashed out `static`
member semantics and translation and `enum` members are naturally represented as `static` members that
initialize to instances of the containing class tagged as members via metadata.

## Abstract

Temper needs enum types: a closed set of named values, each a singleton.

The sweet spot for us is object-oriented enums from which it's easy to get an ordinal.
An enum declaration describes a class with a private constructor, and each enum member is an instance of it.
Ordinals are assigned in declaration order and can't be overridden, and equality and ordering follow them.
Backends are free to translate enums to their host's number-oriented enums, as long as they can get from a number back to the object.

## Background

An earlier write-up, [Comparison of `enum` mechanisms across languages](mike/enum-comparison.md), surveys C, C++, C#, Java, Lua, OCaml, Perl, PHP, Python, Ruby, Rust, Scala, and TypeScript.
Its main split is orientation:

- **Object-oriented enums**, like Java's, Scala's, and PHP's, are classes with a fixed set of instances, which can have fields and methods.
  Java and Scala give each an ordinal (`.ordinal()`); PHP doesn't, and its enum values are never compared as `<` or `>` with each other.
- **Number-oriented enums**, like C's, C++'s, C#'s, and TypeScript's, are named integers.
  C# uses them for bit fields too, with `[Flags]`.
- **Some languages have neither.**
  Lua, Perl, and Ruby use groups of named constants, idiomatically strings rather than numbers.
  OCaml uses sum types, and Rust's enums are sum types too, which is what Temper's sealed interfaces already cover, though that would not prevent translating enum classes to sum types.
- **Python has both**, and Ben's notes there are a warning: an `IntEnum` member IS-A `int` as well as a member of its enum, which drags in multiple inheritance and metaclasses.
  Sharp edges abound if you try to get clever; what's commonly available across languages is the safe and practical zone.

The survey compares languages along six dimensions:

| Dimension | Question |
| --- | --- |
| Orientation | Do enum members resolve to objects or numbers? |
| Ordered | Do members work with `<`, in declaration order? |
| Integral | Do members correspond to integers in user code? |
| Bitmasky | Is there an easy way to <tt>\|</tt> members into a bit set? |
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

An enum declaration describes a class in the object-oriented model, and each enum member is an instance of that.

### Syntax proposal

Using the [Java `enum` documentation arithmetic *Operation* example](https://docs.oracle.com/javase/8/docs/technotes/guides/language/enums.html) but demonstrating fields on enums:

```ts
export enum Operation(
  public operatorText: String,
) {
  // An initial block of enum members.  These are all public.
  Plus("+"),
  Minus("-"),
  Times("*"),
  Divide("/"),
  ;

  // Class members follow the first `;` if any.
  public eval(x: Float64, y: Float64): Float64 {
    when (this) {
      Operation.Plus -> x + y;
      Operation.Minus -> x - y;
      Operation.Times -> x * y;
      Operation.Divide -> x / y;
      // No need for an `else` clause
    }
  }
}
```

That corresponds roughly to this Temper code, but the auto-generated constructor is `private`:

```ts
export @imu  // Enums are imu
class Operation(
  // Auto-inserted ordinal and name field
  public ordinal: Int32,
  public name: String,
  // Explicitly specified fields
  public operatorText: String,
) {
  // Members become statics that tagged as such with metadata.
  public static @enumMember Plus = new Operation(0, "Plus", "+");
  public static @enumMember Minus = new Operation(1, "Minus", "-");
  public static @enumMember Times = new Operation(2, "Times", "*");
  public static @enumMember Divide = new Operation(3, "Divide", "/");

  // The method is unchanged.
  public eval(x: Float64, y: Float64): Float64 {
    when (this) {
      Operation.Plus -> x + y;
      Operation.Minus -> x - y;
      Operation.Times -> x * y;
      Operation.Divide -> x / y;
      // No need for an `else` clause
    }
  }

  // Auto-created comparison operators
  @operation("_==_")
  public eq(that: Operation): Boolean { this.ordinal == that.ordinal }

  @operation("_<=>_")
  public cmp(that: Operation): Int32 { this.ordinal <=> that.ordinal }

  // If not specified
  public toString(): String { name }
}
```

### Ordinals

It's easy to get an ordinal from an enum member.

- The ordinal is not overridable.
  Many languages don't allow explicitly overriding the ordinal.
- Ordinals are zero-indexed: the first member declared has ordinal 0, the next 1, and so on, in declaration order.
- Comparison by ordinal works: members compare in declaration order.
- Temper code must see the same ordinals on every backend.
  If the ordinal is an `Int32`, rather than an opaque int-like type like `StringIndex`, Temper code can do arithmetic on it and use it as a list index, so its numeriv value must not vary by host the way `StringIndex` does.

### Equality and Comparison

Every enum declaration gets an equality (`@operation("_==_")`) operator
and a comparison operator (`@operation("_<=>_")`) that aren't overridable.
Equality and comparison are computed by comparing ordinals.

That also says what it means to use an enum in a `when`: each case compares with that equality.

### Bit fields

```ts
let myEnumBits: Int32 = MyEnum.foo | MyEnum.bar;
```

See open questions below.

### No generic enums

We ban parameterized enum classes.

```ts
enum Foo<T>(  // ERROR: enum type cannot declare type parameters.
  public x: T
) {
  A<String>("foo"),
  B<Int32>(42),
  ;
  // We could define A and B thus
  //     public static A: Foo<String> = new Foo<String>("foo");
  //     public static B: Foo<Int32> = new Foo<Int32>(42);
  // but that is not clearly easily translated.
}
```

Since the enum declaration is a class and each member is effectively a static member, you could imagine a generic enum class whose members choose specific type arguments for their supertype.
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

No breakage.  `enum` would become a builtin name like `class`.
TODO: Is this already done in Tempest?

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

### New builtin `enum`

The `enum` declaration ketword declares a type the same way `class` does.

But unlike a `class` an `enum` has a fixed number of instances; you
don't create `new` instances of an enum type.

This makes them great for representing unchanging groups (north,
south, east, west), state variable values (pending, shipped,
delivered), and exhaustively matched groups (sortedAscending,
sortedDescending).

Importantly, if a `when` expression's type is an enum type and its
cases list every member, then you do not need an `else ->` case.

(INCLUDE *Operations* example from above here, and its rough equivalence)

Note that you can use static member lookup syntax to get a member.

TODO: Continue with examples that continue on from that example to show:

- getting the ordinal value
- looking up an enum member by ordinal (TODO spec a way to do this)
- creating a bitfield of ordinals.
- comparing enum values via `<` and `==`

### Callout to `enum` from existing docs

TODO: From when to mention exhaustivity.

TODO: From static to recommend preferring enums to groups of similarly named statics.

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

A `when` that covers every member of an enum without an `else` translates as if it ended with `else -> panic();`.
Java already does this: `javac` gives each `switch` over an enum an implicit default that throws `IncompatibleClassChangeError` (`MatchException` from Java 21), because the enum class loaded at run time might not be the version the `switch` was compiled against.
The same can happen to a Temper library linked against a newer version of another library's enum, and it gives the hosts that insist on a default case, like C#'s `switch` expressions and C++'s `-Wreturn-type`, the default they want.
A backend can leave the panic out where the host already supplies one, as Java's does, or where the host checks exhaustiveness against the enum it actually runs with, as Rust's `match` does.

The tmpl translator can help: it can record that every case of a `when` is either the `else` case or a match against a member of the same enum, and which enum class they're matching against.


### Translating the `Operation` example

These sketches show how the [`Operation` example](#syntax-proposal) might translate to each existing backend.
Each element of the internal representation should be easy to find in the output:

| Internal representation | C++ | C# | Java | JavaScript | Lua | Python | Rust |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `class Operation` | `struct Operation`, with `enum class Operation::Ordinal` | `class Operation`, with `enum OperationOrdinal` | `enum Operation` | `class Operation` | `temper.type` | `class Operation(Enum)` | `enum Operation`, with `OperationStruct` |
| `ordinal` | `ordinal` (an `Ordinal`), `get_ordinal()` | `Ordinal` (an `OperationOrdinal`) | `ordinal()` | `ordinal` | `ordinal` | `ordinal` (the `value`) | `ordinal()` |
| `name` | `name`, `get_name()` | `Name` | `name()` | `name` | `name` | `name` | `name()` |
| `operatorText` | `operatorText`, `get_operatorText()` | `OperatorText` | `operatorText`, `getOperatorText()` | `operatorText` | `operatorText` | `operator_text` | `operator_text()` |
| `static @enumMember Plus` | `Operation::Plus()` | `Operation.Plus` | `Operation.Plus` | `Operation.Plus` | `Operation.Plus` | `Operation.Plus` | `Operation::Plus` |
| `eval` | `eval` | `Eval` | `eval` | `eval` | `eval` | `eval` | `eval` |
| `eq` (`_==_`) | pointer equality | reference equality | `==` | `===` | `==` | `is`, `==` | derived `PartialEq` |
| `cmp` (`_<=>_`) | `compare_to`, `<` and friends | `CompareTo`, `<` and friends | `compareTo` | `compareTo`, and `valueOf` for `<` | `compareTo` | `<` and friends | derived `Ord` |
| `toString` | `to_string()` | `ToString()` | `toString()` | `toString()` | `toString` | `__str__` | `Display` |
| list members, look up by ordinal | `values()`, `from_ordinal` | `Values`, `FromOrdinal` | `values()`, `fromOrdinal` | `values`, `fromOrdinal` | `values`, `fromOrdinal` | `list(Operation)`, `Operation(n)` | `VALUES`, `from_ordinal` |

The last row isn't in the internal representation above, but [Implementation](#implementation) calls for it, and it's how a host with number-oriented enums gets back to the object.

Since each ordinal has exactly one object, identity equality is the same as comparing ordinals, so most hosts need no `==` of their own.

Member names stay as written, `Plus` rather than `PLUS`, even where the host's convention is upper case.
The `name` that Temper code sees is `"Plus"`, and Java's `name()` and Python's `.name` come from the member's name in the host, so keeping it means the host's own name is the Temper one.

**Splitting.**
Where the host's enums are integers, as in C# and C++, the Temper enum becomes two declarations: a class of objects and an integer enum of ordinals.
The rule is that the Temper name goes to the class, because that's the type Temper signatures mention, and the integer enum is named for what it holds, the ordinal:

- C++ nests it, as `Operation::Ordinal`.
- C# can't nest a type with the same name as a member (`Ordinal`), so it's a sibling, `OperationOrdinal`.

So someone who knows the rule and wants a number to `switch` on or store reaches for `…Ordinal`; for anything else, it's the Temper name.

These are sketches, not the backends' output.
Module initialization, file layout, and documentation comments are simplified; real output would use each backend's usual machinery for statics, as in [`classes-static-properties`](https://github.com/temperlang/temper/tree/main/crates/temper-funtests/cases/classes/static-properties).
They assume the module is `arithmetic`.

#### C++

C++'s `enum class` holds the ordinals, and `Operation` stays a class of shared objects, as other Temper classes are.
`eval` switches on the ordinal, which `-Wswitch` checks covers every member.
The compiler can't rule out an `Ordinal` that isn't one of the four, so the end of `eval` is reachable as far as `-Wreturn-type` is concerned; that's where the implicit `else -> panic();` goes.

```cpp
// init.hpp
namespace arithmetic {

struct Operation : public std::enable_shared_from_this<Operation> {
  // The ordinals: `Operation::Ordinal::Plus` is 0, and so on.
  enum class Ordinal : int32_t { Plus, Minus, Times, Divide };

  // The members.
  static std::shared_ptr<Operation> const & Plus();
  static std::shared_ptr<Operation> const & Minus();
  static std::shared_ptr<Operation> const & Times();
  static std::shared_ptr<Operation> const & Divide();

  // All members, in ordinal order, and the member for an ordinal.
  static std::vector<std::shared_ptr<Operation>> const & values();
  static std::shared_ptr<Operation> const & from_ordinal(Ordinal ordinal);

  Ordinal const ordinal;
  temper::core::Str const name;
  temper::core::Str const operatorText;

  int32_t get_ordinal() const;
  temper::core::Str get_name() const;
  temper::core::Str get_operatorText() const;

  double eval(double x, double y) const;
  int32_t compare_to(Operation const & that) const;
  temper::core::Str to_string() const;

 private:
  Operation(Ordinal ordinal, temper::core::Str name, temper::core::Str operatorText);
};

bool operator<(Operation const & a, Operation const & b);
bool operator<=(Operation const & a, Operation const & b);
bool operator>(Operation const & a, Operation const & b);
bool operator>=(Operation const & a, Operation const & b);

}  // namespace arithmetic

// init.cpp
namespace arithmetic {

std::vector<std::shared_ptr<Operation>> const & Operation::values() {
  static std::vector<std::shared_ptr<Operation>> const members {
    std::shared_ptr<Operation>(new Operation(Ordinal::Plus, TEMPER_STR("Plus"), TEMPER_STR("+"))),
    std::shared_ptr<Operation>(new Operation(Ordinal::Minus, TEMPER_STR("Minus"), TEMPER_STR("-"))),
    std::shared_ptr<Operation>(new Operation(Ordinal::Times, TEMPER_STR("Times"), TEMPER_STR("*"))),
    std::shared_ptr<Operation>(new Operation(Ordinal::Divide, TEMPER_STR("Divide"), TEMPER_STR("/"))),
  };
  return members;
}

std::shared_ptr<Operation> const & Operation::from_ordinal(Ordinal ordinal) {
  return values().at(static_cast<size_t>(ordinal));
}

std::shared_ptr<Operation> const & Operation::Plus() { return from_ordinal(Ordinal::Plus); }
// … and likewise for Minus, Times, and Divide.

int32_t Operation::get_ordinal() const { return static_cast<int32_t>(ordinal); }

double Operation::eval(double x, double y) const {
  switch (ordinal) {
    case Ordinal::Plus: return x + y;
    case Ordinal::Minus: return x - y;
    case Ordinal::Times: return x * y;
    case Ordinal::Divide: return x / y;
  }
  std::abort();  // Every member is covered; this is for other values of `Ordinal`.
}

int32_t Operation::compare_to(Operation const & that) const {
  return get_ordinal() < that.get_ordinal() ? -1 : get_ordinal() > that.get_ordinal() ? 1 : 0;
}

bool operator<(Operation const & a, Operation const & b) { return a.compare_to(b) < 0; }
// … and likewise for <=, >, and >=.

temper::core::Str Operation::to_string() const { return name; }

}  // namespace arithmetic
```

Equality is pointer equality on the `shared_ptr`s; ordering is on the objects, `*a < *b`.

#### C\#

C#'s enums are integers, so `Operation` splits into a class and the sibling `OperationOrdinal` enum.
The class's `Ordinal` property has the enum type, so C# code can `switch` on it with the enum's names; `(int) op.Ordinal` is the number Temper code sees.

C# warns (CS8524) on a `switch` expression over an enum without a `_` case, even when it names every member, since any `int` can be cast to the enum.
Warnings are errors for generated code, and the implicit `else -> panic();` is the `_` case.

```csharp
// OperationOrdinal.cs
namespace Arithmetic;

public enum OperationOrdinal
{
    Plus,
    Minus,
    Times,
    Divide,
}

// Operation.cs
namespace Arithmetic;

public sealed class Operation : IComparable<Operation>
{
    public static readonly Operation Plus = new Operation(OperationOrdinal.Plus, "Plus", "+");
    public static readonly Operation Minus = new Operation(OperationOrdinal.Minus, "Minus", "-");
    public static readonly Operation Times = new Operation(OperationOrdinal.Times, "Times", "*");
    public static readonly Operation Divide = new Operation(OperationOrdinal.Divide, "Divide", "/");

    public static IReadOnlyList<Operation> Values { get; } = new[] { Plus, Minus, Times, Divide };

    public static Operation FromOrdinal(OperationOrdinal ordinal) => Values[(int) ordinal];

    private Operation(OperationOrdinal ordinal, string name, string operatorText)
    {
        Ordinal = ordinal;
        Name = name;
        OperatorText = operatorText;
    }

    public OperationOrdinal Ordinal { get; }

    public string Name { get; }

    public string OperatorText { get; }

    public double Eval(double x, double y) => Ordinal switch
    {
        OperationOrdinal.Plus => x + y,
        OperationOrdinal.Minus => x - y,
        OperationOrdinal.Times => x * y,
        OperationOrdinal.Divide => x / y,
        _ => throw new InvalidOperationException(),
    };

    public int CompareTo(Operation? that) =>
        that is null ? 1 : ((int) Ordinal).CompareTo((int) that.Ordinal);

    public static bool operator <(Operation a, Operation b) => a.CompareTo(b) < 0;
    public static bool operator <=(Operation a, Operation b) => a.CompareTo(b) <= 0;
    public static bool operator >(Operation a, Operation b) => a.CompareTo(b) > 0;
    public static bool operator >=(Operation a, Operation b) => a.CompareTo(b) >= 0;

    public override string ToString() => Name;
}
```

The class is `sealed` with a private constructor, so C# code can't make more members.
Equality is C#'s default reference equality.

#### Java

Java's enums are object-oriented, so this is nearly one to one, and Java supplies much of the generated code itself:
`ordinal()` and `name()` are the generated fields, `compareTo` is final and compares ordinals, `toString()` returns `name()`, and `==` is identity.
The constructor can't be called from outside, so Java code can't make more members.
A `switch` expression over an enum that names every member needs no `default`; `javac` adds the panic itself.

```java
package arithmetic;

import java.util.List;

public enum Operation {
    Plus("+"),
    Minus("-"),
    Times("*"),
    Divide("/");

    private static final List<Operation> VALUES = List.of(values());

    public final String operatorText;

    Operation(String operatorText) {
        this.operatorText = operatorText;
    }

    public static Operation fromOrdinal(int ordinal) {
        return VALUES.get(ordinal);
    }

    public String getOperatorText() {
        return this.operatorText;
    }

    public double eval(double x, double y) {
        return switch (this) {
            case Plus -> x + y;
            case Minus -> x - y;
            case Times -> x * y;
            case Divide -> x / y;
        };
    }
}
```

Java code also gets `EnumSet`, `EnumMap`, `values()`, and `valueOf(String)` for free.
`fromOrdinal` copies `values()` once, since `values()` returns a new array each call.

#### JavaScript

JavaScript has no enums, so `Operation` is a class like any other, with its members made once and frozen into `values`.
After that, the constructor refuses to make more.

`valueOf` returns the ordinal, so JavaScript's `<` and `>` compare in declaration order, the survey's "override numeric coercion" option.
Generated code calls `compareTo`; `valueOf` is for JavaScript users.
`switch (this)` with `case Operation.Plus:` works because members are compared by identity.
TypeScript doesn't know the four cases cover every `Operation`, and the implicit `else -> panic();` is the `default`.

```js
import { type } from "@temperlang/core";

/** @type {readonly Operation[]} */
let Operation$values;

export class Operation extends type() {
  /** @type {number} */
  #ordinal;
  /** @type {string} */
  #name;
  /** @type {string} */
  #operatorText;

  /** @returns {Operation} */
  static get Plus() { return Operation$values[0]; }
  /** @returns {Operation} */
  static get Minus() { return Operation$values[1]; }
  /** @returns {Operation} */
  static get Times() { return Operation$values[2]; }
  /** @returns {Operation} */
  static get Divide() { return Operation$values[3]; }

  /** @returns {readonly Operation[]} */
  static get values() { return Operation$values; }

  /**
   * @param {number} ordinal
   * @returns {Operation}
   */
  static fromOrdinal(ordinal) {
    const member = Operation$values[ordinal];
    if (member === undefined) { throw new RangeError(`${ordinal}`); }
    return member;
  }

  /**
   * Only this module makes members.
   * @param {number} ordinal
   * @param {string} name
   * @param {string} operatorText
   */
  constructor(ordinal, name, operatorText) {
    super();
    if (Operation$values !== undefined) { throw new TypeError("Operation is an enum"); }
    this.#ordinal = ordinal;
    this.#name = name;
    this.#operatorText = operatorText;
  }

  /** @returns {number} */
  get ordinal() { return this.#ordinal; }
  /** @returns {string} */
  get name() { return this.#name; }
  /** @returns {string} */
  get operatorText() { return this.#operatorText; }

  /**
   * @param {number} x
   * @param {number} y
   * @returns {number}
   */
  eval(x, y) {
    switch (this) {
      case Operation.Plus: return x + y;
      case Operation.Minus: return x - y;
      case Operation.Times: return x * y;
      case Operation.Divide: return x / y;
      default: throw new Error("unreachable");
    }
  }

  /**
   * @param {Operation} that
   * @returns {number}
   */
  compareTo(that) { return this.#ordinal - that.#ordinal; }

  /** @returns {number} */
  valueOf() { return this.#ordinal; }

  /** @returns {string} */
  toString() { return this.#name; }
}

Operation$values = Object.freeze([
  new Operation(0, "Plus", "+"),
  new Operation(1, "Minus", "-"),
  new Operation(2, "Times", "*"),
  new Operation(3, "Divide", "/"),
]);
```

A TypeScript-only backend could use a `const enum` of ordinals beside the class, as C# does; for JavaScript, the class is enough.

#### Lua

Lua has no enums, so `Operation` is a `temper.type` like any other class.
Ordinals are still zero-based, which means looking one up in Lua's one-based `values` adds one.

Lua libraries idiomatically select options by string, so `fromName` might be worth generating too.
That's a backend choice; Temper code doesn't see it.

```lua
local temper = require("temper-core")

---@class arithmetic.Operation
---@field ordinal integer
---@field name string
---@field operatorText string

---@class arithmetic.Operation.type: temper.Type
---@field Plus arithmetic.Operation
---@field Minus arithmetic.Operation
---@field Times arithmetic.Operation
---@field Divide arithmetic.Operation
---@field values arithmetic.Operation[]
local Operation = temper.type("arithmetic.Operation")

---@param this arithmetic.Operation
---@param ordinal integer
---@param name string
---@param operatorText string
function Operation.constructor(this, ordinal, name, operatorText)
  this.ordinal = ordinal
  this.name = name
  this.operatorText = operatorText
end

---@param ordinal integer
---@return arithmetic.Operation
function Operation.fromOrdinal(ordinal)
  return Operation.values[ordinal + 1]  -- Ordinals are zero-based; Lua lists aren't.
end

---@param this arithmetic.Operation
---@param x number
---@param y number
---@return number
function Operation.methods.eval(this, x, y)
  if this == Operation.Plus then
    return x + y
  elseif this == Operation.Minus then
    return x - y
  elseif this == Operation.Times then
    return x * y
  elseif this == Operation.Divide then
    return x / y
  else
    error("panic")
  end
end

---@param this arithmetic.Operation
---@param that arithmetic.Operation
---@return integer
function Operation.methods.compareTo(this, that)
  return this.ordinal - that.ordinal
end

---@param this arithmetic.Operation
---@return string
function Operation.methods.toString(this)
  return this.name
end

Operation.values = {
  Operation(0, "Plus", "+"),
  Operation(1, "Minus", "-"),
  Operation(2, "Times", "*"),
  Operation(3, "Divide", "/"),
}
Operation.Plus = Operation.values[1]
Operation.Minus = Operation.values[2]
Operation.Times = Operation.values[3]
Operation.Divide = Operation.values[4]
```

The final `else` of `eval` is the implicit `else -> panic();`.

Lua's `<` and `tostring` would need `__lt` and `__tostring` metamethods, but every Temper instance shares one metatable in the runtime today.
Giving enum members those would need the runtime to let a type add metamethods.
Nothing stops Lua code from calling `Operation(4, …)`, either; that's the case for every Temper class in Lua.

#### Python

Python's `enum.Enum` fits, as long as we stay away from `IntEnum`, per Ben's warning.
Each member's value is its ordinal, so `Operation(2)` is `Operation.Times`, Python's own lookup by value, and `list(Operation)` lists the members in order.
The tuple after each member's name is passed to `__new__`, which keeps the ordinal as the value and the fields as attributes.

Plain `Enum` doesn't support `<`, so `__lt__` and `functools.total_ordering` add it, by ordinal.
Equality is `Enum`'s, which is identity.
The `case _:` is the implicit `else -> panic();`; Python's `match` falls through silently otherwise, which would return `None` from `eval`.

```python
from enum import Enum as _Enum
from functools import total_ordering as _total_ordering

__all__ = ('Operation',)


@_total_ordering
class Operation(_Enum):
    Plus = (0, '+')
    Minus = (1, '-')
    Times = (2, '*')
    Divide = (3, '/')

    _value_: int
    operator_text: str

    def __new__(cls, ordinal: int, operator_text: str) -> 'Operation':
        member = object.__new__(cls)
        member._value_ = ordinal
        member.operator_text = operator_text
        return member

    @property
    def ordinal(self, /) -> int:
        return self._value_

    def eval(self, x: float, y: float, /) -> float:
        match self:
            case Operation.Plus:
                return x + y
            case Operation.Minus:
                return x - y
            case Operation.Times:
                return x * y
            case Operation.Divide:
                return x / y
            case _:
                raise BaseException('panic')

    def __lt__(self, other: object, /) -> bool:
        if not isinstance(other, Operation):
            return NotImplemented
        return self.ordinal < other.ordinal

    def __str__(self, /) -> str:
        return self.name
```

`Enum` already provides `name`, so it's the member's name as written.
Writing the ordinals out, rather than using `enum.auto()`, keeps them visible and makes reordering show up in diffs.

#### Rust

Rust's enums with unit variants fit the ordinals exactly: deriving `PartialEq`, `Eq`, `PartialOrd`, and `Ord` compares in declaration order, `match` is checked for exhaustiveness, and `self as i32` is the ordinal.
Fields can't go in the variants, since then they'd stop being unit variants, so they live in a table indexed by ordinal, `OperationStruct`, named as the Rust backend names a class's fields.
The table's initialized lazily, as the backend does for other statics, since a field's value can be any Temper expression.

Rust's enums are `Copy`, rather than the `Arc` handle other Temper classes get.
That's safe since enums are `@imu` and their identity is their ordinal.

```rust
use std::sync::{Arc, OnceLock};

#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub enum Operation {
    Plus,
    Minus,
    Times,
    Divide,
}

struct OperationStruct {
    name: Arc<String>,
    operator_text: Arc<String>,
}

static OPERATION__FIELDS: OnceLock<[OperationStruct; 4]> = OnceLock::new();

impl Operation {
    pub const VALUES: [Operation; 4] = [
        Operation::Plus,
        Operation::Minus,
        Operation::Times,
        Operation::Divide,
    ];

    pub fn from_ordinal(ordinal: i32) -> Option<Operation> {
        usize::try_from(ordinal)
            .ok()
            .and_then(|i| Operation::VALUES.get(i).copied())
    }

    pub fn ordinal(self) -> i32 {
        self as i32
    }

    fn fields(self) -> &'static OperationStruct {
        let fields = OPERATION__FIELDS.get_or_init(|| {
            let new = |name: &str, operator_text: &str| OperationStruct {
                name: Arc::new(name.to_string()),
                operator_text: Arc::new(operator_text.to_string()),
            };
            [
                new("Plus", "+"),
                new("Minus", "-"),
                new("Times", "*"),
                new("Divide", "/"),
            ]
        });
        &fields[self as usize]
    }

    pub fn name(self) -> Arc<String> {
        self.fields().name.clone()
    }

    pub fn operator_text(self) -> Arc<String> {
        self.fields().operator_text.clone()
    }

    pub fn eval(self, x: f64, y: f64) -> f64 {
        match self {
            Operation::Plus => x + y,
            Operation::Minus => x - y,
            Operation::Times => x * y,
            Operation::Divide => x / y,
        }
    }
}

impl std::fmt::Display for Operation {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str(&self.name())
    }
}
```

Generated code would also need the backend's `impl_any_value_trait!`, as other classes get, so an `Operation` can be an `AnyValue`.



## Open Issues

### Style concention for member names

What naming convention for members in a class.

Java uses SHOUTY\_CASE because Java encourages SHOUTY\_CASE for `public static final` constants and its `enum`s were designed to replace groups of similarly named constants.

Sum types typically use same convention for sub-types as super, so UpperCamel in Temper.

MVS: I used UpperCamel, e.g. *Plus*, in the *Operations* example, but now that I see it, I hate it.  Maybe *lowerCamel*.

### Looking up an ordinal that's out of range

This is about the generated lookup, `Operation.fromOrdinal(7)`, not about `when`, which panics as above.
An out-of-range ordinal there isn't a version mismatch; it's an `Int` from outside, such as a database column or a message, so it's input to validate rather than a bug.
Should the lookup fail (a bubble, handled with `orelse`), or return `Operation?`?
The translation sketches above use each host's natural behavior, which varies: Rust returns `None`, Lua returns `nil`, and the others throw.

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

### Names / toString by default in Temper

In some backends, the identifier text affects the name.  [Java's `Enum.name()`](https://docs.oracle.com/javase/8/docs/api/java/lang/Enum.html#name--) returns the member name "exactly as declared in its enum declaration" so having semantics for accessors like that by storing the Temper name either requires not adjusting member names to fit local naming style, or not connecting Temper's name to the local language fixed name.

Should Temper not expose a String version for enum members, so assign no semantics, or should we recomment that String accessor be exposed as something like `.temperName` instead of as the default name?

