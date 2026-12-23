# Proposal: Flat options

Author(s): Mike S.

Last updated: 2026-12-10

Status: Ready to implement

Discussion at https://github.com/temperlang/temper/issues/684

## Abstract

Temper needs to translate nullable types both to languages that represent a lack of a value with a singleton like `null`, and to languages that use option types.
The two agree, except when options nest.

This proposal sorts type formals into three kinds based on their upper bounds: those agnostic as to whether they bind to a nullable type, those that are nullable, and those that are not.
Static checks on type formals, and on how they're used, keep Temper code from needing nested options.

## Background

Optionality is important in programming languages.
It allows saying "I haven't computed this yet, but I might," or, for an input to a function, "I don't have this kind of input, make do without."
It also affects outputs: a function can say "normally I'd be able to give you something, but for the combination of inputs you gave me, or because of some externality, I don't have a result for you."

In Temper, an optional type has a question mark at the end, and the keyword `null` represents a lack of something.
`Foo?` admits all the values that `Foo` admits, and also the special value `null`, which can be differentiated from the other values: `someFoo != null`.
A temporary whose type is `String?` can be assigned a `String`, the result of an expression whose type is `String` or `String?`, or `null`.

The languages we need to translate to fall into two camps.

Some use `null` or a similar singleton to represent a lack.
JavaScript has `null`, and also `undefined`.  They have slightly more nuance, but it shouldn't matter since JavaScript libraries and programs tend not to be consistent about which they use.
Java has `null`, C has `NULL`, and Go has `nil`.
In all of these there's a singleton value, and you just don't use that if you actually have something usable.

The more functional languages have option types: OCaml's `'a option`, Rust's `Option<T>`, and Java's `Optional<T>`, bolted on rather late.
An option type is a discriminated union, typically with two variants.
`None` is like `null`: there's nothing there, and the `None` value holds nothing.
`Some` holds a value: a string option is either `None` or `Some` of a string.

Temper has some *optioning backends*, where a nullable type translates to an option type: Rust, C# (strangely), and eventually OCaml.
C# has `null`, but doesn't allow its use with type parameters that can bind to both value and reference types.
(Swift calls its nullable types option types, but that seems to be marketing.)

For many things, it's not hard to take code that uses one and switch to the other, but there is a semantic gap: nested options.
A `string option option` in OCaml, or an `Option<Option<String>>` in Rust, distinguishes `None`, where the outer option is `None`, from `Some(None)`, where there is something, but that something is `None`.
With a singleton, both are `null`.

Type parameters are the tricky part.
Without this proposal, any type parameter can bind to anything within its upper bounds, including nullable types.

```ts
let firstOrNull<T>(ls: List<T>): T? {
  if (ls.isEmpty) { null } else { ls[0] }
}

