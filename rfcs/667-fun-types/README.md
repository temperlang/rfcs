# Proposal: functional interfaces vs. arrow types

Author(s): Mike S., Tom (with much Claude)

Last updated: 2026-12-08

Status: Proposed; implemented in
[temper#709](https://github.com/temperlang/temper/pull/709)

Discussion at https://github.com/temperlang/temper/issues/667

## Abstract

Functional interface types avoid translating ad hoc function types, and
they communicate intent: `Predicate<String>` says more than
`Fn (String): Boolean`. They can also carry metadata, such as
[`forbids` clauses](../659-memory-management/README.md), so arrow types
needn't.

But backends for targets without arrow types already translate function
types. Are ad hoc function types a problem in Temper, or for target
languages we have yet to meet? Should we keep arrow types, perhaps
capitalized as `Fn` to match UpperCamel type names, or remove written
function types from the language?

**Decision proposed here:** remove them. A `@fun` interface, a named
interface with one `apply` method, is the only function type.
Declared functions keep signatures, which are never written as types;
a function value takes its `@fun` interface from where it stands, and
converting between interfaces is explicit. The
[Specification](#specification) gives the rules, F1 to F10, each with a
name.


## Background

### Nominal and ad hoc types

Temper is mostly nominally typed: a type has a name, maybe with type
parameters and refinements, and two types are the same if those match.
A name's declaration lives somewhere.

Structural types don't depend on names. A tuple type is the same as any
tuple type of the same size and element types, and no library declares
it. Structural types are the most common *ad hoc types*: the compiler
makes them as needed, and no one declares them. Arrow types are
structural: two are the same if their input and output types are, and
their type formals are compatible.

Ad hoc types are awkward to translate to a language with only nominal
types, since we must put a name somewhere. If library A depends on
library B, and library C off to the side uses the same type, where is
it declared? We risk conflicting or missing declarations. Each
translation unit, roughly a library, should be one complete bundle that
needs no other translated alongside it. So every type name should be
declared somewhere, or implied by a declaration it can live beside.

### What we've learned so far

Translating arrow types hasn't been a huge burden in practice. The Java
backend translates them to SAM (single abstract method) types, which a
lambda's signature and body fill in, and that has worked well, though
there may be corner cases we haven't met. Still, fewer ad hoc types and
more explicitness, which fits how programmers think, would be welcome.

A functional interface type has a name: a fun interface `Predicate<T>`
takes a `T` and returns a `Boolean`, and can be the input type of many
filtering and testing operations; core names a suite of them for
everyday use (F3 `core-role-names`). Since it *is* an interface, our
machinery for attaching metadata to signatures keeps working. It fits
the SAM model, and other hosts that want nominal function-like values,
and in Java it lets us remove a good deal of code.

Named types also avoid wrapping. A Java backend translating structural
function types needs a SAM interface for each shape the JDK has none
for. Declared in each library's own package, with a name built from
its types, it differs from library to library, so a function passed
from one library to another is wrapped in the other's interface, though
Temper sees one type. A named interface is the same Java type in every
library, and its constraints (F1 `only-fun-interfaces`, F4
`strictly-nominal`) still let hosts with structural function types
write it as one. (Kotlin itself shares one family, `Function0` to
`Function22`, in its standard library: the generic family under
[Rationale](#rationale)'s alternatives.)

*Historical note:* Kotlin Temper's Java backend worked this way, with
names such as `Int32PairInt32` and `StringStringStringProcedure`.

### How much code it touches

Temper `main`, core, std, and six showcase libraries
([study](tom/claude-fun-types-study.md)) had 38 `fn` types in 22 shapes,
covered by about 13 names, 8 of them core's; about 420 block lambdas,
already target-typed; 2 forwarding sites, both into core; and 1 untyped
`let` of a literal (a Kotlin stage test).

## Proposal

### Something has to give

We can't use functional interface types everywhere. If every
declaration had a type, and every function type were a functional
interface, then declaring a function only ever called by name would
mean giving it an interface type, an undue burden.

So we relax one of two assumptions:

1. every declaration has a type, and that type can be translated; or
2. every type is nominal, not ad hoc.

We give up the first. A declaration has a type, or a signature: an
arrow type that isn't a real type, and that backends needn't translate.
The compiler's side is studied in
[fun types inside the compiler](tom/claude-internal-fun-types.md),
whose internal signature type is this pseudo-type.

### Boxing: where pseudo-types become types

A named function needs a real type when it's used as a value rather
than called: aliased, or in an expression that doesn't end in a call.
The frontend often aliases expressions with temporaries, even
references to functions it then calls at once; that's a useful
abstraction, but each is another thing that might need a type.

There the typer checks conversion from the pseudo-type to a functional
interface type, with the tricks we already use where an expression
doesn't fully determine its type, as for an empty list or `null`. Those
places often match where languages wrap a function in an object, by
casting, wrapping, or boxing, so it's good to know where they are, and
to make sure the types backends must translate there are never ad hoc.

Places to watch:

- **Statics.** A static function is a named declaration, but getting
  the static and calling it isn't just a name reference, so a
  pseudo-type shows up there too. Used only in immediate calls, it
  shouldn't need a functional interface type.
- **Exports.** Exported named functions have signatures, not functional
  interface types. Keeping it that way lets us put off conveniences for
  converting between signatures and ready-made functional interfaces.

### Generic functions as values

Many arrow type schemes are less flexible than function typing:
Kotlin's arrow types, which end in JVM types, have no type formals. So
a generic function used as a value may need its type parameters chosen
before it's boxed. If its pseudo-type is `<T>(T) => Int` and a
`(String) => Int` is expected, boxing specializes it rather than making
a generic function value. That's much more translatable, and less
controversial, than arrow types that carry their own type parameters.

### Where the specification lands

The specification below follows this proposal: declarations keep
untranslated signatures (F1 `only-fun-interfaces`), and real types
appear only for function values, the boxing above, which is F5
`target-typed-values` and F7 `explicit-conversion`, visible in tmpl,
with generic functions specialized (F5 `target-typed-values`) and
tested on every backend.

## Specification

Each rule has a number, for reading order, and a name, which stays put
when rules are added or reordered: cite rules by name, as F5
`target-typed-values`. Tests are settle cases in
`crates/temper-frontend/tests/settle/` (`types.cases` unless named),
parse cases in `crates/temper-syntax/tests/`, testkit programs in
`crates/temper-be-testkit/programs/`, and Rust tests by crate and
function.

The examples use these declarations. Comments give what the
interpreter logs, or, after a line that's an error, its message:

```temper
@fun interface Pred(x: Int): Boolean; // the short form
@fun interface Check {                // the long form
  apply(y: Int): Boolean;
}
let isPos(x: Int): Boolean { x > 0 } // a signature, not a type
let p: Pred = isPos;
```

### Declaring

- **F1. A `@fun` interface is the only function type**
  (`only-fun-interfaces`). It has a short form, `@fun interface
  Pred(x: Int): Boolean;`, and a long one, with one `apply` method;
  `export` goes before or after `@fun`. A bare `fn (Int): Boolean`
  where a type goes, a result's or a bound's too, is an error ("isn't a
  type; use a @fun interface"). Declared functions and methods keep
  signatures, which source code never writes as types. A `@fun`
  interface is an interface, not a class, with one member, an abstract
  `apply` (no body), and no other (so no `@json`); type parameters go
  on the interface, not `apply`, which needn't use them all or in order
  (`Tagged<T>(x: Int): Int`, `Flip<A, B>(b: B): A`); `apply` has no
  optional parameters and may `throws Bubble`. It extends nothing, and
  nothing extends it. Its values are `AnyValue`s, as every value is,
  but no `is` or `as`, nor a `when`'s `is`, names it, so none gets one
  back from an `AnyValue`, not even from `Pred?` (use `!= null`). Its
  signature never reaches the interface itself, directly, through other
  `@fun` interfaces, or through type arguments (`List<Rec>`); through a
  class is fine. Each breach is an error.

  ```temper
  let all(f: fn (Int): Boolean): Void {}
  // `fn (Int): Boolean` isn't a type; use a @fun interface
  let b = p is Pred;
  // @fun interfaces cannot be targeted with is or as runtime type checks, because backends may make them plain function types: <[Pred]> from Pred
  ```

  *Tests:* "bare function types are errors", "named @fun interfaces are
  nominal", "@fun interfaces keep Kotlin Temper's rules for them", "only
  an interface may be @fun", "nothing extends a @fun interface", "@fun
  interfaces as the function types they stand for, as Kotlin Temper
  reports them", "apply has no optional parameters", "a @fun
  interface's signature never reaches itself", "no as from Pred? to
  Pred"; temper-frontend `fun_interface_export_either_order`; testkit
  `functions` (`AnyValue`s; type parameters out of order, unused, and
  bounded).
- **F2. A `@fun` value's only member is `apply`** (`only-apply`). `p(x)`
  calls it, and `p.apply(x)` means exactly `p(x)`. Anything else,
  `p.toString()`, `p == q`, or `p.apply` uncalled, is an error ("use
  `p`" for the last). A string template shows each part by its
  `toString()`, checked as that call is, so `"${p}"` is the same error,
  as is a part of any type without one.

  ```temper
  console.log("${p(1)} ${p.apply(-1)}");
  // logs: true false
  let s = p.toString();
  // Pred is a @fun interface, whose only member is apply, not toString
  let pa: Pred = p.apply;
  // p.apply is only called, as p.apply(…); for the function itself, use `p`
  ```

  *Tests:* "p.apply(x) is p(x)", "a @fun value has no other members",
  "a template's part shows by its toString, as a call of it does".
- **F3. Core names the roles callbacks play** (`core-role-names`), in
  `lib/core/functions.temper.md`, and core's and std's members use
  them:

  ```temper
  @fun export interface Mapper<T, R extends AnyValue>(item: T): R;
  @fun export interface Predicate<T>(item: T): Boolean;
  @fun export interface Comparator<T>(left: T, right: T): Int;
  @fun export interface Accumulator<A extends AnyValue, T>(accumulated: A, item: T): A;
  @fun export interface Consumer<T>(item: T): Void;
  @fun export interface Supplier<T extends AnyValue>(): T;
  @fun export interface EntryMapper<K, V, R extends AnyValue>(key: K, value: V): R;
  @fun export interface EntryConsumer<K, V>(key: K, value: V): Void;
  ```

  `Void` results have their own names (`Consumer`, `EntryConsumer`),
  since a type argument is never `Void`: `R extends AnyValue`, so
  `Mapper<T, Void>` is an error. None of them may bubble; where none
  fits, core and std declare their own (std's `Replacer` and `TestFun`,
  core's private `GeneratorStep`), as libraries may.

  ```temper
  let words = [1, 2].map { n => "n${n}" }; // a Mapper<Int, String>
  let show: Consumer<String> = fn (w) { console.log(w) };
  show(words.join(",") { w => w });
  // logs: n1,n2
  let m: Mapper<Int, Void> = fn (x: Int): Void {};
  // Void is only what a function returns, as f(): Void; it is never a value's type
  // Type formal <R extends AnyValue> cannot bind to Void which does not fit upper bounds [AnyValue]
  ```

  *Tests:* "core's role names are @fun interfaces"; temper-frontend
  `core_capabilities.rs`; temper-tmpl `core_fixture.rs`; testkit
  `functions`.

### Typing

- **F4. Strictly nominal and invariant** (`strictly-nominal`). A value
  of one `@fun` interface is never another's, whatever their shapes or
  type arguments. No other type's value is a `@fun` value, not even a
  class with a matching `apply`; a `@fun` value is a value of no other
  type but `AnyValue`. The error suggests F7 `explicit-conversion`, at
  the operand where one is a branch of `if`, `when`, or `??`.
  `@overload` sets need no rule of their own: a call names the member
  that fits it best, and hosts see only members' own names, so members
  may differ only in `@fun` interfaces, or in type arguments that some
  hosts erase.

  ```temper
  let c: Check = p;
  // A Pred isn't a Check; to convert it, write `Check(p)`
  ```

  *Tests:* "named @fun interfaces are nominal", "@fun interfaces are
  invariant, and their names convert between their instances",
  "overloads resolve by Temper's types, which hosts never see", "only an
  interface may be @fun".
- **F5. A function value takes its `@fun` interface from where it
  stands** (`target-typed-values`). A function literal (or trailing
  block), or a reference to a declared or imported function or method,
  takes the interface wanted where it stands, as `[]` or `null` does: a
  declared type, an assignment, an object literal's property, a typed
  list, an argument, a conversion (F7 `explicit-conversion`), and
  through `if` and `when` branches, a block's result, both operands of
  `??`, and a call's own type wanted, which solves even a bare `T`
  (`let p: Pred = keep(fn (x) { … })` for `keep<T>(x: T)`). `Pred?`
  wanted means `Pred`. The interface must be known; its type arguments
  may come from other arguments, explicit type arguments, the type
  wanted, or the value itself (declared types, or a literal's body
  result: `ls.map { x => x.toString() }` solves `R`). Anything else is
  an error: an untyped `let` or `var` of a reference, as `let pf =
  isPos;`, unlike a literal's (F6 `literals-in-lets`); an untyped `var`
  of a literal (F6 `literals-in-lets`); `AnyValue` wanted; an untyped
  list literal; or a parameter of bare type `T` that nothing else
  solves ("…needs a @fun interface type here: give it one, as in `let
  p: Predicate<Int> = …`").
  - **A method reference binds early:** `e.m` evaluates `e` once, where
    the reference stands (module-level statements run in dependency
    order; see
    [RFC 666](../666-top-level-safety/README.md)), as Java's `k::m`,
    C#'s method groups, and Python's bound methods.
  - **It fits soundly:** the same number of parameters, each accepting
    at least `apply`'s type, and a result at most `apply`'s; only a
    `Void` function fits a `Void` `apply`; bubbling only if `apply` may;
    optional parameters fit only at full arity. A literal's undeclared
    parameter types are `apply`'s; its parameter names needn't be. A
    literal for a `Void` `apply` drops its last value, as a statement's
    value is dropped: what of it may do something still runs (`fn (n) {
    f(n) * 2 }` runs `f(n)`).
  - **A generic function is specialized:** its type parameters are
    solved as a call's are, from `apply`'s parameters, then its result
    (`id` as a `Mapper<String, String>` is `id<String>`), within an
    enclosing generic call too; given type arguments and bounds are
    checked; one left unsolved is an error. No function value is
    generic (F6 `literals-in-lets`).

  ```temper
  let keep(f: Pred, n: Int): Boolean { f(n) }
  let id<T>(x: T): T { x }
  let r1 = keep(fn (x) { x > 1 }, 3);    // x is Pred's Int
  let r2 = keep(4) { x => x > 5 };       // a trailing block
  let same: Mapper<String, String> = id; // id<String>
  console.log("${r1} ${r2} ${same("s")}");
  // logs: true false s
  let a: AnyValue = isPos;
  // isPos needs a @fun interface type here, not AnyValue
  let tick: Consumer<Int> = isPos;
  // Cannot assign to Consumer<Int32> (apply(item: Int32): Void) from a function of Int32 returning Boolean
  let pf = isPos;
  // pf needs a declared @fun interface type, since a function reference has no type of its own
  ```

  *Tests:* "function literals and references take the @fun interface
  each place wants", "a function value takes its @fun interface from
  where it stands" (`AnyValue`, untyped list, bare `T`, explicit type
  arguments, a call's type wanted), "targets through when, Pred?, and
  ??", "R solved from a literal's body and a reference's result", "a
  function fits a @fun interface only soundly" (parameters and results
  part by part, bubbling, optional parameters, wrong parameter count,
  an `Int` result where a `Consumer` is wanted, a `Void` literal's last
  value), "a generic function as a value takes the interface's type
  arguments", "a
  generic function as a value needs its type parameters solved", "a
  function literal needs a type wanted", "a function reference needs a
  type wanted", "method references bind early" (reassigned local and
  module `var` receivers, a receiver with a side effect); `run.cases`'
  "a literal's parameter names needn't be apply's", "a trailing block
  goes to a @fun interface's parameter"; temper-frontend
  `imported_function_passed_to_filter`; testkit `generic-references`,
  `functions` (a `Void` literal's last value, pure and not).
- **F6. A function literal in a `let` or `var`** (`literals-in-lets`).
  An untyped `let f = fn (x: Int): Int { … }` declares a function,
  exactly as `let f(x: Int): Int { … }` does, with the same requirements
  and its name `f`. Only a literal does: an untyped `let` of a reference
  is an error (F5 `target-typed-values`). A typed `let p: Pred = fn …`
  holds a value, and its literal may call itself by `p`. A `var` of a
  function needs a type, and its literal can't name the `var`, at
  module level too ("v has not been declared"), since the `var` may
  hold another value by then. A generic literal, `fn<T>(x: T): T { x
  }`, may only be an untyped `let`'s value, which declares a generic
  function; anywhere else it's an error.

  ```temper
  let fact = fn (n: Int): Int { // declares fact
    if (n <= 1) { 1 } else { n * fact(n - 1) }
  };
  console.log("${fact(4)}");
  // logs: 24
  var v = fn (x: Int): Boolean { x > 0 };
  // v needs a declared @fun interface type, since a function literal has no type of its own
  let g: Pred = fn<T>(x: T): Boolean { true };
  // A generic function literal can't be a value; give apply's types instead
  ```

  *Tests:* "an untyped let of a literal declares a function" (called,
  referenced where a @fun interface is wanted, hoisted, exported, named
  in hosts, the same errors as `let f(…)` for missing types), "a typed
  literal calls itself by its let's name" (and a `var`'s can't, locally
  and at module level), "a generic function literal is only an untyped
  let's value", "a function literal needs a type wanted" (an untyped
  `var`); testkit `functions` (in methods too, reading the instance).
- **F7. Converting is explicit** (`explicit-conversion`). `Check(p)`
  makes a `Check` of any function value that fits it (F5
  `target-typed-values`), the only way between names; `Check { y => y
  > 1 }` takes a trailing block. Its argument is a place that wants a
  type like any other (F5 `target-typed-values`), so a literal there
  takes `apply`'s types through `if` and `when` branches and `??`'s
  operands, and each branch is converted. Type arguments come from the
  type wanted, are given, or come from the value. It takes one
  argument, never nullable (`Check(p)` of a `Pred?` is an error); `new
  Check(p)` is an error suggesting `Check(p)`. Whether it returns its
  argument is unspecified.

  ```temper
  let c: Check = Check(p);
  let big = Check { y => y > 1 };
  console.log("${c(2)} ${big(1)}");
  // logs: true false
  let n = new Check(p);
  // Cannot instantiate abstract type Check; to convert a function to it, write `Check(p)`
  let toCheck(pn: Pred?): Check { Check(pn) }
  // Expected subtype of a function of Int32 returning Boolean, but got Pred? (apply(x: Int32): Boolean)
  ```

  *Tests:* "a @fun interface's name converts a function value to it"
  (a trailing block, a nullable value), "a conversion's argument takes
  the type wanted through branches"; temper-frontend
  `fun_interface_conversions`; testkit `functions`,
  `generic-references`.
- **F8. `fn (…): R { … }` is a literal after an operator too**
  (`literal-after-operator`). A `:` right after a closed `fn (…)` or
  `fn<T>(…)` group takes only that group, so `m ?? fn (x: Int): Boolean
  { false }` needs no parentheses. Where a type goes, it's still a bare
  function type (F1 `only-fun-interfaces`).

  ```temper
  let orZero(pn: Pred?): Check {
    Check(pn ?? fn (x: Int): Boolean { x == 0 }) // converts each branch
  }
  console.log("${orZero(null)(0)}");
  // logs: true
  ```

  *Tests:* `parse/edge-cases.cases`' "a `:` right after `fn (...)` is
  its return type, even after an operator"; "a function literal after
  an operator"; testkit `functions`.
- **F9. Tools show a `@fun` interface's shape** (`tooling-shapes`)
  *(non-normative, tooling)*. Hovering one, or a value of one, shows its
  `apply` as a literal is written, with the use's type arguments:
  `Predicate<T> = fn (item: T): Boolean`.

  *Tests:* temper-analysis `hover_shows_fun_interface_shapes`,
  `hover_on_a_fun_interface_valued_let`; temper-lsp
  `hover_shows_fun_interface_shape`; `site/playground/smoke.mjs`.

### Hosts

- **F10. Names reach hosts as each host writes functions**
  (`host-function-types`), so host code passes its own functions and
  lambdas. Nominal typing is Temper's only: host code may pass any
  function of the right host shape. Host callbacks are trusted only to
  match their host type; they may throw exceptions other than Temper's
  own. A call, `p(x)` or `p.apply(x)`, is the host's function call,
  `p(x)`, except in Java, which calls the interface's own method
  (`p.test(x)`, `k.apply(i)`). There's no parameter limit. An `orelse`
  around a call of a function that may bubble, `f(n) orelse -1`, also
  catches what a host's function throws (JS and C# anything, Java a
  `RuntimeException`, Python an `Exception`, Lua any error), so a host
  callback's own failure becomes the fallback; how bubbles meet host
  exceptions is [RFC 164](../164-exceptions/README.md)'s to settle.

  | Host | Core's role names | `export @fun interface Tick(i: Int): Void;` |
  |---|---|---|
  | C++ | `std::function<bool(int32_t)>` | `using Tick = std::function<void(int32_t i)>;` |
  | C# | the signature's `Func` or `Action`; `Comparator<T>` is `Comparison<T>` | `using Tick = System.Action<int>;` per file; past `Func`'s 16 parameters, a `delegate` of its name |
  | Java | the JDK's (below) | `@FunctionalInterface interface Tick { void apply(int i); }` |
  | JavaScript | a JSDoc function type, `(arg0: number) => boolean` | a JSDoc `@callback`, `import("lib/mod").Tick` from other libraries |
  | Lua | a LuaCATS `fun(arg0: integer): boolean` | `---@alias mod.Tick fun(i: integer)`, generic too |
  | Python | `Callable[[int], bool]` | `Tick: TypeAlias = Callable[[int], None]` |
  | Rust | `Arc<dyn Fn(i32) -> bool + Send + Sync>` | `pub type Tick = Arc<dyn Fn(i32) + Send + Sync>;` |

  Java writes a role as its JDK interface, or, where written directly
  (not nullable, not in a type argument), as the first primitive
  specialization its type arguments' kinds fit: `d` `Float64`, `i`
  `Int`, `l` `Int64`, `b` `Boolean`, `o` any type.

  | Role | Generic | Specializations |
  |---|---|---|
  | `Accumulator<A, T>` | `BiFunction<A, T, A>` | `dd` `DoubleBinaryOperator`, `ii` `IntBinaryOperator`, `ll` `LongBinaryOperator` |
  | `Comparator<T>` | `java.util.Comparator<T>` | none |
  | `Consumer<T>` | `Consumer<T>` | `d` `DoubleConsumer`, `i` `IntConsumer`, `l` `LongConsumer` |
  | `EntryConsumer<K, V>` | `BiConsumer<K, V>` | `od` `ObjDoubleConsumer<K>`, `oi` `ObjIntConsumer<K>`, `ol` `ObjLongConsumer<K>` |
  | `EntryMapper<K, V, R>` | `BiFunction<K, V, R>` | `ddd`, `iii`, `lll` as `Accumulator`'s; `ood` `ToDoubleBiFunction<K, V>`, `ooi` `ToIntBiFunction<K, V>`, `ool` `ToLongBiFunction<K, V>` |
  | `Mapper<T, R>` | `Function<T, R>` | `dd` `DoubleUnaryOperator`, `di` `DoubleToIntFunction`, `dl` `DoubleToLongFunction`, `id` `IntToDoubleFunction`, `ii` `IntUnaryOperator`, `il` `IntToLongFunction`, `ld` `LongToDoubleFunction`, `li` `LongToIntFunction`, `ll` `LongUnaryOperator`, `do` `DoubleFunction<R>`, `io` `IntFunction<R>`, `lo` `LongFunction<R>`, `od` `ToDoubleFunction<T>`, `oi` `ToIntFunction<T>`, `ol` `ToLongFunction<T>` |
  | `Predicate<T>` | `Predicate<T>` | `d` `DoublePredicate`, `i` `IntPredicate`, `l` `LongPredicate` |
  | `Supplier<T>` | `Supplier<T>` | `b` `BooleanSupplier`, `d` `DoubleSupplier`, `i` `IntSupplier`, `l` `LongSupplier` |

  A value crossing between a primitive and a generic position gets an
  adapter, a method reference. Making a role-typed parameter nullable
  changes its Java type, from `IntPredicate` to `Predicate<Integer>`.

  *Tests:* testkit `functions` (with `p.apply(x)`, a 17-parameter
  `@fun` interface, past C#'s `Func`, which C# host code passes and
  calls, and every row of Java's table,
  called, passed to core, and with `apply`), `generic-references`,
  `async-turns` (shapes host code passes and calls: a nullable role, a
  `Comparator`, a generic `Mapper`, a role Temper returns, and `orelse`
  around a host callback), `modules`,
  `imports-library`, `testing`, every
  backend's goldens; each backend's `tests/host/`; temper-be-csharp
  `fun_aliases_only_unclashed`, `fun_docs_read_as_signatures`;
  temper-be-rust `class-edges`.

## Rationale

- **Named, not `Fn`:** `Tokenizer` says what `fn (String, Int, Boolean):
  List<Token>?` doesn't, gives parameter names and docs one home, and
  gives Java a chosen name, not one built from its types. A family
  of `Fn0`, `Fn1`, … types in core, like .NET's `Func` or Kotlin's
  `Function0` to `Function22`, would put Temper's core types in every
  library's API, where Java users would meet them instead of their own
  idioms: Kotlin serves Kotlin code on the JVM first, but Temper's first
  aim is idiomatic libraries in each host. And a family stops at some
  arity, past which function types would fall back to per-library ones.
- **Nominal, explicit conversion (F4 `strictly-nominal`, F7
  `explicit-conversion`):** conversion allocates in Java and C#, so it's
  visible; the study found two such sites, both gone with F3
  `core-role-names`. `Check(p)` reads as Go's `T(x)`.
- **Sound fits, no subtypes (F1 `only-fun-interfaces`, F5
  `target-typed-values`):** C#, Rust, and C++ functions have no
  variance or subtypes, and C# delegates implement no interfaces. No
  interface's signature names itself (F1 `only-fun-interfaces`), since
  hosts' type aliases can't refer to themselves.
- **Only `apply` (F2 `only-apply`):** hosts' functions share no other
  members; `p.apply(x)` reads as Java's.
- **A wanted type for every value (F5 `target-typed-values`, F6
  `literals-in-lets`):** hosts' lambdas need a target type, as in Java
  and C#, and can't be generic. An untyped `let` of a literal is the
  short form of a declared function, as Tom and Mike intended. Early
  binding is what those hosts do. This is the boxing above, and statics
  and exports, called directly, need no interface.
- **`Void` names (F3 `core-role-names`):** hosts split them (C#'s
  `Action`, Java's `Consumer`).
- **A literal after an operator (F8 `literal-after-operator`):** without
  it, ordinary precedence reads `m ?? fn (x: Int): R { … }` as `(m ??
  fn (x: Int)): R { … }`.
- **Hosts (F10 `host-function-types`):** .NET advises `Func` and
  `Action`; Java's APIs take primitive interfaces, but only directly,
  since a list's would be copied.
- **Alternatives:** a generic `Fn` family in core (above; two kinds of
  function type), or structural types only (no chosen names in Java, no
  home for metadata).

## Compatibility

Code with bare function types, such as `fn (Int): Boolean` as a
parameter's type, no longer compiles; each needs a `@fun` interface,
mostly core's role names. In core, std, docs, tests, and the showcase
libraries, that was 14 types in three libraries.

*Historical note:* Kotlin Temper also accepted structural and unsound
fits, extending a functional interface, and untyped `var`s of literals,
and parsed F8 `literal-after-operator`'s form the old way, so code
written for it may need those changes too.

## Implementation

- **Signatures stay internal** for calls, overloads, and generic
  solving; messages show them in words, "a function of Int32 returning
  Boolean".
- **tmpl** types a literal or reference with its interface, and another
  interface's value as `toFun(fromFun(f))`: nothing in most hosts, a
  method reference in Java (`f::apply`, `plus::applyAsInt`), and `new
  Comparison<T>(f)` in C# between delegate types. A reference that only
  fits, or a generic one, becomes an adapter literal. The interpreter
  passes the value itself.
- **Self-calling literals:** a literal naming its own `let` is tmpl's
  local function group, as a declared local function is; C# writes it
  as a local function; at module level Java reads a `final` static its
  static block hasn't assigned yet as `Global.r`, and C# as `r!`. In a
  method, a group's functions read its instance: Java as `Outer.this`,
  JS from a `const` before the `function`, and Rust and C++ from a field
  of the group's struct.
- **Known gaps:** Rust can't yet write a local function group (a
  self-calling literal or declared local function) in a generic
  function; not yet: C# and C++ calling a generic class's statics, and
  references to `@overload` methods.

## Testing and examples

Generic functions used as values need extensive tests, especially on
backends like Kotlin whose arrow types have no type formals.  Such tests
shouldn't be hard to write.

Each rule above lists its tests. The testkit programs `functions` and
`generic-references` run on every backend, with host code passing and
calling functions in each backend's `tests/host/`.

## Documentation

Core's role names are documented in `lib/core/functions.temper.md`;
the language docs use named interfaces throughout.

## Effect on Backends

- **Host mechanics:** C# names a non-generic interface by a per-file
  `using` alias unless a name clashes, and its docs show the signature,
  `<c>int IntOp(int x)</c>`, for parameters, properties, and results.
  C++ names the parameters in the alias's `std::function`, and Rust's
  and Python's aliases list them in a doc line. JS re-`@typedef`s callbacks in the
  module's public file. Lua's aliases have no value, so no table holds
  them. Python and Rust write the bare function type when the alias
  can't carry the type parameters (out of order, or unused), and C# and
  Rust give a call's type arguments where a parameter's interface drops
  one (`tagged::<bool>(t)`). Rust and C++ box a `@fun` value as an
  `AnyValue` (`fun_any_value`, `any_box`). Rust puts
  a generic type's statics in an `impl` over its parameters' bounds
  (`impl Box<()>`), so they need no type arguments, `Box::wrap(14)`,
  since Rust can't infer an unused one (E0283). Java declares its own
  interfaces for non-role shapes.
- **Names are API:** Java's interface types and C#'s parameter names
  reach host code, so renaming one is a breaking change.

## Open Issues

- **Errors as a type argument,** with RFC 164's error parameters:
  `Mapper<T, R, E>`, so a non-failing callback makes a non-failing
  `map`. Until then a failing callback needs its own interface.
- **Names as API** recorded with `temper.keep`.
- **Doc comments** reaching hosts, once they reach tmpl.
- **A `Void` literal's last value** checked like any dropped result,
  with [RFC 698](../698-semi-after-block/tom/claude-distilled-spec.md)'s
  R8, instead of dropped silently.
- **Calling other types:** a class's values might be called as
  functions too, through `apply` or a method marked `@operator("()")`.
- **Markers** (purity, `forbids`) as decorators, not supertypes; core's
  `GeneratorFn` is already one.
