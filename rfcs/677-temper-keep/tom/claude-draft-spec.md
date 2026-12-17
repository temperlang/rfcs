# temper.keep: draft distilled specification

By Claude Code (Claude Opus 5.5), 2026-12-11, for
[#677](https://github.com/temperlang/temper/issues/677). A very drafty
draft for Tom; nothing here is decided. Builds on
[initial thoughts](claude-initial-thoughts.md) and
[what a library can change safely](claude-compat-changes.md).

## In one paragraph

Each library keeps its **API summary** in `temper.keep/` beside its
sources, committed with them: small text files, one per module, so a
change's diff sits in the file for the module that changed. It lists every
public declaration as Temper sees it (names, signatures, shape-changing
decorators), never bodies, host names, or anything per backend. Each
build writes the summary afresh and reports how it differs from the kept
one, with each change classed as compatible, a silent break, or a loud
break, plus hazards. A separate release file carries the version bump
the changes since the last release need. Committing the files is how an author
accepts a change, and a release must bump at least that much. Backends
promise, through a short list of obligations, that a change the summary
calls compatible stays compatible for their hosts.

## Specification

Rules have numbers for reading order and names for citing.

### What's kept

- **K1. One summary per library, split by module** (`one-summary`). A
  library's summary is in `temper.keep/` (*Open:* the directory's name)
  in the library's root directory: `temper.keep/release`, with the
  format version, the library's name, its last released version, and
  the pending bump (K13); and `temper.keep/api/MODULE`, one file per
  module that has public declarations, its path following the module's
  path. A file whose module has gone is deleted. Other names in
  `temper.keep/` are reserved for later records (such as Q10's
  referents in compat-changes) and not read; the compiler never treats
  its contents as sources (as today).
- **K2. Written by builds, committed by authors** (`build-writes`).
  `temper build` and `temper test` write the summary when it would
  differ, after the report (K12). Authors commit it like source; it's
  never gitignored. With `--locked` (*Open:* name), a summary that would
  change is an error instead, for CI.
- **K3. Public API only** (`public-only`). The summary lists exported
  declarations, the public members of exported types, and the modules
  that hold them; nothing private, local, or test-only (`@testonly`).
- **K4. Temper-level, from declarations** (`temper-level`). Entries
  come from the typed declarations as written, before lowering: no host
  names, host signatures, or per-backend entries, and no members the
  compiler generates (`@json` adapters, `@auto` members, error
  messages), which follow from the decorator that makes them.
  Explicit host-name decorators are kept as written.
- **K5. What an entry holds** (`entry-content`). Kind; qualified name
  (module path, then declaration path); type parameters with bounds;
  parameter names and types in order, each marked if it has a default
  (not the value); result type; `throws`; `static`; for properties,
  read-only or `var`; for interface members, abstract or with a body;
  supertypes; `sealed`; a class's constructor; and the decorators that
  change shape or behavior: `@data`, `@json` (and `@jsonName`), `@auto`,
  `@fun`, `@connected`, `@extension` and `@staticExtension` with their
  targets, `@overload` with its set's name, and host-name decorators.
  *Open:* whether a sealed type also counts its unexported subtypes.
- **K6. What's left out** (`left-out`). Bodies, default values, doc
  comments, private declarations, and declaration order, except the
  order of parameters (which is API).
- **K7. One spelling per meaning** (`normalized`). A field, a property,
  and a getter are written alike, as `x: T`; a getter with a setter, or
  a `var`, as `var x: T`. Types are written as core names them. So a
  change the contract calls equivalent (a field becoming a computed
  getter) leaves the summary unchanged.
