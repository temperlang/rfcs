# Proposal: What is the meaning of `this`!?

Author(s): Mike S.

Last updated: 2026-11-28

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/660

## Abstract

`this` has one meaning in method, constructor, getter/setter bodies, and property initializers.

It has another meaning inside `test("testname") { assert(...) }` blocks.

It'd be nice if we could have lambdas use `this` implicitly to enable idioms like the below, touched on in [RFC 659](../659-memory-management/README.md):

```
buildList {
  add(1)    // equivalent to this.add(1)
}
```

The goal is to let people extend the language with structured approaches, Kotlin DSL style, by crafting interfaces whose block lambdas get a `this`.

This proposal has three problems to solve:

1. a syntax for qualified `this`, to say which of several `this` values is meant;
1. a syntax for declaring a `this` parameter, in a functional interface type and in an explicit block lambda signature;
1. how bare words in block lambdas resolve, when some of them may be implicit members of a (possibly implicitly declared) `this` parameter in scope.

## Background

### Structured approaches

In structured approaches, operations align with block scopes.
Things happen on entry into a block and on exit from it, so there can be corresponding actions or checks at the beginning and end of a block, and the way an API is used reflects the structure of the program.

- **Structured resource use and release.**
  A `processFile` operation takes a block lambda.
  Just before the block starts, the file is opened, and within the block, it's available.
  Then, regardless of how control leaves the block, any cleanup on the file handle happens.
  Users of this operation do not need to worry about cleanup; the same `processFile` user function
  via which they specify the file and the operation on its content handles all that.
- **Structured parsing.**
  The block structure mirrors what you'd do in a handwritten recursive descent parser.
  You consume some tokens, delegate parsing a prefix of the remaining input to another parser, and abandon a parsing context when you don't find the token you expected, backtracking to another part of the grammar.
  Intermediate parse states are cleaned up consistently, so what you end up with is guaranteed to reflect the grammar expressed in the code.
- **Structured building** of tree structures, where the tree's structure mirrors, to some degree, the code's structure.

Delegation works in each of these.

Kotlin DSLs have proved remarkably effective in encouraging structured approaches, as long as someone thinks through the problem and puts the effort into crafting a good API.
They depend very much on resolving members and operators against `this`.
That's what we want to enable.
Where structured approaches work, they're really good for code quality and software reliability, and it would be great if people could experiment, extending the language with structured approaches to the problems they face.

### Bare words and `this`

Bare words in program texts need to be resolved to references.  In the
examples in the abstract above, `test` is a bare word that eventually resolves to a
reference to the `test` builtin, `assert` is a bareword that resolves
to `this.assert` based on the fact that there is a `this` type in
context whose type is `Test` from `std/testing`.  In the second
example, `buildList` and `add` are bare words that need similar
resolution.

In a class or interface body, a bare word can be a reference to a member defined in that class or interface, or to a non-private member inherited from a supertype.
In the same way, `assert` is a member of the test's `this`, so resolving names needs to know the type of `this`.
Previously, we resolved all names before typing anything.

In the old Kotlin-based Temper compiler, *DotHelper* allowed
suspending judgement over the meaning of some operations until type
information was available to disambiguate.

### Block lambdas today

Today, a block lambda can have a signature and say what inputs it takes, but it can't take a `this` parameter.

Test blocks are the exception, which shows that we've already recognized this is useful.
A test block runs in the context of a test object that provides assertions, available in the test's scope.
The test object is stateful, which allows soft assertions by default.
The structural guarantee is that however control exits the test block, the test macro's expansion checks the test object immediately after, propagating any soft assertions built up over the course of the test, so a test never spuriously passes, as long as the block actually exits.

### Qualified `this` elsewhere

OO programming languages in the C++ / Java / JavaScript tradition often
use the pronoun `this` to refer to the current object.

Name masking is a thorny problem.  When block scopes nest, or names are
reused, a declaration can make a name in an outer scope unavailable.
`let x; ... do { let x; ... /* Outer x is masked */ }`.  To allow
referring to `this` from outer scopes, Java allows qualified-this
syntax: `TypeName.this` and Kotlin achieves something similar with `this@TypeName`.

