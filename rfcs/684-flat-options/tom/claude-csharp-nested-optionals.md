# C#: nested optionals, the options

By Claude Code (Claude Opus 5.5), 2026-12-17, for
[#684](https://github.com/temperlang/temper/issues/684). Compares ways
to finish the C# backend's last nested-optionals case, to show that a
total solution exists before one is chosen. It replaces the "general
fix" parts of [the earlier note](claude-csharp-nested-nullables.md).

Every C# snippet here was compiled with the .NET 6 SDK (C# 10, as the
generated libraries' `net6.0` uses), and the runtime claims were run.
The proposed `Optional<T>` API was also run on .NET 10 and published
with NativeAOT (.NET SDK 10.0.405, linux-x64), as was option 5's
runtime. Snippets are cut down from those files: bodies are shortened,
and std's `JsonAdapter` is a two-method stand-in with the same shape.

## Summary

- **The problem:** a generic declaration whose `U` is used both bare and
  as a `U?` inside another type (`List<U?>`) can't be called from code
  that knows `U`. Generic code writes that `U?` as `Optional<U>`, the
  caller as `int?` or `string?`, and C# can't convert a list of one to a
  list of the other.
- **Recommended: option 3,** one rule. A top-level `X?` stays as today:
  C#'s own `X?`, or `Optional<U>` for an unconstrained generic `U?`.
  Any `X?` inside a type argument or function type is always
  `Optional<X>`, in concrete and generic code alike. Unwrapped mode goes
  away.
- **Why:** it's total, sound (nothing converts, so builders alias), and
  signature-local: a declaration's C# shape depends only on how its own
  types are written, so it's stable under RFC 677. It's also errkinds'
  principle: one uniform form inside containers, and the host's
  convenient form only at the top level.
- **What it costs, counted:** of 1,841 public C# signatures in std and
  the six showcase libraries, one changes: std's hand-written
  `INetResponse.BodyContent`, `Task<string?>` to
  `Task<Optional<string>>`. None of the libraries' do. For scale, 211
  have a top-level nullable, and those stay as they are
  ([counts](#counts)).
- **A better `Optional<T>` for hosts:** a typeless `Optional.None`,
  `OrNull()` for both kinds of type, `TryGet`, `Or`, and cheap views
  that convert whole lists and dictionaries both ways. The implicit
  conversion from `T` stays, so hosts pass plain values and nulls, and
  the lambda `default` trap is documented
  ([host API](#a-better-optionalt-for-hosts)).
- **Not chosen: option 5,** a companion type parameter `UOrNull`. It's
  also total, and keeps `List<int?>` idiomatic, but it adds type
  parameters, a runtime check, and a rule for classes. We'd revisit it
  if nested nullables became common in public APIs.
- **DotNext:** don't depend on it (net10.0 only, fast-moving). Keep
  matching its member names where the meaning is the same
  ([DotNext](#dotnext)).

## The problem

Four representative Temper declarations: a generic function, a generic
class, a bare `U` inside a type argument, and std's supertype case.

```temper
export let pick<U extends AnyValue>(x: U, ls: List<U?>): U { ls[0] ?? x }

export class Box<U extends AnyValue>(public item: U) {
  public all(): List<U?> { [item, null] }
}

export let compact<U extends AnyValue>(ls: List<U?>): List<U> {
  let b = new ListBuilder<U>();
  for (let x of ls) { if (x != null) { b.add(x); } }
  b.toList()
}

// std/json
export class OrNullJsonAdapter<T extends AnyValue>(
  private adapterForT: JsonAdapter<T>,
) extends JsonAdapter<T?> { … }
```

What the backend writes today, in short:

```csharp
public static U Pick<U>(U x, IReadOnlyList<Optional<U>> ls)
public IReadOnlyList<Optional<U>> All()                    // in Box<U>
public static IReadOnlyList<U> Compact<U>(IReadOnlyList<Optional<U>> ls)
public class OrNullJsonAdapter<T> : IJsonAdapter<Optional<T>>
```

A caller that knows `U` has the C# types `IReadOnlyList<int?>` and
`IReadOnlyList<string?>` for `List<Int?>` and `List<String?>`:

```csharp
IReadOnlyList<int?> ls = new int?[] { null };
Now.G.Pick<int>(1, ls);
// error CS1503: cannot convert from 'IReadOnlyList<int?>'
//   to 'IReadOnlyList<Optional<int>>'
Mock.IJsonAdapter<int?> a = new Now.OrNullJsonAdapter<int>(new Mock.IntAdapter());
// error CS0266: cannot implicitly convert 'OrNullJsonAdapter<int>' to 'IJsonAdapter<int?>'
```

For the first three, the compiler reports "not yet". The fourth slips
past that check (t1869): `@json export class Rec(public b: List<Int?>)`
builds in Temper today, and its C# fails in `csc` with these same two
errors, for `List<String?>` fields too (t1314).

Three facts of C# make this hard:

1. **An unconstrained `U?` is only an annotation.** With `U = int` it's
   `int`, which can't hold null. `where U : notnull` changes nothing:
   `Wrap<U>(U x): IReadOnlyList<U?>` gives `IReadOnlyList<int>` for an
   `int` (CS0266 against `IReadOnlyList<int?>`). That's why the backend
   uses `Optional<U>`.
2. **Generic types don't convert.** C#'s variance (`out T`) covers only
   reference conversions, and `int?` to `Optional<int>` isn't one. A
   single value converts at a call's top level (the backend already
   does this), but a list, a function, or an adapter of values can't.
   Copying a list would break aliasing: a callee's writes to a copied
   `ListBuilder<Int?>` never reach the caller's (checked: the host sees
   1 item, the callee 2).
3. **Overloads and classes can't differ only by constraints:** CS0111
   for two `Wrap<U>(U x)` with `where U : struct` and `where U : class`,
   and CS0101 for two such `Box<U>` classes.

**Which declarations.** Since RFC 684, the problem is limited to
non-nullable formals that aren't class-bounded (`extends AnyValue`,
`MapKey`, `Equatable`) whose owner has both a bare `U` and a `U?` inside
a type argument or function type. Those that never use `U` bare already
work ("unwrapped" mode: `U` binds `int?`, and `U?` is C#'s own). The
shapes: `pick(x: U, ls: List<U?>)`, `tryMap(x: U, f: Mapper<U, U?>)`,
`Box<U>.all(): List<U?>`, `pairUp(a: A, b: B): Pair<A, B?>`,
`compact(List<U?>): List<U>`, and `OrNullJsonAdapter`. None of the six
showcase libraries has one. std has one, and `@json` reaches it.

## The rule

**Today** (checked in `temper-be-csharp`'s `ty` and `is_optional`, and
in the outputs counted below):

- `Int?` is `int?`, `String?` is `string?`, and a Temper class's `Foo?`
  is `Foo?`, wherever they appear.
- A generic `U?` is `Optional<U>` wherever it appears, if `U` is
  non-nullable and not class-bounded. A class-bounded `U`'s (`where U :
  class, IShown`) is `U?`. An unwrapped `U`'s is `U?`, with `U` bound to
  `int?` for `Int`.
- Where a generic callee's top-level `U?` meets a concrete value, the
  call converts: `Optional<int>.None` for a null literal, else
  `Optional.Of<int>(x)`; and a result by `Optional.ToNullable<int>(r)`
  for a value type, else `Optional.OrNull<string>(r)`. Inside generic
  code, a `U` becomes a `U?` by `Optional<T>`'s implicit conversion from
  `T`.

**The rule:** a top-level `X?` (a parameter's, a result's, a property's
or field's, or a local's type) stays as today. Any `X?` inside a type
argument or a function type is always `Optional<X>`: `List<Int?>` is
`IReadOnlyList<Optional<int>>`, `Promise<String?>` is
`Task<Optional<string>>`, a class-bounded `List<U?>` is
`IReadOnlyList<Optional<U>>`, and a nullable formal given a nullable
type, `Queue<Int?>`, is `Queue<Optional<int>>` (so its `T` results are
`Optional<int>` too).

**What changes in the backend:** unwrapped mode and the nested-optionals
"not yet" check go, and nested nullables print as `Optional<X>`. No
call needs a new conversion, as both sides of every call now write a
nested `X?` the same way. Dropping the implicit conversion
([below](#a-better-optionalt-for-hosts)) means a generic `U` becoming a
`U?` is written `Optional.Some(x)`.

## Counts

Each library's `main` (`git archive`) and std, built to C# with the
`flat-options` tree's release compiler (built today, at `addfca765`),
then parsed with Roslyn. Counted: public signatures (methods,
constructors, properties, fields, indexers, and delegates of public
types, and public types' supertype lists; interface members count as
public). Kelpto counts its four libraries (`kelpto`, `kelpto-core`,
`kelpto-html`, and `kelpto-md`), not its test libraries. std leaves out
`testing`. Argmas's `main` needed `extends AnyValue` on eight `T`s to
build under RFC 684; Chromarite's and Ordable's `main` still use bare
function types, which the compiler reports while writing their C#.

| Library | Public signatures | With a top-level `X?` | With a top-level `Optional<U>` | Changed by the rule |
|---|---|---|---|---|
| std | 272 | 18 | 2 | 1 |
| Argmas | 241 | 40 | 2 | 0 |
| Chromarite | 70 | 5 | 0 | 0 |
| Hrefine | 164 | 39 | 0 | 0 |
| Kelpto | 927 | 95 | 0 | 0 |
| Ordable | 23 | 1 | 0 | 0 |
| Wherewith | 144 | 13 | 0 | 0 |
| **Total** | **1,841** | **211** | **4** | **1** |

- **The one change:** std's `INetResponse.BodyContent`, hand-written
  C# for `net`'s `bodyContent(): Promise<String?>`, from
  `Task<string?>` to `Task<Optional<string>>`.
- **Already `Optional<U>` inside a type argument:** one, std's
  `OrNullJsonAdapter<T> : IJsonAdapter<Optional<T>>`. It doesn't change,
  but under the rule a concrete `JsonAdapter<Int?>` is
  `IJsonAdapter<Optional<int>>` too, so it now fits.
- **Generated members:** none of the libraries uses `@json`, so no
  generated adapter or record property is in the count. A `@json`
  record with a `List<Int?>` field would change (and builds in C# only
  under the rule; it fails today, t1314).
- **Unchanged:** all 211 signatures with a top-level `X?`, and the four
  with a top-level `Optional<U>` (Argmas's `IMaybeArg<T>.Read` and
  `Args.GetMaybe<T>`; std's `OrNullJsonAdapter` members).

## Options at a glance

| Option | Total? | Signature-local? | C# API effect | Runtime cost | Size |
|---|---|---|---|---|---|
| 1. Overloads by constraint | No: classes, return-only `U?` | Yes | 3 copies of each | None | Large |
| 2. Twins under other names | No: generic code can't take a twin | Yes | 3 names each | None | Large |
| **3. `Optional<X>` nested everywhere (recommended)** | Yes | Yes | Every nested `X?`: 1 of 1,841 signatures today | Today's | Small |
| 4. Wider unwrapped mode | No: `compact`, `tryMap`, the adapter | No: members | `Box<int?>` for `Box<Int>` | `.Value` at top level | Small |
| 5. Companion `UOrNull` | Yes | With rule (a) | One more type parameter: affected functions, and classes per rule (a) | One virtual call per check or conversion | Medium |
| 6. Convert at the boundary | No: user classes, aliasing | Yes | None | Copies, or per-access views | Large |

## Option 1: overloads by constraint

Keep today's `Optional<U>` declaration for generic callers, and add twins
`where U : struct` (whose `U?` is `Nullable<U>`) and `where U : class`
for concrete ones:

```csharp
public static U Pick<U>(U x, IReadOnlyList<Optional<U>> ls) { … }
public static U Pick<U>(U x, IReadOnlyList<U?> ls) where U : struct { … }
public static U Pick<U>(U x, IReadOnlyList<U?> ls) where U : class { … }
```

- **Callers:** `Pick(1, ints)` and `Pick("a", strs)` pick the right twin
  by inference, and a generic `Relay<W>` gets the `Optional` one
  (checked). `Compact` works the same way.
- **Not total:** twins that differ only in their result, like
  `wrap<U>(x: U): List<U?>`, are CS0111, and classes (`Box`) are CS0101.
- **Cost:** no runtime cost, but each body is translated three times,
  and a declaration with two affected parameters needs nine.

## Option 2: twins under other names

Option 1 with names for what can't overload: `BoxOfValue<U> where U :
struct`, `BoxOfRef<U> where U : class`, and `Box<U>` for generic code;
`WrapValue`, `WrapRef`, and `Wrap`.

```csharp
IReadOnlyList<int?> a = new BoxOfValue<int>(1).All();
IReadOnlyList<string?> s = new BoxOfRef<string>("a").All();
```

- **Not total:** generic Temper code that takes a `Box<W>` gets the
  `Optional` twin, so a `BoxOfValue<int>` can't be passed to it (CS0411
  for `Size(new BoxOfValue<int>(1))`). Concrete code would have to pick a
  twin per use, and objects can't move between twins.
- **API:** three public names per affected declaration, none of them the
  Temper name for concrete callers.

## Option 3: `Optional<X>` nested everywhere (recommended)

[The rule](#the-rule) above. The declarations stay as today; concrete
callers change. With the host API proposed below:

```csharp
IReadOnlyList<Optional<int>> ints = new[] { Optional.None, Optional.Some(2) };
IReadOnlyList<Optional<string>> strs = new List<string?> { null, "b" }.AsOptionals();
G.Pick(1, ints);
G.Pick("a", strs);
IReadOnlyList<int> c = G.Compact(ints);
IReadOnlyList<Optional<int>> all = new Box<int>(1).All();
IJsonAdapter<IReadOnlyList<Optional<int>>> la =
    new ListAdapter<Optional<int>>(new OrNullJsonAdapter<int>(new IntAdapter()));
var rec = new Rec(new List<int?> { 1, null }.AsOptionals());  // @json, b: List<Int?>
IReadOnlyList<int?> b = rec.B.AsNullables();
```

- **Total and sound:** one representation per Temper type, so nothing
  converts, and builders alias. All four examples, `tryMap`, and the
  `@json` adapters work, as both sides agree.
- **Signature-local:** a declaration's C# types follow from its own
  types as written, with no scan of members, supertypes, or callers. So
  none of the changes in the [stability table](#classes-and-signature-stability)
  moves a C# signature, and RFC 677 needs no C# exception for it. Today's
  unwrapped mode is the opposite; it goes.
- **API:** every nested nullable in every C# API is `Optional<X>`: one
  signature today ([counts](#counts)). Hosts with a `List<int?>` use a
  view (`AsOptionals()`), which keeps aliasing, rather than a copy.
- **Hazards for hosts,** and their fixes: `null` isn't an
  `Optional<int>` (CS0037), so hosts write `Optional.None`; and the
  lambda `default` trap becomes a compile error once the implicit
  conversion from `T` goes ([below](#a-better-optionalt-for-hosts)).
- **Narrowing doesn't work.** The earlier note suggested `Optional<X>`
  only for value types. That's unsound: generic code's `List<U?>` is
  `IReadOnlyList<Optional<U>>` for every `U`, so with `U = String` it
  still meets a concrete `IReadOnlyList<string?>`.
- **Size:** less code than today: unwrapped mode (about 180 lines) and
  the "not yet" check go, and printing a nested `X?` gets one case.
  Closes t1210, t1314, t1869, and t1879.

## Option 4: wider unwrapped mode

Today's unwrapped mode, also where `U` is bare at the top level: `U?` is
C#'s own `U?`, a value type binds `U` as its nullable (`int?`), and a
top-level `U` converts with `.Value`.

```csharp
public static U Pick<U>(U x, IReadOnlyList<U?> ls)
public static KeyValuePair<A, B?> PairUp<A, B>(A a, B b)
int r = G.Pick<int?>(1, ints)!.Value;
KeyValuePair<int, int?> p = PairUp<int, int?>(1, 2);
```

- **Works for** `pick`, `pairUp`, and `Box` (checked).
- **Not total:** a bare `U` inside a type argument gets the nullable
  too. `Compact<int?>` returns `IReadOnlyList<int?>`, not
  `IReadOnlyList<int>` (CS0266); `tryMap`'s `Mapper<U, U?>` becomes
  `Func<int?, int?>`, so a host's `Func<int, int?>` doesn't fit (CS1503);
  and `OrNullJsonAdapter<int?>` wants an `IJsonAdapter<int?>` for its
  `adapterForT`, not the `IJsonAdapter<int>` a caller has (CS1503).
- **API:** Temper's `Box<Int>` is `Box<int?>` in C#, and C# lets a host
  write `new Box<int?>(null)`, a null where Temper has none (checked).

## Option 5: a companion type parameter (not chosen)

Give each affected type parameter `U` a companion `UOrNull` that stands
for `U?`, and write every `U?` of that declaration as `UOrNull`:

```csharp
public static U Pick<U, UOrNull>(U x, IReadOnlyList<UOrNull> ls)
{
    UOrNull s = ls[0];
    return Nullables<U, UOrNull>.It.IsNull(s) ? x : Nullables<U, UOrNull>.It.Value(s);
}

public class Box<U, UOrNull>
{
    public IReadOnlyList<UOrNull> All() =>
        new[] { Nullables<U, UOrNull>.It.Of(item), default(UOrNull)! };
}

public static IReadOnlyList<U> Compact<U, UOrNull>(IReadOnlyList<UOrNull> ls)

public class OrNullJsonAdapter<T, TOrNull> : IJsonAdapter<TOrNull>
```

Each caller gives its own spelling of `U?`:

```csharp
G.Pick(1, ints);                          // inferred: Pick<int, int?>
G.Pick("a", strs);                        // inferred: Pick<string, string?>
IReadOnlyList<int?> all = new Box<int, int?>(1).All();
IReadOnlyList<int> c = G.Compact<int, int?>(ints);
IJsonAdapter<IReadOnlyList<int?>> la =
    new ListAdapter<int?>(new OrNullJsonAdapter<int, int?>(new IntAdapter()));
// Generic Temper code passes its own W?, Optional<W>:
public static W Relay<W>(W w) => Pick<W, Optional<W>>(w, new[] { Optional<W>.None });
```

So `UOrNull` is one of three types: `U` itself (a reference type's `U?`),
`Nullable<U>`, or `Optional<U>`. Runtime support (in `TemperLang.Core`)
picks a converter once per instantiation, and rejects anything else:

```csharp
public abstract class Converter<U, UOrNull>
{
    public abstract bool IsNull(UOrNull x);
    public abstract U Value(UOrNull x);
    public abstract UOrNull Of(U x);
}
// SameConverter<U> : Converter<U, U>, NullableConverter<U> : Converter<U, U?>
// where U : struct, OptionalConverter<U> : Converter<U, Optional<U>>.

public static class Nullables<U, UOrNull>
{
    public static readonly Converter<U, UOrNull> It = Pick();

    // `where U : struct` implies a parameterless constructor, which
    // the trim analyzer can't see U has. (Not on net48.)
    [UnconditionalSuppressMessage("Trimming", "IL2091",
        Justification = "U is a value type here; value types have parameterless constructors.")]
    static Converter<U, UOrNull> Pick()
    {
        // U may already be nullable, as an unwrapped type parameter's
        // int? is, but a plain value type has no null to give.
        if (typeof(UOrNull) == typeof(U)
            && (!typeof(U).IsValueType || Nullable.GetUnderlyingType(typeof(U)) != null))
            return (Converter<U, UOrNull>)(object)new SameConverter<U>();
        if (typeof(UOrNull) == typeof(Optional<U>))
            return (Converter<U, UOrNull>)(object)new OptionalConverter<U>();
        if (Nullable.GetUnderlyingType(typeof(UOrNull)) == typeof(U))
            return (Converter<U, UOrNull>)Activator.CreateInstance(
                typeof(NullableConverter<>).MakeGenericType(typeof(U)))!;
        throw new ArgumentException($"{typeof(UOrNull)} isn't a nullable {typeof(U)}");
    }
}
```

- **Total:** all four examples, `tryMap`, generic callers, `@json`'s
  `List<Int?>` and `List<String?>` adapters, and an unwrapped `U` bound
  to `int?` (`Pick<int?, int?>`) run correctly (checked).
- **Companions spread through signatures.** A `W` given to an affected
  type also needs one: generic `size<W>(b: Box<W>)` becomes
  `Size<W, WOrNull>(Box<W, WOrNull> b)`. Without it, generic code's
  `Box<W>` would be `Box<W, Optional<W>>`, which a concrete
  `Box<int, int?>` can't be passed to (CS1503, checked). The same holds
  for a class that extends an affected type. It's a fixpoint over
  signatures only. In a body, a `W?` without a companion stays
  `Optional<W>`. Overrides keep the same arity, as their signatures
  match.
- **Sound:** a `ListBuilder<U?>` is held as the caller's own
  `IList<int?>`, so writes alias (checked). A wrong companion, such as
  `Pick<int, long?>` or `Pick<int, int>`, fails at its first use with a
  `TypeInitializationException` rather than giving wrong values
  (checked). C# constraints can't say "`UOrNull` is `U?`", so this check
  has to run at runtime.
- **Runtime cost:** one virtual call per null check or conversion. No
  allocation (checked for all four kinds below). A first try that cast
  through `object` boxed: 24 bytes per conversion for `int` and 32 for
  `Optional<string>`, even fully optimized on .NET 6. Compacting a
  million items took 6 to 25 ms with today's code and with converters,
  in noisy back-to-back runs, with no consistent difference. The one
  reflection call happens once per `(U, Nullable<U>)` instantiation.
- **API:** C# parameter names don't change; affected declarations gain a
  type parameter, and only they do (under rule (a), every generic class
  and interface with such a formal counts as affected; see
  [below](#classes-and-signature-stability)). Inference covers `Pick` and `Size`.
  Where `U` appears only in the result, hosts spell both type arguments:
  `Compact<int, int?>` (CS0411 otherwise). C# never infers a class's
  type arguments, so `new Box<int, int?>(1)` spells both too. A lambda
  that returns `i` or `null` needs `(int?)null` to fix `UOrNull` (CS0411
  otherwise). std's `OrNullJsonAdapter<T>` becomes
  `OrNullJsonAdapter<T, TOrNull>`, which breaks hosts that construct it
  directly. The companion's name goes through the name-clash tracker.
- **Size:** about what unwrapped mode took (180 lines in
  `temper-be-csharp`), plus about 50 lines of runtime C#. It also
  closes the upcast gap (t1869).

**Why not.** Option 5 keeps `List<int?>` idiomatic for hosts, but the
counts show that buys almost nothing today: one public signature in std
and the six libraries has a nested nullable. For that, it adds a type
parameter that spreads through generic signatures, result-only
companions hosts must spell (`Compact<int, int?>`), a runtime check
where C# constraints fall short, a trim-warning suppression, and a
class rule of its own (rule (a)) to stay stable under RFC 677. Option
3 has none of these, and less backend code than today.

**When we'd revisit.** If nested nullables become common in public C#
APIs (many `@json` records with `List<Int?>` fields, or libraries
taking `List<String?>`), hosts would meet `Optional<X>` often, and
option 5's idiomatic types would be worth its machinery. Switching
later is a breaking change for those signatures, so it's worth
recounting before 1.0. The two options share the runtime's
`Optional<T>`, and option 5's generic code still uses it.

### NativeAOT (option 5 only)

Option 5's runtime needs one reflection call. Option 3 needs none; its
helpers, below, publish with no warnings. Option 5's runtime, the four
examples, and host callers, published with `PublishAot=true` for
linux-x64 (.NET 10, with gcc as the linker), all ran correctly as a
native binary:

- `Nullables<U, UOrNull>.It` works for `(int, int?)`, `(int,
  Optional<int>)`, `(string, string)`, `(string, Optional<string>)`,
  `(long, long?)`, the unwrapped `(int?, int?)`, value types `U` from
  another assembly (`(Point, Point?)`, `(Point, Optional<Point>)`, and a
  struct holding a string), a generic struct whose code AOT shares
  (`Wrap<string>`), and a host's own generic method passing `T?` for
  `T : struct`. `@json`'s `List<Int?>` adapter round-trips.
- `MakeGenericType` and `Activator.CreateInstance` never failed: the AOT
  compiler builds `NullableConverter<U>` for each `U` that `Nullables`
  is instantiated with, and it reports no IL3050 for this pattern. A
  wrong companion (`Pick<int, int>`, `Pick<int, long?>`) fails as under
  the JIT: a `TypeInitializationException` at its first use.
- No allocation per check or conversion, for every kind above.
- **One warning:** IL2091 on `MakeGenericType`, from both the analyzer
  (with `IsAotCompatible`) and the AOT compiler, which every host that
  publishes with AOT would see. The `UnconditionalSuppressMessage` above
  removes it: no warnings at all, and the same results under AOT, the
  .NET 10 JIT, and the .NET 6 JIT.

Checked as an alternative with no reflection: a converter for
`Nullable<U>` that casts through `object`, like the first try. It's AOT
clean too, and allocates nothing on .NET 10 (JIT and AOT), but 24 bytes
per `Value` and `Of` on .NET 6. So the suppressed reflection call is
the better choice while `net6.0` is a target.

## Option 6: convert at the boundary

A caller could convert `IReadOnlyList<int?>` to
`IReadOnlyList<Optional<int>>` when calling generic code, either by
copying or by a view that converts each element on access.

- **Copies** break aliasing for builders (checked above) and cost a pass
  over the data per call.
- **Views** keep aliasing, but need an adapter class per container
  interface (lists, builders, maps, delegates, `Task`, every Temper
  interface with a nullable formal) and change identity. A Temper
  *class* with a nullable formal, `class Holder<T extends AnyValue?>`,
  can't be viewed as another instantiation at all, so `mk<U>(x: U):
  Holder<U?>` stays stuck. Not total.

Option 3 offers views too, but only as a host convenience for lists and
dictionaries: the library's types already agree, so nothing has to be
viewable for the backend to work.

## Other ideas checked

- **C# 9+ features.** `where T : default` only helps overrides, and
  static abstract interface members (C# 11, beyond `net6.0`'s default
  C# 10) still can't relate `UOrNull` to `U`. Nothing in C# 10 or 11
  says "`U` or `Nullable<U>`".
- **A runtime helper alone** (`NullableOf<U>` keyed on
  `typeof(U).IsValueType`) can pick a representation at runtime, but
  the problem is static: `List<Optional<int>>` and `List<int?>` are
  different compile-time types. Option 5 uses such a helper, behind a
  type parameter that carries the static type.
- **A hint in Temper users' code,** like requiring `U extends Object`
  or a C#-only annotation, would push a C# limit into every backend's
  language. Class-bounded formals already avoid the problem; it's fine
  advice, not a fix.
- **Keeping "not yet"** is a valid choice for user code, since none of
  the six libraries hits it. std's `OrNullJsonAdapter` still needs a fix
  for `@json` with `List<Int?>` fields.

## Classes and signature stability

This section is the argument for a signature-local rule. Unwrapped mode,
and option 5's companions as given above, decide a class's or
interface's C# type parameters from all its members' and supertypes'
types. So changes [RFC 677](../../677-temper-keep/tom/claude-draft-spec.md)
calls compatible change a class's C# type, against its
`signatures-from-decls` (a host signature follows from its own summary
entry). What counts today (`find_unwrapped` in `temper-be-csharp`,
checked by building each case): every member's signature, private ones
included, and the supertypes; method bodies don't. A function counts
only its own signature. Option 3 has none of this: it removes unwrapped
mode, and nothing else looks past a signature.

Starting point, with today's C# and a host:

```temper
export class Shelf<T extends AnyValue>(private items: List<T?>) {
  public all(): List<T?> { items }
}
export class Box<U extends AnyValue>(public item: U) {}
export let firsts<T extends AnyValue>(ls: List<T?>): List<T?> { ls }
```

```csharp
public class Shelf<T> { public IReadOnlyList<T?> All() … }   // unwrapped
public class Box<U> { public U Item … }
public static IReadOnlyList<T?> Firsts<T>(IReadOnlyList<T?> ls)

IReadOnlyList<int?> a = new Shelf<int?>(ints).All();
int i = new Box<int>(1).Item;
Firsts(ints);
```

What compatible changes do to that host, with option 5 (the Temper
builds and the host errors checked; option 5's C# written by hand):

| Change (RFC 677 class) | C# after | Host above |
|---|---|---|
| Add `public same(x: T): T` to `Shelf` (compatible) | `Shelf<T, TOrNull>` | CS0305 |
| Add `public all(): List<U?>` to `Box` (compatible) | `Box<U, UOrNull>` | CS0305 |
| Add `private same(x: T): T` to `Shelf` (compatible) | `Shelf<T, TOrNull>` | CS0305 |
| Use `let y: T` in a method body | no change | compiles |
| `Shelf` adds `extends Echo<T>`, an interface with a default `echo(x: T): T` (compatible for Temper, hazard for hosts) | `Shelf<T, TOrNull> : IEcho<T>` | CS0305 |
| Add `skip: List<T> = []` to `firsts` (compatible) | `Firsts<T, TOrNull>(IReadOnlyList<TOrNull> ls, IReadOnlyList<T>? skip = null)` | `Firsts(ints)`: CS0411; `Firsts<int?>(ints)`: CS0305 |

Under option 3, every row is "no change": `Shelf<T>` is always
`Shelf<T>`, with `IReadOnlyList<Optional<T>>` members, and `Firsts`
always takes an `IReadOnlyList<Optional<T>>`. Hosts write
`new Shelf<int>(ints.AsOptionals())` from the start.

Without option 5 or 3, today's backend writes `Optional<T>` in these
cases instead (checked): `Box` keeps its C# type, but `Shelf`'s
constructor takes an `IReadOnlyList<Optional<T>>`, so `new
Shelf<int?>(ints)` is CS1503. The private member is the worst case:
RFC 677's summary leaves private declarations out, so its checker would
report no change while hosts break.

**Implementing classes elsewhere.** Temper classes extend only
interfaces ("Cannot extend concrete type(s)"), so the cross-library case
is an interface. `interface Shelf<T extends AnyValue> { all(): List<T?>
}` is unwrapped, and a class in another library that implements it with
a bare `T` (`class Labeled<T>(…, public label: T) extends Shelf<T>`)
isn't. Today that builds in Temper, but its C# fails: CS0738, as
`Labeled<T>.All()` returns `IReadOnlyList<Optional<T>>` (t1879). Under
option 3 both sides write `IReadOnlyList<Optional<T>>`, so it compiles.
Under option 5 it would compile only by binding the interface's formal
to the class's companion, `Labeled<T, TOrNull> : IShelf<TOrNull>`
(checked for `int` and `string`). And the interface's library can't see
its implementors: adding a member with a bare `T` to the interface flips
it, and every implementor's supertype with it.

### Option 5's rules that don't depend on other members

If option 5 were chosen, it would need one of these. "Formal" below
means a non-nullable formal that isn't class-bounded: the only kind
whose `U?` needs care. Nullable formals (std's `Queue<T>`, Argmas's
`Arg<T>`) have no `U?`, and class-bounded ones use C#'s own.

**(a) Always a companion.** Every formal of a generic class or of a
non-`@fun` interface gets a companion, whether or not a member uses
`U?`. Every `U?` in its members is `UOrNull`.

```csharp
public class Box<U, UOrNull> { public U Item … }   // no U? yet
new Box<int, int?>(1)          // still compiles once all(): List<U?> is added
public class Labeled<T, TOrNull> : IShelf<T, TOrNull>
public static int Size<W, WOrNull>(Box<W, WOrNull> b)   // Size(box) infers both
public static Box<W, WOrNull> MakeBox<W, WOrNull>(W x)  // MakeBox(1): CS0411
```

- **API:** hosts always write both type arguments of such a class. C#
  never infers a class's type arguments anyway, so that's one more
  `int?`, not a lost inference. Generic functions taking a `Box<W>` gain
  a `WOrNull`, inferred from the argument; a factory that only returns
  one needs both spelled. In std and the six showcase libraries, this
  touches one exported type, std's `OrNullJsonAdapter`, which needs a
  companion anyway.
- **Cost:** none at runtime where `U?` is unused (C# accepts an unused
  type parameter). A wrong companion (`Box<int, long?>`) is caught at
  its first `U?` use; a constructor could check it eagerly with one
  static field read. Backend: simpler, as classes need no member scan.

**(b) From the header.** A companion only where a supertype's type
arguments hold `U?` (`OrNullJsonAdapter`'s `JsonAdapter<T?>`). Elsewhere,
a nested `U?` in a member is `Optional<U>`: option 3 for those members
only.

- **API:** `Box<int>` stays natural, but `Shelf<int>.All()` returns
  `IReadOnlyList<Optional<int>>`. Two shapes for one Temper type,
  depending on the header.
- **Not fully stable:** adding a supertype with `U?` (compatible for
  Temper) adds a companion: CS0305 wherever the class is named.

**(c) An explicit marker.** A decorator or bound spelling saying "`U?`
may appear in my API" gives a companion, and anything else gets (b).
Stable only if the author foresees the need, and it's a Temper feature
existing only for one backend: the C#-shaped hint rejected under
[other ideas](#other-ideas-checked).

**(d) Per member.** Where the class has no companion, a method with a
nested `U?` carries its own (`All<UOrNull>()`). Not total: C#
constructors and properties can't have type parameters (CS1519 and
CS7002), and hosts spell the companion at every call that returns
`List<U?>` (CS0411 otherwise).

**(e) No unwrapped mode for classes.** Unwrapped mode depends on
members, so under (a) or (b) it has to go for classes and interfaces.

For option 5, (a) with (e) would be the choice: the only rule here that
nothing inside a class can flip. Functions would keep the signature
rule, with one RFC 677 C# exception: a new defaulted parameter that
brings a bare `U` beside a nested `U?` (the table's `firsts`) adds a
companion. Option 3 needs neither the class rule nor the exception.

## A better `Optional<T>` for hosts

Under option 3, hosts meet `Optional<T>` wherever a Temper API nests a
nullable, so `TemperLang.Core`'s `Optional<T>` should be pleasant to
use. Before this RFC (in `runtime/temper-core/Optional.cs`): a struct with a
public `HasValue` field, `Value` (throws `NullReferenceException`), an
implicit conversion from `T?`, an explicit one to `T`; and a static
`Optional` with `Of` (value and reference overloads), `None<T>()`,
`Some<T>(x)`, `ToNullable` (value types), and `OrNull` (reference
types). Generated code uses only `Optional<X>.None`, `Optional.Of<X>`,
`Optional.ToNullable<X>`, `Optional.OrNull<X>`, `HasValue`, `Value`,
and the implicit conversion.

**Shipped** (on the `flat-options` branch):

```csharp
public readonly struct Optional<T> : IEquatable<Optional<T>>
{
    public static Optional<T> None { get; }      // as default
    public bool HasValue { get; }                // a property now
    public T Value { get; }                      // InvalidOperationException for none
    public bool TryGet([MaybeNullWhen(false)] out T value);
    public T Or(T defaultValue);
    public Optional<TResult> Convert<TResult>(Func<T, TResult> converter);  // null result: none
    public object? ToObject();                   // null for none
    public static implicit operator Optional<T>(OptionalNone none);
    public static implicit operator Optional<T>(T? value);  // null: none
    public static explicit operator T(in Optional<T> optional);
    // Equals only to an equal Optional<T>; ToString "" for none.
}
public readonly struct OptionalNone { }

public static class Optional
{
    public static OptionalNone None { get; }     // converts to every Optional<T>
    public static Optional<T> Some<T>(T value);  // ArgumentNullException for null
    public static Optional<T> Of<T>(T? value) where T : struct;
    public static Optional<T> Of<T>(T? value) where T : class;
    public static T? OrNull<T>(this in Optional<T> optional) where T : class?;
    public static T? ToNullable<T>(in Optional<T> optional) where T : struct;  // kept
    public static Optional<TSuper> Up<T, TSuper>(in Optional<T> optional) where T : TSuper;
    public static TTo Wrap<TFrom, TTo>(TFrom f, Func<TFrom, TTo> wrap);  // function values
    // Views, following later changes to the source:
    public static IReadOnlyList<Optional<T>> AsOptionals<T>(this IReadOnlyList<T?> list);  // struct, class
    public static ListView<T?, Optional<T>> AsOptionals<T>(this List<T?> list);            // struct, class
    public static IReadOnlyDictionary<K, Optional<V>> AsOptionals<K, V>(
        this IReadOnlyDictionary<K, V?> map);                                             // struct, class
    public static IReadOnlyList<T?> AsNullables<T>(this IReadOnlyList<Optional<T>> list) where T : class;
    public static IReadOnlyDictionary<K, V?> AsNullables<K, V>(
        this IReadOnlyDictionary<K, Optional<V>> map) where V : class;
}
public static class OptionalExtensions          // value types' OrNull and AsNullables
public sealed class ListView<TSource, TResult> : IList<TResult>, IReadOnlyList<TResult>
```

- **`Optional.None`** works for every `T`, so `null`'s stand-in needs
  no type argument: `Optional<int> x = Optional.None`, and `cond ?
  Optional.Some(i) : Optional.None` types as `Optional<int>`. It
  replaces `Optional.None<T>()`, which nothing generated uses (C# can't
  have both a property and a method named `None`; CS0102).
- **The implicit conversion from `T?` stays,** so hosts write
  `Optional<int> o = 5` and `Optional<string> s = null` (none), as
  DotNext's conversion allows. Its cost is the lambda trap:
  `Func<int, Optional<int>> f = i => i > 0 ? i : default;` compiles and
  `f(0)` is `Some(0)`, as `int? x = b ? i : default` gives 0 in plain
  C#. The XML docs and the backends README warn of it and point to
  `Optional.None`.
- **`OrNull()` for both kinds.** C# can't overload by constraint in one
  class (CS0111), but it drops candidates whose constraints fail across
  classes, so `OrNull` for value types lives in `OptionalExtensions`, and
  `o.OrNull()` works for `Optional<int>` and `Optional<string>` alike
  (checked). The same split serves `AsNullables`. `Optional.OrNull<X>`
  and `ToNullable<X>` keep working for generated code.
- **`Some` checks for null,** so an `Optional<string>` never holds a
  null value. `Of` is the one that maps null to none. `Optional.Of(5)`
  doesn't compile (CS0452, as today): C# doesn't infer `T` from an
  `int` for a `T?` parameter, so a plain value takes `Some`.
- **`Value` throws `InvalidOperationException`,** as `Nullable<T>.Value`
  does (today `NullReferenceException`). Generated code catches any
  exception for `orelse` (a bare `catch`), so nothing depends on the
  type.
- **Views, not copies.** `AsOptionals()` and `AsNullables()` wrap the
  source and convert each item on access: O(1) to make, no allocation
  per read (checked: 0 bytes over 300,000 reads on .NET 10, JIT and
  AOT; on .NET 6 a constant 80 bytes whether 1 or 10,000 rounds, so
  nothing per read), and they follow later changes to the source. A
  `List<int?>`'s view is a `ListView` that is both an `IList` and an
  `IReadOnlyList`, so it passes for a `ListBuilder<Int?>` with writes
  going through to the host's list (checked: `Add`, indexer set,
  `Insert`), and for a `List<Int?>`. One overload on `IList` and one on
  `IReadOnlyList` would be ambiguous for `List<T>` and arrays (CS0121,
  checked), hence `List<T>` and `IReadOnlyList<T>`; an `int?[]` gets a
  read-only view. Views change identity, and a Temper `List` seen
  through one can change if the host changes its list, as a host's
  `List<int>` passed to a library can today.
- **Dictionaries convert values only:** map keys are `K extends
  MapKey<K>`, which is never nullable. A `MapBuilder<String, Int?>` view
  is left out until something needs it; so are sequences, which LINQ
  covers (`seq.Select(x => Optional.Of(x))`, lazy and copy-free).
- **For generated code:** `Convert` (a nullable function value read
  once and converted, a null result as none), `Wrap` (a function value
  between generic and concrete types, at most one wrapper deep, the
  original remembered in a `ConditionalWeakTable`), `Up` (a `W?` as a
  `U?` for `W extends U`), and `ToObject` (a generic `T?` as an
  `AnyValue?`, null for none, where boxing the optional would never
  give null).
- **Equality** is `IEquatable<Optional<T>>` and `Equals(object)` for
  another `Optional<T>` only, so it's symmetric: never equal to a plain
  `T` or to null. No `IStructuralEquatable`.
- **Left out:** `Map`, `ValueOrDefault` (a `0` for none is the trap
  again), operators, and nullable keys.

Checked, for the draft that preceded it: the file builds for `net48` and `net6.0` with no warnings, and
inside `TemperLang.Core` for `net6.0`; a host exercising every member
(29 checks) passes under .NET 10 (JIT, and a NativeAOT publish with no
warnings) and .NET 6 (built by SDK 6, C# 10; the allocation check sees
the constant 80 bytes above); option 3's example above compiles and
runs against it.

## DotNext

[DotNext](https://www.nuget.org/packages/DotNext) (.NET Foundation, MIT)
has its own `DotNext.Optional<T>`, and the old `Optional.cs` said it was
"meant to be API compatible" with it and might be retired in its favor.
From the 6.17.2 package (2026-12-16; its nuspec, XML docs, and the
NuGet registration API):

- **Target frameworks:** net10.0 only, since 6.0 (March 2026). 5.x was
  net8.0 only and 4.x net6.0 only; no release targets `net48`, and the
  last `netstandard2.0` one is 1.x.
- **Dependencies and size:** `System.IO.Hashing`; a 553 KB package with
  an 809 KB DLL (about 2,950 documented members), of which `Optional<T>`
  is a small part.
- **Churn:** a major version about every two years, each dropping the
  previous target frameworks, and about 35 releases in 6.x's nine
  months. Popular: about 12 million downloads (from a search snippet,
  unverified).
- **Semantics differ:** three states (undefined, null, and a value);
  `new Optional<string>(null)` and the implicit conversion from a null
  `T` give "null", not "undefined", and `HasValue` is false for both.
  Temper's `T?` has only one null, so ours has two states.
- **API:** `None`, `HasValue`, `Value` (throws
  `InvalidOperationException`), `TryGet`, `Or`, `OrInvoke`, `OrThrow`,
  `ValueOrDefault`, `Convert`, `If`, operators `|`, `^`, `==`, the
  implicit conversion from `T`, the explicit one to `T`; static
  `Optional.None<T>()`, `Some<T>`, `Null<T>`, `ToOptional`, and `OrNull`
  (value types).

**Options:**

- **Depend on it:** not possible while `TemperLang.Core` targets
  `net48` and `net6.0`; it would move every Temper C# library to
  net10.0, add a supply-chain dependency and its update cadence to each
  one, and need Tom's approval as a new package. Its three-state
  semantics also don't match Temper's `T?`.
- **Match its names where the meaning is the same:** cheap, and hosts
  who know DotNext feel at home. The proposal does this (`None`,
  `HasValue`, `Value`, `TryGet`, `Or`, `Some`, `OrNull`, the explicit
  conversion, `InvalidOperationException`), and differs where meaning
  does: a null is none, a typeless `Optional.None` property rather
  than `None<T>()`, `Some(null)` throws, `Of` for both kinds rather
  than `ToOptional`, equality never to a plain `T`, and `OrNull` for
  both kinds. Not aiming at DotNext compliance; the backends README
  lists the differences. A host importing both namespaces must alias one
  `Optional` (CS0104).
- **A separate opt-in package of conversions:** it'd have to target
  net10.0 and follow DotNext's majors, for a one-line conversion hosts
  can write themselves (`o.TryGet(out var v) ? DotNext.Optional.Some(v)
  : DotNext.Optional.None<T>()`).

**Chosen:** match names, don't depend, no bridge package, and no aim at
full compliance. The "retired in favour of DotNext" comment is now
"names follow DotNext's where they mean the same". Revisit a bridge
package only if hosts ask.

## Errkinds (RFC 164) has the same shape

For Rust and C++, a `@fun` interface with an error parameter is in
plain form (`Fn(f64) -> f64`) or result form (`Fn(f64) -> Result<…>`)
depending on how it's instantiated: `Never` errors could be plain.
RFC 164 settled it this way (`temper-tmpl`'s `plain_roles`):

- Inside lists, builders, fields, and type arguments, such a value is
  always in result form: one uniform representation, since containers
  can't be converted.
- Plain form only for exported top-level parameters, wrapped once on
  entry, so host callers pass ordinary functions.
- Bridges where an override takes a parameter in another form than the
  method it overrides.

**The same:** the host representation depends on instantiation; generic
code has only one; single values convert at the top level (`int?` to
`Optional<U>`, a plain function into a result one); and containers can't
convert (C# invariance, Rust's distinct closure types), where copying
would break builder aliasing.

**One principle for both:** never convert containers; inside them, use
one uniform form; give hosts their convenient form only at the top
level, converting single values there. Errkinds' result form inside
containers touches only hosts that build containers of callbacks;
option 3's `Optional<X>` inside containers touches only hosts that use a
nested nullable, which the counts show is one signature today. In both,
the uniform form costs almost no one, and it needs no machinery that
looks beyond a signature.

**The difference:** C# hosts can't abstract over both forms (no
constraint says "`UOrNull` is `U?`"), where Rust traits and C++
templates could. That made option 5 need a runtime check; option 3
sidesteps it.

## Recommendation

Option 3: any `X?` inside a type argument or function type is
`Optional<X>`, everywhere; top-level `X?` stays as today; unwrapped mode
goes. It's total, sound for aliasing, signature-local (stable under RFC
677 with no C# exception), needs no reflection, and shrinks the backend.
Measured cost: one public signature in std and the six libraries.
Option 5 is the alternative not chosen, to revisit if nested nullables
become common in public APIs.

What it'd take:

1. **Tests first:** settle cases for the six shapes with `Int` and
   `String` callers, generic callers (`relay`, `size<W>(Box<W>)`), a
   class extending `Holder<U?>`, a class implementing an interface with
   a nested `T?` (t1879), `@json` `List<Int?>` and `List<String?>`
   fields, a class-bounded `List<U?>`, and a nullable formal given
   `Int?`; C# goldens for the testkit `flat-options` and
   `nullable-generics` programs; and a host test using the new
   `Optional` API.
2. **Runtime:** the proposed `Optional.cs` in `TemperLang.Core`, and
   std's hand-written `INetResponse.BodyContent` as
   `Task<Optional<string>>`.
3. **Backend:** print every nested `X?` as `Optional<X>`; write a
   generic `U` becoming a `U?` as `Optional.Some(x)`; remove unwrapped
   mode and the nested-optionals "not yet"; close t1210, t1314, t1869,
   and t1879.
4. **Docs:** say in the C# backend's docs how Temper's nested nullables
   look to hosts, with the view helpers.

Decisions for Tom:

- Option 3, as recommended, or option 5.
- The `Optional<T>` API: in particular dropping the implicit conversion
  from `T` (hosts write `Optional.Some(x)` or `Optional.None`), and
  `Optional.None` as a typeless property instead of `None<T>()`.
- DotNext: match names only, as recommended.
