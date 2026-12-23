# Flat options: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-16, rewritten 2026-12-18, for
[#684](https://github.com/temperlang/temper/issues/684), from the
[README](../README.md) and Tom's [census](claude-initial-thoughts.md).
Complete against Temper's `main`: every change the proposal makes is
one of these rules. Cite rules by name alone, as `three-kinds`.
**Proposed:** marks what the README doesn't decide, for Mike to confirm.

*Tests:* lines name settle cases in `crates/temper-frontend/tests/settle/`
(`flat-options.cases` unless another file is named), testkit programs
(`crates/temper-be-testkit/programs/`, run on every backend, with their
sections in parentheses), and other tests by name.

Names: `T` is an agnostic type formal, `U` a non-nullable one, `V` a
nullable one; `Foo` and `Bar` are classes, with `Foo extends Bar`.

**Model.** Temper's `?` flattens: `X??` is `X?`. So every type is either
a non-nullable `X` or `X?` for exactly one non-nullable `X`, which is
what makes `X?` translate exactly to `Option<X>`. An agnostic `T` is the
one type whose form is unknown. A nullable formal `<V extends Bar?>` is
a non-nullable formal `<N extends Bar>` under `?`: every `V` means `N?`,
as the Rust translation `Option<V>` with `V: Bar` shows. `N` is never
written and never named in messages, which speak of `V`. Most rules
below follow from this model.

## Kinds

- **F1. Three kinds** (`three-kinds`). Each type formal is one kind,
  from its `extends` clause alone:
  - *agnostic*: no bound, or only bounds that are agnostic formals;
  - *nullable*: every bound is `X?`, or a nullable formal;
  - *non-nullable*: every bound is a type without `?` that isn't a
    formal, or a non-nullable formal.

  `U?` as a bound is nullable, though `U` isn't. A bound may name a
  formal declared after it. A bound that only mentions a formal, as
  `MapKey<U>` in `<U extends MapKey<U>>`, is a type like any other.

  ```temper
  let f<A, N extends AnyValue?, NN extends Bar, A2 extends A, N2 extends N, NN2 extends NN, N3 extends NN?>(): Void {}
  // A, A2 agnostic; N, N2, N3 nullable; NN, NN2 non-nullable
  ```

  *Tests:* "type formals are agnostic, nullable, or non-nullable by
  their bounds", "a bound that's a formal gives its kind".
- **F2. Pick a lane** (`pick-a-lane`). Bounds of different kinds are
  an error. Its fix makes every bound nullable, or, beside an agnostic
  bound, which is a formal, declares that formal in the other bound's
  lane; with all three kinds, it gives none.

  ```temper
  let f<T extends Foo & Bar?>(x: T): Void {}
  // T mixes nullable and non-nullable bounds; pick a lane: make every bound nullable, as Foo? & Bar?, or none
  let g<A, T extends A & Foo?>(x: T): Void {}
  // T mixes agnostic and nullable bounds; pick a lane: declare <A extends AnyValue?>
  ```

  *Tests:* "mixed nullable and non-nullable bounds: pick a lane", "an
  agnostic bound with another kind: pick a lane by declaring it".
- **F3. No cyclic bounds** (`no-cyclic-bounds`). A formal whose bounds
  lead back to itself through bounds that are formals, with or without
  `?`, is an error, reported on each formal in the cycle. A formal in a
  cycle has no bounds, so it's agnostic, and so is a formal whose bounds
  reach the cycle; no other rule reports on the cycle's own bounds.

  ```temper
  let f<A extends A, B extends B?, C extends D, D extends C, E extends C>(e: E): E? { null }
  // A's bound leads back to A; bound it by a type that isn't one of these formals (and so for B, C, and D)
  // E? isn't allowed, as E may itself be nullable; declare <E extends AnyValue> to use E?
  ```

  *Tests:* "cyclic bounds: direct, through ?, and indirect", "a cyclic
  formal's other bounds aren't checked", "a cyclic formal is agnostic,
  and so is one bounded by it"; `MapKey<K>` in "a bounded formal's
  values: no == or != yet".
- **F4. Several nullable bounds** (`nullable-bounds`). **Proposed:** a
  nullable formal may have several bounds, all nullable
  (`pick-a-lane`). `<V extends Foo? & Bar?>` is `<N extends Foo & Bar>`
  used as `N?`, so the intersection is only `N`'s bounds, as for a
  non-nullable `<U extends Foo & Bar>`, and is never a value's written
  type.

  *Tests:* "a nullable type formal may have several nullable bounds".

## Types

- **F5. `?` on formals** (`question-on-formals`). `U?` is a type like
  any other. `T?` is an error, as `T` may already be nullable. `V?` is
  an error too (Mike's decision): under the model it's harmless, `N??`
  being `N?`, so that error is only style and could be lifted later.

  **Proposed:** so is a `T?` that inference would make, reported at the
  expression that makes it: `x ?? null`, `f() orelse null`,
  `if (c) { x } else { null }`, and `h?.value` for an `h: H<T>?`, for an
  `x: T`; and a list literal or call that would bind a `T?`, as
  `[x, null]` or `pair(x, null)` for `pair<X>(a: X, b: X)`. Where the
  context gives the type, it wins: `let ls: List<AnyValue?> = [t, null]`
  makes no `T?`, and the error is only `agnostic-values`' for `t`.
  `getOr(k, null)` makes no `T?`, as its fallback is the element's type:
  it's legal where that's nullable (`Int?`, `V`), and a type error
  otherwise.

  ```temper
  let firstOrNull<T>(ls: List<T>): T? { null }
  // T? isn't allowed, as T may itself be nullable; declare <T extends AnyValue> to use T?
  let ok<U extends AnyValue>(ls: List<U>): U? { null }
  let f<V extends Bar?>(v: V): V? { v }
  // V is already nullable; write V
  ```

  *Tests:* "agnostic T? is an error", "orelse null, ?? null, and an if
  with a null branch on an agnostic T are errors there", "?. on a
  nullable holder of an agnostic T makes T?, an error there", "a T?
  that inference makes inside a type is an error there", "a T? that
  inference doesn't make stays legal", "U? is a type", "nullable V? is
  an error", "an agnostic value in a list where AnyValue is wanted",
  "getOr with a null fallback stays legal on Int? and V receivers",
  "getOr with a null fallback is an error on non-nullable values", "a
  U? parameter given null"; testkit `flat-options` ("First or null").

## Values of formals

- **F6. Agnostic values** (`agnostic-values`). **Proposed:** a `t: T`
  allows only what translates without knowing whether `T` is an option.
  - Allowed: storing, returning, and passing it where a `T` is wanted,
    or as a type argument.
  - Errors: null checks (`== null`, `!= null` either way round, `??`,
    `?.`, and `is X?`); `==` and `!=` between `T`s; `"${t}"`; member
    calls (a bare `T` has none); `is` and `as` (a test of `Some(x)` must
    look inside an option generic code can't see); and `t` as another
    type, as `AnyValue` or `AnyValue?` (converting needs to know whether
    to wrap). Rust would need a trait bound on each formal that compares
    or shows its values, so allowing those later is compatible.

  ```temper
  let f<T>(a: T, b: T): String {
    if (a != null) {}
    // Can't check a value of type T for null, as T may or may not be nullable; declare <T extends AnyValue?> to check
    let x: AnyValue? = a;
    // A value of type T can't be used as AnyValue?, as T may or may not be nullable; declare <T extends AnyValue> or <T extends AnyValue?>
    if (a is Foo) {}
    // Can't use is or as on a value of type T, as T may be nullable; declare <T extends AnyValue> or <T extends AnyValue?>
    a == b
    // Can't compare T values, as T may or may not be nullable; pass a Comparator<T> to compare them
    "${a}"
    // Can't show a value of type T in a string, as T may or may not be nullable; pass a Mapper<T, String> to show it
  }
  ```

  *Tests:* "null checks on agnostic T are errors", "agnostic values:
  pass and store", "agnostic values: no ==, interpolation, methods, is,
  as, or other types"; testkit `flat-options` ("Agnostic values").
- **F7. Bounded values** (`bounded-values`). A value of a non-nullable
  formal (`u: U`) or a nullable one (`v: V`), or of a `U?`, is a value
  of its bounds' types, with their members, but:
  - *Null checks* are allowed on all of them. A `U` is never null, so a
    check on it has its one outcome; the value is still evaluated.
    Translations use that outcome rather than ask the host, only for a
    value whose type is a formal's (a `U`, or a `V` known not null), for
    a literal, for a value the host writes as a value type (as an `Int`
    or a string index in C++, C#, or Java), and for any value where the
    host can't pass null for a non-nullable type at all (Rust). A check
    on any other non-nullable type, as a `String`, stays as written,
    since a host may pass null where Temper says it can't.
    **Proposed:** where a `V` is known not null (as any local is
    narrowed today), it's an `N`, `V`'s non-null part: it has
    the members of `V`'s bounds without `?`, following a bound that's a
    formal (`T extends U?` narrows to `U`), and since `N <: N? = V`, it's
    still a `V`. So `if (a != null) { a } else { b }` is a `V`.
  - *`==` and `!=`* with one as either operand are errors, even with a
    bound such as `Equatable<U>` or `MapKey<U>`, and even against a
    class with its own `==`. How a bound gives a formal its operators is
    [RFC 670](../../670-type-associated-operators/README.md)'s to settle,
    so this waits for it; allowing it later is compatible. A null check
    isn't a comparison.
  - *`"${u}"`* calls its `toString()`, so one of its bounds, or of
    theirs where they're formals, must have a `toString()` taking
    nothing and giving a `String`; without one, it's an error. A `V` or
    `U?` shows as `null` where it's null.

  ```temper
  let firstNonNull<U extends AnyValue, T extends U?>(ls: List<T>): U {
    for (let el of ls) { if (el != null) { return el; } }
    panic()
  }
  let eitherOr<V extends AnyValue?>(a: V, b: V): V { if (a != null) { a } else { b } }
  let same<U extends MapKey<U>>(a: U, b: U): Boolean { a == b }
  // Can't compare U values with == until RFC 670 lets a bound such as MapKey<U> or Equatable<U> give them one; pass a Comparator<U> to compare them
  let show<U extends AnyValue>(u: U): String { "${u}" }
  // Can't show a value of type U in a string, as no bound of U has a toString(); pass a Mapper<U, String> to show it
  let checked<U extends AnyValue>(u: U): Boolean { u != null }  // always true
  ```

  *Tests:* "null checks on non-nullable U are allowed, as on any
  non-nullable type", "null checks on U? and nullable V are allowed", "is
  Foo? on a U and on a U? is allowed, which null passes", "a checked
  nullable V is its bound without ?, and still a V", "narrowing
  follows a bound that's a formal", "a narrowed V has the members of
  each bound", "a bounded formal's values: no == or != yet", "a bounded
  formal's values show by a bound's toString()", "a bounded formal's
  values without a toString() don't show"; testkit `flat-options`
  ("First or null", "Either or", "First non-null", "Several bounds").

## Bindings

- **F8. What each kind binds** (`formal-bindings`). Wherever a type
  argument is written or inferred (a call, a `new`, or a written type
  such as `I<Foo>`), a formal binds by its kind. "Written" means a type
  argument written out; "inferred" one inference picks. Where a formal
  is written, `W` below is a non-nullable formal, `N` a nullable one,
  and `A` an agnostic one.

  | Formal | `Foo` | `Foo?` | `W` | `N` | `A` |
  |---|---|---|---|---|---|
  | agnostic `T` | yes | yes | yes | yes | yes |
  | non-nullable `U` | yes | error | yes | error | error |
  | nullable `V` | written: error, write `Foo?`; inferred: `Foo?` | yes | written: error, write `W?`; inferred: `W?` | yes | error |

  An inferred `Foo` becomes `Foo?` only at the top level: `List<V>`
  can't bind a `List<String>`, as no `List<String>` is a
  `List<String?>` (invariance), and the error says so.

  **Bounds that are formals.** **Proposed:** in `<T, W extends T>`,
  when `T` binds a nullable type, `W` must too, since generic code can't
  wrap a `W` where a `T` is wanted: written, an error; inferred,
  promoted, at the top level only, as above. Every bound is checked, and
  a formal with several binds only a type that fits each. Bounds settle
  before the formals that name them, whatever their order, so chains
  (`<T, W extends T, X extends W>`) and forward references
  (`<X extends W, W extends T, T>`) promote all the way. A formal bound
  only through another's bound is solved from it: `T = String?` with
  `<U extends AnyValue, T extends U?>` gives `U = String`. Type arguments
  written for some formals only are checked as written, and the rest
  inferred by the same rules.

  **Null alone.** What a `null` binds, where nothing else binds the
  formal, differs by kind, as `null` fits each differently:
  - agnostic `T`: **Proposed:** nothing, so it's an error asking for a
    type argument. The only candidate, `AnyValue?`, would invent a
    nullable form of a bound `T` doesn't have, says nothing, and
    translates poorly. The message suggests the call with `String?`
    there, unless another formal's bound depends on it or another type
    argument is unknown.
  - nullable `V`: `null` is a `V` for any `N`, so it says nothing about
    `N`, which binds its bound as any unsolved formal does
    (`no-implicit-bound`): `eitherOr(null, null)` is an `AnyValue?`.
  - non-nullable `U`: `null` isn't a `U`, a type error, as for any
    non-nullable type, except as a defaulted parameter's argument
    (`parameter-defaults`).

  Where a binding is an error, it's the call's only error for that
  argument: no type mismatch is reported on top of it.

  ```temper
  let g<U extends Bar>(u: U): U { u }
  g<Foo?>(null);
  // <U extends Bar> is non-nullable and can't bind Foo?; pass a value of type Foo, or declare <U extends Bar?>
  let h<W>(w: W): Void { g(w); }
  // <U extends Bar> is non-nullable and can't bind W, which may be nullable; declare <W extends Bar>
  eitherOr("a", "b");            // V = String?
  eitherOr<String>("a", "b");
  // <V extends AnyValue?> is nullable; write String?
  let countNulls<V extends AnyValue?>(ls: List<V>): Int { ls.length }
  let names: List<String> = ["a"];
  countNulls(names);
  // V is nullable, so it binds String?, and List<String> doesn't convert to List<String?>; pass a value of type List<String?>
  let pair<T, W extends T>(t: T, w: W): List<T> { [t, w] }
  pair<String?, String>(null, "a");
  // W extends T, which binds String?, so W must be nullable too; write String?
  let id<T>(x: T): T { x }
  id(null);
  // null alone doesn't bind T; give it, as id<String?>(null)
  ```

  *Tests:* "an agnostic formal binds any type or formal", "a
  non-nullable formal binds only non-nullable types and formals", "a
  nullable formal binds nullable types, and promotes inferred
  non-nullable ones", "a nullable formal promotes in a call, a
  constructor, and with several bounds", "a written non-nullable binding of a nullable
  formal says to add ?", "a nullable formal binds its nullable form only
  at the top level", "a nullable formal can't bind an agnostic one", "W
  extends T binds nullable where T does", "a formal is solved from
  another's bound", "bounds on formals settle in dependency order",
  "every bound of a formal is checked", "null alone binds no agnostic
  formal", "null alone suggests a type argument only where one fits",
  "null alone or nothing binds a nullable formal's bound", "bare <T> is agnostic,
  and <T extends AnyValue> rejects nullable types"; testkit
  `flat-options` ("Bounds on formals", "Either or").

## Defaults

- **F9. No implicit bound** (`no-implicit-bound`). A bare `<T>` has no
  bound: it ranges over every value type, nullable or not, never `Void`
  (as now). `<T extends AnyValue>` is non-nullable, and `AnyValue?` no
  longer fits `AnyValue`. A formal that nothing binds binds `AnyValue` if
  it's bare, as now; its bound if it's non-nullable; its bound's
  non-null part under `?` if it's nullable (its bound, as `Bar?`); and
  what its bound binds where that's a formal. **Proposed:** with several
  bounds, it needs a type argument, as no one bound need fit the
  others. The message suggests the call with a bound that fits every
  other, made nullable where any bound is, and else none.

  ```temper
  let pick<S, T, W extends S & T>(s: S, t: T): List<W> { [] }
  pick(1, 2);
  // nothing binds W, which has several bounds; give it, as pick<Int32, Int32, Int32>(1, 2)
  ```

  *Tests:* "bare <T> is agnostic, and <T extends AnyValue> rejects
  nullable types", "null alone or nothing binds a nullable formal's
  bound", "a formal with several bounds that nothing binds needs a type
  argument".
- **F10. Parameter defaults** (`parameter-defaults`). A parameter with a
  default whose type is a `T` is an error, being `T?` underneath. One
  of type `U`, `V`, or `U?` is fine, and a `null` passed for it means
  "use the default", as for every defaulted parameter now, even for a
  `U`; that `null` binds nothing. So does any nullable argument there
  that is null, computed or not, even for a connected parameter of a
  non-nullable type (as core's `radix`); it's evaluated once, in order,
  and binds formals by its non-null part, so `g("c", maybeString())`
  binds `U` to `String`.

  ```temper
  let f<T>(x: T, y: T = x): List<T> { [x, y] }
  // A parameter of type T can't have a default, as T may be nullable; declare <T extends AnyValue> or <T extends AnyValue?>
  let g<U extends AnyValue>(x: U, y: U = x): List<U> { [x, y] }
  g("c", null);  // [c, c]
  ```

  *Tests:* "a default on an agnostic parameter is an error", "defaults
  on U and V parameters", "a U? parameter's null default, read or not",
  "a defaulted parameter binds by a nullable argument's non-null part";
  testkit `flat-options` ("Defaults").

## Core and std

- **F11. Core's and std's bounds** (`core-std-bounds`). These change;
  all else already fits, and no method moves out to an extension
  function.
  - `Mapper`'s `R`, `Accumulator`'s `A`, `Supplier`'s `T`, and
    `EntryMapper`'s `R` lose `extends AnyValue`. **Required,** as
    `listedMap<T, O>`, `Listed.reduce`, `listedReduceFrom`, and
    `mappedToListWith` bind them to agnostic formals; it also keeps
    `ls.map { … }` giving a `List<String?>`. `Void` stays out by the
    rule that no type argument is `Void`.
  - `Promise`'s and `PromiseBuilder`'s `R` lose it, as std net's
    `bodyContent(): Promise<String?>` needs. **Proposed:** the generator
    types' `YIELD` (`Generator`, `SafeGenerator`, `GeneratorResult`,
    `ValueResult`, `DoneResult`, `doneResult`, and the internal
    `GeneratorStep`, `GeneratorFnWrapper`, and `SafeGeneratorFnWrapper`)
    too, for the same reason: otherwise no `Generator<String?>` can be
    built.
  - std json's `OrNullJsonAdapter<T>` becomes `<T extends AnyValue>`
    (it writes `T?`); the adapters `@json` makes bind it only to
    non-nullable types.
  - Unchanged: `Equatable` and `MapKey` (non-nullable), and the
    agnostic `Listed`, `List`, `ListBuilder`, `Mapped`, `Map`,
    `MapBuilder` values, `Pair`, `Never`, `Queue`, `JsonAdapter`, and
    `ListJsonAdapter`; core's ten generic extensions (`Listed`'s `map`,
    `filter`, `reduce`, `reduceFrom`, `reduceFromIndex`, `join`, and
    `sorted`; `Map`'s `forEach`, `toListWith`, and `toListBuilderWith`);
    and `Predicate`, `Comparator`, `Consumer`, and `EntryConsumer`.

  Helpers returning `T?`, as `firstOrNull`, would have to be extension
  functions with their own non-nullable formals; none exists in core or
  std now, so none is needed.

  *Tests:* "core's callback roles take nullable results", "a Promise
  may hold a nullable value"; temper-frontend `core_capabilities.rs`;
  `settle-std/json.cases`' "OrNullJsonAdapter takes non-nullable types
  only"; testkit `flat-options` ("Nullable lists and callbacks"),
  `async-turns` (a `PromiseBuilder<String?>` completed with null), and
  `json-adapters`.

## Translation

- **F12. Flat on every backend** (`flat-translation`). A program gives
  the same output on every backend, and no backend sees a nested
  option: each gets a nullable formal `<V extends Bar?>` as its non-null
  part `<N extends Bar>`, each use of it an `N?`, and `?` only on
  non-nullable formals' types. So on optioning backends (Rust, C#), a
  nullable formal binds the un-optioned type. How each backend spells an
  option is its own, in the RFC's
  [implementation notes](claude-README.md#implementation-notes).

  Host code is outside these rules. A host whose generics allow it (as
  JSDoc's `@template` and Python's `TypeVar` do) may bind a nullable
  formal to the null type itself; that's harmless, since its values are
  still null or the formal's non-null part, and generated code never
  relies on how a host binds. A host that passes null for a non-nullable
  formal breaks the library's contract, as passing any wrong type does:
  hosts with nullness checking (Rust, C# nullable references, Java with
  NullAway, strict TypeScript) reject it, and elsewhere it fails as it
  would in a library written in that host. Generated code adds no
  run-time guard for it.

  ```temper
  let firstOrNull<U extends AnyValue>(ls: List<U>): U? { if (ls.isEmpty) { null } else { ls[0] } }
  console.log("${firstOrNull<String>([])} ${firstOrNull(["foo"])}");
  // logs: null foo
  ```

  *Tests:* testkit `flat-options` (every section) and
  `nullable-generics` ("Nested nullables", "Function types", "Nested
  function types", "Nullable formals", "Checks of non-nullable
  values"), with each backend's host `interop` test, which calls a
  nullable formal's function and class in its own idiom, and passes
  null in a list of `Int`s where its host's lists can hold one; temper-frontend `settle.rs`' backstop, which validates
  every settle case's code without errors in tmpl; temper-tmpl
  `text/generics.cases`' "a type parameter's T? only where T is
  non-nullable (T5)" and "bounds that are AnyValue, other type
  parameters, and several (T5)".

## Error messages

Each error names the formal and says how to fix it, as the examples
above show: add a bound (`extends AnyValue` or `extends AnyValue?`),
add or remove `?`, give a type argument, or pass another value. A
suggestion to change a formal's bound is left out where the formal is
core's or std's, builtins' among them, as `MapBuilder`'s `K`, or where
its bounds name it, as `<K extends MapKey<K>>`, which made nullable
would pass a nullable `K` to `MapKey`. A nullable formal passed where a
non-nullable one is wanted is told to drop its bounds' `?`, as
`<K extends MapKey<K>>` for `<K extends MapKey<K>?>`. Errors that were
there before, as a type that doesn't fit a bound, keep their messages.
Errors only, no warnings.

*Tests:* "a formal bounded by itself gets no fix that would pass it
nullable".

## Out of scope

- A declared type binding a formal, as `let s: String? = id(null)`
  giving `T = String?`; for now that `null` alone is still an error.
- `==` on bounded values, until RFC 670.
- Signature narrowing in overrides: overrides match exactly, as now.
- Variance: type formals are invariant, and `X` is assignable to `X?`
  only at the top level, never through type arguments (`List<String>`
  is no `List<String?>`), as now; the README's contravariance rule waits
  for variance to return, if it does.
- `Void` as a value type, and new helpers such as `firstOrNull`.
- A warning period: outside code, if any, gets the errors.
- An editor quick fix that applies a message's fix.