Kotlin DSLs are remarkably effective at allowing block lambdas with
type-mediated resolution of bare names to properties and methods on multiple
`this` values defined in overlapping scopes to work together.
This allows bolting on structured (around block scopes) approaches to
any number of problems like building tree like values, exposing resources
that are reclaimed when control leaves a scope, and guaranteeing if-this-then-that
relationships based on entry into and out of scopes.

Extending structured programming and by-construction guarantees is
good for system health, and flexible yet consistent implicit `this`
member resolution from bare names is good.

Sound IDE refactorings to exisitng code that has multiple `this` values in play
benefit from being able to rewrite an implicit (bare name) use of a paricular
`this`'s member to use an explicit and possibly qualified member.

## Proposal

The design spaces for the two syntax problems are smaller, without many competing proposals, so they come first.

### Qualified `this`

New syntax should be familiar to our target audience, if there are familiar analogs.

- **JavaScript doesn't solve this problem.**
  Classes nest, and non-arrow functions nest, and each introduces a `this`, but JavaScript has never offered a way to say which one you mean.
  If you want an outer `this` available, unmasked by an inner one, you assign it to a `const` in the outer scope and use that from the inner one.
  That would probably work in Temper too.
- **JVM languages and C#** show that it's good to have a syntax, at least so that IDEs can refactor automatically, that lets the programmer or the IDE say explicitly "we're depending on this specific `this`".
- **Java** mainly needs it for nested classes, and has `TypeName.this`.
- **Kotlin** has more kinds of `this` pronoun, since two main syntactic constructs introduce one: classes and lambdas with receivers.
  It writes `this@label`, where the label can be a type name, from class nesting, or the label of a block lambda.
  Kotlin uses the same labels to disambiguate `break` and `continue`, on arbitrary labeled blocks and loops, so it's a pretty flexible mechanism.

I propose following Kotlin: `this` followed by an unambiguous qualifier.

The qualifier names one of these:

- a type, the enclosing class or interface, or
- the declared `this` type from the signature of an enclosing block lambda.
- the implied `this` type of an enclosing block lambda whose receiver parameter's functional type specifies a `this` parameter.

A general way for a block lambda to give itself a name would probably encourage recursive block lambdas, which is a can of worms we don't want to open.
And if a function's name were the qualifier, `name.this` would be ambiguous with a member access.
Kotlin's implicit lambda labels sidestep both: a lambda's label is the name of the function it's passed to, as in `this@buildList`, so a lambda gets a usable label without being able to name itself.
That might be worth adopting too.

I don't think we want to rethink our syntax for labeled `break` and `continue`, but going full Kotlin in this respect wouldn't be terrible.

Possible syntactic changes involving `@` in infix position:

- `this@Qualifier` is one reference, not `this` followed by a decoration.
- `Qualifier @ {...}` is a block lambda given a qualifier name.  Similar to Kotlin syntax.
- `break@label`, `continue@label`, `return@Qualifier`, `yield@Qualifier`: Possible syntax for specifying which label or block a control-flow statement is referring too.  Perhaps `break label` would be legacy syntax for `break@label`.

So the rule here is that `@` is in infix position when it is:

- Preceded by keyword `this`
- Followed by an open-curly token.
- Possibly preceded by one of the control flow keywords above: `break`, `continue`, `return`, `yield`.

### `this` parameters

Somewhere we declare parameters, we want to be able to say that the first parameter is a `this` parameter: don't expect it to be passed explicitly, since it's passed by implicit channels, but it's there, and it has a type.

- In a **block lambda's** explicit signature, that says what type `this` has: `{ (this: Foo, x) => ... }`.
- In a **functional interface type**, it lets us determine the type of `this`.
  When a block lambda is passed where a functional interface type is expected, we know whether the lambda gets a `this`, and what type to use to find which members are visible as bare words in its body.

The syntax: a parameter declaration is a `this` parameter if its name is the keyword `this`.

- It may be preceded by decorations, and followed by a colon and a type.
- It probably can't have a default expression.
- `` nym`this` `` doesn't count; it declares an ordinary parameter named `this`.
- A parameter declared with the keyword `this` that isn't the first parameter is an error.

Java's receiver parameter is a precedent: Java allows an explicit `this` parameter, first, specifically so you can attach annotations to it.