let ls: List<String?> = [null];
firstOrNull(ls); // Is this `None` or `Some(None)`?
```

Translated to Rust, `firstOrNull` returns an `Option<Option<String>>` here: `Some(None)`, which is distinguishable from the `None` for an empty list.
Translated to JavaScript, both are `null`.

For a type parameter `T`, an optioning backend needs to know:

- Is `T` an option type?  Do we need to pack an option when passing a value into a `T`, or unpack one when the return type is `T`?
- Could the type `T?` introduce a nested option type?
- Can a `T` be `null`?  We want to avoid asking `.is_some()` when the value's representation is not statically known to be an option.

### Goals

**Support optioning languages** by translating nullable types even where there's no `null` value, or where, as in C#, it can't be used with type parameters that bind to both value and reference types.

Provide **flexible container types** like `List<String>` and `List<String?>`, for bundling results and for intermediate computations.

Provide **consistent semantics for null checks**: `x == null`.  Specifically, avoid option nesting that would lead `Some(None)` to be spuriously recognized as distinct from `null`/`None`.

Clarify **which subtype-like relationships are translatable**.  Temper uses a number of type relationships related to subtyping.  What restrictions do we need to put on them, and which cause translation problems?

## Proposal

### Three kinds of type formals

Every type formal definition must fall into one of three cases:

1. **Agnostic**: the type formal has no `extends` clause or its `extends` clause is only agnostic type parameter references.
   It may bind to a nullable type or to a non-nullable type.
   On a backend like Rust, it might bind to a Rust option type or to a type that is not an option type.
   Temper's `List<String>` could be a Rust `Vec<String>`, but `List<String?>` would be a `Vec<Option<String>>`.
2. **Nullable**: the `extends` clause is non-empty, and all of its upper bounds are nullable.
   An upper bound is nullable when it is a question mark type, or when it's a reference to a type formal that is itself nullable by these rules.
3. **Non-nullable**: the `extends` clause is non-empty, and every upper bound is non-nullable.
   An upper bound is non-nullable when it's a reference to a type formal that is non-nullable by these rules, or when it is not a reference to a type formal and does not have a question mark.

(See documentation below for examples of these kinds)

This needs no new syntax.  The `extends` clauses are enough. Unlike before, the compiler no longer infers an *AnyValue* upper bound for a type formal without an explicit one, and it is illegal to mix nullable and non-nullable upper bounds.

Below, `T` names an agnostic type formal, `U` a non-nullable one, and `V` a nullable one.

- Values of an agnostic type could be `null`, so it does not make sense to call methods on them.
  What you can do with them is under *Agnostic type formals* below.
- `U?` is a distinct, usable type.
  You can call methods on values of type `U` based on its upper bounds.
- `V` translates to an option type on optioning backends, and it makes sense to ask whether a `V` is `null`.
  Inside an `if (myV != null)` context, `myV` narrows to `V`'s non-null part (see *A model of nullable type formals* below): it has the members of `V`'s upper bounds with nullity erased, so `myV.method()` works, because it's safe to unwrap the option on optioning backends, and it is still a `V`.
  In `firstNonNull` below, where `<T extends U?>`, a checked `T` is returned as a `U`.
  Proposed: a nullable type formal may have several upper bounds, as long as all are nullable; a narrowed value has the members of each.

### A model of nullable type formals

Temper's `?` flattens: `X??` is the same type as `X?`, where `Option<Option<X>>` is not `Option<X>`.
So every type is either a non-nullable `X` or `X?` for exactly one non-nullable `X`, and `X?` translates exactly to `Option<X>`.
An agnostic `T` is the one type whose form isn't known, which is why `T?` and `t == null` can't translate.

A nullable `<V extends Bar?>` is then a non-nullable `<N extends Bar>` under `?`: every use of `V` means `N?`.
That's exactly the Rust translation, `Option<V>` with `V: Bar`, under *Nullable type formals* below.
`N` is never written, and error messages speak of `V`.

Several rules follow from the model rather than needing their own:

- Narrowing: once `v != null`, `v` is an `N`, and since `N` is assignable to `N?`, which is `V`, it is still a `V`, so `if (a != null) { a } else { b }` is a `V`.
- Several bounds: `<V extends Foo? & Bar?>` is `<N extends Foo & Bar>`, so the intersection is only `N`'s bounds, as for a non-nullable `<U extends Foo & Bar>`, and never needs writing as a value's type.
- `V?` is `N??`, which is `N?`, which is `V`: harmless, though an error for now (see *Open Issues*).
- Binding `V` chooses `N`: `eitherOr<String?>` picks `N = String`, `eitherOr<String>` has no `N` with `N? = String`, and inference promoting `Foo` to `Foo?` is solving `N = Foo`.

A capital letter inside angle brackets, `<X>`, refers to a type parameter declaration.
A single capital letter name without the angle brackets, `X`, denotes a use of that declared type in the signature or body of the declaring type or function.

Since a type parameter can have a previously declared type parameter as an upper bound:

| Declaration | Kind of `W` | Because |
| ---- | ---- | ---- |
| `<W>` | agnostic | `W` has no upper bounds |
| `<W extends AnyValue>` | non-nullable | the upper bound is not nullable |
| `<W extends AnyValue?>` | nullable | the upper bound is nullable |
| `<V extends AnyValue?, W extends V>` | nullable | `W`'s upper bound is nullable |
| `<U extends AnyValue, W extends U>` | non-nullable | `W`'s upper bound is not nullable |
| `<T, W extends T>` | agnostic | `W`'s only upper bound is agnostic |

Proposed: for `<T, W extends T>`, when `T` binds to a nullable type, `W` must too, since generic code can't wrap a `W` where a `T` is wanted: `T = Foo?` with `W = Foo` is an error when written out, and inference promotes `W` to `Foo?`.

### Static checks on type formal definitions

There are two main ways a type formal definition could fail to fall into one of those cases.

The upper bounds could mix nullable and non-nullable types.
The error message for that just needs to say "pick a lane."

```ts
let f<T extends Foo & Bar?>(x: T): Void { ... } // ERROR: pick a lane
```

The type formal could have an upper bound that is a reference to a type formal that transitively refers back to the first: `T extends U` and `U extends T`.
It's not clear whether `T` is nullable until we know whether `U` is, and vice versa.
It may be difficult in practice to write that, since `U` is not in scope at `T extends U`, but weirder things have happened in compilers.
In general, cyclicity in `extends` clauses is something we want to reject early because other analyses might not terminate if we don't come down hard on it.

### Rules

With `T` agnostic, `U` non-nullable, and `V` nullable:

1. No asking if a `T` is `null`.
   Assuming erasure at some level, we can't translate that.
   If the actual binding is not a nullable type, the answer is always no, but we can't turn that into instructions.
2. `T?` is an illegal type, since it could lead to nested option types.
   Often it would not, but sometimes it does, and that's the thing we've got to avoid.
   This rules out `firstOrNull<T>` above; its `<T>` would have to be non-nullable.
3. A non-nullable type formal binds only to non-nullable types and to references to non-nullable type formals.
   Nullable types like `Foo?`, and references to agnostic (`T`) or nullable (`V`) type formals, are banned, since any of them could be `null`.
4. No asking if a `U` is `null`, but it's ok to ask if a `U?` is `null`.
   "Asking if it's `null`" covers every null check: `== null`, `!= null`, `?.`, `??`, and `is X?`.
5. `V?` is a semantic no-op: `V` already is nullable.
   It is an error for now (see *Open Issues*).
6. Passing an agnostic `T` as the type argument of a nullable type formal is illegal, since it's not clear when to insert option wrapping and unwrapping instructions.
   (The other way round is fine: a nullable `V` may bind an agnostic formal, as the bindings table shows.)
7. (Future, if variance returns: Temper's type parameters are invariant today, and `in`/`out` markers are errors.)
   Given a contravariant, non-nullable definition like `<in X extends AnyValue>`, binding `X` to a nullable type formal is illegal, since option types are covariant on their type parameter.

To make clear what's not prohibited by the rules:

- `U`, `U?`, and `V` can bind to an agnostic type formal.
- `U?` can bind to a nullable type formal.
  Written out, `U` there is an error ("use `U?`"); where inference picks the binding, it promotes `U` to `U?`.
- Any agnostic type formal reference can bind to another agnostic type formal.
- Any non-nullable type formal reference can bind to another non-nullable type formal.
- Any nullable type formal reference can bind to another nullable type formal.
- Any concrete type can bind to an agnostic type formal, e.g. `String` and `String?`.
- Any non-nullable concrete type can bind to a non-nullable type formal, e.g. `String`.
- Any nullable concrete type can bind to a nullable type formal, e.g. `String?`.

### Agnostic type formals

Consider `List<T>` translated to Rust.
`List` corresponds to Rust's vector type, and a vector can hold options or non-options.
That doesn't matter to our translations or connections of `List`'s methods; they can give you the thing at index three regardless of whether it's an option.
So `List`'s `<T>` is agnostic about whether what we're storing is an option on a backend that uses them.

```ts
let listOf2<T>(a: T, b: T): List<T> { [a, b] }
```

The optioning Rust backend doesn't need to care whether a `T` is an option.

```rust
fn list_of_2<T>(a: T, b: T) -> Vec<T> { vec![a, b] }
```

Proposed: what code may do with a value `t` of agnostic type `T`, keeping only what translates without knowing whether `T` is an option:

- Allowed: storing and returning it, and passing it where a `T` or another agnostic type formal is wanted, as above.
- Banned for now: `==` and `!=` between two `T`s, and string interpolation, `"${t}"`.
  They'd be sound, since options never nest, but Rust would need a trait bound on every type formal that compares or shows its values, and Temper has done without them so far.
  Allowing them later is compatible.
  Take a function instead: a `Comparator<T>` to compare, or a `Mapper<T, String>` to show.
- Banned: `t == null` and `t != null` (rule 1), and `?.` and `??` on `t`.
- Banned: `is` and `as`, since on Rust and C# a test of `Some(x)` has to look inside an option that generic code can't know is there.
- Banned: method calls, and using `t` as another type, such as `AnyValue?`, since converting to another nullable type needs to know whether to wrap.

Use `<T extends AnyValue>` or `<T extends AnyValue?>` to do more.

### Non-nullable type formals

`firstOrNull` works with a non-nullable type formal.
It uses `U?` as a distinct type for its return type.

```ts
let firstOrNull<U extends AnyValue>(ls: List<U>): U? {
  if (ls.isEmpty) { null } else { ls[0] }
}
```

Converting a `U` to a `U?` needs a wrapping instruction.

```rust
fn first_or_null<U: Clone>(ls: &Vec<U>) -> Option<U> {
  if ls.is_empty() { None } else { Some(ls[0].clone()) }
}
```

### Nullable type formals

A nullable type formal binds only to nullable types, so on a backend that uses options to represent nullable types, its representation is always an option.
Code can ask whether a value of its type is `null`, cast away nullity, and do all those things.

The use case is basically anywhere we want to check whether something is present, and maybe supply a default.
For example, our optional input scheme represents missing inputs as `null`, which lets us substitute the result of evaluating the input's default expression.

```ts
let eitherOr<V extends AnyValue?>(a: V, b: V): V {
  if (a != null) { a } else { b }
}
eitherOr<String?>(null, "${f()}");
eitherOr("${f()}", "${g()}");
```

On Rust, the type parameter binds to the un-optioned type.

```rust
fn either_or<V>(a: Option<V>, b: Option<V>) -> Option<V> {
  if a.is_some() { a } else { b }
}
either_or::<String>(None, Some(...));
either_or::<String>(Some(...), Some(...));
```

Where a non-nullable type would bind to a nullable type formal, inference promotes the binding to the nullable type, as for the second call above, and our implicit cast detection inserts the wrapping.
Written out, the non-nullable binding is an error whose message says to add `?`: `eitherOr<String>(...)` should be `eitherOr<String?>(...)`.

### Example: first non-null element

Here's an extension function with both a nullable and a non-nullable type formal.
It is not a method of `List`; `List`'s `<T>` is agnostic.

```ts
@extension("firstNonNull")
let firstNonNull<U extends AnyValue, T extends U?>(ls: List<T>): U {
  for (let el of ls) {
    if (el != null) {
      return el;
    }
  }
  panic()
}
```

`U` has an upper bound of `AnyValue`, so it's non-nullable, and we want a non-nullable return type.
A list with no non-null element is a bug here, so it panics; a function that wants to report that would return `U?` instead.
The list element type, `T`, has an upper bound of `U?`, clearly nullable.

It type checks under these rules.
Binding `List`'s agnostic `<T>` to a nullable `T` is fine.
We can ask whether elements are `null`, and once we know one isn't, safely cast away its nullity and return it as a `U`.

On a backend that uses option types, `T` is an `Option<U>`, and the check that the element is not `null` unpacks the option.

### Core and std types

Part of this is a breaking change.
We need to go over all of our existing std stubs and core template code and have them follow the new discipline as far as upper bounds.
For example, core's callback roles (RFC 667's `Mapper`, `Accumulator`, `Supplier`, and `EntryMapper`) bound their results by `AnyValue`, which now makes them non-nullable; `Listed`'s `map` and `reduce` bind them to agnostic type formals, so their bounds go, which also keeps `Mapper<T, String?>` legal.
The bounds that change are listed in the [distilled spec](claude-distilled-spec.md)'s `core-std-bounds`; the other roles (`Predicate`, `Comparator`, `Consumer`, and `EntryConsumer`) return no type formal and stay as they are.

Core already has the place for helpers with their own type formals.
An interface's methods can't be generic, since a method that implementations may override doesn't translate everywhere as a generic one (C++ has no virtual templates, and a Rust trait with one can't be used as `dyn`).
So core's generic helpers are instance extensions (`@extension`), functions called like methods:
`Listed`'s `map`, `filter`, `reduce`, `reduceFrom`, `reduceFromIndex`, `join`, and `sorted`, and `Map`'s `forEach`, `toListWith`, and `toListBuilderWith`.
Their type formals are all agnostic, as is right for them: none writes `T?` or checks for `null`, so none changes.

A helper returning `T?`, as `firstNonNull` above, joins them as an extension whose own formal is non-nullable.
None exists in core or std today, so no method moves.

#### Example: `getOr`

`Mapped`'s and `Listed`'s `getOr` need no change:

```temper
public getOr(key: K, fallback: V): V { this[key] orelse fallback }
```

The fallback must be a `V`, as declared, so `m.getOr(k, null)` is a type error on a `Map<String, Int>` ("null where an Int is wanted") and legal on a `Map<String, Int?>` or where `V` is a nullable formal.
On an agnostic `T`, a null fallback is the same error, never a `T?`.
Kotlin Temper instead gave such a call the join of `V` and the fallback's type (an `Int?` here); the case "getOr with a null fallback stays legal on Int? and V receivers" pins this compiler's rule.
Whether a join would be the better design is open (see *Open Issues*); a separate `getOrNull` isn't proposed either way.

### Subtype-like relationships

#### Plain old subtyping

If `X <: X?`, then a translation of `X` to a language with subtypes should preserve the relationship: the translation of `X` should be a subtype of the translation of `X?`.

That's trivially not the case on optioning backends: `String <: String?`, but `String </: Option<String>`.

#### Assignable to

A *String* is not an *Option\<String>*, but it is assignable to one if we insert a wrapping instruction.

Assignable-to is used in static checks and in type inference.
For inferring types, we can treat `X?` as like a supertype of `X`, using `<~:` to mean assignable-to/subtype-ish, though we need to insert unpacking instructions later.

```ts
let foo: Foo = f();
let temporary;
let fooOrNull: Foo?;
temporary = foo;
fooOrNull = temporary;
```

To solve the type of *temporary*, it helps to know that *Foo <~: temporary's type <~: Foo?*, which makes sense when *Foo <~: Foo?*.

This assignable-to but not subtype-of relationship is exactly where we need to insert boxing and unboxing instructions.
The above has two valid translations on an optioning backend:

```ts
// Translation 1: temporary is an Option
let foo: Foo = f();
let temporary/*: Option<Foo>*/;
let fooOrNull: Option<Foo>;
temporary = Option.some(foo);
fooOrNull = temporary;

