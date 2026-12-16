# Pattern matching over objects: notes from MVS

Mike S.'s notes for [#686](https://github.com/temperlang/temper/issues/686), adapted from
[Functional patterns & API/implementation independence](https://github.com/mikesamuel/pl-musings/blob/main/patterns-oop/index.md),
which has a playground and a fuller treatment.
Nothing here is decided, and all the Temper syntax below is hypothetical.

Tom's [initial thoughts](../tom/claude-initial-thoughts.md) put patterns in `when` last, after deep destructuring, spreading and punning.
These notes cover three problems any design for them has to solve:

1. [**TOCTOU**](#the-toctou-problem): objects can give a different answer each time they're asked, so a pattern's checks have to hold in its arm's code.
1. [**Property chains and value lines**](#property-chains-and-value-lines): an abstraction that lowers rich patterns to temporaries, `if`s, and a `when` on an index, which every backend already supports.
1. [**Left-hand and right-hand names**](#left-hand-and-right-hand-names): whether a bare name in a pattern captures a value or compares against one.

## The TOCTOU problem

With algebraic data types, a pattern matches against the representation.
The `status` an arm sees is the `status` that was tested, and reading fields in any order means the same thing.

Temper's classes have getters, and a getter is code.
Nothing but its current implementation makes it free of side effects, or makes it return the same value twice.
Encapsulation is why it can change, and it's also why a pattern can't assume anything about it.

TOCTOU (time of check isn't time of use) bugs, and attacks, come in two kinds.

**Reading twice.**
The check reads a property, and the use reads it again:

```js
function gatekeeper(o) {
  if (o.x === "good") {
    privilegedCode(o.x);  // A getter can return "good" the first time and "evil" the second.
  }
}
```

Reading once, `let { x } = o`, and using what was checked fixes this kind.

**User code running between the check and the use.**
Even reading each property once, any user code that runs after the check can change what was checked:

```js
function gatekeeper(o) {
  let arr = o.arr;                              // Read once.
  if (arr.every((el) => el.startsWith("good"))) {
    let n = o.n;                                // n's getter rewrites arr's elements.
    privilegedCode(arr, n);
  }
}
```

Reading once doesn't fix this kind, when what was read is mutable.
[CWE-367](https://cwe.mitre.org/data/definitions/367.html) counts concurrency and races as enough, but as this shows, a single thread suffices.

### What Temper can guarantee

- **Each property chain is read at most once on any path through a match**, and an arm's captures are the values that were tested.
  Patterns lower to reads into temporaries, so this holds however the getters behave.
  Destructuring, `let { a, b } = o`, gives the same guarantee.
- **Tests on values from value lines are safe from both kinds.**
  Booleans, numbers, strings and null are immutable, so once read and tested, a value stays what was tested.
- **Type tests are safe**, since an object's class doesn't change.
- **Captures of mutable objects aren't safe from the second kind.**
  A pattern that tests a `ListBuilder`'s length and captures it can't stop a getter read later in the same match from adding to it.

So patterns in Temper are TOCTOU-safe exactly when what they test and capture is immutable.
Some things that could help with the rest:

- `@imu` already marks deeply immutable classes, so a lint could point out captures of types that aren't, at least in code marked security-sensitive.
- An `as copy`, or a convention of capturing `xs.toList()`, would copy defensively before checking.
- Getters declared free of effects, if [RFC 674](../../674-pluggable-effects/README.md)'s effects can say so, would let the compiler reorder and share reads freely.

### Order of reads

A decision tree shares tests between rules, which means reading properties in an order the programmer didn't write.
That's harmless for ADTs, but a getter with effects could notice.
There's no general way to have both efficient tests and a fixed order of reads, so the guarantee is the one above, at most once per chain, and not an order.
Type authors should make their getters' meaning independent of the order they're read in, and the docs should say so.

Encapsulation also costs something here.
If a response's `ok` is computed from `status`, a match in the same module as the class could test `ok` using the `status` it already read.
A match in another module can't, since the class could change in a later version of its library.

## Property chains and value lines

The goal is to lower a `when` with patterns to simpler constructs every backend has, in three parts:

1. **Temporaries**, so that each property chain is read at most once: the stable view of an unstable object.
1. **A decision tree** of nested `if`s, which sets an index saying which arm applies.
1. **A `when` on that index**, which runs the arm with its captures bound.

```temper
// Hypothetical.
when (response) {
  let { ok: false, status } -> handleError("unexpected response: ${status}");
  let { shortMimeType: ["application", "json"], json } -> handleJson(json);
  let { status: 307, headers } -> fetchAgain(headers.location);
  else -> handleError("unrecognized response");
}
```

lowers to something like:

```temper
// A sketch of the lowered form.
let matched = response;
var status: Int? = null;               // read by both a test and a capture
var shortMimeType: List<String>? = null;  // a prefix shared by two tests
var decision = -1;
if (matched.ok) {
  status = matched.status;
  if (status == 307) {
    decision = 2;
  } else {
    shortMimeType = matched.shortMimeType;
    decision = if (shortMimeType.length == 2 && shortMimeType[0] == "application" && shortMimeType[1] == "json") { 1 } else { 3 };
  }
} else {
  decision = 0;
}
when (decision) {
  0 -> do { let status = matched.status; handleError("unexpected response: ${status}") };
  1 -> do { let json = matched.json; handleJson(json) };
  2 -> do { let headers = matched.headers; fetchAgain(headers.location) };
  else -> handleError("unrecognized response");
}
```

Arm 0 reads `status` itself, since no test on its path did; on every path, `status` is read at most once.
Backends with a native `match`, such as Python, Rust, C# and Java, can resugar from the patterns rather than this lowered form, as Tom's notes suggest.

### Property chains

A **property chain** is a path from the matched value down through its properties and indices: `.status`, `.shortMimeType[0]`, `.headers.location`.
Every test and every capture is about one chain.

```kotlin
sealed class PropertyKey
data class NamedKey(val name: String) : PropertyKey()  // obj.name
data class IndexKey(val index: Int) : PropertyKey()    // obj[index]

data class PropertyChain(val keys: List<PropertyKey>)
```

The set of all chains of a type needn't be finite, or even enumerable, since object graphs have cycles.
Only the chains a particular `when` mentions need to be, and they always are.

**Temporaries:** there's one for each chain that's read more than once among the tests and captures, plus each prefix shared by two or more chains that are read, so that intermediate objects like `matched.shortMimeType` are read once too.
Not every path needs every temporary, so they start empty, as with the `Int?`s above, and are filled in as the tree reaches the tests that need them.

### Atomic tests and prerequisites

Each inner node of the tree performs one **atomic test** on one chain:

```kotlin
sealed interface AtomicTest {
    val tested: PropertyChain
    /** Must hold before [tested] can be read safely. */
    val prereqs: List<Requirement>
}

/** Whether [tested]'s value is a [type]. */
data class RttiTest(
    override val tested: PropertyChain,
    override val prereqs: List<Requirement>,
    val type: TypeDescriptor,
) : AtomicTest

/** Whether [tested]'s value is in [range], on [valueLine]. */
data class ValueTest<T : Any>(
    override val tested: PropertyChain,
    override val prereqs: List<Requirement>,
    val valueLine: ValueLine<T>,
    val range: Range<T>,
) : AtomicTest
```

**Prerequisites** are what lets a tree test OOP sequences safely.
A cons list can be taken apart step by step, but an indexed list can't: reading `xs[0]` is only safe on a path where some earlier test implies `xs.length >= 1`.
The tree builder only picks a test whose prerequisites are implied by the tests already on the path.
In Temper, prerequisites come from:

- **indices**: `xs[i]` needs `xs.length > i`;
- **nulls**: `.p.x` needs `.p` not to be null;
- **types**: `.r` in `is Circle { r }` needs `is Circle`, since only circles have an `r`.

ID3, which greedily picks the test that best splits the remaining rules, works once restricted to tests whose prerequisites hold.
It does better if it also counts the tests a test unlocks.
Maranget's [good decision trees](https://dl.acm.org/doi/abs/10.1145/1411304.1411311) are the literature to start from.

### Value lines

A **value line** is a total order over the values of one type, with no NaN surprises:

```kotlin
interface ValueLine<T : Any> {
    val min: T?               // null if there's no least value
    val max: T?               // null if there's no greatest value
    fun follower(x: T): T?    // the next value, or null if unknown
    fun preceder(x: T): T?    // the previous value, or null if unknown
    fun compare(a: T, b: T): Int
}

data class Range<T : Any>(val min: EndPoint<T>?, val max: EndPoint<T>?)  // null: the line's limit
sealed interface EndPoint<T : Any>
data class Open<T : Any>(val value: T) : EndPoint<T>    // excludes value
data class Closed<T : Any>(val value: T) : EndPoint<T>  // includes value
```

Ranges let the tree builder merge, split and contradict tests:

- `[0, 3] ∪ [4, 5]` is `[0, 5]` on `Int`, because 4 follows 3, but not on `Float64`.
- `{ x: 0, x: 1 }` is an empty range, which can be reported before building the tree.

Temper's value lines follow its own `<=>`, in the temper repo's `docs/language/builtins.md`, so that patterns agree with `==`:

| Type | Order | Min | Max |
|---|---|---|---|
| `Boolean` | `false`, `true` | `false` | `true` |
| `Int`, `Int64` | numeric | the type's least | the type's greatest |
| `Float64` | −∞, …, −0.0, +0.0, …, +∞, NaN | −∞ | NaN |
| `String` | by code point | `""` | none |
| null | a single value | `null` | `null` |

Unlike in the essay, NaN sorts above +∞, because that's what Temper's `<=>` does.
A nullable chain is tested on the null line first, then on its type's line.
Enums ([RFC 50](../../50-enum-types/README.md)) could be value lines too, with every follower known, which makes exhaustiveness over their values checkable.

### Rules as disjunctions of conjunctions

An arm can have several patterns, and a pattern can require several things, so each arm becomes an OR of ANDs:

```kotlin
data class Requirement(val test: AtomicTest, val outcome: Boolean)
data class ReqConjunction(val requirements: List<Requirement>)
data class RuleDisjunction(
    val alternatives: List<ReqConjunction>,
    val captures: Captures,       // property chains, and the names they're bound to
    val actionIndex: Int,
    val isFallback: Boolean = false,  // `else`
)
```

This is the separation of duties: a pattern's syntax only has to produce rule disjunctions, and the tree builder never sees syntax.
Custom pattern syntax for types with familiar textual forms, such as URLs, could produce the same rules later.

### Checks the tree makes possible

- **Missing cases:** a leaf no rule reaches.
  The path to it gives the message: "no arm matches when `status` is 200 and `shortMimeType[0]` is `"text"`".
  In a `Void` context, an implicit `else -> {}` is safe.
- **Overlapping patterns:** a leaf more than one rule reaches.
  The first arm can win, as `when` does today, or it can be an error.
- **Impossible tests:** empty ranges, pruned from the tree, and reported when a pattern contradicts itself.

The tree keeps testing after only one rule is left, so that a rule isn't taken for values it doesn't match.

The matched expression has to be typed before the tree is built, because its type chooses each chain's value line.
Unlike ADT patterns, these don't help infer the matched expression's type.

## Left-hand and right-hand names

In a pattern, a bare name could be either:

- **left-hand**: a capture, declaring a name for the matched part, as `x` does in `{ x: 0, y }`; or
- **right-hand**: a reference, comparing the matched part against the name's value, as `PI` should in `[_, _, PI]`.

Literals are always right-hand: `0`, `"json"`, `true` and `null`.
Names are the problem, and constants like `PI` show it best.

### What other languages do

| Language | Rule | Known trouble |
|---|---|---|
| Python | Bare names capture, dotted names compare: `case Color.RED`. | `case PI:` captures, and matches everything; Python reports it only when it makes later arms unreachable. |
| Scala | Lower-case names capture; upper-case names, and lower-case names in backticks, compare. | Depends on a naming convention. |
| Rust | A name that resolves to a constant or a unit variant compares; anything else captures. | A misspelled constant captures, and matches everything; there's a lint. |
| Swift | `let x` captures: `case .point(let x, 0)`. | Wordy in nested patterns. |
| C#, Java | Captures declare a type or `var`: `Point(var x, 0)`. | Wordy, but never ambiguous. |
| The essay | Bare names capture; `$(…)` unquotes an expression to compare against. | |

### Destructuring decides the default

In `let { x, p: { y } } = o`, every name is left-hand, and [Tom's notes](../tom/claude-initial-thoughts.md) start with deep destructuring.
Patterns should read the same way, so **names in patterns are left-hand by default**.

### Arms introduced by `let` or `case`

A pattern arm starts with a keyword, `let` or `case`, and an arm without one is an expression, as today:

```temper
// Hypothetical.
when (p) {
  LIMIT -> …;               // an expression: compares p with LIMIT, as today
  let { x: &LIMIT, y } -> …;  // a pattern: captures y where p.x is LIMIT
  is Circle -> …;           // a type test, as today
}
```

- **Today's `when` keeps working.**
  Bare arms stay right-hand, so `LIMIT ->` compares as it does now.
  The keyword says where left-hand names start, and the braces and brackets don't need to mean anything on their own.
- **A pattern arm reads like destructuring.**
  `let { x, y } -> …` in a `when` and `let { x, y } = p;` in a block declare `x` and `y` the same way.
  A destructuring `let` is a pattern that can't fail, or that bubbles if it can.
- **The captures are declarations, so they can be decorated.**
  Whatever can decorate a `let` can decorate a capture's implied declaration:

  ```temper
  // Hypothetical.
  when (request) {
    let { method: "POST", @copy items, var retries } -> …;
  }
  ```

  `var` makes a capture assignable in its arm.
  `@copy` could be the defensive copy from [the TOCTOU section](#what-temper-can-guarantee), taken before the arm's tests rely on the value, so a later getter can't change it.
  Other decorations work as on any declaration, and new ones need no new pattern syntax.
- **`case` is already reserved.**
  The grammar has `MatchCase := "is" Expr | "case" BalancedTokenList | Expr`.
  The tokens after `case` are kept unparsed, for a macro belonging to the subject's type to take apart, which Kotlin Temper planned and never wrote.
  The new compiler reports it as unsupported for now.

That suggests a division of work between the two keywords:

- **`let` for ordinary patterns:** braces for properties, brackets for indices, and literals and `&` names for values.
  It needs no knowledge of the subject's type to parse, and it lowers to property chains as above.
- **`case` for patterns a type provides,** such as the essay's URL patterns, `case "https://example.com" ("/" ... as path) "?q=" q`.
  The tokens wait until the subject's type is known, as they do now, and the type's macro produces the same rule disjunctions, so the tree builder and its checks are shared.

### `&` for right-hand names

A prefix `&` would mark a name as right-hand:

```temper
// Hypothetical.
when (angles) {
  let [_, _, &PI], let [_, _, &(-PI)] -> deliciousPie();
  let { x: 0.0, y } -> pointOnYAxis(y);
  let [x] -> one(x);
}
```

- `&PI` compares against `PI`'s value, and `&(expression)` against an expression's.
- Prefix `&` isn't used in Temper yet.
  Infix `&` needs a left operand, so in a pattern, where an operand would start, `&` can only be the prefix.
- Dotted names need it too, `&Color.red`, so the rule stays simple, even though a capture can only be a simple name.
- A misspelled `&Pi` is an undeclared name, an error, rather than a capture that matches everything.
- A forgotten `&` is a capture that matches everything, which the tree finds: it makes later arms unreachable, or overlaps them.
  A lint can also warn when a capture masks a name already in scope, as `PI` would: "did you mean `&PI`?"

### Names that `&` refers to

- **What `&` may refer to.**
  A `let` is fixed for the match, but a `var` could change between one match and the next, and while the match runs if a getter changes it.
  `&` could be limited to `let`s, or the value could be read once at the start of the match, like a temporary.
- **Values not known when compiling.**
  If `&PI` isn't a constant the compiler knows, the tree builder can't put it on a value line next to other values.
  It becomes an opaque equality test, so arms comparing against it can't be proved not to overlap, and the first one wins.
- **Interaction with [#660](../../660-what-is-this/README.md).**
  Inside a block lambda with a `this`, `&length` resolves as any bare name does there, possibly to `this.length`.
  A capture declares a local in its arm, which masks a member of `this` of the same name.

## Open questions

- Left-hand by default with `&`, or another marker?
  `&` reads as "the value of", but it could suggest a pointer to people who know C, C++ or Rust.
- Which decorations make sense on captures, besides `var` and `@copy`.
- Whether `case` patterns can use `&` names and decorated captures too, or each type's macro decides its own syntax.
- Whether a pattern can appear where a destructuring `let` can, so `let { status: 200, body } = response;` fails, or bubbles, when `status` isn't 200.
- Overlapping patterns: the first wins, as `when` does today, or an error?
- How a pattern says "this chain is captured and also tested": `{ status: 307 as s }`?
- Whether patterns should offer `as copy` or a lint for mutable captures, and where the line for "security-sensitive" is.
- Sequence patterns ("starts with this, then any number of those") need parsing-like matching, as in [OMeta](https://tinlizzie.org/~awarth/papers/dls07.pdf), rather than a fixed tree, and a defensive copy to stay stable.
  Probably later, if ever.