IDE refactorings should be able to expand a minimal lambda signature into an explicit one, to aid in sound refactorings.
`{ x => ... }` might have an implicit `this` parameter, and `{ (this: Foo, x) => ... }` makes it explicit.

### Resolving bare words in block lambdas

There are two main approaches explored here which differ in how much resolution can happen before any type information is available.

#### Approach A: type-dependent, inside out

The rule here is to resolve a bare name to a member of a `this` parameter for a block when there is a scope such that:

- There is a `this` parameter for that block
- There is no nested `this` parameter or block with an explicit masking declaration that is narrower and also contains the bare name,

For example, regardless of whether the `this` parameters are explicit as below, or implied by the callee's functional receiver:

```ts
// Assuming these definitions,

interface Foo {
  bareName: String;
}

@fun interface FooBlock(this: Foo): Void;

let f(fooBlock: FooBlock): Void { ... }


// Example 1: no masking

f a@{ (this: Foo) =>

  bareName  // resolves to this@a.bareName

}


// Example 2: no masking, implicit this

f a@{ // No signature.  This parameter known to be a Foo based on f's signature.

  bareName  // resolves to this@a.bareName

}


// Example 3: nested block lambdas and masking

f b@{

  bareName  // resolves to this@b.bareName

  f c@{

    bareName;  // resolves to this@c.bareName

  }

  let bareName = "foo";

  bareName;  // resolves to that let declaration which masks this@b.bareName
  this.bareName;  // resolves to this@b.bareName; explicit but unqualified `this` resolves to the narrowest `this` name with a visible member of that name.
}

// Example 4: not masked

do {
  bareName;  // No this parameter with a bareName in scope, nor a declaraiton.  ERROR: Resolves to a builtin-name with no referent.

  let bareName = "foo";

  f d@{

    bareName;  // resolves to this@d.bareName.  this@d's scope is narrower than the scope containing `let bareName` above.

  }

  bareName;  // resolves to the `let` declared `bareName` in this scope above.

  this.bareName;  // ERROR: no `this` parameter in scope.
}
```

We can't resolve names in a block lambda, other than its declared parameters, until we have type information about the parameter of the call that the block lambda is passed to.

We don't need a full type.
We need to know which class, interface, or type formal receives the lambda; if it's a `?` type, we ignore the `?`.
From that type's definition and type parameters, we can find the class or interface definition that is the static type of `this`, which is enough to ask "does it have a member with this name?"

Then, for each bare name, we decide which `this`, if any, provides it, based on which members are visible.
A bare name is a member of the innermost `this` that provides a member matching it, or it isn't a member of any `this`, and we resolve it using normal scoping rules.
Where masking declarations come between a bare name and the `this` that provides the member, we prefer the innermost.

- **Pro:** innermost to outermost follows programmers' expectations of how masking works.
- **Con:** it intermingles typing with name resolution, requiring more inference steps, which may mean we can't infer as aggressively.

This needs the ready loop to export at least the `this` parameter types of functional interfaces early enough to help with bare name resolution.
That shouldn't need a full typing pass: knowing that `this` is a `ListBuilder` of some unknown element type still tells us that `this` has an `add` member, even if it doesn't let us enumerate the applicable extension methods.
So knowing which functional interface, or something about the arrow type, is useful.

#### Approach B: assume minimal masking

If a bare name doesn't correspond to a name in scope, we assume it's a member of `this`.

Here are the examples from above, but with these rules applied and `NOTE` where they differ.

```ts
// Assuming these definitions,

interface Foo {
  bareName: String;
}

@fun interface FooBlock(this: Foo): Void;

let f(fooBlock: FooBlock): Void { ... }


// Example 1: no masking

f a@{ (this: Foo) =>

  bareName  // resolves to this@a.bareName

}


// Example 2: no masking, implicit this

f a@{ // No signature.  This parameter known to be a Foo based on f's signature.

  bareName  // resolves to this@a.bareName

}


// Example 3: nested block lambdas and masking

f b@{

  bareName  // resolves to this@b.bareName

  f c@{

    bareName;  // resolves to this@c.bareName

  }

  let bareName = "foo";

  bareName;  // resolves to that let declaration which masks this@b.bareName
  this.bareName;  // resolves to this@b.bareName; explicit but unqualified `this` resolves to the narrowest `this` name with a visible member of that name.
}

// Example 4: not masked

do {
  bareName;  // No this parameter with a bareName in scope, nor a declaraiton.  ERROR: Resolves to a builtin-name with no referent.

  let bareName = "foo";

  f d@{

    bareName;  // NOTE: resolves to that `let` declaration above even though `this@d` is in scope and has a member named `bareName`.

  }

  bareName;  // resolves to the `let` declared `bareName` in this scope above.

  this.bareName;  // ERROR: no `this` parameter in scope.
}
```


