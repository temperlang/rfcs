# Flat options: distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-16, for
[#684](https://github.com/temperlang/temper/issues/684), from the
[README](../README.md) and Tom's [census](claude-initial-thoughts.md).
Complete against Temper's `main`: every change the proposal makes is
one of these rules. Cite rules by name alone, as `three-kinds`.
**Proposed:** marks what the README doesn't decide, for Mike to confirm.

*Tests:* lines name settle cases in `crates/temper-frontend/tests/settle/`
(`types.cases` unless another file is named), testkit programs
(`crates/temper-be-testkit/programs/`, run on every backend), and Rust
tests by name.

Names: `T` is an agnostic type formal, `U` a non-nullable one, `V` a
nullable one; `Foo` and `Bar` are classes, with `Foo extends Bar`.

**Model.** Temper's `?` flattens: `X??` is `X?`. So every type is either
a non-nullable `X` or `X?` for exactly one non-nullable `X`, which is
what makes `X?` translate exactly to `Option<X>`. An agnostic `T` is the
one type whose form is unknown. A nullable formal `<V extends Bar?>` is
a non-nullable formal `<N extends Bar>` under `?`: every `V` means `N?`,
as the Rust translation `Option<V>` with `V: Bar` shows. `N` is never
written and never named in messages, which speak of `V`. Narrowing,
nullable bounds, and bindings below follow from this model.

## Kinds

- **F1. Three kinds** (`three-kinds`). Each type formal is one kind,
  from its `extends` clause alone:
  - *agnostic*: no bound, or only bounds that are agnostic formals;
  - *nullable*: every bound is `X?`, or a nullable formal;
  - *non-nullable*: every bound is a type without `?` that isn't a
    formal, or a non-nullable formal.

  `U?` as a bound is nullable, though `U` isn't.

  ```temper
  let f<A, N extends AnyValue?, NN extends Bar, A2 extends A, N2 extends N, NN2 extends NN, N3 extends NN?>(): Void {}
  // A, A2 agnostic; N, N2, N3 nullable; NN, NN2 non-nullable
  ```

  *Tests:* "type formals are agnostic, nullable, or non-nullable by
  their bounds", "a bound that's a formal gives its kind".
- **F2. Pick a lane** (`pick-a-lane`). Bounds of different kinds are
  an error.

  ```temper
  let f<T extends Foo & Bar?>(x: T): Void {}
  // T mixes nullable and non-nullable bounds; pick a lane: make every bound nullable, as Foo? & Bar?, or none
  ```

  *Tests:* "mixed nullable and non-nullable bounds: pick a lane".
- **F3. No cyclic bounds** (`no-cyclic-bounds`). A formal whose bounds
  lead back to itself, directly, through `?`, or through other formals,
  is an error, reported on each formal in the cycle.

  ```temper
  let f<A extends A, B extends B?, C extends D, D extends C>(): Void {}
  // A's bound leads back to A; bound it by a type that isn't one of these formals (and so for B, C, and D)
  ```

  *Tests:* "cyclic bounds: direct, through ?, and indirect".
- **F4. Nullable bounds** (`nullable-bounds`). **Proposed:** a nullable formal may
  have several bounds, all nullable (`pick-a-lane`). Under the model,
  `<V extends Foo? & Bar?>` is `<N extends Foo & Bar>` used as `N?`, so
  the intersection is only `N`'s bounds, as for a non-nullable
  `<U extends Foo & Bar>`, and is never a value's written type. Once
  narrowed (`nullable-narrowing`), a `V` has the members of every bound.

  ```temper
  interface Named { public name(): String; }
  interface Sized { public size(): Int; }
  let f<V extends Named? & Sized?>(v: V): String {
    if (v != null) { "${v.name()}: ${v.size()}" } else { "none" }
  }
  ```

  *Tests:* "a nullable type formal may have several nullable bounds",
  "a narrowed V has the members of each bound".

## Types

- **F5. No `T?`** (`agnostic-no-question`). `T?` is an error, as `T`
  may already be nullable. So is a `T?` that inference would make:
  **Proposed:** `x ?? null`, `f() orelse null`, `if (c) { x } else
  { null }` for an `x: T`, and `getOr(k, null)` on a `Map<K, T>` or
  `Listed<T>` (whose call's type is the join, `T?`), reported at that
  expression. On a receiver of `Int`, `U`, or `V`, `getOr(k, null)`
  stays legal (`Int?`, `U?`, `V`). `U?` is a type
  like any other.

  ```temper
  let firstOrNull<T>(ls: List<T>): T? { null }
  // T? isn't allowed, as T may itself be nullable; declare <T extends AnyValue> to use T?
  let ok<U extends AnyValue>(ls: List<U>): U? { null }
  ```

  *Tests:* "agnostic T? is an error", "orelse null, ?? null, and an if
  with a null branch on an agnostic T are errors there", "U? is a type".
- **F6. No `V?`** (`nullable-no-question`). `V?` is an error (Mike's
  decision). Under the model it's harmless, `N??` being `N?`, so the
  error is only style and could be lifted later.

  ```temper
  let f<V extends Bar?>(v: V): V? { v }
  // V is already nullable; write V
  ```

  *Tests:* "nullable V? is an error".

## Null checks and narrowing

- **F7. Null checks by kind** (`null-checks`). `== null`, `!= null`,
  `??`, `?.`, and `is X?` are errors on a `T` and on a `U`, and allowed
  on a `U?` and a `V`.

  ```temper
  let f<T, U extends Bar, V extends Bar?>(t: T, u: U, uq: U?, v: V): Void {
    if (t != null) {}
    // Can't check whether a T is null, as T may or may not be nullable; declare <T extends AnyValue?> to check
    if (u != null) {}
    // A U is never null; remove the check, or use U? where it may be
    if (uq != null && v != null) {}
  }
  ```

  *Tests:* "null checks on agnostic T are errors", "null checks on
  non-nullable U are errors", "null checks on U? and nullable V are
  allowed". Testkit `generic-null-checks`' checks on a bare `T` become
  error cases here, and its other checks move to `flat-options`.
- **F8. Narrowing a nullable formal** (`nullable-narrowing`).
  **Proposed:** where a
  `v: V` is known not null (as any local is narrowed today), it is an
  `N`, `V`'s non-null part: it has the members of `V`'s bounds without
  `?`, following a bound that's a formal (`T extends U?` narrows to
  `U`), and since `N <: N? = V`, it is still a `V`. So
  `if (a != null) { a } else { b }` is a `V`, with no rule of its own.

  ```temper
  let firstNonNull<U extends AnyValue, T extends U?>(ls: List<T>): U {
    for (let el of ls) { if (el != null) { return el; } }
    panic()
  }
  let eitherOr<V extends AnyValue?>(a: V, b: V): V { if (a != null) { a } else { b } }
  ```

  *Tests:* "a checked nullable V is its bound without ?, and still a V",
  "narrowing follows a bound that's a formal"; testkit `flat-options`.

## Bindings

The README's 15-row table, as rules. "Written" means a type argument
written out, as `I<Foo>`; "inferred" means one inference picks.

- **F9. Agnostic formals bind anything** (`agnostic-bindings`). A `<T>`
  binds `Foo`, `Foo?`, and a reference to a formal of any kind.

  ```temper
  class C<W extends Foo?>(public w: W) { public ls(): List<W> { [w] } }
  ```

  *Tests:* "an agnostic formal binds any type or formal".
- **F10. Non-nullable formals bind non-nullable types**
  (`non-nullable-bindings`). A `<U extends Bar>` binds `Foo` and a
  non-nullable formal; `Foo?`, an agnostic formal, and a nullable formal
  are errors.

  ```temper
  let g<U extends Bar>(u: U): U { u }
  let h<W>(w: W): Void { g(w); }
  // <U extends Bar> is non-nullable and can't bind W, which may be nullable; declare <W extends Bar>
  g<Foo?>(null);
  // <U extends Bar> is non-nullable and can't bind Foo?; pass a Foo, or declare <U extends Bar?>
  ```

  *Tests:* "a non-nullable formal binds only non-nullable types and
  formals".
- **F11. Nullable formals bind nullable types** (`nullable-bindings`).
  A `<V extends Bar?>` binds `Foo?` and a nullable formal. A `Foo`, or a
  non-nullable formal `W`, is an error written (with `?` as the fix) and
  promoted to `Foo?` or `W?` inferred. An agnostic formal is an error
  either way.

  ```temper
  eitherOr("a", "b");            // V = String?
  eitherOr<String>("a", "b");
  // <V extends AnyValue?> is nullable; write String?
  let k<W>(w: W): W { eitherOr(w, w) }
  // <V extends AnyValue?> can't bind W, which may or may not be nullable; declare <W extends AnyValue?>
  ```

  *Tests:* "a nullable formal binds nullable types, and promotes
  inferred non-nullable ones", "a written non-nullable binding of a
  nullable formal says to add ?", "a nullable formal can't bind an
  agnostic one".
- **F12. Formals bounded by formals** (`bounds-on-formals`).
  **Proposed:** in `<T, W extends T>`, when `T` binds a nullable type,
  `W` must too, since generic code can't wrap a `W` where a `T` is
  wanted: written, an error; inferred, promoted. **Proposed:** a formal
  bound only through another's bound is solved from it: `T = String?`
  with `<U extends AnyValue, T extends U?>` gives `U = String`.

  ```temper
  let pair<T, W extends T>(t: T, w: W): List<T> { [t, w] }
  pair<String?, String>(null, "a");
  // W extends T, which binds String?, so W must be nullable too; write String?
  console.log(firstNonNull([null, "foo"]));  // U = String
  // logs: foo
  ```

  *Tests:* "W extends T binds nullable where T does", "a formal is
  solved from another's bound".

## Values of agnostic type

- **F13. What an agnostic value allows** (`agnostic-values`).
  **Proposed:** only what translates without knowing whether `T` is an
  option.
  - Allowed: storing, returning, and passing a `t` where a `T` is
    wanted, or as a type argument.
  - Errors: `==` and `!=` between `T`s, and `"${t}"` (out of scope for
    now: Rust would need a trait bound on each formal that compares or
    shows its values; allowing them later is compatible); `null-checks`
    on `t`; method calls; `is` and `as` (a test of
    `Some(x)` must look inside an option generic code can't see); and
    `t` as another type, as `AnyValue` or `AnyValue?` (converting needs
    to know whether to wrap).

  ```temper
  let f<T>(a: T, b: T): String {
    let x: AnyValue? = a;
    // A T can't be used as AnyValue?, as T may or may not be nullable; declare <T extends AnyValue> or <T extends AnyValue?>
    if (a is Foo) {}
    // Can't check a T's type with is or as, as T may be nullable; declare <T extends AnyValue> or <T extends AnyValue?>
    a == b
    // Can't compare T values, as T may or may not be nullable; pass a Comparator<T> to compare them
    "${a}"
    // Can't show a T in a string, as T may or may not be nullable; pass a Mapper<T, String> to show it
  }
  ```

  *Tests:* "agnostic values: pass and store", "agnostic values: no
  ==, interpolation, methods, is, as, or other types"; testkit `flat-options`
  ("Agnostic values").

- **F13a. What a bounded value allows** (`bounded-values`).
  **Proposed:** a value of a nullable or non-nullable formal has its
  bounds' members (`nullable-narrowing` once checked), but:
  - `==` and `!=` with it as an operand are errors for now, even with a
    bound such as `Equatable<U>` or `MapKey<U>`, unless the other
    operand's class has an `==` that takes it, as `bar == u` for
    `<U extends Bar>`. How a bound gives a formal its operators is
    [RFC 670](../../670-type-associated-operators/README.md)'s to settle,
    so this waits for it; allowing it later is compatible. A null check
    (`null-checks`) isn't a comparison.
  - `"${u}"` calls a `toString()` taking nothing and giving a `String`
    that one of its bounds has: the first such bound in order, following
    bounds that are formals. A `V` shows as `null` where it's null.
    Without such a bound, it's an error.

  ```temper
  let same<U extends MapKey<U>>(a: U, b: U): Boolean { a == b }
  // Can't compare U values, as U is a type formal; pass a Comparator<U> to compare them
  let show<U extends AnyValue>(u: U): String { "${u}" }
  // Can't show a U in a string, as no bound of U has a toString(); pass a Mapper<U, String> to show it
  interface Shown { public toString(): String; }
  let label<U extends Sized & Shown, W extends U>(w: W): String { "${w}" }
  ```

  *Tests:* "a bounded formal's values: no == or != yet", "a bounded
  formal's values show by a bound's toString()", "a bounded formal's
  values without a toString() don't show"; testkit `flat-options`
  ("Several bounds").

## Defaults

- **F14. No implicit bound** (`no-implicit-bound`). A bare `<T>` has
  no bound: it ranges over every value type, nullable or not, never
  `Void` (as now). `<T extends AnyValue>` is non-nullable, and
  `AnyValue?` no longer fits `AnyValue`. **Proposed:** `null` alone
  binds no formal; an agnostic formal that only `null`s would bind is
  an error asking for an explicit type argument, rather than binding
  `AnyValue?`, which says nothing and translates poorly. An agnostic
  formal that nothing at all binds binds `AnyValue`, as now.

  ```temper
  let id<T>(x: T): T { x }
  let a = id(null);
  // null alone doesn't bind T; give it, as id<String?>(null)
  let b = id<String?>(null);
  ```

  *Tests:* "bare <T> is agnostic, and <T extends AnyValue> rejects
  nullable types", "null alone binds no agnostic formal".
- **F15. Defaults need a nullable or non-nullable type**
  (`parameter-defaults`). A parameter with a default whose type is a
  `T` is an error, being `T?` underneath. One of type `U` or `V` is
  fine. Where the parameter's type admits `null` (a `V`, or a `U?`), a
  `null` passed means "use the default", as everywhere now; passing
  `null` for a `U` is a type error, as for any non-nullable type.

  ```temper
  let f<T>(x: T, y: T = x): List<T> { [x, y] }
  // A parameter of type T can't have a default, as T may be nullable; declare <T extends AnyValue> or <T extends AnyValue?>
  let g<T extends AnyValue?>(x: T, y: T = x): List<T> { [x, y] }
  ```

  *Tests:* "a default on an agnostic parameter is an error", "defaults
  on U and V parameters"; testkit `flat-options` ("Defaults", on Rust
  and C# too).

## Core and std

- **F16. Core's and std's bounds** (`core-std-bounds`). These change;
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
    `ListJsonAdapter`.

  Core's ten generic extensions (`Listed`'s `map`, `filter`,
  `reduce`, `reduceFrom`, `reduceFromIndex`, `join`, and `sorted`;
  `Map`'s `forEach`, `toListWith`, and `toListBuilderWith`) keep their
  agnostic formals, as do `Predicate`, `Comparator`, `Consumer`, and
  `EntryConsumer`.

  Helpers returning `T?`, as `firstOrNull` or `firstNonNull`, would have to be extension functions with their own
  non-nullable formals; none exists in core or std now, so none is
  needed.

  *Tests:* "core's callback roles take nullable results", temper-frontend
  `core_capabilities.rs`; `settle-std/json.cases`' "OrNullJsonAdapter
  takes non-nullable types only"; "a Promise may hold a nullable
  value"; testkit `json-adapters`.

## Translation

- **F17. Flat on every backend** (`flat-translation`). No backend
  sees a nested option. On optioning backends (Rust, C#), a nullable
  formal binds the un-optioned type, and each use of it is an option.
  A program gives the same output on every backend.

  ```temper
  let firstOrNull<U extends AnyValue>(ls: List<U>): U? { if (ls.isEmpty) { null } else { ls[0] } }
  console.log("${firstOrNull<String>([])} ${firstOrNull(["foo"])}");
  // logs: null foo
  ```

  *Tests:* testkit `flat-options` ("First or null", "Either or",
  "First non-null"); temper-tmpl's validator rejects `Nullable(TypeParam
  p)` for a `p` that isn't non-nullable (a negative test).

## Error messages

Each error names the formal and says how to fix it, as the examples
above show: add a bound (`extends AnyValue` or `extends AnyValue?`),
add or remove `?`, or remove the check. An editor quick fix offers the
bound. Errors only, no warnings.

## Out of scope

- Signature narrowing in overrides: overrides match exactly, as now.
- Variance: type formals are invariant, and `X` is assignable to `X?`
  only at the top level, never through type arguments (`List<String>`
  is no `List<String?>`), as now; the README's contravariance rule waits
  for variance to return, if it does.
- `Void` as a value type, and new helpers such as `firstOrNull`.
- A warning period: outside code, if any, gets the errors and the quick
  fix.
