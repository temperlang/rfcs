# Approach A and the single settle loop

By Claude Code (Claude Opus 5.5), 2026-12-12, for Tom. Suggestions
only; nothing here is decided.

Reads the [draft's approach A](../README.md#approach-a-type-dependent-inside-out)
against RFC 675's rules: the [distilled spec](../../675-single-settle-loop/tom/claude-distilled-spec.md)
(L5, S2, S6, S7, S8), [typing](../../675-single-settle-loop/tom/claude-typing-and-inlining.md)
(T11, T13), and the [architecture](../../675-single-settle-loop/tom/claude-architecture.md)
(`receiver_of`), aiming at what Mike prefers: semantics close to
Kotlin's, and approach A.

## Verdict

- **Typing already runs outside in,** and a block's receiver is just
  another parameter of its function type. So the existing inference
  rule already keeps the receiver's type from ever depending on the
  block's body: magic `this` adds no type cycle.
- **The only new problem is when names resolve.** Today expansion
  resolves every name before typing. If every bare word must wait for
  its block's receiver, and the receiver is known only by typing, that
  is a cycle (3.1 to 3.3).
- **My approach:** Kotlin's order (locals, then receivers innermost
  out, then module, imports, and builtins), with builtin macros never
  shadowed by members. Expansion resolves locals and macros as today;
  every other name in a receiver block stays pending and is resolved
  once, in the typing walk, when the block's receiver is known. S2, S6,
  and main's two rounds are unchanged. Roughly 800 to 1,300 lines.

Examples use today's syntax plus RFC 660's proposed `this` parameter,
marked `// 660`.

## 1. What approach A asks

```temper
@fun interface FooBlock(this: Foo): Void;  // 660
let f(block: FooBlock): Void { … }
f { bareName }  // this.bareName if Foo has one, else lexical
```

Every bare word first asks the receivers' members, innermost first, so
resolving it needs the receiver's class.

## 2. Typing is already outside in

S2's walk types a call top-down: the callee first, then the other
arguments, then each block against the function type its place wants.
For a generic call, T11 and the existing rule "function literals'
results from their bodies" fix the order: type arguments given, else
the other arguments, then the wanted type, then each literal's body,
one at a time, in order, for what's still open. A body gives only type
parameters that appear in the result or `throws` of the function type
it's placed at, and in none of that type's parameters, so a literal's
parameters never wait for a literal's body. A body's solution outside
the type parameter's bound isn't taken.

**A receiver is just another parameter** of the function type
(`ListBlock<T>(this: ListBuilder<T>)`), so the rule already says its
type never comes from the block's body. Typing needs no change for
magic `this`.

What changes is name resolution: expansion resolves every name before
typing, since a name might be a macro. Naive approach A makes every
bare word in a receiver block wait for the receiver. Where declarations
alone give it (`buildList`, `html { body { … } }`, test blocks, a
method on a declared variable, `{ (this: Foo) => … }`), that's fine.

## 3. What breaks if every name waits for the receiver

Breaks of naive members-first, not of the loop or of typing.

### 3.1 `this` solved from another argument

```temper
@fun interface WithBlock<T>(this: T): Void;  // 660
let with<T>(x: T, block: WithBlock<T>): Void { block(x) }
with(order) { ship() }  // Kotlin's with(order) { … }
```

`T` comes from typing `order`. If every word (`let` and `if` too,
macros resolved by name) waits for the receiver's members, the block
can't expand, and the unit is typed only once expanded (S2). Forcing
ends the cycle (L5): `ship` is undeclared. No hang, but it fails.

### 3.2 and 3.3: a callee only typing knows, overloads

```temper
pick(builders).div { text("hi") }  // pick<T>(items: List<T>): T
@overload("write") public writeHtml(d: HtmlDoc, block: HtmlBlock): Void { … }
@overload("write") public writeSvg(d: SvgDoc, block: SvgBlock): Void { … }
out.write(doc) { title("x") }
```