There's some design space here.

- **Tiers.** Things declared in the same file take priority, if they're in scope; then members of `this`, assuming they're visible.
  If a name matches a builtin, we could suspend judgment, tentatively saying "a member of `this`, or a builtin", and decide once type information is available.
- **Or a small, fixed set of builtins.** We say our set of language builtins is very small, and we'll keep it that way.
  If you explicitly want a member of `this`, you can always write `this.` in front of it, and IDEs can help with that.

- **Pro:** we can do a lot of name resolution before typing happens, which to some degree disentangles the two.
- **Con:** adding a builtin potentially breaks a lot of existing code, so we'd have to be careful not to.
- **Con:** with wildcard imports, something added to a library has all its names unpacked into the local scope, where they now take precedence over members declared deeper.
  There's potential for annoying bugs.

We can always disambiguate explicitly with `this.`, and if need be we could add syntax that says "definitely not a member of `this`".
That means inventing syntax again, but it's something IDEs could use, for semantics-preserving refactorings and quick fixes.

If ambiguities that don't surface as type errors are rare in the wild, I think there's a lot of benefit to this approach.

#### Prior art to research

How have languages that do this kind of thing fared?
Some starting points, to be checked:

- **Kotlin** resolves an unqualified name to local declarations first, then to members and extensions of the implicit receivers from innermost out, then to top-level declarations and imports.
  So a local beats a receiver's member, but a receiver's member beats a top-level function, which is a hybrid of A and B.
  Its `@DslMarker` annotation stops an inner DSL lambda from implicitly using an outer receiver of the same DSL, which was added because outer receivers leaking into inner blocks caused bugs.
- **Groovy** closures have an owner, the lexically enclosing object, and a delegate, which a DSL sets, and a *resolve strategy* that chooses the order: owner first, the default, delegate first, or one only.
  Gradle's build scripts are the large-scale experience with this.
- **Ruby**'s `instance_eval` and `instance_exec` run a block with `self` rebound.
  A bare word that's a local variable assigned earlier stays a local; anything else is a method call on `self`.
  That's approach B, and the familiar complaint is that methods of the outer `self` become unreachable inside the block.
- **Swift** I don't remember having a qualified `self`; its result builders transform statements rather than rebinding `self`.
  Static languages are more likely to provide examples, so it's worth looking further.

#### Still to do

Once a block lambda is known to have a `this` parameter, how do we map the `this` parameters' types to groups of available bare words, to enable resolution?

## Rationale

Test blocks already show that a block lambda with a `this` is useful.
This proposal generalizes them, so that library authors, not just the compiler, can offer structured approaches.

A qualifier on `this`, rather than relying only on aliasing `this` to a local, lets IDEs and programmers state which `this` a member comes from, which sound refactorings need.

## Compatibility

Code that doesn't use block lambdas with a `this` parameter resolves as it does now.

Test blocks become one use of the general mechanism, and should keep working unchanged.

Under approach B, adding a builtin or a name to a wildcard-imported library can change what existing code means, so either the builtins must stay fixed, or such changes need care.

## Implementation

- Implement the infix `@` parsing rules from above.
- Parse `this` as the first parameter in parameter lists and functional interface types, and `this@Qualifier`.
- Under approach A, suspend judgement about bare-name resolution in block lambdas but preserve enough information about possible `this` and non-`this` resolutions so that once type info is available, we can fully resolve them.
- Under approach A, have the ready loop export functional interfaces' `this` parameter types early enough for bare name resolution.
- Map a `this` type to the bare words it makes available, including inherited non-private members.
- Re-express the test macro's `this` using the general mechanism.

