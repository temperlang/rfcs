# Fun types: distilled specification (Tom's preferences)

By Claude Code (Claude Opus 5.5), 2026-11-30, for
[#667](https://github.com/temperlang/temper/issues/667). Tom's position
from the [fun types study](claude-fun-types-study.md#toms-recommendation-strictly-nominal-without-fnn),
stated as numbered rules, with implementation notes kept apart. A draft
for Mike to compare with his; nothing here is decided.

Each rule names the tests it needs. Updated 2026-12-04: F5 and F9
follow the prototype, and [a closing section](#mikes-notes-and-the-prototype)
compares the prototype with Mike's README notes of 2026-12-03.

## Specification

### Declaring

- **F1. Function types are named.** A function type is a `@fun
  interface`: one `apply` method, type parameters only on the interface,
  no supertype but `AnyValue`, no properties or statics, no `is` or
  `as` on it, and nothing extends it (hosts' function types have no
  subtypes). Bare `fn (A): R` types are removed from the language.
  `@fun interface Name<T>(x: T): R;` is sugar for the full interface
  form. *Tests:* each restriction rejected with its message; `fn (A): R`
  in a type position rejected with a plain error ("isn't a type; use a @fun interface").
- **F2. Its signature is its contract.** Parameter names, docs, a
  failure parameter (`throws E`, with `E` bounded by `Error`), and later
  `forbids` clauses live on the interface, once, not on each use.
  *Tests:* a failing `apply` without `throws` rejected; docs and
  parameter names reach every backend.
- **F3. Core has a few role names,** chosen by meaning: `Mapper<T, R, E>`,
  `Predicate<T, E>`, `Comparator<T, E>`, `Accumulator<A, T, E>`,
  `Consumer<T, E>`, `Supplier<T, E>`, `EntryMapper<K, V, R, E>`, and
  `EntryConsumer<K, V, E>`. Core's and std's callback parameters use
  them; std adds domain names only where none fits (regex's `Replacer`).
  Libraries use core's names or declare their own. `Void` results use
  their own names (`Consumer`, `EntryConsumer`), not `Void` as a type
  argument, as hosts split them (C# `Action`, Java `Consumer`).
  *Tests:* core and std declare no other function types; `Void` as
  `Mapper`'s result rejected.

### Typing

- **F4. Strictly nominal.** A value of one fun interface is never
  another, even with the same signature: a `KeySelector<T, K>` isn't a
  `Mapper<T, K>`. *Tests:* passing one for the other is an error whose
  message suggests F6's conversion.
- **F5. Literals and references take their target's type.** A function
  literal, or a reference to a declared function or method, becomes the
  fun interface wanted where it's written: an argument, a typed `let`,
  a return, a property. It must fit that interface's `apply` soundly:
  each parameter at least as wide as `apply`'s, the result at most as
  wide, and errors no wider than its `E`, so `fn (String): Boolean`
  doesn't fit an `apply` taking `AnyValue`, though the reverse does. With no target
  (`let f = fn (x: Int) { x + 1 }`) it's an error suggesting a type,
  scripts and tutorials included, as in Java and C#. A reference to a
  generic function is specialized: its type parameters are solved from
  the interface wanted, as a call's are, so `id` where a
  `Mapper<String, String>` is wanted is `id<String>`; no function value
  is itself generic. *Tests:* each target position; a misfit literal;
  the untargeted error; generic references on every backend.
- **F6. Converting is explicit.** `Mapper(key)` makes a `Mapper` from
  any function value whose `apply` fits, as F5 would for a literal, as
  Go converts with `T(x)`. It's the only way between names, and visibly
  may allocate, though it may give back the same value where hosts
  share one type; `new Mapper(key)` is an error suggesting it. A literal
  or trailing block covers anything fancier. *Tests:* conversion between
  two same-shape names; one that doesn't fit; `new` rejected with the
  suggestion.
- **F7. No variance.** Fun interfaces are invariant like every other
  type; F5 and F6 already accept any function that fits, so
  "a `Mapper<Animal, …>` where a `Mapper<Cat, …>` is wanted" is a
  conversion, not a subtype. *Tests:* the subtype rejected, the
  conversion accepted.
- **F8. Errors are a type argument.** A callback that can't fail has
  `E = Never<Error>`, written out where a type is spelled (an omitted
  type argument binds to its bound, so `Mapper<Int, Int>` may fail with
  any `Error`); a generic function passes its callback's `E` on
  (`map<T, R, E>(f: Mapper<T, R, E>): List<R> throws E`), solved per
  call as RFC 164's error parameters are, so a non-failing callback
  makes a non-failing call without variance. *Tests:* `map` with a
  failing and a non-failing literal; the join of two callbacks' errors.

### Hosts

- **F9. Names reach hosts.** In Java a fun interface is a
  `@FunctionalInterface` of its own name, keeping parameter names. In
  C# it's its signature's `Func` or `Action`, as .NET's guidelines
  advise, with its name and parameter names in XML docs. Elsewhere it's
  an alias of the host's function type (Python, JS JSDoc, Lua, Rust,
  C++), so host users pass plain functions. Core's role names map to
  host standard types where the meaning matches (Java `Function`,
  `Predicate`, `Comparator`, `Consumer`, `Supplier`, `BiFunction`,
  `BiConsumer`; C# `Func`, `Action`, `Comparison<T>`). *Tests:* each
  backend's signature for a library interface and for each core name;
  host code passing a plain function or lambda.
- **F10. Names are API.** An interface's name and its parameter names
  are part of a library's host API (C# named arguments, Java types) and
  are recorded for compatibility checks. *Tests:* later, with
  `temper.keep`.

## Implementation notes

- **Why nominal:**
  - **Clarity and brevity:** a structural type such as
    `fn (String, Int, Boolean): List<Token>?` can be obscure where a name
    (`Tokenizer`) is short and says what the function is for. Type
    aliases could name structural types too, but named-only makes naming
    the expected, ordinary way.
  - **Visible costs:** an implicit conversion between interfaces
    allocates an adapter in Java and C#; an explicit one keeps the cost
    visible. The study found two forwarding sites in all of core, std,
    and six libraries, both into core, and both disappear with F3's
    names.
- **Signatures stay internal:** the compiler keeps a structural
  signature type for declared functions and methods (call checking,
  overloads, generic solving), as Java's compiler has method types
  without structural function types in the language. Only values'
  types must be named; see
  [claude-internal-fun-types.md](claude-internal-fun-types.md) for where
  each is used.
- **Conversion lowering:** nothing in JS, Python, Lua, Rust, or C++
  (both names are the same host function); a method reference in Java
  (`key::apply`), a method group in C# (`key.Invoke`, or
  `new Func<…>(key)`). Backends may skip it where both
  sides map to one host type and identity isn't observed.
- **Java on `main`** picks a `java.util.function` interface by shape
  and synthesizes `StringStringStringProcedure`-style names otherwise;
  F9 replaces both with named interfaces or meaning-matched JDK types,
  as the prototype does.
- **Unused declarations** (C++ and Lua emit an interface nobody uses)
  go away.
- **Migration:** 38 `fn` types in core, std, and the six libraries, 22
  shapes; about 13 names cover them all (study appendix). Callers write
  about 420 block lambdas, already target-typed, so few call sites
  change.

## Alternatives

- **A generic `Fn0`–`Fn3` family** with named interfaces widening to it
  (the study's first suggestion): no adapters for forwarding and a
  natural type for untargeted literals, but two kinds of function type.
  Not proposed.
- **Structural only:** simplest, but leaves Java with names nobody
  chose and metadata nowhere to live.

## Open

- **Literals whose target is a type parameter or `AnyValue`** are errors
  under F5. Measure first: make that case a warning on a branch and run
  the functional tests and libraries
  ([study](claude-internal-fun-types.md)).
- **References to `@overload` methods and to functions with default
  parameters:** the target could pick the overload, and a function with
  defaults fits only its full arity; both may simply stay errors.

## Later

- **Default type arguments** (their own RFC) could let `Mapper<Int, Int>`
  mean `Never<Error>`; F5 already makes writing `E` rare.
- **Markers** (say, purity) as checked properties, likely decorators on
  the interface, not supertypes: C# delegates can't implement
  interfaces, and Rust, C++, Python, JS, and Lua functions can't carry
  one, so a fun interface can't be upcast to a marker in those hosts.
  F1 keeps "only `AnyValue`". Core's `GeneratorFn` is already such a
  flag in practice: `extends GeneratorFn` on a block lambda tells the
  compiler to make a generator factory, and no value has that type.

## Mike's notes and the prototype

Added 2026-12-04. Mike's README notes of 2026-12-03 and the
`named-fun-types` prototype branch of the Temper compiler (2026-12-02
to 12-04) reach the same design independently.

**Two things can't both be true:** (1) every declaration has a type
that backends translate, and (2) every type is nominal. Both give up
the first for declarations:

- **Declarations keep signatures,** internal pseudo-types that source
  code can't write and backends never translate as types. A named
  function, a method, or a static only ever called directly needs no
  fun interface. Bare `fn (A): R` in a type position is an error
  naming core's role name that fits, or suggesting a `@fun interface`.
- **Real types appear only where a function is a value.** Mike's
  "boxing" is the prototype's target typing (F5) plus explicit
  conversion, `Check(p)` (F6). tmpl gives a literal or reference the
  interface wanted as its type; another interface's value becomes
  `toFun(fromFun(f))`, which hosts write as nothing except Java's
  method reference and C#'s wrapping; a reference that only fits gets
  an adapter literal. So every boxing site is visible in tmpl, as Mike
  asks.
- **Statics and exports:** a declared function or static method used
  as a value goes through the same path; called directly, it keeps its
  signature. Exported named functions translate as host functions with
  their signatures, so no conversion helpers to core's role names are
  needed.
- **Hosts:** as F9 says. C# also names a non-generic interface inside
  generated code by a per-file alias (`using IntOp = System.Func<int,
  int>;`), unless a name would clash; host callers see the `Func`.

**Generic functions as values** are where the prototype stops short.
Typing accepts `let m: Mapper<String, String> = id` for `id<T>(x: T): T`
but leaves `T` unknown rather than solving it, and tmpl reports "not
yet in tmpl: a generic function as a value" on every backend. Mike's
rule, specializing to the interface wanted, is now part of F5. As he
asks, it needs extensive tests, especially for hosts whose function
values can't be generic (lambdas in Java, C#, and Rust; C++'s
`std::function`), as Kotlin's arrow types can't: direct references, statics,
generic methods, partly solved type parameters, and references inside
generic code whose `T` stays a type parameter. To-do t1477 tracks them.
