# Fun types: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-04, for
[#667](https://github.com/temperlang/temper/issues/667). A draft for
Tom, complete against Temper's `main`, redistilled from the 2026-11-30
draft and the `named-fun-types` branch, with Tom's 2026-12-04 decisions
on untargeted function values and on an independent review. The
options and numbers are in the
[fun types study](claude-fun-types-study.md), and the compiler's own
function types in [claude-internal-fun-types.md](claude-internal-fun-types.md).

Tests are settle cases in `crates/temper-frontend/tests/settle/`
(`types.cases` unless named), parse cases in `crates/temper-syntax/tests/`,
testkit programs in `crates/temper-be-testkit/programs/`, and Rust
tests by crate and function. *(new)* marks tests still to write.

## Declaring

- **F1. A `@fun` interface is the only function type,** short, `@fun
  interface Pred(x: Int): Boolean;`, or long, with one `apply` method;
  `export` goes before or after `@fun`. A bare `fn (Int): Boolean`
  where a type goes is an error ("isn't a type; use a @fun interface").
  Declared functions and methods keep signatures, which source code
  never writes as types. An untyped `let f = fn (x: Int): Int { … }`
  declares a function, exactly as `let f(x: Int): Int { … }` does, with
  the same requirements and its name `f` (Tom and Mike's intent for the
  short form); a typed `let p: Pred = fn …` holds a value, and its literal may call
  itself by `p`; a `var` of a function needs a type, and its literal
  can't name the `var` (it may hold another value by then). A `@fun` interface is an interface, not a
  class, with one method, `apply`, and no other member (so no `@json`);
  type parameters go on the interface, not `apply`; `apply` has no
  optional parameters and may `throws Bubble`. Its only supertype is
  `AnyValue`, and nothing extends it. No `is` or `as` names it, not even
  from `Pred?` (use `!= null`). Its signature never reaches the
  interface itself, directly, through other `@fun` interfaces, or
  through type arguments (`List<Rec>`); through a class is fine. Each
  breach is an error.

  *Tests:* "bare function types are errors", "named @fun interfaces are
  nominal", "@fun interfaces keep Kotlin Temper's rules for them", "only
  an interface may be @fun", "nothing extends a @fun interface", "@fun
  interfaces as the function types they stand for, as Kotlin Temper
  reports them"; temper-frontend `fun_interface_export_either_order`;
  *(new)* "apply has no optional parameters", "a @fun interface's
  signature never reaches itself", "no as from Pred? to Pred".
- **F2. A `@fun` value's only member is `apply`:** `p(x)` calls it, and
  `p.apply(x)` means exactly `p(x)`. Anything else, `p.toString()`,
  `p == q`, or `p.apply` uncalled, is an error ("use `p`" for the last).
  Errors suggest no `@operator` methods.

  *Tests (new):* "p.apply(x) is p(x)", "a @fun value has no other
  members".
- **F3. Core names the roles callbacks play**
  (`lib/core/functions.temper.md`), and core's and std's members use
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

  `Void` results have their own names, never a type argument. None may
  fail; where none fits, core and std declare their own (std's
  `Replacer` and `TestFun`, core's private `GeneratorStep`), as
  libraries may.

  *Tests:* "core's role names are @fun interfaces"; temper-frontend
  `core_capabilities.rs`; temper-tmpl `core_fixture.rs`; testkit
  `functions`.

## Typing

- **F4. Strictly nominal and invariant.** A value of one `@fun`
  interface is never another's, whatever their shapes or type
  arguments, and never a value of another class or interface, nor
  theirs a function. The error suggests F6: "A Pred isn't a Check; to
  convert it, write `Check(p)`". Since hosts may see one type, an
  `@overload` set whose members differ only in `@fun` interface
  parameter types is an error.

  *Tests:* "named @fun interfaces are nominal", "@fun interfaces are
  invariant, and their names convert between their instances";
  *(new)* "overloads differing only in @fun interfaces".
- **F5. Every function value needs a `@fun` interface wanted.** A
  function literal (or trailing block), or a reference to a declared or
  imported function or method, takes the interface wanted where it
  stands, as `[]` or `null` does: a declared type, an assignment, an
  object literal's property, a typed list, an argument, a conversion
  (F6), and through `if` and `when` branches, a block's result, both
  operands of `??`, and a call's own type wanted. `Pred?` wanted means
  `Pred`. The interface must be known; its type arguments may come from
  other arguments, explicit type arguments, the type wanted, or the
  value itself (declared types, or a literal's body result: `ls.map { x
  => x.toString() }` solves `R`). Anything else is an error: an untyped `var` ("v needs a declared @fun
  interface type, since a function literal has no type of its own"),
  `AnyValue` wanted ("A function literal needs a @fun interface type
  here, not AnyValue"), an untyped list literal, or a parameter of bare
  type `T` that nothing else solves ("…needs a @fun interface type
  here: give it one, as in `let p: Predicate<Int> = …`").
  - **A method reference binds early:** `e.m` evaluates `e` once, where
    the reference stands, as Java's `k::m`, C#'s method groups, and
    Python's bound methods.
  - **It fits soundly:** the same number of parameters, each accepting
    at least `apply`'s type, and a result at most `apply`'s; only a
    `Void` function fits a `Void` `apply`; bubbling only if `apply` may;
    optional parameters fit only at full arity. A literal's undeclared
    parameter types are `apply`'s; its parameter names needn't be. A
    literal for a `Void` `apply` ends in statement position, so a value
    there is checked like any dropped result
    ([RFC 698](../../698-semi-after-block/tom/claude-distilled-spec.md)'s
    R8).
  - **A generic function is specialized:** its type parameters are
    solved as a call's are, from `apply`'s parameters, then its result
    (`id` as a `Mapper<String, String>` is `id<String>`), within an
    enclosing generic call too; given type arguments and bounds are
    checked; one left unsolved is an error. No function value is
    generic.

  *Tests:* "function literals and references take the @fun interface
  each place wants", "a function fits a @fun interface only soundly",
  "function types compared part by part, as Kotlin Temper reports
  them", "a generic function as a value takes the interface's type
  arguments", "a generic function as a value needs its type parameters
  solved", "a function literal needs a type wanted", "a function
  reference needs a type wanted"; `run.cases`' "a literal's parameter
  names needn't be apply's", "a trailing block goes to a @fun
  interface's parameter"; testkit `generic-references`, `functions`.
  *(New:)* "a function value needs a @fun interface wanted" (`AnyValue`,
  untyped list, untyped `var`, bare `T`, explicit type arguments); "an
  untyped let of a literal declares a function", "a typed literal calls
  itself by its let's name" (called, referenced
  where a @fun interface is wanted, hoisted, exported, named in hosts,
  same errors as `let f(…)` for missing types); "R solved from a
  literal's body and a reference's result"; "targets through when,
  Pred?, and ??"; "an imported function passed to filter"; "method
  references bind early" (reassigned local and module `var` receivers,
  a receiver with a side effect); "fits: wrong parameter count, Int
  where Consumer is wanted, a valued body for a Void apply".
- **F6. Converting is explicit.** `Check(p)` makes a `Check` of any
  function value that fits it (F5), the only way between names; `Check
  { y => y > 1 }` takes a trailing block. Type arguments come from the
  type wanted, are given, or come from the value. It takes one
  argument, never nullable (`Check(p)` of a `Pred?` is an error); `new
  Check(p)` is an error suggesting `Check(p)`. Whether it returns its
  argument is unspecified.

  *Tests:* "a @fun interface's name converts a function value to it";
  temper-frontend `fun_interface_conversions`; testkit `functions`,
  `generic-references`; *(new)* nullable `Check(p)`, `Check { y => y >
  1 }`.
- **F7. `fn (…): R { … }` is a literal after an operator too:** a `:`
  right after a closed `fn (…)` or `fn<T> (…)` group takes only that
  group, so `m ?? fn (x: Int): Boolean { false }` needs no parentheses.
  Where a type goes, it's still a bare function type (F1).

  *Tests:* `parse/edge-cases.cases`' "a `:` right after `fn (...)` is
  its return type, even after an operator"; "a function literal after
  an operator"; testkit `functions`.
- **F8. Tools show a `@fun` interface's shape** *(non-normative,
  tooling)*: hovering one, or a value of one, shows its `apply` as a
  literal is written, with the use's type arguments: `Predicate<T> = fn
  (item: T): Boolean`.

  *Tests:* temper-analysis `hover_shows_fun_interface_shapes`,
  `hover_on_a_fun_interface_valued_let`; temper-lsp
  `hover_shows_fun_interface_shape`; `site/playground/smoke.mjs`.

## Hosts

- **F9. Names reach hosts as each host writes functions,** so host code
  passes its own functions and lambdas. Nominal typing is Temper's
  only: host code may pass any function of the right host shape.
  Host callbacks are trusted only to match their host type; they may
  throw exceptions other than Temper's own. A call, `p(x)` or
  `p.apply(x)`, is the host's function call, `p(x)`, except in Java,
  which calls the interface's own method (`p.test(x)`, `k.apply(i)`).
  There's no parameter limit.

  | Host | Core's role names | `export @fun interface Tick(i: Int): Void;` |
  |---|---|---|
  | C++ | `std::function<bool(int32_t)>` | `using Tick = std::function<void(int32_t)>;` |
  | C# | the signature's `Func` or `Action`; `Comparator<T>` is `Comparison<T>` | the same, `Action<int>`; past `Func`'s 16 parameters, a `delegate` of its name |
  | Java | the JDK's (below) | `@FunctionalInterface interface Tick { void apply(int i); }` |
  | JavaScript | a JSDoc function type, `(arg0: number) => boolean` | a JSDoc `@callback`, `import("lib/mod.js").Tick` from other modules |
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

  *Tests:* testkit `functions`, `generic-references`, `async-turns`,
  `modules`, `imports-library`, `testing`, every backend's goldens;
  each backend's `tests/host/`; temper-be-csharp
  `fun_aliases_only_unclashed`, `fun_docs_read_as_signatures`;
  temper-be-rust `class-edges`; *(new)* a 17-parameter `@fun` interface
  on C#, `p.apply(x)` on every backend.

## Why

- **Named:** `Tokenizer` says what `fn (String, Int, Boolean):
  List<Token>?` doesn't, gives parameter names and docs one home, and
  gives Java a chosen name, not `StringStringStringProcedure`.
- **Nominal, explicit conversion (F4, F6):** conversion allocates in
  Java and C#, so it's visible; the study found two such sites, both
  gone with F3. `Check(p)` reads as Go's `T(x)`.
- **Sound fits, no subtypes (F1, F5):** C#, Rust, and C++ functions
  have no variance or subtypes, and C# delegates implement no
  interfaces. No recursion, since hosts' type aliases can't recurse.
- **Only `apply` (F2):** hosts' functions share no other members;
  `p.apply(x)` reads as Java's.
- **A wanted type for every value (F5):** hosts' lambdas need a target
  type, as in Java and C#, and can't be generic. Early binding is what
  those hosts do.
- **`Void` names (F3):** hosts split them (C#'s `Action`, Java's
  `Consumer`).
- **F7:** by precedence, `m ?? fn (x: Int): R { … }` parsed as `(m ??
  fn (x: Int)): R { … }`.
- **Hosts (F9):** .NET advises `Func` and `Action`; Java's APIs take
  primitive interfaces, but only directly, since a list's would be
  copied.
- **Alternatives:** a generic `Fn0`–`Fn3` family (two kinds of function
  type), or structural types only (no chosen names in Java, no home for
  metadata).

## Implementation notes

- **Signatures stay internal** for calls, overloads, and generic
  solving; messages show them in words, "a function of Int32 returning
  Boolean".
- **tmpl** types a literal or reference with its interface, and another
  interface's value as `toFun(fromFun(f))`: nothing in most hosts, a
  method reference in Java (`f::apply`, `plus::applyAsInt`), and `new
  Comparison<T>(f)` in C# between delegate types. A reference that only
  fits, or a generic one, becomes an adapter literal. The interpreter
  passes the value itself.
- **Host mechanics:** C# names a non-generic interface by a per-file
  `using` alias unless a name clashes, and its docs show the signature,
  `<c>int IntOp(int x)</c>`. JS re-`@typedef`s callbacks in the
  module's public file. Lua's aliases have no value, so no table holds
  them. Python and Rust write the bare function type when the alias
  can't carry the type parameters (out of order, or unused). Rust puts
  a generic type's statics in an `impl` over its parameters' bounds
  (`impl Box<()>`), so they need no type arguments, `Box::wrap(14)`,
  since Rust can't infer an unused one (E0283). Java declares its own
  interfaces for non-role shapes.
- **Kotlin Temper** accepts bare function types, structural and unsound
  fits, extending one, and untyped `var`s of literals, and parses F7's form the old
  way (`fn-colon` in `compat/deviations.py`).
- **Self-calling literals:** a literal naming its own `let` is tmpl's
  local function group, as a declared local function is; C# writes it
  as a local function; at module level Java reads a `final` static its
  static block hasn't assigned yet as `Global.r`, and C# as `r!`.
- **Known gaps:** Rust can't yet write a local function group (a
  self-calling literal or declared local function) in a generic
  function (t1557); not yet: C# and C++ calling a generic class's
  statics, and references to `@overload` methods.
- **Migration:** core, std, docs, and tests use named interfaces;
  libraries name their `fn` types, mostly with core's names (14 in
  Chromarite, Ordable, and Wherewith).

## Future work

- **Errors as a type argument,** with RFC 164's error parameters:
  `Mapper<T, R, E>`, so a non-failing callback makes a non-failing
  `map`. Until then a failing callback needs its own interface.
- **Names are API** (Java types, C# named arguments), recorded with
  `temper.keep`.
- **Doc comments** reaching hosts, once they reach tmpl.
- **Markers** (purity, `forbids`) as decorators, not supertypes; core's
  `GeneratorFn` is already one.

## Mike's notes

Mike's [proposal](../README.md) (2026-12-03) reaches the same design:
declarations keep untranslated signatures (F1), and real types appear
only for function values, his "boxing", which is F5 and F6, visible in
tmpl, with generic functions specialized (F5) and tested on every
backend.

## Evidence

Temper `main`, core, std, and six showcase libraries
([study](claude-fun-types-study.md)): 38 `fn` types in 22 shapes,
covered by about 13 names, 8 of them core's; about 420 block lambdas,
already target-typed; 2 forwarding sites, both into core; and 1
untyped `let` of a literal (a Kotlin stage test).