// Translation 2: temporary is not an Option
let foo: Foo = f();
let temporary/*: Foo*/;
let fooOrNull: Option<Foo>;
temporary = foo;
fooOrNull = Option.some(temporary);
```

Most type solvers prefer lower bounds to upper bounds where both are available, so translation 2 is more likely.

#### Signature narrowing in overrides

Out of scope for this RFC: overrides keep today's rule that their signatures match exactly, nullability included, and bridges are a backend matter for later.
The analysis below is kept for that later work.

When a subtype overrides a method, can it widen input types and narrow output types?

```ts
interface I {
  public f(i: Int): String?;
}
class C extends I {
  public f(i: AnyValue?): String { "Hello" }
}
```

On Java, a non-optioning backend, that's fine, but we'd need to insert a bridge to widen Java `int`, a value type, to `@Nullable Object`, a reference type.

```java
interface I {
  @Nullable String f(int i);
}
class C implements I {
  @Override
  public @Nonnull String f(int i) {
    return f((Object) i);
  }
  public @Nonnull String f(@Nullable Object i) {
    ...
  }
}
```

On an optioning backend we run into the same subtype problem: an option is not a supertype of its type parameter.

```ts
interface I {
  f(i: Int): Option<String>;
}
class C extends I {
  public f(i: Option<AnyValue>): String { "Hello" }
}
```

Since *Int </: Option\<AnyValue>* and *String </: Option\<String>*, those signatures are not compatible between *I*'s declaration and its subtype *C*'s.
When a narrower return type like `SomeType` overrides a `SomeType?`, we can detect that using the same kind of signature adjustment checks we need for Java and C#.
Optioning backends that allow method overloading could bridge like the Java above, but how overloading works is very language specific and potentially creates other translation hazards.

The solution here is in TmpL, for an optioning backend to use public override to public bridges.

```patch
 interface I {
   f(i: Int): Option<String>;
 }
 class C extends I {
-  public f(i: Option<AnyValue>): String { "Hello" }
+  public f(i: Option<AnyValue>): Option<String> { Some(f$1(i)) }
+  private f$1(i: Option<AnyValue>): String { "Hello" }
 }