- **K8. The form** (`summary-form`). `release` is one line, as K1
  lists. Each module's file starts with a line giving the format version,
  then its declarations, sorted by name (byte order), one per line, in
  Temper-like syntax; a type's members are indented under it, sorted
  too (constructor first).
  A default shows as `= …`, an interface member's body as `{…}`.
  Example under [Implementation notes](#the-form-by-example).
- **K9. Stable across compilers** (`stable-form`). The summary depends
  only on the library's declarations: a compiler upgrade never changes
  it for unchanged sources. A new format version comes with a reader
  for every earlier one, and the checker compares entries, not text.

### Classifying changes

- **K10. Four classes** (`change-classes`). The checker compares the
  kept summary with the new one and gives each difference one class:
  - *compatible:* existing callers and implementors keep compiling and
    behave the same;
  - *hazard:* compatible under the contract's allowances (K11), yet
    some caller may notice: a new export a wildcard import can clash
    with, or a shape change with intended behavior (a property added to
    an `@auto("==")` or `@json` class);
  - *silent break:* existing calls compile but go somewhere else
    (parameters of the same type reordered, an `@overload` set grown);
  - *loud break:* some caller or implementor stops compiling or
    type-checking (anything removed or renamed, a new required
    parameter, `throws` changed).

  A change is classed for Temper callers and for host callers, and
  counts as the worse. A change of a kind the checker doesn't know is a
  loud break.
- **K11. The contract's allowances** (`allowances`). Host code must not
  subclass Temper classes, implement sealed interfaces, rely on
  wildcard imports or host extension methods never clashing, or rely on
  a member name an open interface lacks staying free. Breaking only
  such code is a hazard, not a break.
- **K12. The report** (`api-report`). `temper build` and `temper test`
  print each change with its class, and a one-line total with the bump
  it needs (K13). The report is output, not diagnostics: it never fails
  a build (except under K2's `--locked`).
- **K13. Two levels and the bump** (`tolerance`). A library's config
  picks **strict** (the default) or **lax**. Strict counts hazards,
  silent breaks, and loud breaks as breaking; lax counts silent and
  loud breaks. The needed bump: none if the summary is unchanged; minor
  if nothing counts as breaking; major otherwise (one step less for
  0.x: minor becomes patch, major becomes minor). The release file's pending
  bump is the largest needed since the last release; it only grows
  until a release resets it. *Open:* a change reverted within a release
  cycle leaves the bump raised; fine, or worth keeping the released
  summary too?
- **K14. Accepting a change** (`accept-by-commit`). Committing the
  written summary accepts its changes, breaks included; the diff and
  the pending bump are what reviewers see. There's no other override.
- **K15. Releasing** (`release-check`). The release step (*Open:*
  `temper publish`, or a build flag, as there's no publish yet) fails
  if the library's version isn't at least the last released one plus
  the pending bump, and otherwise records the new version as released,
  with no pending bump.

### Backends

- **K16. Backend exceptions** (`backend-exceptions`). A backend that
  can't meet an obligation lists the obligation, the reason, and which
  changes therefore differ for its hosts, in its own docs and to the
  checker. A change that hits an enabled backend's exception counts at
  least as a hazard.
- **K17. Host shapes are the compiler's promise** (`compiler-promise`).
  The summary keeps nothing per host, so a compiler that changes host
  output for an unchanged summary makes a breaking compiler release,
  with release notes, held by each backend's golden tests.

Obligations, each so that a change the contract calls compatible stays
compatible for the backend's hosts:

- **O1. Classes are sealed** (`seal-classes`): host code can't subclass
  a Temper class.
- **O2. Sealed interfaces are sealed** (`seal-interfaces`): host code
  can't implement them.
- **O3. Fields are private** (`private-fields`): hosts reach properties
  only through accessors, so a field and a getter look alike.
- **O4. Optional parameters stay optional** (`optional-params`): adding
  a trailing parameter with a default never breaks a host call that
  omits it.
- **O5. Interface defaults reach implementors**
  (`interface-defaults`): a new member with a body doesn't break host
  implementors.
- **O6. Exported sealed hierarchies aren't exhaustive to hosts**
  (`open-to-hosts`): where a host checks exhaustiveness, it needs a
  default arm.
- **O7. Stable host names** (`stable-names`): a host name follows only
  from the declaration's own Temper name and host-name decorators;
  clashes are build errors, never suffixes.
- **O8. Signatures from declarations** (`signatures-from-decls`): a
  host signature follows from its summary entry alone, never from
  bodies or other declarations.
- **O9. Errors map uniformly** (`uniform-errors`): `throws` maps to host
  types the same way for every function.
- **O10. Overloads keep calls in place** (`stable-overloads`): host
  overloads a backend generates differ in arity or in types no host
  value fits both; otherwise they get distinct names.

### Out of scope

- Binary compatibility (JVM, .NET, a C++ ABI): backend exceptions only.
- Behavior: bodies, default values, messages, and speed are the
  author's call (body-only changes need no bump).
- Pinning host names per backend: O7 and decorators replace it.
- Dependency version solving, and which compiler versions a library
  supports.
- Std's own summary. *Open:* ship one with the compiler?

## Implementation notes

### Today

`temper.keep/` is an unused skeleton: source discovery, the CLI, and
`fmt` skip it, and nothing reads or writes it. Kotlin Temper 0.4.0's
per-backend `name-selection.json` files there were never read back.

### Where entries come from

The frontend's settled declarations, not tmpl (K4): they keep what
lowering drops (`sealed`, `@data`, `@json`, `@overload`, a default's
presence apart from nullability, properties as written) and have none
of its additions (generated members, ids, lowered names). The language
server's hover already prints Temper types from them; the summary's
printer can share that.

### Classes in detail

[What a library can change safely](claude-compat-changes.md) has the
full table of changes with their Temper and host classes (its C is
compatible here, A and Bh are hazards, Bs a silent break, Bl a loud
break), the obligations' status per backend, and the open questions
(binary compatibility, parameter names, members against extensions,
growing sealed hierarchies, `@overload`).

### The form, by example

`temper.keep/release`:

```text
temper.keep 1 library shapes released 0.3.0 pending minor
```

`temper.keep/api/shapes`:

```text
temper.keep api 1
class Circle extends Shape
  new(radius: Float64)
  area: Float64
  radius: Float64
class Counter
  new(count: Int = …)
  bump(by: Int? = …): Void
  var label: String
  static make(): Counter
  value: Int
  static zero: Int
@json class Msg
  new(id: Int, body: String)
  body: String
  id: Int
@data class Point
  new(x: Int, y: Int = …)
  x: Int
  y: Int
sealed interface Shape
  area: Float64
  describe(): String {…}
let firstOr<T>(items: List<T>, fallback: T?): T?
let parseSign(text: String): Int throws ParseError
let scale(s: Shape, factor: Float64 = …): Float64
```
