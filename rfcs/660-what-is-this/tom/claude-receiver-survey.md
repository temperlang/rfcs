# Bare names and `this`: a proposed rule and a usage survey

By Claude Code (Claude Opus 5.5), 2026-12-11, for Tom.
Suggestions only; nothing here is decided.

## 1. The proposed rule

A bare name `x` resolves in this order, and the first match wins:

1. **Lexical names:** locals and parameters, then the module's top level
   and its explicit imports, then builtins. Members *declared* in a
   lexically surrounding class count as lexical too, at that class's
   scope depth. Inherited members don't, except through step 2 when
   that class's `this` is the nearest `this`.
2. **Members of the innermost `this` only,** declared or inherited.
3. Otherwise, an error.

And for `this` itself:

- Plain `this` always means the innermost `this`.
- Any other `this` needs `this@label`, both for members (`this@Outer.x`)
  and as a value.
- No wildcard imports (they're being removed; namespace imports cover
  the need with qualified names).

**Aim:** no other library can change what a bare name means by adding
members or exports. Lexical names come only from code you wrote or
names you imported one by one, and the only implied scope is one type.
So adding a member can only make a failing name valid; it never makes
valid code fail or mean something else. There are no ambiguity errors
to break on, because the priority is fixed.

Compared with the draft: it is approach B (lexical first) with two
limits, innermost `this` only and no wildcard imports, which remove
B's listed cons. Lexical lookup needs no types; only names that miss it
wait on the innermost receiver's type. It replaces the earlier review's
"ambiguity is an error" idea (`claude-review.md`), which would have made
every member addition a possible break.

It also covers class bodies. Today, an inherited interface default
`foo` beats a module-level `foo` in an implementing class, so a library
adding a default silently redirects the call. Under the rule the module
name wins, and the inherited `foo` is reached as `this.foo`.

## 2. Survey: how receivers are used in a large Kotlin codebase

**Method.** Kotlin's own resolver, not a heuristic: the K1 analyzer
(`kotlin-compiler-embeddable` 2.2.0, `TopDownAnalyzerFacadeForJVM`) over
all 1,376 `.kt` files (42 modules) of `~/projects/ktemper`, main and test
source sets. For every bare name it records the resolved call, which
implicit receiver supplied it, the full implicit-receiver stack at the
use, any lexical declaration of the same name, and each `this` target.
13 generated files are counted separately and left out below. Kotlin's
own order differs (locals, then receivers innermost out, then top level),
so the survey counts where the proposed rule would pick differently.
Caveat: 1,515 K1 errors (mostly missing classes from module splits), so
counts may be low by well under 1%.

**Scale.** 5,028 receiver lambdas, 1,254 extension functions, and 400
extension properties. About half the receiver lambdas sit inside another
implied receiver.

### Innermost vs outer implied receiver

| bare name resolves to | innermost | outer (skips a nearer receiver) |
|---|---|---|
| lambda receiver | 9,325 | 126 |
| extension receiver | 1,709 | 57 |

178 of about 11,200 (1.6%) reach past the innermost receiver, after
removing 5 where the outer receiver is the class's own `this`. They
cluster: 83 in one test file, 20 in one translator test DSL, 9 in one
tree-building DSL, and a few `buildList { x.run { addAll(...) } }` spots.

### Where "lexical first" picks differently

Bare names Kotlin resolved to a receiver while a lexical declaration of
the same name exists:

| lexical candidate | uses | under the rule |
|---|---|---|
| enclosing class's declared member, same object | 203 | no change |
| enclosing class's declared member, other object | 73 | changes |
| top level (same package or import) | 52 | changes |
| local or parameter | 9 | changes |

About 134 uses (1.2%) change meaning. They are generic DSL verbs
(`value`, `key`, `If`, `While`) colliding with a class member or a
same-package function. Several would still type-check, for example
`value(x)`, so some changes would be silent. 3,145 more names also match
an outer receiver's member; both orders pick the inner one there.

### Inherited members via a non-nearest `this`

73 bare names reach an *inherited* member of an enclosing class from
inside a receiver lambda, inner class, or anonymous object (61 from
lambdas, 46 of those inherited from another module, such as a backend
base class). Declared members reached that way: 1,325, unaffected.

### `this` and `this@label`

| where | `this` uses | labeled |
|---|---|---|
| everywhere | 2,922 | 184 (6.3%) |
| inside a receiver lambda | 611 | 112 (18%) |

- Labels name a class 99 times, an extension function 51, and a lambda's
  callee 34 (`buildMap` 6, `buildString` 5, `buildSet` 4, `buildList`
  3). 30 of those 34 name the nearest receiver anyway, for readability,
  as in `mapTo(this@buildList)`.
- Unlabeled `this.x` on the innermost lambda receiver: 70 would work
  bare; in 19 a lexical name would win if bare (local 9, class 7, both 2,
  top level 1). On extension receivers: 499 would work bare, and 50 need
  `this.` because a local shadows the name. People already write
  `this.` where a nearer name gets in the way.