```

#### Signature specialization

```ts
interface I<T extends AnyValue?> {
  f(): T;
}
class C(public x: String?) extends I<String?> {
  // The output type works because
  // I's <T> is String? in this context.
  public f(): String? { x }
}
```

The bindings table under *Testing and examples* goes through each of the three kinds of type formals on the left, against five kinds of bindings on the right.
By including type parameters among the bindings, it also covers when one type parameter can have another as an upper bound.

### Interactions with other RFCs

- RFC 667 (fun interfaces): core's callback roles take agnostic type parameters, so `Mapper<T, R?>`-style bindings like `Mapper<Int, String?>` stay legal.
  `Void` still can't bind any of them, by RFC 667's own rule that a type argument is never `Void`.
- RFC 164 (declared errors): a type parameter after `throws` is bounded by `Error`, so it is non-nullable, and `T? throws E` is no nested option.

## Rationale

Nested options are the one place where translating between the two camps of languages has a semantic gap.
Ruling them out at type formal definitions, and where type formals are used, lets the `null` camp keep using its singleton and the option camp use options without either changing meaning.

The agnostic case exists so that containers like `List` don't need to care what they store.

An earlier sketch marked each type formal declaration as agnostic, non-nullable, or nullable with new syntax, and treated an unmarked `<W>` as non-nullable, inferring an implicit upper bound of *AnyValue*.
The `extends` clauses are sufficient to break type formals into the three kinds, so no new syntax is needed, and an empty `extends` clause is how to declare an agnostic one.

### `Void`, `Empty`, and `null`

Could Temper's *Void* type have *Unit* semantics while preserving the semantics and translatability of `x == null` where `x` could be `null`?

`null` and `void` are both singleton values.
*Unit* semantics allow zero-value-returning functions to have a result: a special, stateless, singleton "unit" value that is the output of any function called for its side effect.
That's important in generic programming; when every function has exactly one result, it's easier to use functions with higher-order functions.

In Java, `void` cannot bind to a type parameter, but the pseudo-reference-type `java.lang.Void` can.
Using a void-returning function-like type, e.g. *Runnable*, where a unary function like *Supplier\<Void>* is expected requires adapting it.

```java
Runnable r = () -> {};
Supplier<Void> s = () -> { r.run(); return null; };
```

Short answer: no, because many dynamic languages conflate the concepts of null and void.

- Python3 uses `None` for both.
- JavaScript uses `undefined` for `void`, and assigning distinct semantics to `null` and `undefined` makes for brittle library APIs.
- Lisps often treat the empty list, `nil`, as both.

If *Void* had *Unit* semantics, then `Void?` would be a mentionable type, and at runtime we'd need to distinguish the translation of `void` from the translation of `null`.
This Temper code would not preserve its semantics:

```ts
let f<T extends AnyValue>(x: T?, y: T?): Int {
  var n = 0;
  if (x != null) { n++ }
  if (y != null) { n++ }
  n
}
f(void, null) == 1
```

It would translate to Python3 as:

```py
def f[T](x: T | None, y: T | None) -> int:
    n = 0
    if (x is not None): n += 1
    if (y is not None): n += 1
    return n

