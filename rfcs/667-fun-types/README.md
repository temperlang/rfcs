# Proposal: functional interfaces vs. arrow types

Author(s): Mike S.

Last updated: 2026-12-03

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/667

## Abstract

Functional interface types help avoid having to translate ad-hoc function types.

They also communicate intent. `Predicate<String>` is more self-documenting than `Fn (String): Boolean`.

Functional interfaces can also store useful metadata.  For example [`forbids` clauses](../659-memory-management/README.md) can appear on interfaces, so there's no need to separately specify them on arrow types.

But existing backends for targets that don't have arrow types do translate function types.

Are ad-hoc function types a problem in Tempest?
Are they a problem for target languages we have yet to encounter?

Should we keep arrow types, but capitalize the "fn" to "Fn" or something
similar to keep with our style convention that type names are
UpperCamel?

Or should we excise function types that appear lexically from existing code?

We need a decision.


## Background

### Nominal and ad hoc types

Temper is mostly nominally typed: every type has a name, and maybe type
parameters and refinements, and two types are the same if their names and
those other parts match.  A name's declaration lives somewhere.

Structural types aren't so dependent on names.  A tuple type is the same as
any other tuple type with the same size and element types, and no library
needs to declare a tuple type of that size.  Structural types are the most
common kind of *ad hoc type*: the compiler synthesizes them as needed, and
no one declares them anywhere.  Arrow types are structural: two arrow types
are the same if their input and output types are, and their type formals
are compatible.

Ad hoc types are awkward for Temper because to translate them to a language
with only nominal types, we need to put a name somewhere.  If library A
depends on library B, and library C off to the side uses the same type,
where is it declared?  We risk conflicting or missing declarations.  We
translate translation units, pretty much libraries, and each should be one
complete bundle that needn't be translated alongside another to have
everything it needs.  So it's really great if every type name is declared
somewhere, or its declaration is implied by something declared somewhere so
it can live in the same place.

### What we've learned so far

In practice, translating arrow types hasn't been a huge burden.  The Java
backend translates them to SAM (single abstract method) types, where the
toolchain agrees on which method a lambda's signature and body fill in, and
that has worked really well.  Maybe there are corner cases we haven't run
into yet.  And in general, fewer ad hoc types and more explicitness, which
works naturally with how programmers think, would be great.

A functional interface type has a name, as in a fun interface `Predicate<T>`
that takes a `T` and returns a `Boolean`.  One such type could be the input
type of many filtering and testing operations, and the plan is that `std`
has a suite of functional interfaces sufficient for everyday use.  Since a
functional interface *is* an interface, all the machinery we've built to
attach metadata to signature elements and carry it around keeps working.
It fits the SAM model, and probably other places with nominal requirements
for function-like values, and in Java it could let us eliminate a bunch of
code.

## Proposal

### Something has to give

We can't use functional interface types everywhere.  If every declaration
has a type, and every type is a functional interface, then declaring a
named function, one only ever called directly by name, would also mean
giving it an interface type.  That's an undue burden on the programmer.

So we must relax one of two existing assumptions:

1. every declaration has a type, and that type can be translated; or
2. every type is nominal, not ad hoc.

I think we have to give up the first.  A declaration either has a type or
has something similar to one: an arrow type that we don't treat as a real
type, and don't expect backends to translate.  The compiler's side of this
is studied in [fun types inside the compiler](tom/claude-internal-fun-types.md),
whose internal signature type is this pseudo-type.

### Boxing: where pseudo-types become types

A named function needs a real type when it's used as a value, not
immediately called: aliased, or used in an expression that doesn't bottom
out in a call.  The frontend often uses temporaries to alias arbitrary
expressions, including references to functions that are then immediately
called; that's a useful abstraction, but it means another thing that might
need a type.

There, the typer needs to check conversion from the pseudo-type to a
functional interface type.  That means making some distinctions it
otherwise wouldn't, but the tricks are the ones we already use where an
expression doesn't fully determine its type, like an empty list or `null`.
Those places often correspond to where languages implicitly or explicitly
wrap a function in an object, so a casting, wrapping, or boxing operation,
and it's good to know where that happens.  We need to be aware of where we
switch from one to the other, and make sure the types we expect backends to
translate are not ad hoc.

Places to watch:

- **Statics.**  A static function is a named function declaration, but
  getting the static and then calling it isn't just a name reference, so
  it's another place a pseudo-type shows up.  If it's only used in
  immediate calls, we shouldn't burden anyone with a functional interface
  type for it.
- **Exports.**  Some exports have fully fledged types, but exported named
  functions have signatures, not functional interface types.  If we can
  keep it that way, we can punt on any convenience for converting between
  signatures and a suite of ready-made functional interfaces.

### Generic functions as values

Many arrow type schemes don't expose the full flexibility of function
typing.  Kotlin's arrow types, which bottom out in JVM types, don't allow
type formals.  So if a generic function is used as a value, we may need to
choose a parameterization of its type parameters before we can box it.
For example, if the pseudo-type is `<T>(T) => Int` and it's used where a
`(String) => Int` is expected, boxing specializes the generic function
rather than producing a generic function value.  I suspect that's much more
translatable and less controversial than converting arrow types that carry
their own type parameters.

## Rationale


## Compatibility


## Implementation



## Testing and examples

Generic functions used as values need extensive tests, especially on
backends like Kotlin whose arrow types have no type formals.  Such tests
shouldn't be hard to write.


## Documentation


## Effect on Backends

## Open Issues

