By Claude Code (Claude Opus 5.5), 2026-12-10, for Tom and Mike

# Simpler alternatives to type-associated operations

Suggestions only. Section 1 answers Tom's inline comments on the
[README](../README.md); sections 2 to 4 ask whether the proposal can be
split into smaller pieces, what map keys need, and what to do first.

## 1. Tom's comments

**`Formatting<T> for T` versus `supports T`.** `for` is already
reserved, so it costs no new word, and it reads like Rust's
`impl Formatting for T`. But in every example the clause repeats the
interface's type argument (`I<A> supports A`; even
`Formatting<Box<T>> supports Box<T>`), so it carries one bit: "fill this
in". A parameter decorator says that bit without repeating `T`, needs no
new syntax (inputs already take decorators, as `@noProperty i: Int` in
`crates/temper-funtests/cases/functions/connected/connected.temper.md`),
and settles the open issue *Alternative for `X supports T`*, since
`supports` would then mean only the class clause:

```temper
// HYPOTHETICAL: `@given` is Scala's word; `@implied` would also do.
let formatList<T>(ls: List<T>, @given elementFormatter: Formatting<T>): String { … }
```

**Host companion examples.** Strongly agree. Under the proposal, a
reifying input is an ordinary host parameter, and hosts build the
supporter chain by hand. For `formatList(ls)` with `ls: List<List<Int32>>`
(contingent support for `List`), a caller writes roughly this; all
runtime names are invented, since `List` and `Int32` are host types and
their accessors would have to live in each runtime:

| Backend | Host call |
|---|---|
| C++ | `lib::formatList(ls, core::listFormatting(core::listFormatting(core::int32Formatting())))` |
| C# | `LibGlobal.FormatList(ls, Core.ListFormatting(Core.ListFormatting(Core.Int32Formatting())))` |
| Java | `LibGlobal.formatList(ls, Core.listFormatting(Core.listFormatting(Core.int32Formatting())))` |
| JavaScript | `formatList(ls, listFormatting(listFormatting(int32Formatting())))` |
| Lua | `lib.format_list(ls, temper.list_formatting(temper.list_formatting(temper.int32_formatting())))` |
| Python | `format_list(ls, list_formatting(list_formatting(int32_formatting())))` |
| Rust | `lib::format_list(ls, temper_core::list_formatting(temper_core::list_formatting(temper_core::int32_formatting())))` |

What the table shows:

- **Host code gets nothing from resolution.** Every host writes the
  whole chain, and the chain mirrors the type. That's fine for experts
  and a hurdle for a first-time user of a generated library.
- **Mistakes are caught unevenly.** C++, C#, Java, and Rust reject a
  wrong chain at compile time; Python and JavaScript only under a
  checker; Lua not at all.
- **More API to keep stable.** Input names are API (C# named
  arguments, Python keywords), and so are accessor names, as the
  README's *Host callers* says. Accessors for core types need a home
  and a name in all seven runtimes.
- **One mitigation:** an exported function could also get a host
  overload with the input filled in, when the type is fully known (a
  non-generic wrapper, say `formatIntLists`). Library authors can write
  that by hand today.

**`@supporter` versus `@support`.** Prefer `@supporter`: it names what
the static returns, as `@extension` names what a function is, and it
matches the README's term *supporter accessor*. `@support` reads as a
verb, and would invite confusion with the `supports` clause.

**A small fact for *Open Issues*.** *Accessors on super-types and
variance* asks whether Temper has variance annotations. `main` has
them (`Mapped<@in K …>` and `Pair<@out K, @out V>` in
`lib/core/maps.temper.md`), but PR #697 drops variance entirely, so
type parameters are invariant and the question goes away.

## 2. Two problems that separate

The README solves two problems with one mechanism. Each has a smaller
answer on its own.

### P1: built-in operations on hosts without self-describing values

> [!NOTE]
> MVS: This exposes some unstated assumptions: that each host type
> stands for one Temper type, that the runtime knows how every type does
> each operation, that the set of operations is fixed, and that host
> values carry their types reliably.  See the README's *Why not type
> descriptors made by the runtime*.

Generic code that formats, compares, or equates a `T` must know whether
`1` is an `Int32` or `true`, on hosts where both look alike.

**Simpler answer: a backend lowering, no language change.** A backend
whose values can't tell their types apart passes a *type descriptor*
beside each generic value: `formatList<T>(ls)` becomes
`formatList(T_desc, ls)`, and `"${x}"` on a `T` becomes
`T_desc.format(x)`. Descriptors form a small closed set made by the
runtime (`int32`, `boolean`, `list(d)`, one per user class), so there
are no user traits, no resolution rules, no overlap checks, and nothing
for Temper authors to write. Backends with self-describing values (all
seven today) do nothing.