f(None, None) == 1
```

So *Void* may not bind to type parameters.
Temper instead has a singleton *Empty* type, whose value, from `empty()`, is distinct from `null`.
*Empty* is like *Unit*, and translates to it on typed functional language backends.
A function that would be effectively *Void* can return *Empty* instead, so its return type can bind to a type parameter.
*Empty* is non-nullable, so `f(empty(), null) == 1` above, and `Empty?` is a flat option like any other.

## Compatibility

This will break existing code that writes `T?` for a `T` with no upper bounds, or that compares a value of such a type to `null`.

Std stubs and core template code need to follow the new discipline (see *Core and std types* above); no method needs to move into an extension function.

## Implementation

- `TypeFormal` upper bounds need to be able to be nullable, e.g. `AnyValue?`, and need to be `Type2`s, since a bound can be a reference to another type formal.
- Stop inferring an *AnyValue* upper bound for type formals without an explicit one.
- Classify each type formal definition as agnostic, nullable, or non-nullable, rejecting mixed bounds and cyclic `extends` clauses.
- Check type phrases like `T?`, `null` checks, casts that remove nullity, and type bindings against the classification.
- Go over std stubs and core templates, adjusting bounds.
  Most upper bounds for things like Listed/Mapped/PromiseBuilder/Promise/Generator are agnostic.
  Methods that filter nulls, or return null on not-found, would need to become extension functions; none exists in core or std today.

### Implementation notes

Done on the temper repo's `flat-options` branch, against the [distilled specification](claude-distilled-spec.md).

- **Frontend:** `typing/kinds.rs` holds the kinds' checks, and `typing/generic_calls.rs` the bindings: bounds that are formals settle in dependency order (`bound_order`), every bound is unified and checked, and inferred promotion reaches only the top level. A nullable formal is a hidden non-nullable formal used as `N?`, so narrowing, several bounds, and bindings follow from types. A `null` passed for a defaulted parameter is skipped in inference. No method moved to an extension function. `@connected` members' Temper bodies, which backends replace with their own, are exempt from `bounded-values`' `==` rule, as `Mapped.get`'s `key == entry.key`.
- **Lowering to TmpL:** a null check on a value whose type is a formal's, a `U`'s or a narrowed `V`'s, lowers to its one outcome, `true` or `false`, after the value where reading it may do more than read, and an `if` on such a check lowers to its taken branch alone; so do `?.` and `??` on such values. So no backend has to spell a null check on a value its host can't compare to `null` (C#'s unconstrained `U`). A check on a literal does the same. Other null checks lower to `isNull`, even on a non-nullable type such as `String`, since hosts may pass null there. A backend whose host writes a type as a value type folds checks on it itself, by the shared TmpL pass `null_checks::fold_where`, which also reduces the `if`, `while`, `&&`, and `||` they decide: C++ for `Int`, `Int64`, `Float64`, `Boolean`, `String` (`core::Str`), and string indices; C# for those but `String`, plus `Date` (`DateTime`); Java where the expression itself is a primitive, string indices included, so not a list's item, a generic call's result, or a callback's parameter that its interface boxes, as `Comparator<Integer>`'s, all of them `Integer`s that hosts may pass as null (the predicate sees the node, not just its type); and Rust, whose hosts can't pass null for a non-nullable type at all, for every type (`null_checks::fold_all`, one left-to-right post-order pass that narrows a `let` of a folded value as it goes). The reducer also drops statements after a `while (true)` with no `break`, and turns `a || true` and `a && false` into `a`'s effects and the constant, so Rust's output builds without rustc or clippy warnings. A parameter that such folds leave unread, or that nothing reads, is named with a leading `_` in Rust, so its crate builds without warnings.
- **Lowering defaulted arguments:** a nullable argument for a defaulted parameter that isn't nullable, as core's `radix`, lowers by the shared TmpL pass `defaults::lower` to a choice between the call without the argument and the call with its non-null value, the receiver and arguments evaluated once, in order; a call that's a statement becomes an `if` statement, as Java and C# write no conditional expression as a statement. A call with *k* such arguments has 2^*k* copies; core has at most three, `splice`'s. Each backend lowers only the connected members its host writes in a way that can't take null there (its `connected::NON_NULL_DEFAULTS`, as Java's `int` radix for `Int.toString`); others, whose host function takes null for "not given" (Python's `None`, Lua's `temper.null`, C#'s nullable list parameters and C++'s `splice`, Rust's `Option`), get the call as it is, with one copy. A user-written function's defaulted parameter always lowers, as does a call of a function value. An argument already known not to be null (a literal, or one upcast or made nullable from a non-null value) needs no choice.
- **TmpL:** type parameters keep all their bounds, `AnyValue` and other type parameters included. A nullable formal arrives as `<N extends Bar>` used as `N?`. The validator's T5 allows `T?` only on a non-nullable type parameter, so no backend sees a nested option.
- **Rust:** a nullable formal is `Option<N>`, and bounds that are formals carry their traits through.
- **C#:** no nullable form fits every type parameter, so the runtime's `Optional<T>` stands in where C#'s own `X?` can't: a top-level `T?` of a type parameter not bounded by a class or interface, and any `X?` inside a type argument, generic or not (`List<Int?>` is `IReadOnlyList<Optional<int>>`). A function type's own parameters and results count as top-level, and so do a `@fun` interface's own `X?`s inside a type argument, while those from its type parameters are `Optional<X>`. Where the two views meet, function values are wrapped layer by layer, and lists never convert. `Optional<T>`'s host API takes [DotNext](https://dotnet.github.io/dotNext/features/core/optional.html)'s names without depending on it. Tom's [comparison](claude-csharp-nested-optionals.md) (option 3) has the reasoning, and the temper repo's `docs/backends/README.md` the details. In C#'s public API, then, a nullable formal's values and a `U?` are `Optional<N>` and `Optional<U>` (as `Optional<V> EitherOr<V>(Optional<V> a, Optional<V> b)`), unless the formal is bounded by a class or interface, where they're C#'s own `N?` and `U?`.
- **C++:** a nullable is the runtime's `NullableParam<T>`.
- **JavaScript:** a nullable formal's `V` is JSDoc's `V | null` under `@template V`, so a `null` argument where a call or `new` binds `V` is cast to its type, as `new Cell(/** @type {string | null} */ (null))`, since tsc would bind `V` to `null`; host code does the same.
- **Python and Lua:** a `TypeVar` or `---@generic` takes one bound, so values are cast to a formal's other bounds where they're used as them.
- **Not done:** a declared type binding a formal (out of scope), and an editor quick fix that applies an error's fix.

## Testing and examples

See in documentation the nutshell example.

----

Cyclic extends.

```ts inert
let f<
  A extends A,  // ERROR: cyclic extend
  B extends B?, // ERROR: cycle with `?` so type is not exactly the same
  C extends D,  // ERROR: indirect cycle
  D extends C,  // ERROR: other half of that indirect cycle
