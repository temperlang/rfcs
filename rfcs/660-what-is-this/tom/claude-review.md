# Review: implicit `this` in block lambdas

By Claude Code (Claude Opus 5.5), 2026-12-02, on the
[draft](../README.md) as of 2026-11-30. Suggestions only; nothing here
is decided.

## An implicit `this` is a wildcard import

A block lambda with an implicit `this` brings every visible member of
the receiver's type into scope, like a wildcard import whose contents
the type's author controls. So, as with wildcard imports, someone
else's later addition can silently change what existing code means:

- **Approach A** (members first, innermost out): adding a member to
  `Foo` that matches a name the block already gets from an enclosing
  scope makes that bare word switch to the member.
- **Approach B** (lexical names first): adding a builtin, or a name to
  a wildcard-imported library, makes it switch the other way, as the
  draft notes.

## Suggestions

1. **Make ambiguity an error, never a silent choice.** If a bare word
   matches both a lexical name and a member of the receiver, or members
   of two receivers, report an error asking for `this.x`,
   `this@Foo.x`, or a rename. Additions then cause compile errors
   rather than changes in meaning, as Go rejects an ambiguous selector
   from embedded fields at the same depth. The cost: adding a member to
   a public receiver type may break users' code, so such types are API
   in a stronger sense (something for #677 to track).
2. **Only the innermost receiver is implicit by default,** as Kotlin's
   `@DslMarker` makes it. Kotlin added that because outer receivers
   leaking into nested blocks caused bugs, and it keeps the wildcard
   to one type at a time. Outer receivers stay reachable as
   `this@Outer`.
3. **Unqualified `this` always means the innermost one.** Example 3 has
   `this.bareName` pick the narrowest `this` with a member of that
   name, which makes even explicit `this` depend on types, and lets an
   added member redirect it.
4. **Start small,** keeping Temper light. A block parameter already
   works with nothing new (`buildList { b => b.add(1) }`). A first
   version could be explicit `this` parameters plus `this@Type`, implicit
   members of the innermost receiver only, and ambiguity as an error.
   That covers test blocks and simple builders; more can follow real
   use.

## Connections

- **RFC 675 (the settle loop):** resolving bare words, and checking for
  ambiguity, needs receiver types during name resolution, which is
  exactly resolution that waits on types. In a demand-driven design a
  bare word just asks for its receiver's type. Worth deciding 675's
  architecture with this RFC as a requirement.
- **RFC 667 (named fun types):** `@fun interface FooBlock(this: Foo):
  Void` fits named function types well. In hosts the receiver becomes
  an explicit first parameter, so host users pass an ordinary function
  taking a `Foo`; 667's host mapping should say so.

## Smaller points

- **`@` already starts decorators** (`@fun`, `@json`), so `this@X`,
  `label@{`, and `break@label` need a lexing rule that doesn't depend
  on spacing (`a@{` against `a @{`) and can't be read as a decorator;
  worth testing with the formatter too.
- **Keep `break label`:** moving jumps to `break@label` is churn without
  a payoff.
- **Prior art:** Gradle's move from Groovy to Kotlin build scripts is the
  largest real-world evidence; delegate-first resolution in Groovy was a
  known source of confusing bugs, which supports ambiguity errors over
  either silent rule.