This is not the rejected boxing. Boxing put the tag inside each value,
so a host had to box values nested deep in lists of structs. A
descriptor travels beside the value, once per type parameter, so the
values themselves stay plain host values.

**Tom's caveat: does this make host code obscure or unpredictable?**
Yes, if the rule depends on function bodies. Were descriptors added
only where a body (transitively) formats or compares a `T`, then
whether an exported function has an extra parameter would depend on its
implementation, and changing a body, or a callee's, would change the
host API. That's unacceptable. Two signature-only rules avoid it:

| Rule | Host API | Cost |
|---|---|---|
| Every type parameter of an exported generic function or class gets a descriptor | predictable from the signature alone | an extra parameter even where unused |
| Only type parameters marked in the signature (say `<@typed T>`) get one | predictable, and smaller | authors must mark them; forgetting is a compile error at the first `"${x}"`, which is clear |

Inside a library, non-exported functions can use the body-based rule
freely, since no host sees them. Either way, a host caller writes
`format_list(list_of(int32), ls)`, which is the same shape as the
supporter chain in the table above, only with the runtime's own small
set of names.

It may also be needed less than it seems. Perl 5.36 and later track
booleans: checked on Perl 5.38.2 here, `builtin::is_bool(1 == 1)` is
true, `is_bool(1)` is false, and a boolean copied into a list stays a
boolean. Stringifying loses it, and `false` prints as an empty string.
`builtin::created_as_number` and `created_as_string` tell `1` from
`"1"` as long as the value hasn't been converted. Lua 5.1 and LuaJIT,
already backends, have one number type (`1 == 1.0`, and `tostring(1.0)`
is `"1"`), and handle it because types are static where values are
formatted; a generic `T` would hit the same gap.

### P2: user-defined traits with contingent support

`List<E>` is formattable when `E` is, for user operations as well as
built-in ones.

**Simpler answer: ordinary explicit inputs.** Keep the meta interfaces
and the contingent factories, but drop resolution:

```temper
// HYPOTHETICAL: a plain interface (or a @fun interface, per RFC 667).
export let formatList<T>(ls: List<T>, fmt: Formatting<T>): String { … }

formatList(lists, List.formatting(List.formatting(Int32.formatting())));
```

- Callers write exactly what host callers write under the full
  proposal, so Temper and host usage look the same.
- No `supports` clauses, `@supporter` checks, orphan rule, overlap
  rule, or library metadata index.
- With a [`@fun` interface](../../667-fun-types/README.md) (one `apply`
  method), callers can pass a lambda or function reference, which is
  the easiest thing for hosts to build too.
- Core already works this way: `mappedToListWith` and `join` take a
  function rather than requiring a trait.
- Implicit filling-in can be added later without breaking anything,
  since explicitly passed inputs stay valid and host signatures don't
  change.

The cost: `"${x}"`, `==`, and `<` on a `T` don't "just work" in generic
code; the author calls `fmt.formatTo(x, sb)` or `cmp.compare(a, b)`.
That's more typing in generic code, and nothing more elsewhere, since
operators on concrete types keep their built-in meanings.

## 3. Maps with other key types

Today `MapKey` is sealed: only `Int32` and `String` are keys
(`lib/core/any.temper.md`; `Int64` is a TODO in `numbers.temper.md`). A
new key type needs equality and hashing (or ordering) that agree on
every backend. Here's what each runtime's maps use now:

| Backend | Map in the runtime | Key needs | Custom equality? |
|---|---|---|---|
| C++ | `Mapped::Ordered`: `std::vector` for order plus `std::map` (`mapped.hpp`) | `operator<`, not `std::hash` | `std::map` takes a `Compare`; `unordered_map` would take `Hash` and `KeyEqual` functors |
| C# | runtime `OrderedDictionary` over `Dictionary<TKey, int>` | `Equals` and `GetHashCode` | yes: `IEqualityComparer<TKey>` |
| Java | `LinkedHashMap` | `equals` and `hashCode` | no (only `TreeMap` takes a `Comparator`); needs wrapper keys |
| JavaScript | `Map` (`FreezeMap` when read-only) | SameValueZero: objects by identity | no; needs an encoding or buckets |
| Lua | the table itself, with a side list for order | raw equality: tables by identity, `__eq` ignored | no; needs an encoding or buckets |
| Python | `dict` (`MappingProxyType` when read-only) | `__eq__` and `__hash__` | no; needs wrapper keys |
| Rust | `IndexMap` | `Hash` and `Eq` | no: a `BuildHasher` changes the hash algorithm, not equality; needs a newtype |