>(): Void {}
```

----

Functional tests

```ts
let firstOrNull<U extends AnyValue>(ls: List<U>): U? {
  if (ls.isEmpty) { null } else { ls[0] }
}

let firstNonNull<U extends AnyValue, T extends U?>(ls: List<T>): U {
  for (let el of ls) {
    if (el != null) {
      return el;
    }
  }
  panic()
}

console.log("firstNonNull: ${firstNonNull([null, null, "foo", "bar"])}"); //!logs "firstNonNull: foo"
console.log("firstOrNull([]): ${firstOrNull<String>([])}"); //!logs "firstOrNull([]): null"
console.log("firstOrNull(['foo']): ${firstOrNull(["foo"])}"); //!logs "firstOrNull(['foo']): foo"
```


### Bindings

Each row is a type formal declaration on the left, like `I`'s `<T>` in `interface I<T> { f(): T; }`, and a binding for it on the right, like `Foo` in `class C extends I<Foo>`.

On the left, `<T>` is agnostic, `<U extends Bar>` is non-nullable, and `<V extends Bar?>` is nullable.

On the right:

- `Foo`: a non-nullable type.
- `Foo?`: a nullable type.
- `W`: a reference to a type parameter declared in the same or a narrower scope than the left parameter, like `class C<W> extends I<W>`.
  `<W>` is agnostic, `<W extends Foo>` non-nullable, and `<W extends Foo?>` nullable.

| Declared | Bound to | Verdict | On an optioning backend |
| ---- | ---- | ---- | ---- |
| `<T>` | `Foo` | OK | `I<Foo>` |
| `<T>` | `Foo?` | OK | `I<Option<Foo>>` |
| `<T>` | `W` from `<W>` | OK | `I<W>` |
| `<T>` | `W` from `<W extends Foo>` | OK | `I<W>` |
| `<T>` | `W` from `<W extends Foo?>` | OK | `I<Option<W>>`; the option shows up in the extends clause |
| `<U extends Bar>` | `Foo` | OK | `I<Foo>` |
| `<U extends Bar>` | `Foo?` | Banned | |
| `<U extends Bar>` | `W` from `<W>` | Banned | |
| `<U extends Bar>` | `W` from `<W extends Foo>` | OK | `I<W>` |
| `<U extends Bar>` | `W` from `<W extends Foo?>` | Banned | |
| `<V extends Bar?>` | `Foo` | Written out, an error: use `Foo?`; inferred, promoted to `Foo?` | `I<Foo>`, once promoted |
| `<V extends Bar?>` | `Foo?` | OK | `I<Foo>`, with `f(): Option<Foo>` |
| `<V extends Bar?>` | `W` from `<W>` | Banned | `f(): Option<W>` could nest |
| `<V extends Bar?>` | `W` from `<W extends Foo>` | Written out, an error: use `W?`; inferred, promoted to `W?` | `I<W>`, with `f(): Option<W>` |
| `<V extends Bar?>` | `W` from `<W extends Foo?>` | OK | `I<W>`, with `f(): Option<W>` |

For example, here's an agnostic `<T>` bound to a nullable `W`, and its translation.

```ts
interface I<T> {
  f(): T;
}
class C<W extends Foo?> extends I<W> {
  f(): W {...}
}