## Testing and examples

TODO

- A `this` parameter that isn't first is an error.
- `` nym`this` `` as a parameter name is an ordinary parameter.
- A block lambda passed to a functional interface with a `this` parameter resolves bare words to members of that type.
- Nested block lambdas with two `this` values: a bare word provided by both resolves as the chosen approach says, and `this@Qualifier` reaches the outer one.
- A local declaration that masks a member of `this`.
- Under approach B, a builtin with the same name as a member of `this`.
- Test blocks still fail when a soft assertion fails, however the block exits.

### Possible resolution corner cases

Here are some potential corner cases specifically for type-driven inside out resolution.

Assuming we can get at least broad type information for many expressions before resolving names in nested block lambdas, it's viable but some of these probe where there might be entanglement between the type of a potential `this` parameter and the details of the block lambda.

Bare-name resolution needs only the *head* of `this`'s type: the class, interface, or type formal, without its type arguments.
The cases that really entangle resolution with typing are the ones where that head can only be learned from the block lambda's own body.

#### Overloads that differ only in `this`'s type

Here's one where overload resolution is ambiguous.  I think in this case, we should just report that overload resolution is ambiguous.

```ts
@fun interface ThisString(this: String): Void;
@fun interface ThisInt32(this: Int32): Void;

interface I {
  @overload("f")
  let fString(f: ThisString): Void;

  @overload("f")
  let fInt32(f: ThisInt32): Void;
}

let length = 123;

let f(myI: I, ): Void {
  myI.f {
    console.log(length);  // If `this` is a String then length is a property, otherwise it's that constant top-level.
  }
}
```

Even a sufficiently smart compiler can't disambiguate this one: typing the body as each candidate succeeds both times, since `length` is a property of a String, and otherwise it's the top-level constant.
Typing the body once per candidate only helps when exactly one candidate type-checks, and it's costly and fragile:

- Each nested block lambda multiplies the candidates to try, which is how Swift's type checker ends up giving up with "expression too complex".
- Adding a member to one candidate's `this` type could silently change which overload is chosen.

So the overload is chosen without looking into a block lambda unless the lambda declares `this`, as Java doesn't let a lambda with implicit parameter types decide which overload applies.
Declaring it, `myI.f { (this: String) => … }`, resolves the ambiguity, and an IDE quick fix can offer that.

#### `this`'s type from the arguments

In this next example, the `this` type is hidden behind a type parameter, but on the plus side you always need to provide a `this` value before calling the function, so there needs to be some indication from the parameter list that let's you type `this` before typing the block lambda.

```ts
@fun interface Foo<T>(this: T): T;

let f<T>(a: T, fun: Foo<T>): Void { fun(this = a) }

let x = 1;

f(g()) {
  x;   // Whether this is a member required full resolution of `f`'s T?
  h();
};
```

This one is fine: `T`'s head is the head of `g()`'s type, and `g()` is outside the block lambda, so it's typed first.
It only becomes a problem when nothing outside the body fixes `T`, as with `g<R>(): R`, which is the next case.

#### `this`'s type from the block lambda's own result

```ts
@fun interface Foo<T>(this: T): T;

let f<T>(fun: Foo<T>): T { … }

f { length }  // `T` comes from the body's result, and the body's names depend on `T`
```

Block lambdas' return types are inferred from their bodies, so this is reachable, and it's a true cycle that no compiler should try to solve.
Guessing `T` is `String` makes `length` a member, so the result is an `Int32`, so `T` is `Int32`, which contradicts the guess; other bodies could fit more than one `T`.
It's an error that asks for `{ (this: String) => … }` or `f<String> { … }`.

#### Builder inference

An inner block lambda's `this` can be a type argument of an outer one's, inferred from the outer body's statements:

```ts
// ListBuilder<T> has `eachSoFar(block: Foo<T>): Void`.
buildList {
  add("a");
  eachSoFar { length }  // `this` is `T`, known only from `add("a")` above
}
```

Fixing `T` from the statements before the inner block lambda would work here, but then meaning depends on statement order, and moving a line changes what `length` refers to.
Kotlin's builder inference ran into exactly this, and settled on forbidding the use of members of a type variable that isn't inferred yet.
So if an inner `this`'s head isn't known when it's reached, it's an error that asks for `buildList<String> { … }` or `(this: String)`.
DSLs whose nested blocks are typed by the outer block's elements are realistic, so this error needs a clear message.

