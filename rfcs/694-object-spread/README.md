# Proposal: Object spread and `@data`

Author(s): Tom P., drafted with Claude Code (Claude Opus 5.5)

Last updated: 2026-12-24

Status: Implemented

Discussion at [#694](https://github.com/temperlang/temper/issues/694)
(split out of [#686](https://github.com/temperlang/temper/issues/686)).

## Abstract

- **Spread:** `{ ...old, x: 3 }` copies an object with some properties
  changed.
- **`@data`:** a checked promise that a class is plain data, which
  spreads require.

## Background

- Copying an immutable object with one change means naming every
  property, so code grows with the class instead of the change:

  ```temper
  let moved = { class: Point, x: p.x + 1, y: p.y, label: p.label }; // today
  let moved = { ...p, x: p.x + 1 };                                  // proposed
  ```

- JavaScript, Rust (`..old`), C# (`with`), and Kotlin (`copy`) all have
  a form of this.

## Specification

Each rule has a number, for reading order, and a name, which stays put
when rules are added or reordered: cite rules by name alone, as
`spread-meaning`, not by number. Each names its tests: settle cases in the compiler's
`crates/temper-frontend/tests/settle/types.cases`, quoted by name, and
"spreads", the shared testkit program run on every backend.

The examples use this class and value. Comments give what the
interpreter logs, or, after a line that's an error, its message:

```temper
@data class Point(x: Int, y: Int, label: String? = null) {
  public norm1(): Int { x + y }
}
let p = new Point(1, 2, "a");
```

### Spread

- **S1. Meaning** (`spread-meaning`). `{ ...old, a: e1, b: e2 }` is the
  object literal of `old`'s class that gives every constructor
  parameter: `a` and `b` as written, the rest read from `old` by name,
  as the written-out literal would read them. A `@data` class's
  properties are all public (S7 `data-properties`), so a spread never
  needs a private one.

  ```temper
  let moved = { ...p, x: p.x + 10 }; // y and label from p
  console.log("${moved.x} ${moved.y} ${moved.label ?? "-"} ${moved.norm1()}");
  // logs: 11 2 a 13
  ```

  *Tests:* "a spread copies the properties it doesn't give"; spreads.
- **S2. Order** (`spread-order`). Left to right, as if the spread were
  written out: `old` is evaluated once, before `e1`, then `e2`,
  whatever the constructor's parameter order. Each copied property is
  read at its parameter's place among the given values, as the
  written-out literal reads it, so a given value that changes a `var`
  of `old` is seen by the copies after it.

  ```temper
  let tell(n: Int): Int { console.log("${n}"); n }
  let make(): Point { console.log("old"); p }
  let r = { ...make(), y: tell(2), x: tell(1) };
  // logs: old, then 2, then 1
  @data class W(m: Int, var n: Int) {}
  let w = new W(1, 2);
  let bump(): Int { w.n = 5; 0 }
  let v = { ...w, m: bump() };
  console.log("${v.m} ${v.n}");
  // logs: 0 5
  ```

  *Tests:* "a spread reads each copy at its parameter's place"; spreads.
- **S3. Construction** (`spread-construction`). A spread builds a new
  object of `old`'s class, as the written-out literal would. A `@data`
  class has no constructor of its own (S8 `data-round-trip`), so
  nothing runs but storing the values: each is checked against its
  parameter's type when compiling (S5 `spread-types`), and a `null` for
  a parameter with a default gives the default, which S8
  `data-round-trip` makes `null` wherever a property can hold null. The
  copy is shallow:

  ```temper
  @data class Bag(n: Int, items: ListBuilder<Int>) {}
  let a = new Bag(0, new ListBuilder<Int>());
  let b = { ...a, n: 1 };
  b.items.add(5);
  console.log("${a.items.length}");
  // logs: 1
  ```

  *Tests:* spreads.
- **S4. Which spreads** (`spread-limits`). For now: exactly one spread,
  written first, of a value whose type is a `@data` class; that class
  is built, so a spread may name `class:` only as `old`'s own class.
  Anything else is an error.

  ```temper
  @data class Other(x: Int, y: Int) {}
  class Plain(public x: Int) {}
  let same = { class: Point, ...p, x: 0 };
  let a = { x: 5, ...p };
  // Only one spread, written first, is supported in an object literal for now
  let b = { ...new Plain(1) };
  // Spreads need a @data class; Plain isn't one
  let c(pn: Point?): Point { { ...pn } }
  // A spread needs a value of a class type, not Point?
  let d = { class: Other, ...p };
  // A spread of Point builds Point, so class: may name only Point, not Other
  ```

  *Tests:* "spreads report what they can't copy", "a spread names its
  class only as old's", "a spread of a value whose type is unknown
  reports only why".
- **S5. Types** (`spread-types`). The result is checked against the
  type wanted as the written-out literal would be, with the same
  messages. So is each given property: naming one the class lacks is an
  error, which suggests a close name or lists the class's properties.

  ```temper
  @data class Other(x: Int, y: Int) {}
  let unlabeled: Point = { ...p, label: null };
  let e: Other = { ...p };
  // Cannot assign to Other from Point
  let f = { ...p, z: 3 };
  // Point has no property `z`; did you mean `x`?
  let h = { ...p, color: 3 };
  // Point has no property `color`; it has `x`, `y`, and `label`
  let g = { ...p, x: "s" };
  // Expected subtype of Int32, but got String
  ```

  *Tests:* "a spread that doesn't fit the type wanted reports as its
  literal does", "spreads report what they can't copy".
- **S6. `orelse` in properties** (`spread-orelse`). Any property's
  value may use `orelse`, not just the first one's:

  ```temper
  let f(): Int throws Bubble { bubble() }
  let q = { ...p, x: f() orelse -1, y: f() orelse -2 };
  console.log("${q.x} ${q.y}");
  // logs: -1 -2
  ```

  *Tests:* parser cases (`edge-cases.cases`); REPL `basics.cases`.

### `@data`

Each broken rule is an error naming it.

- **S7. Properties** (`data-properties`). Each constructor parameter is
  a property, public whether or not it says so; `private` or
  `protected` is an error. There are no other instance properties. In
  an `@imu @data` class, no property is a `var`. `Point`'s `x` is
  public, so `p.x` reads it anywhere.

  ```temper
  @data class Hidden(private n: Int) {}
  // @data class Hidden's property n must be public
  @data class Extra(n: Int) { public twice: Int = n * 2; }
  // @data class Extra may declare only its constructor's properties, methods, and statics, not property twice
  @imu @data class Frozen(var n: Int) {}
  // @data class Frozen's property n can't be a var, as the class is @imu
  ```

  *Tests:* "@data classes keep to their rules", "@data properties are
  public by default".
- **S8. Construction** (`data-round-trip`). No custom constructor. A
  `@data` object round-trips: constructing it from its own properties
  gives the same values. Passing `null` to a parameter with a default
  gives the default, so a property that can hold null may default only
  to `null`. A `var` can hold null if its type may (nullable, or a
  type parameter); any other property, only if its default may give
  null.

  ```temper
  @data class Tagged(var tag: String? = null, n: Int = 0) {}
  @data class Reset(var n: Int? = 5) {}
  // @data class Reset's property n can hold null, so it may default only to null: rebuilding a Reset from its properties would turn its null into the default
  ```

  *Tests:* "@data classes keep to their rules", "a @data property that
  can hold null may default only to null", "@data defaults that can't
  give null are fine".
- **S9. Everything else** (`data-members`). Methods (with explicit
  visibility), supertypes, and statics (methods, and properties, `let`
  or `var`) are allowed. Statics are the class's, not its objects', so
  spreads and round trips never touch them.

  ```temper
  interface Shape { area(): Int; }
  @data class Square(side: Int) extends Shape {
    public static unitSide: Int = 1;
    public area(): Int { side * side }
    public static unit(): Square { new Square(Square.unitSide) }
  }
  let s = { ...Square.unit(), side: 3 };
  console.log("${s.area()} ${Square.unitSide}");
  // logs: 9 1
  @data class Loose(n: Int) { twice(): Int { n * 2 } }
  // Members of class Loose require explicit visibility: [.twice(...)]
  ```

  *Tests:* "@data methods and hidden properties still need their
  visibility", "spreads with other decorators and shapes", "a @data
  class's statics are the class's, not its objects'".
- **S10. Where** (`data-classes-only`). Only on classes, and not on
  `@connected` ones.

  ```temper
  @data interface Face {}
  // @data applies only to classes, not interface Face
  @connected @data class Hosted(n: Int) {}
  // @data class Hosted can't be @connected
  ```

  *Tests:* "@data applies only to classes".

## Implementation notes

Worked out while building it, on the `object-spread` branch.

- **Lowering (S1 `spread-meaning`, S2 `spread-order`):** `do { let
  spread#1 = old; new C(…) }` on every backend. Where `old` is a name
  nothing can reassign (a parameter, `this`, or a non-`var` local or
  top-level name, not narrowed by a check) and something is copied,
  there's no temporary: `new C(old.a, e)`, as written by hand. A spread
  that gives every property keeps the temporary, so reading `old` is
  still checked (an unassigned `let` is still reported). A given value
  that's out of parameter order goes into a temporary first, so S2
  `spread-order` holds.
- **tmpl marks (S1 `spread-meaning`, S7 `data-properties`, S8
  `data-round-trip`):** copies carry a `SPREAD_COPY` mark. Two
  validator rules check them:
  - **C4:** each mark copies its own class's field, from a local, a
    module `let`, or `this`, which nothing assigns between the copies'
    reads and the object's construction: not a module `var` (a call
    could assign it), nor a local that the constructor call's arguments
    assign. A local `var` they don't assign is fine, as a `let` whose
    value may jump (`return`, `break`) is lowered to a `var` assigned in
    each branch;
  - **C5:** a `@data` class's constructor only stores each parameter in
    its field.
- **Native copies (an optimization, never a change of meaning):** only
  for `@data` classes without `var`, since a given value could otherwise
  change `old` between reads.
  - **Rust:** struct update, `C(Arc::new(CStruct { a: e, ..(*old.0).clone() }))`,
    in the class's own module only; elsewhere, the constructor call.
  - **C++:** `std::make_shared<C>(*old)` and then field assignments.
  - **The rest:** the constructor call, which reads like a careful
    hand-written copy.
  - If a parameter has no same-named field, there's no native copy, just
    the constructor call.
- **Host forms (provisional):** a spread's form for host code, to prove
  the point, to be revisited with host-facing names (RFC 676); other
  backends to follow.
  - **Java:** a static `from(old)` on a `@data` class's `Builder` (two
    or more parameters, none named `from`),
    `Point.Builder.from(p).x(3).build()`. Users can't add members to
    `Builder`, so nothing clashes.
  - **JavaScript:** `with(changes)` on a `@data` class with `static
    new`, `p.with({ x: 3 })`; a key left out or `undefined` keeps a
    property, and `null` is passed on, as a spread's is. A member named
    `with` is `with_`, a keyword's escape.
- **Host compatibility:** adding a property adds a constructor
  parameter. A new last one with a default keeps positional host calls
  working except in Rust; Python's and C#'s named arguments,
  JavaScript's `.new`, and Java's `Builder` cope with a new optional one
  anywhere.
- **Parser (S6 `spread-orelse`):** a `:` after a comma in `{ }` binds
  like the first property's, but only in a list whose first entry is a
  property, a spread, or a one-word shorthand. That keeps `let x: Int, y: Int;`
  inside blocks a declaration. A comparison with main's parser over
  1,939 Temper files found only former parse errors changed.
- **Generic classes (S5 `spread-types`):** a spread whose given values
  bind a type parameter two ways depends on the general fix for such
  calls on another branch; checked once both merge.
- **Backend fixes found by the shared tests:** Rust now ends `if` chains
  that end in a value or panic as tail values. Lua no longer assigns
  `error("panic")`.

## Rationale

- **Sugar for an object literal:** one meaning, one lowering, no new
  runtime, checked as the written-out literal is.
- **`@data` required:** a spread reads properties by constructor
  parameter name, which is only reliable when the class promises its
  properties *are* its parameters. Alternatives:
  - **Any class with readable same-named properties:** structural and
    surprising (getters, renames). Deferred to #686, and relaxing to it
    later is backward compatible. For example, `{ ...d, y: "b" }` of

    ```temper
    class D {
      private x_: String;
      public y: String;
      public constructor(x: String, y: String) { this.x_ = x; this.y = y; }
      public get x(): String { x_ }
    }
    ```

    would read the getter `x` and pass it to the constructor's `x`,
    which match by name only. A spread never reads a private property,
    inside the class or out, so its meaning doesn't depend on where
    it's written.
  - **No checks:** wrong copies on some classes.
- **Defaults (S8 `data-round-trip`):** round-tripping is `@data`'s own promise, and
  spreads rely on it to give the same values as writing every property
  out from `old`.
- **Not `@connected` (S10 `data-classes-only`):** Temper can't check that a host
  implementation keeps `@data`'s promise.
- **One spread, first:** several spreads, or spreads after properties,
  raise ordering and conflict questions; they can come later.
- **Rejected:**
  - generated `copy`/`with` methods, since they need named arguments,
    which Temper keeps to object literals;
  - per-property withers, which mean N generated methods and chained
    intermediate objects.

## Compatibility

- New syntax and a new decorator only; existing programs mean the same.
- Rust's output changed: `if` chains ending in a value or panic are now
  tail values (Wherewith's Rust output changed this way; its tests
  pass).

## Testing

- A shared `spreads` program on the interpreter and all seven backends:
  `this`, generics, sealed smart casts, `if` values, function literals,
  `orelse`, `await`.
- `@data` classes spread across modules and libraries.
- Settle, parser, REPL, and tmpl validator cases.
- A parse comparison with main over 1,939 Temper files: only former
  parse errors changed.
- Surveyed libraries' generated code compared before and after.

### Order of evaluation (S2 `spread-order`)

For the `spreads` program: `++` shows the given values are evaluated in
written order, not parameter order.

```temper
@data class C(
  public a: Int32,
  public b: Int32,
  public c: Int32,
  public d: Int32,
  public e: Int32,
) {
  public toString(): String { "C(${a}, ${b}, ${c}, ${d}, ${e})" }
}

do {
  let oneTwoThreeFourFive = new C(1, 2, 3, 4, 5);
  let j = 10;
  let spreadOutOfOrderProps = {
    ...oneTwoThreeFourFive,
    e: j++,
    d: j++,
    c: j++,
  };
  console.log("${spreadOutOfOrderProps}");
  //!logs "C(1, 2, 12, 11, 10)"
}
```

## Documentation

- `docs/language/builtins.md`: `@data` and spreads.
- Release notes, and the typing notes.

## Open issues

### Several spreads, or spreads after properties

Implemented: one spread, before any properties.

Could in future allow multiple spreads with last-property wins rule or
error on overlap not resolved by an explicit property following.

### Building a different class from a spread

(`{ class: Point3, ...p2, z: 6.0 }`) or by target typing
(`let p: Point3 = { ...p2, z: 6.0 }`). Both are errors today, so
either can come later compatibly, within one boundary: **a different
class is built only when one is named or the target is a class.**
Classes can't be subclassed, so a spread value fits only its own class
or that class's interfaces; for an interface target (`let s: Shape =
{ ...p2 }`), or none, the spread's own class stays, as today.

----

Implemented only building same class, but can relax the error.

Decided on a mental model where a spread contributes properties not contributed elsewhere,
and the picking of a constructed type is based on the totality of properties.

We could include a syntax for subtracting properties from a spread.

### Native host data shapes for `@data`: records, dataclasses, and Python's `dataclasses.replace`

Decision: No action taken

### Lua fast construction for trivial constructors, which would help spreads and object literals alike

Decision: No action taken

### A spread changing a type argument (`{ ...p, second: "s" }` for a `Two<Int>`)

Deferred until the general fix for type parameters bound two ways lands.

### Spread ergonomics in translations

Translated code builds a whole new object for a spread: C#, Java, JS,
Python and Lua construct it from every property, and C++ copies then
assigns.  Rust uses its own struct update syntax, but only within the
same module.  For host code, Java and JS have provisional host forms
(see *Host forms* above); C#, Python, Lua, C++ and Rust outside the
module don't yet.  Temper's spread goes on the left, the opposite of
Rust's, which keeps the JS style that Temper leans towards and that
[#686](https://github.com/temperlang/temper/issues/686) may extend.

Decision: other backends' host forms come with host-facing names
(RFC 676).
