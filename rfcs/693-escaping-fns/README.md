# Explicit guarantees on functional type passing and use in scope

TODO: Put these in a proper format.

(Some initial thoughts dumped on Discord)

We've been pretty strict on defaults.  If you want to do something unusual with an referent, specify that on the declaration.

- `let` means `const` by default; explicitly say `var` if you want to reassign.
- `class` fields are `private` unless specified `public`.

Tom dropped some [notes about memory management](../659-memory-management/tom/claude-non-escaping-params.md), and one thing his notes point out is that only escaping closures need some extra checks.

I think Rust has some notations around whether a lambda is affine / linear.
Swift apparently has a notation on function inputs that can receive a lambda which say whether it might be stored and called after the function that receives it returns: `@escapes`.  The meaning of that might be a bit muddled if it's passed to a coroutine but I don't know enough about coros in Swift to say.
Kotlin contracts allow InvocationKind claims.

We could do something similar but there are degrees of strictness, and it could affect some of our guarding.

```ts
var x: Int32? = null;
f { x = 123 }
x.sign()
```

There, if `f` is known to be called at least once by `f` then we can conclude that x is not null at the point where we call its method.

Does classifying block lambdas at the callee appeal to people?
Here are some distinctions we could make:

- `@fnEscapes` means the function value passed could be called after the call completes, maybe even off-thread.
- `@calledMany` means the function can be called many time before the call completes.  This makes sense for inputs to `.map` and `.filter` calls.
- `@called` means the function is guaranteed to be called at least once.  This means that variables assigned inside the function are guaranteed to initialized after it assuming the function doesn't bubble.

If the default assumption for a block receiver is that the minimum number of calls is 0 and the maximum is 1, then `@called @calledMany` narrows it down to >= 1 calls.

## Why non-escaping is the common case

The goal is to let the compiler conclude, for most places where we create
lambdas, that they don't outlive the block that creates them, so we needn't
worry about their captures creating cycles (see
[RFC 659](../659-memory-management/README.md)).  That's the pressing
benefit, but not the only one.

Prevailing programmer patterns support this.  In common languages, most
lambdas are passed to a function that calls them on the same thread.  That
function might pass them on, or store them in bookkeeping objects that also
don't outlive the call, but they're never stored in an object that outlives
the call, assigned to a global, or sent to another thread.  Then closure
records can be scoped like locals.

Escape analysis is hard without the whole program, so we'd like to aid it
with notations on the parameters that receive lambdas.  The question is
whether we can do that without going whole hog on lifetimes like Rust,
which raises the bar for who can write code in the language.  Rust's
heuristics make most of its lifetimes implicit, but we'd rather avoid
lifetimes altogether.

Swift has escaping notations on function parameters, and maybe we'd like to
extend such a scheme beyond functions, to say of any input "you give this to
me, and I won't keep it beyond the call".  In a reference-counted language
that's very nice: passing a value to a function that doesn't retain it
needn't increment its reference count and decrement it afterwards, since the
call ends with the same number of pointers to it.

## Vetting a notation scheme

This isn't about which notations to pick, but how to vet a proposed set of
input (and maybe output) notations and the checks based on them.  We'd have
much more confidence in a scheme if we could show that no sequence of
operations that passes the checker leaks a value its notations say doesn't
escape.

To do that, define a micro language: less expressive than Temper, but with
the moving parts that Temper's operations map onto.  Methods are functions
that take `this` as a parameter.

- **Objects** live somewhere in memory and have a single field, `x`: a
  `var`, nullable property that can hold any value.  It's as if every
  Temper class had one assignable reference.
- **The global object** stands for the global namespace.  Anything assigned
  to its field is leaked, since its lifetime exceeds every call, so that's
  the one way to leak.
- **Functions** take zero or more inputs, which aren't `var`, and return a
  single value, which may be `null`; void and non-void returns aren't
  distinguished.
- **A function body** is a list of instructions over local variables, which
  are all `var` and start out `null`:
  - create a new object and assign it to a local;
  - assign an input to a local;
  - assign the global object to a local;
  - read the field of the object in one local into another local;
  - assign a local to the field of the object in another local;
  - return a local's value, `null` or an object.

That captures the flows of values from inputs to locals, back out to
returns, and possibly into the global object.  There's no control flow, so
the analysis is flow-insensitive.  A checker scheme can then say, for
example: this local could receive this input, and could flow on to the
global object, but the input's notation says it doesn't escape, so that's
a violation.

If we express checker schemes in terms of these operations, we can map them
back to Temper with fairly high confidence, use them to construct
counterexamples, and ideally mechanize a proof of correctness.
[RFC 659's Lean model](../659-memory-management/lean/README.md) of the
cycle checker took the same approach: a micro language, a bounded search
for counterexamples, then a proof.  [RFC 680](../680-formal-verification/tom/claude-initial-thoughts.md)
discusses mechanizing core calculi more generally.
