# Proposal: `internal` visibility

Author(s): Mike S.

Last updated: 2026-12-24

Status: Draft

Discussion at [#742](https://github.com/temperlang/temper/issues/742)

## Abstract

Temper keeps a module's implementation details private by not exporting
them.  But members of exported types have to be either `public` or
`private`.  This proposal adds `internal`: a member usable by any code in
the same module, and by nothing outside it.

```temper
export class Foo {
  private constructor() {}

  internal static new(): Foo { new Foo() }
}

// Anywhere in Foo's module:
let myFoo = Foo.new();
```

It starts with static functions only, called directly.  Where a target
language has an equivalent level, the translation uses it; where it
doesn't, the translation makes outside use awkward and obvious, not
impossible.

## Background

### What visibility exists today

- **Top-level declarations** are visible only within their module unless
  they're `export`ed.  A module is a directory's source files.
- **Type members** are `public` or `private`.  A `private` member is
  usable only within its class definition, on `this` or another instance
  of the same class ([#625](https://github.com/temperlang/temper/issues/625)).
  `protected` has a documentation heading but no description yet.

So a module can hide a whole declaration, but not part of an exported
type.

### Why that's a problem

The motivating case is a type that's publicly usable but only
constructible by code in its own module.  If only the module's own
functions can make a `Foo`, then any `Foo` that exists has the invariants
that code preserves.  For example, if those functions guarantee safety
against some vulnerability by construction, every `Foo` is safe by
construction.

Other cases:

- **Frameworks that need setters.**  With only `private`, a framework
  that sets up objects from elsewhere in its module must expose public
  setters, and users can then close loops the library never would.  The
  noise trial for [Temper RFC 659](../659-memory-management/README.md)
  (suggestion 9 in `tom/claude-reaction.md`) ran into this.
- **Private constructors on the host side.**  C# emits them public and
  Java package-private ([Temper RFC 671](../671-core-cleanup/README.md)'s
  leftovers), so host code can construct what Temper code can't.

### What visibility is for

Visibility here isn't a security boundary between mutually suspicious
code.  `private` doesn't completely prevent access in Python or C++
either.  Its job is to remove plausible deniability: code that gets at a
hidden member is clearly circumventing an attempt to hide implementation
details, and can't complain when it breaks in a later version.  The docs
already say private members "entail no backwards compatibility
commitments"; `internal` members are the same.

## Proposal

### The modifier

`internal` is a visibility like `public` and `private`.  An `internal`
member may be used by code anywhere in the module that declares its
type, and not outside it.

### Start small

At first, `internal` applies only to **static functions**.  Others,
like constructors, methods, and properties, may come later.  A private
constructor plus an internal static factory, as in the abstract, already
covers the motivating case.

An internal function may only be **called directly**: `Foo.new()`.
Any other use, such as passing `Foo.new` as a value, is an error.  That
way it never needs converting to a fun interface value, which could
then escape the module.

### The check

The frontend checks each reference to an internal member, which means it
needs to know whether a reference crosses a module boundary.  Using an
internal member from another module is an error:

```
Foo.new is internal to module my-lib//foo but is used from my-lib//bar
at src/bar/bar.temper.md:12:3
```

### Translation

Where the target language has an equivalent, TmpL outputs it.
Otherwise TmpL rewrites internal members so that outside use is awkward
and visible.

| Backend | Translation |
|---|---|
| C# | `internal` (assembly-wide, so wider than the module) |
| Java | package-private, if a module translates to one package |
| Rust | `pub(crate)` or narrower |
| JS | a member keyed by a non-exported `Symbol` |
| Python, Lua, C++ | a mangled name plus a sentinel check (below) |

**JS: non-exported symbols.**  A member keyed by a symbol that the
module doesn't export needs no name mangling:

```js
const new$ = Symbol("new");  // not exported

export class Foo {
  static [new$]() { return new Foo(); }
}

// In the same module:
let myFoo = Foo[new$]();
```

Symbols don't make the member impossible to reach, by reflection for
example, but reaching it is clearly circumvention.

**Elsewhere: a sentinel and a mangled name.**  A non-exported sentinel
value must be passed, and the name says not to use it:

```ts
const moduleInternalSentinel = {};  // Not exported

export class Foo {
  static MODULE_INTERNAL_DO_NOT_USE$new(sentinel): Foo {
    if (sentinel !== moduleInternalSentinel) { throw new Error(); }
    return new Foo();
  }
}

// In the same module:
let myFoo = Foo.MODULE_INTERNAL_DO_NOT_USE$new(moduleInternalSentinel);
```

The exact mangling is per backend, since `$` isn't valid in every
language's names.

**Private constructors need the sentinel anyway.**  In JS and Python,
constructors aren't called by a name that a symbol or mangling could
hide.  So a private constructor needs the sentinel trick whether or not
`internal` exists, and this proposal's machinery serves both.

## Rationale

### An exported sealed interface with one unexported class

The same effect is possible today:

```temper
// Code anywhere can use IFoo.
export sealed interface IFoo {}

// Only code in this module can say `new Foo()`.
class Foo extends IFoo {}
```

Outside code sees only what `IFoo` declares, and only this module can
construct a `Foo`.  It's cute, and it was a workable pattern in Kotlin,
but it doubles the number of types, and outside code has to work with the
interface instead of the type itself.  It probably shouldn't be the way
Temper recommends.

### Make `private` mean `internal`

Tom's suggestion: if `internal` works well enough, change `private` to
mean it.  The module is arguably a better unit of abstraction than the
class, and Temper can't promise `private` means any one thing across
backends anyway.  A backend-specific decorator could cover anyone who
needs host-level `private` in, say, Java.

Against it: many languages have `private`, and it matters for
properties, if less for methods.  Code reads as `private` in the
languages Temper translates to, so a different meaning would surprise.
And a member that's semantically internal but only used within its type
can be translated as private on targets that have it: "module-internal,
effectively private."

This is an open issue.

## Compatibility

Adding `internal` breaks nothing that compiles today, unless `internal`
becomes a reserved word that some code uses as a name.  See *Keyword or
decorator* below.

Changing an internal member is never a breaking change for other
modules, since nothing outside the module may use it.  Host code that
circumvents a translation's hiding has no compatibility guarantee.

## Implementation

1. **Frontend:** parse `internal`; record a member's visibility;
   check references to internal members for module boundaries and
   direct calls.
2. **TmpL:** carry internal visibility, and offer backends both
   forms: the native level, or the symbol or sentinel rewrite.
3. **Backends:** choose per the table above.

## Testing

- An internal static function called from its own module: allowed, in
  every backend.
- Called from another module in the same library: an error.
- Used as a value, not called: an error.
- A private constructor with an internal factory: outside modules can't
  construct the type.
- Each backend's output: the native level where there is one, or the
  symbol or sentinel form, and the sentinel check fails when given the
  wrong value.

## Documentation

- The visibility section of the builtins reference gains `internal`,
  and the empty `public` and `protected` sections get written.
- A short guide entry on the safe-by-construction pattern: a private
  constructor and an internal factory.
- Backend author docs: how to translate internal members, and the
  sentinel trick for private constructors.

## Open issues

- **`private` as `internal`.**  Tom's suggestion, under *Rationale*.
- **Beyond static functions:** constructors, methods, and properties,
  and which of them can be used other than by a direct call.
- **Keyword or decorator.**  `private` is a legacy decorator, so `@`
  is optional.  `internal` could be the same, which avoids reserving a
  word.
- **Module or library.**  C#'s `internal` covers the whole assembly,
  wider than a module.  Is a module the right unit in Temper, or a
  library?
- **Modules that translate to several files.**  If one Temper module
  becomes several host files, a JS symbol or a sentinel has to be shared
  among them without being exported from the library.
- **The sealed interface pattern.**  Discourage it in docs, or disallow
  it?
- **Host-facing names** ([Temper RFC 676](../676-host-facing-names/)):
  the mangled names should follow its rules.