Which `div` needs `pick(builders)` typed (as does an unannotated `let b
= pick(builders)`, T13); which `write` needs `doc` typed. Same cycle.
Typing "easy" cases during expansion would be a second, partial typer,
which S2 exists to rule out.

### 3.4 Not a break: a type parameter only the body could give

```temper
let xs = buildList { add(1) }  // Kotlin infers List<Int> from add(1)
```

Bodies do give type parameters: `ls.map { x => x + 1 }` gets `O` from
the body and `x`'s type from `ls`. `buildList` fails because its `T`
appears in a parameter, `this: ListBuilder<T>`, so the existing rule
won't take it from the body, and T11 asks for `buildList<Int>` or a
declared type. Kotlin's builder inference would type the body (section 4).

### 3.5 Members shadowing macros

```temper
test("sums") { assert(sum(xs) == 6) }
```

With `this: Test`, members-first finds `Test`'s `assert(success,
message)` before the macro, losing its generated message; a member
named `if` would change how the whole body expands.

## 4. Why the rules are this way

- **Expansion before typing.** A macro rewrites the code around it, so
  typing first types the wrong thing. *Relaxing it* means typing
  provisional trees and throwing work away.
- **S2: one typing walk per expanded unit:** linear time, each error
  once at its site, no backtracking. *Relaxing it* means typing some
  arguments early and again later; errors show up twice or disagree.
- **S6: facts are only added.** A resolved name never changes, so
  output is the same every run. *Relaxing it* (resolve lexically, then
  switch to a member once types arrive) means undoing expansions that
  used the first answer, which can oscillate.
- **T11 and literal bodies: a fixed inference order.** Type arguments
  come from what's written around a block before its body, and a body
  only gives its result and `throws`, so a block is typed knowing what
  its parameters, `this` included, must be. *Relaxing it* is Kotlin's
  builder inference: typing a body to learn its own parameters' types.
- **L5 and S8: unknown is lexical, cycles are errors;** nothing hangs.

## 5. My approach

### Rules

1. **Order, close to Kotlin's.** A bare name resolves to the first of:
   locals (declarations inside the enclosing functions and blocks,
   parameters included); then members of implicit receivers, innermost
   out, the enclosing class's `this` last; then module-level names,
   imports, and core. Kotlin does the same: locals beat receiver
   members, which beat top-level and imported declarations. So `val
   length = 5; with("abc") { println(length) }` prints 5, and a
   top-level `append` loses to `with(sb) { append("x") }`'s member.
   (Kotlin's extensions and `invoke` add finer points, not covered.)
2. **Macros and keyword-like builtins** (`let`, `if`, `for`, `assert`,
   `true`, `null`, operators: Temper's builtin table) are never
   shadowed by members; locals and module names still shadow them, as
   today. All macros are builtins now; user-defined ones (planned,
   temperlang/temper#8) would follow the same rule. So expansion needs
   to know only which names are macros.
3. **Pending names.** In a block with an implicit receiver, expansion
   resolves a name if it is a local or a builtin macro. Any other name
   stays pending, keeping its lexical answer. Type names (annotations,
   `new`, `is`, `as`, type arguments) resolve lexically, as members
   aren't types. Outside receiver blocks nothing changes.
4. **Resolved once, in typing.** The typing walk reaches a block after
   its callee and other arguments, so it knows the block's wanted
   interface and its `this`. Each pending name there resolves to the
   innermost receiver with that member, else its lexical answer, else
   it's undeclared. Facts are only added (S6); one walk (S2).
5. **Where `this` comes from:** anything typed before the block: the
   callee expression, other arguments (`with(order) { ship() }`),
   explicit type arguments, the wanted type, or the overload candidate
   other arguments choose. Never the block's body (section 2). The
   receiver's class is enough to resolve names; its open type
   arguments are T11's business.
6. **Errors.**
   - Receiver unknown before the block (only the body could say, or
     overload candidates differ in it and nothing chooses), at the
     block: "can't tell what `this` is in this block; write `{ (this:
     Foo) => … }` or give a type argument".

   - A name in neither the receivers nor lexically: the usual
     undeclared name.
   - A member named like a macro is reachable only as `this.name`.
     I'd document it rather than make it an error at the declaration.
     std's `Test` has exactly such a member, `assert`, called on purpose
     as `test.assert(…)` by the macro; an error would reject it, and the
     `this.` fix is obvious. When in doubt, leave it out.
   - A hidden receiver (an error elsewhere): pending names take their
     lexical answer, and nothing more is reported (L5).

### Worked examples

```temper
with(order) { ship() }                        // ok: order's ship
pick(builders).div { text("hi") }             // ok: div's this from pick's T
out.write(doc) { title("x") }                 // ok if doc's type picks one
buildList { add(1) }                          // T11 error: say buildList<Int>
test("sums") { assert(sum(xs) == 6) }         // assert stays the macro
```

```temper
let fill(): List<Int> {
  let add(x: Int): Void { … }
  buildList<Int> { add(1) }  // calls the local, not the builder's add
}
```

Local beats member, as in Kotlin, where it's a known gotcha; an IDE
hint can offer `this.add`. A module-level `add` would lose.

### The alternative: lexical first

The [receiver survey](claude-receiver-survey.md)'s rule puts all
lexical names, module-level ones included, before members. Compared:

- **Closeness to Kotlin.** Mine matches Kotlin's order. Lexical first
  differs wherever a module-level name or an enclosing class's member
  collides with a receiver's member: about 125 of 11,200 implied uses
  in Kotlin Temper's own sources.
- **Stability.** Under lexical first, no library can redirect a name by
  adding a member. Under mine, as in Kotlin, a new receiver member can
  silently take over a module-level or imported name in its blocks.
- **What's pending.** Lexical first leaves only lexical misses pending
  (DSL verbs and typos). Mine leaves every non-local, non-macro name in
  a receiver block pending: most names in DSL bodies, helper functions
  and constants included. Same machinery, more names through it.

Costs of mine, honestly: those names get their meaning only in typing.
A macro in the block asking about one gets "unknown" (S7; no round-1
macro asks today). IDE hover and go-to-definition need the unit typed. Main's dead-branch pass between rounds can't count
a pending name as undeclared, so an `if (false)` branch inside a
receiver block is reported, not dropped as recovery. Flow facts are
unaffected, since locals resolve as before.

I'd take Kotlin's order: the code cost is the same, the run-time cost
small (a lookup per pending name), and it's what Mike and Kotlin users
expect. If stability wins instead, rules 2 to 6 stand as they are.

### Cost and fit

Roughly 800 to 1,300 lines plus tests, without `this@`: the pending
state, member lookup with inherited members (the `ClassScope` fact has
them), resolution in the typing walk recorded as a fact (lowering adds
the `this`), the receiver error, the `(this: Foo)` check (RFC 667's
strictly-nominal rule), and the test macro's `this`. It fits main's two
rounds (round 1 leaves names pending, round 2's typing resolves them)
and the one loop alike, where `receiver_of` becomes a query.

## 6. Open questions

1. **Order:** Kotlin's (recommended), or lexical first for stability?
2. **Macro-named members:** document `this.name` (recommended), or an
   error at the declaration?
3. **Overload sets** whose candidates differ in the block's receiver:
   accept when other arguments choose (recommended), or require the
   method's own name?
4. **Outer receivers:** innermost out as Kotlin, or innermost only as
   the survey suggests, with `this@label` for the rest? Kotlin's
   `@DslMarker` exists because outer receivers leaked.
5. **T11's wording** should name literals' bodies as the last source
   of type arguments, as typing already does.