#### Extensions whose receiver's type arguments matter

```ts
@extension("sum")
let sumInts(b: ListBuilder<Int32>): Int32 { … }

let sum(): Int32 { … }

buildList {
  add(1);
  sum()  // a member of `this` only if `T` is `Int32`, which the body decides
}
```

Whether a bare name is a member is decided by the head alone.
`sumInts`'s receiver is a `ListBuilder`, so `sum` is a member of `this`, and if `T` turns out not to be `Int32`, that's a type error, not a quiet fallback to the top-level `sum`.
The same goes for any member whose availability depends on type arguments.

#### Cases that only constrain the order

These need some typing done before names are resolved, but nothing circular:

- **A factory lambda beside the block.**
  With `f<T>(make: fn (): T, use: Foo<T>)`, `f({ open(path) }) { readLine() }` gets the second block lambda's `this` from the first's result, which is plausible for resource APIs.
  Block lambdas whose parameter types involve no unsolved type variables are analyzed first, then the rest as their types become known, and it's an error if that gets stuck.
  Kotlin's postponed analysis of lambda arguments does something similar.
- **The type wanted from context.**
  In `let s: Shelf<String> = make { length }`, only the declared type fixes `T`.
  Generic calls are solved from their arguments today, with the wanted type used for reporting errors, so either the wanted type is passed down before the body is resolved, or this is the "own result" error above.
- **Narrowing.**
  In `if (x is Foo) { f(x) { bar } }`, the head comes from `x`'s narrowed type, so the resolver needs the narrowing analysis's results, not just declared types.
- **Common supertypes.**
  `f(pick(a, b)) { … }`, with a `String` and an `Int32`, needs the common supertype's members.
  That has to be specified, but it's computed from code outside the block lambda.

#### The rule

Before a block lambda's body is resolved, the head of its `this` type must be known from:

- its explicit signature;
- the chosen overload, chosen without looking into block lambdas that don't declare `this`; or
- type arguments, written or solved from ordinary arguments, the wanted type, or block lambdas already analyzed.

Otherwise it's an error that asks for an annotation.
Whether a bare name is a member of `this` is decided by the head alone: its members, including inherited non-private ones, and the extensions whose receiver has that head.

That keeps resolution a single pass from outer block lambdas to inner ones, with at most an ordering among sibling block lambdas, and no search for a fixed point.

## Documentation

TODO

- Where we document functional interfaces and function definitions, refer to a new section on `this` parameters: they're optional; here's the syntax; and point to block lambdas.
- In the documentation for block lambdas: you've got a block lambda, and you can do this cool thing with it.
  All you need is a functional type for the block lambda parameter that specifies a `this` parameter.
  You don't need `this.` syntax, but if you ever run into trouble, use it.

## Effect on Backends

Better, more flexible name resolution shouldn't affect existing backends.
Target languages that don't allow for disambiguating nested `this` still
allow for aliasing `this` which is uncontroversial because often there's
no way to reassign `this` within a stack frame.

In JavaScript, for example, `this` names are implicitly inserted for
every nested `function` declaration (though not for arrow lambdas), so
it is not unusual to see code like the below:

```js
function outer() {
  const outerThis = this;
  return function () {
    f(this, outerThis);
  }
}
```

## Open Issues

### Which approach to bare word resolution?

Type-dependent inside out (A), or assume minimal masking (B)?
That depends partly on research into how Kotlin, Groovy, Ruby, and others have fared, and partly on how often real ambiguities that aren't type errors come up.

### The qualifier

A type name only, or also Kotlin-style implicit labels from the callee's name, as in `this@buildList`?

### "Definitely not a member of `this`"

Under approach B, do we need syntax to say a bare word isn't a member of `this`, and if so, what?

### Growth of builtins

Under approach B, can we commit to keeping the set of builtins small and fixed?

### Infix `@` syntax for `break`, etc.

Do we also make Kotlin-esque infix `@` syntax the preferred syntax for jump statements?

If so, do we preserve the legacy C-esque `break label` syntax in Temper?