//----

interface I<T> {
  f(): T
}
class C<W extends Foo> extends I<Option<W>> {
  f(): Option<W> {...}
}
```

And a nullable `<V>` bound to `Foo?`, where `V` translates without the option.

```ts
interface I<V extends Bar?> {
  f(): V;
}
class C extends I<Foo?> {
  f(): Foo? {...}
}

//----

interface I<V extends Bar> {
  f(): Option<V>
}
class C extends I<Foo> { // No option here
  f(): Option<Foo> {...}
}
```

A nullable `<V>` bound to an agnostic `W` is banned because the translation can't say whether `f`'s output is a nested option.

```ts
interface I<V extends Bar?> {
  f(): V;
}
class C<W> extends I<W> {
  f(): W {...}
}

//----

interface I<V extends Bar> {
  f(): Option<V>
}
class C<W> extends I<W> {
  f(): Option<COULD_NEST> {...}
}
```

## Documentation

The reference documentation for type formals needs to explain the three kinds, with the background on nested options above, and explain how to fix "pick a lane" errors and uses of an agnostic type formal that need a nullable or non-nullable one.

### New documentation section: type-parameter-kinds

This is referenced from the documentation for `class`, `interface`, `let` and `fn` since all of those allow declaring type parameters, or if there's an existing type formal topic, from there.

----

Temper has generic type parameters similar to many programming languages `<T extends Foo>` specifies an unknown type that can be any subtype of *Foo*.

But Temper places some restrictions on type parameters; each has to be one of three kinds:

1. Agnostic: it has no upper bounds, or all its upper bounds are references to agnostic type parameters
2. Nullable: all its upper bounds are nullable
3. Non-Nullable: all its upper bounds are not nullable

The reason for these restrictions is to allow translating nullable types with consistent semantics; some target languages use `null`-accepting references and some use "Option" types.

Consider a type parameter with mixed upper bounds.

```ts
interface Foo {}