### Illustrative cases (ktemper paths)

- Outer receiver reached through an inner one, in `buildList { (node as?
  TypeNode)?.run { addAll(fullBounds.upperBounds) } }`:
  `fundamentals/src/commonMain/kotlin/lang/temper/type2/TypeSolver.kt:2227`.
  `addAll` is the list's; the rule asks for `this@...addAll` or a local.
- Two test DSLs nested; `partialType` comes from the outer one:
  `fundamentals/src/commonTest/kotlin/lang/temper/type2/TypeSolverTest.kt:196`.
- Class member vs DSL verb: `key("kind") { value(kind.name) }` inside a
  class that has its own `value`:
  `tooling/src/commonMain/kotlin/lang/temper/tooling/ToolTree.kt:99`.
  Kotlin picks the sink's `value`; the rule picks the class's.
- Top level vs DSL verb: `key("getter", ...) { value(hasGetter) }` with a
  top-level `value` in the same package:
  `fundamentals/src/commonMain/kotlin/lang/temper/value/ClosureRecord.kt:74`.
- Call vs local of the same name: `for (value in values) { value(value) }`:
  `format/src/commonMain/kotlin/lang/temper/format/ConsoleBackedContextualLogSink.kt:155`.
- Inherited base-class member from inside a builder lambda:
  `for (file in rawBackendFiles)`,
  `be-cpp/src/commonMain/kotlin/lang/temper/be/cpp/CppBackend.kt:159`.

## 3. Suggestions

1. **Keep the rule.** The cost is small and concentrated: about 1.6%
   of implied uses need `this@label`, 1.2% change to the lexical
   meaning, and 73 inherited uses need `this@Class.x`. In exchange, no
   library change can redirect a name.
2. **IDE hint, not a warning.** Temper has errors or nothing, so this
   belongs in the IDE: when a bare name resolves lexically but the
   innermost `this` also has that member, hint and offer `this.name`
   (or a rename). That covers the silent `value(x)` cases above, and
   the reverse quick fix (`this.name` to `name` when nothing lexical
   interferes) is cheap too.
3. **Extension receivers.** If extensions get a `this` parameter (the
   draft's `this` parameter syntax would allow it), treat that receiver
   as the innermost `this` in the extension's body, and lambdas inside
   it as nearer. Treating extension receivers as lexical instead would
   save the 57 outer uses above, but it would make another type's
   members lexical, which is exactly what the rule avoids.
4. **Labels.** Start with type names (`this@Foo`): they carry most
   real labels and need nothing new. Callee-name labels (`this@buildList`)
   are mostly decorative in the data; park them unless nested receivers
   of the same type turn out to need them. Open: whether a type label
   names the nearest `this` of that type (simple) or must be unique.
5. **Plain `this` is always innermost.** The draft's Example 3 resolves
   unqualified `this.bareName` to the narrowest `this` that has the
   member. That makes even explicit `this` type-dependent and lets an
   added member redirect it. Drop it. Likewise, Example 4's `bareName`
   inside `f d@{ ... }` should resolve to the outer `let`, as in B.
6. **Remaining compatibility gaps** (adding members can still change
   meaning elsewhere):
   - **Overloads by best fit.** Adding `putInt(Int)` to an `@overload`
     set makes an existing `put(1)` pick it over `putAny`, bare or not.
     Options: require exactly one applicable member, or treat exported
     overload sets as closed.
   - **Member beats `@extension`.** `c.shout()` switches from an
     extension to a newly added member `shout`. If bare names in a
     receiver's scope may also reach extensions on that receiver (Kotlin
     code does this often: 1,593 uses, like `appendLine`), the same
     switch applies to bare names. Making "member and extension both
     match" an error breaks loudly with an obvious fix.
   - **Inherited members from other libraries** reached via the
     innermost `this`: a new member in a supertype can't steal a lexical
     name, but it can still collide in overload sets or as a diamond
     default (loud today).
   - **Builtins.** As lexical names, new builtins can take a name from
     the innermost `this`. Temper controls builtins, so that is a
     language-versioning matter, not another library's; worth keeping
     the set small and recording it.

## 4. Open questions for Tom and Mike

1. Do builtins rank with lexical names (above the innermost `this`), or
   below it? Above keeps libraries out; below keeps new builtins from
   stealing members.
2. Should bare names in a receiver's scope reach `@extension` functions
   on that receiver, or only members? If yes, member-vs-extension needs
   a rule.
3. Exactly-one-match for `@overload`, or closed exported overload sets?
4. Labels: type names only, or also callee names (`this@buildList`), or
   explicit `label@{ ... }`?
5. Is the one-time migration in class bodies acceptable (module names
   now beat inherited members), with the IDE hint to find the spots?
6. Does the rule settle the draft's approach A vs B question, so that
   Examples 3 and 4 can be rewritten to match?