Checked: a JS `Map` doesn't find `{a: 1}` with another `{a: 1}`, and
Lua 5.1 finds `t[1]` as `t[1.0]`.

**(a) Keys equal by their own structure.** A record or value type
(RFC 668's value types, a `@data` class from RFC 694, or a class with
`@auto("==")`, which exists today for `==` only) used as a key. No 670 machinery is needed: the
backend generates host-native equality and hashing.

- Java: `equals` and `hashCode` (or a `record`); C#: `Equals`,
  `GetHashCode`, and `IEquatable<T>`; Python: `__eq__` and `__hash__`
  (frozen dataclass); Rust: `#[derive(PartialEq, Eq, Hash)]`; C++:
  a generated `operator<` (lexicographic over fields) for `std::map`.
- JavaScript and Lua: the map encodes such a key to a string (or
  number) for lookup and keeps the original key beside it. The encoding
  must be injective, and it costs an allocation per lookup; a runtime
  hash table with buckets is the faster but larger alternative.
  JavaScript's Composites proposal (Stage 2, per RFC 668's survey) may
  make this native later.
- Requirements: keys must be deeply immutable (a changed field would
  strand the entry), which RFC 668's `@imu` restriction gives, and one
  rule for float fields (NaN and -0.0), which both RFCs leave open.
- Hash values never show: Temper maps iterate in insertion order, so
  host hashing differences can't change output. That also answers most
  of the README's *HashCode* open issue for this case: Temper code never
  sees a hash code at all.

**(b) Keys with a custom equality,** such as case-insensitive strings.
The map would take supporters in its constructor
(`new MapBuilder<K, V>(eq, hsh)`). Only C#'s `IEqualityComparer` and
C++'s functors fit natively; Java, Python, and Rust need wrapper keys
(an allocation per entry and per lookup), and JavaScript and Lua need
buckets. Worse for interop, a Java `Map<Wrapped<K>, V>` is no longer a
`Map<K, V>`, so such maps can't be plain host maps the way Temper's maps
are today. This is where 670-style supporters, and the *HashCode*
question, really matter.

**Which is common?** (a), by far: coordinates, composite IDs, enum
values, tuples of strings. (b) can usually be turned into (a) by
normalizing the key (store the lower-cased string). So the simpler path
is (a): open `MapKey` to value types (or `@auto` types) with generated
host equality and hashing, and leave (b) out until someone needs it.

## 4. Recommendation

A staged path, in the spirit of "keep Temper light" and "when in doubt,
leave it out":

1. **Now: nothing for P1.** No current backend needs descriptors. Write
   down the signature-only lowering rule as the plan for a Perl or PHP
   backend, and decide whether such a backend would require Perl 5.36 or
   later, which may shrink the problem to `"1"` versus `1`.
2. **Now, if wanted: explicit supporters for P2.** Plain interfaces (or
   `@fun` interfaces) in core for `Formatting`, `Equating`, and
   `Comparing`, with ordinary static factories like
   `List.formatting(el)`, passed by hand. Host and Temper usage match,
   and nothing in the type checker changes.
3. **Next: map keys via value types.** Generated host equality and
   hashing for RFC 668 value types (or `@auto` classes), and `MapKey`
   opened to them; `Int64` keys too. Encoded keys on JavaScript and Lua.
4. **Defer:** implicit filling-in, `supports` clauses, operator lowering
   through supporters, overlap and orphan rules, custom-equality maps,
   and a `HashCode` type. Each is additive, so it can follow if explicit
   passing proves painful in real libraries.

**Facts to verify:**

- PHP: from memory, values are tagged at runtime (`is_bool(true)` is
  true, `is_bool(1)` is false, `var_dump` shows `bool` versus `int`),
  so the README's "no clear distinction between ints and booleans" may
  be true only of loose `==` and of array keys (where `true` and `"1"`
  both become the key `1`). PHP isn't installed here, so unchecked.
- Perl: `builtin::is_bool` and boolean tracking, and
  `created_as_number`/`created_as_string`, checked on 5.38.2 here;
  from memory they arrived in 5.36, with the `created_as_*` pair
  documented as best effort. Dual vars (`Scalar::Util::dualvar`) can
  still hold a number and a string that disagree.
- JavaScript Composites' stage: taken from RFC 668's survey, not
  rechecked.