interface Bar {}

class C extends Foo & Bar {}

let f<T extends Foo & Bar?>(x: T): Void {}
```

Translating to Java, which allows nullable references, *C* extends *Foo* and it extends *Bar*, so that seems like it should translate just fine.
**The problem**: On OCaml, *Foo* might translate to type `foo` and *Bar?* to `bar option`; because of that `option` affix, those are not both super-types of any common sub-type.

The kind of type parameter constrains how you can use it
Here are the restrictions in a nutshell:

```ts inert
let f<

// Examples of the kinds
  A,                       // Agnostic
  N extends AnyValue?,     // Nullable because extends a `?` type
  NN extends StringIndex,  // Non-Nullable, extends but not nullable.

// When a type parameter has an upper bound that is a type parameter reference, it's the same kind
// (as long as you're not mixing bounds).

  A2 extends A,            // Agnostic because, although it has an upper-bound, that is agnostic.
  N2 extends N,            // Nullable because N is a nullable upper-bound
  NN2 extends NN,          // Non-Nullable because NN is a non-nullable upper-bound

// NN? is a nullable upper-bound even though NN is not, so N3 is nullable.

  N3 extends NN?,

>(): Void {

  // And whether something is nullable restricts how you can use it.

  let a1: A = ...;    // OK
  let a2: A? = ...;   // ERROR: Using `?` with an agnostic bound is not ok.

  // ERROR: Doesn't make sense to ask if an agnostic type is null.
  // We can't always translate this check.
  if (a1 != null) { ... }


  let n1: N = ...;    // OK
  let n2: N? = ...;   // ERROR: Already nullable.

  // OK: We can translate a null-check for a nullable type even without knowing the exact type.
  if (n1 != null) { ... }


  let nn1: NN = ...;  // OK
  let nn2: NN? = ...; // OK

  // Also OK.
  if (nn2 != null) { ... }
  // ERROR: No, don't ask if a value of a non-null type is null.
  if (nn1 != null) { ... }
}
```

### Optional arguments

The section on optional inputs should have an explicit caveat about `null` and type parameter kinds.
The sections on null coalescing (`?.` and `??`) do not need explicit caveats since they are obviously null-related.

----

> [!CAUTION]
>
> Because optional arguments pass `null` under the hood, they can interact badly with [restrictions on generic type parameters].
> A parameter with a default has a nullable type underneath, so one of type `T` is a `T?`.
> If `T` binds `String?`, then `f<String?>("a", null)` and `f<String?>("a")` both pass `null` on JavaScript, Python, or Java, and both give `["a", "a"]`,
> while in Rust they pass `Some(None)` and `None`, giving `["a", null]` and `["a", "a"]`.
> No typing inside `f` can fix that, since the difference is in what the caller passed.
>
> ```ts inert
> let f<T>(x: T, y: T = x): List<T> { [x, y] }
> // ERROR: A parameter of type T can't have a default, as T may be nullable; declare <T extends AnyValue> or <T extends AnyValue?>
> ```
>
> It is often possible to rephrase an agnostic type parameter to have an explicit upper bound.
>
> ```ts
> let f<T extends AnyValue?>(x: T, y: T = x): List<T> { [x, y] }
> // OK
> ```


## Effect on Backends

Backends whose target languages use a `null`-like singleton should not need changes.

Tom did a [census](./tom/claude-initial-thoughts.md#impact-census) on how this affects existing libraries translated to optioning backends.

Backends that use option types can rely on there being no nested options.
A nullable type formal's representation is always an option, and it binds to the un-optioned type; an agnostic one's is whatever it binds to.
Where a value is assigned across an assignable-to but not subtype-of relationship, the backend inserts wrapping or unwrapping instructions.

C# drew heavily from Java so it has Java-style reference types, and it also value types. Unlike Java, C#'s value types are an open category and
it does not use auto-boxing the way Java does.  This leads to C# generics that often work only with one of reference/value types, and these
restrictions help Temper only produce TmpL that translates well to C# generics workarounds.
See also [Tom's writeup](./tom/claude-csharp-nested-nullables.md).
[.NEXT's *Optional* type](https://dotnet.github.io/dotNext/features/core/optional.html) is where that backend should move when version support allows.

Rust, OCaml, F#, and other FP-style languages tend to use option types instead of nullable reference/pointer types.  Backends for these languages will need to plan for fewer corner cases with these constraints.

## Open Issues

### `getOr` with a null fallback

Should `m.getOr(k, null)` on a `Map<String, Int>` be an `Int?` (the join, as Kotlin Temper had it) rather than an error? The join is convenient and stays flat except for an agnostic `V`, where it would make a `T?`; the error keeps `getOr`'s declared signature the whole story.

### `V?` where `V` is nullable

Decision: error for now.

----

Should `V?` for a nullable `V` be an error, a warning, or allowed since it means the same as `V`?

### Signature narrowing

Out of scope; see *Signature narrowing in overrides* above.
