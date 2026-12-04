# Fun types: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-04, for
[#667](https://github.com/temperlang/temper/issues/667). A draft for
Tom, complete against Temper's `main`, redistilled from the 2026-11-30
draft and the `named-fun-types` branch, with Tom's 2026-12-04 decision
on untargeted function values (F5). The options and numbers are in the
[fun types study](claude-fun-types-study.md), and the compiler's own
function types in [claude-internal-fun-types.md](claude-internal-fun-types.md).

Tests are settle cases in `crates/temper-frontend/tests/settle/`
(`types.cases` unless named), parse cases in `crates/temper-syntax/tests/`,
testkit programs in `crates/temper-be-testkit/programs/`, and Rust
tests by crate and function. *(new)* marks tests still to write.

## Declaring

- **F1. Function types are named.** A function type is a `@fun
  interface`, short, `@fun interface Pred(x: Int): Boolean;`, or long,
  with one `apply` method; `export` goes before or after `@fun`. A bare
  `fn (Int): Boolean` where a type goes is an error ("isn't a type; use
  a @fun interface"). Declared functions and methods keep signatures,
  which source code never writes as types.

  *Tests:* "bare function types are errors", "named @fun interfaces are
  nominal"; temper-frontend `fun_interface_export_either_order`.
- **F2. A `@fun` interface is only a function type:** an interface,
  not a class; one method, `apply`, and no other member (so no
  `@json`); type parameters on the interface, not `apply`; no supertype
  but `AnyValue`; nothing extends it; no `is` or `as` of it. Each
  breach is an error. `apply` may `throws Bubble`; a value is called as
  a function, `p("a")`.

  *Tests:* "@fun interfaces keep Kotlin Temper's rules for them", "only
  an interface may be @fun", "nothing extends a @fun interface", "@fun
  interfaces as the function types they stand for, as Kotlin Temper
  reports them".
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
  convert it, write `Check(p)`".

  *Tests:* "named @fun interfaces are nominal", "@fun interfaces are
  invariant, and their names convert between their instances".
- **F5. Every function value needs a `@fun` interface wanted.** A
  function literal (or trailing block), or a reference to a declared
  function or method (not a `var`, parameter, or import's binding),
  becomes the interface its place already determines: a declared
  `let`, `var`, field, parameter, or result type, an assignment, an
  object literal's property, a list whose type argument is known, a
  type parameter bound by other arguments or explicit type arguments,
  or a conversion (F6). Anywhere else it's an error: "f needs a
  declared type, such as a @fun interface", including an untyped
  `let`, an `AnyValue`, an untyped list literal, and an unbound type
  parameter.
  - **It fits soundly:** parameters at least `apply`'s, result at most
    `apply`'s, bubbling only if `apply` may; optional parameters fit
    only at full arity. A literal's undeclared parameter types are
    `apply`'s; its parameter names needn't be.
  - **A generic function is specialized:** its type parameters are
    solved as a call's are, from `apply`'s parameters, then its result
    (`id` as a `Mapper<String, String>` is `id<String>`), within an enclosing generic call too;
    given type arguments and bounds are checked; one left unsolved is
    an error. No function value is generic.

  *Tests:* "function literals and references take the @fun interface
  each place wants", "a function fits a @fun interface only soundly",
  "function types compared part by part, as Kotlin Temper reports
  them", "a generic function as a value takes the interface's type
  arguments", "a generic function as a value needs its type parameters
  solved", "a function literal needs a type wanted", "a function
  reference needs a type wanted", "a function value needs a @fun
  interface wanted" *(new: `AnyValue`, untyped list, unbound type
  parameter, explicit type arguments)*; `run.cases`' "a literal's
  parameter names needn't be apply's", "a trailing block goes to a @fun
  interface's parameter"; testkit `generic-references`, `functions`.
- **F6. Converting is explicit.** `Check(p)` makes a `Check` of any
  function value that fits it (F5), the only way between names. Type
  arguments come from the type wanted, are given, or come from the
  value. It takes one argument; `new Check(p)` is an error suggesting
  `Check(p)`. Whether it returns its argument is unspecified.

  *Tests:* "a @fun interface's name converts a function value to it";
  temper-frontend `fun_interface_conversions`; testkit `functions`,
  `generic-references`.
- **F7. `fn (…): R { … }` is a literal after an operator too:** a `:`
  right after a closed `fn (…)` or `fn<T> (…)` group takes only that
  group, so `m ?? fn (x: Int): Boolean { false }` needs no parentheses.
  Where a type goes, it's still a bare function type (F1).

  *Tests:* `parse/edge-cases.cases`' "a `:` right after `fn (...)` is
  its return type, even after an operator"; "a function literal after
  an operator"; testkit `functions`.
- **F8. Tools show a `@fun` interface's shape:** hovering one, or a
  value of one, shows its `apply` as a literal is written, with the
  use's type arguments: `Predicate<T> = fn (item: T): Boolean`, in
  editors, the playground, and the REPL alike.

  *Tests:* temper-analysis `hover_shows_fun_interface_shapes`,
  `hover_on_a_fun_interface_valued_let`; temper-lsp
  `hover_shows_fun_interface_shape`; `site/playground/smoke.mjs`.

## Hosts

- **F9. Names reach hosts as each host writes functions,** so host code
  passes its own functions and lambdas. Core's role names are the
  host's plain function type unless named below.
  - **C++:** `using Tick = std::function<void(int32_t)>;`.
  - **C#:** its signature's `Func` or `Action` (core's `Comparator<T>`
    is `Comparison<T>`); docs show its name and signature, `<c>int
    IntOp(int x)</c>`. Over 16 parameters is an error.
  - **Java:** a `@FunctionalInterface` of its name, `interface Tick {
    void apply(int i); }`. Core's names are the JDK's (`Function`,
    `Predicate`, `Comparator`, `Consumer`, `Supplier`, `BiFunction`,
    `BiConsumer`), and at primitive type arguments (`Int`, `Int64`,
    `Float64`, a `Supplier`'s `Boolean`), unless nested in a type
    argument or nullable, its primitive ones (`IntPredicate`).
  - **JavaScript:** a JSDoc `@callback`, `import("lib/mod.js").Tick`
    from other modules.
  - **Lua:** a LuaCATS `@alias`, generic too.
  - **Python:** `Tick: TypeAlias = Callable[[int], None]`.
  - **Rust:** `pub type Tick = Arc<dyn Fn(i32) + Send + Sync>;`. A
    generic type's statics need no type arguments: `Box::wrap(14)`.

  *Tests:* testkit `functions`, `generic-references`, `async-turns`,
  `modules`, `imports-library`, `testing`, every backend's goldens;
  each backend's `tests/host/`; temper-be-csharp
  `fun_aliases_only_unclashed`, `fun_docs_read_as_signatures`;
  temper-be-rust `class-edges`; C# over 16 parameters *(new)*.

## Why

- **Named:** `Tokenizer` says what `fn (String, Int, Boolean):
  List<Token>?` doesn't, gives parameter names and docs one home, and
  gives Java a chosen name, not `StringStringStringProcedure`.
- **Nominal, explicit conversion (F4, F6):** conversion allocates in
  Java and C#, so it's visible; the study found two such sites, both
  gone with F3. `Check(p)` reads as Go's `T(x)`.
- **Sound fits, no subtypes (F2, F5):** C#, Rust, and C++ functions
  have no variance or subtypes, and C# delegates implement no
  interfaces.
- **A wanted type for every value (F5):** hosts' lambdas need a target
  type, as in Java and C#, and can't be generic.
- **`Void` names (F3):** hosts split them (C#'s `Action`, Java's
  `Consumer`).
- **F7:** by precedence, `m ?? fn (x: Int): R { … }` parsed as `(m ??
  fn (x: Int)): R { … }`.
- **Hosts (F9):** .NET advises `Func` and `Action`; Java's APIs take
  primitive interfaces, but only directly, since a list's would be
  copied; Rust can't infer a static's unused type parameter (E0283).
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
  `using` alias unless a name clashes. JS re-`@typedef`s callbacks in
  the module's public file. Lua's aliases have no value, so no table
  holds them. Python and Rust write the bare function type when the
  alias can't carry the type parameters (out of order, or unused).
  Rust puts a generic type's statics in an `impl` over its parameters'
  bounds (`impl Box<()>`).
- **The branch today accepts F5's untargeted cases** (`AnyValue`, an
  untyped list literal such as testkit `functions`' `bumps`, an unbound
  type parameter), keeping the signature as an unnamed host function
  type, and a call with explicit type arguments (`ls.map<String> { …
  }`) isn't target-typed.
- **Kotlin Temper** accepts bare function types, structural and unsound
  fits, extending one, and untyped `let`s, and parses F7's form the old
  way (`fn-colon` in `compat/deviations.py`).
- **Known gaps:** `p ?? inc` for `p: Predicate<Int>?` where a
  `Mapper<Int, Int>` is wanted isn't reported (t1496); not yet: C# and
  C++ calling a generic class's statics, and references to `@overload`
  methods.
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
