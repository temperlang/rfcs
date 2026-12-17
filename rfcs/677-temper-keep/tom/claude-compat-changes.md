# What a library can change safely

By Claude Code (Claude Opus 5.5), 2026-12-11, for Tom. Suggestions
only; nothing here is decided.

Backends are pluggable, so compatibility is defined once, at the Temper
level: which kinds of change are compatible or breaking (the
**contract**), and what every backend must do so its hosts see the same
answers (the **obligations**). `temper.keep/` then stores only a
Temper-level API summary. The rules were checked against the seven
current backends (C++, C#, Java, JS, Lua, Python, and Rust) and the
planned ones (C, Go, PHP, and Swift). They aim to be useful, not
perfect: a checker that classifies changes and counts them is enough to
recommend version bumps and to show where the rules need work.

The Temper described is `main` plus declared errors
([#164](../../164-exceptions/README.md), on `error-custom-kinds`).
Findings marked *(checked)* were run on the interpreter or read from
generated output on 2026-12-11.

## 1. Change kinds

**Classes.** Each change gets one class for Temper callers and one for
the host contract:

- **C**, compatible: callers keep compiling and behave the same.
- **A**, allowed hazard: compatible by the contract's stated rules
  (below), but some caller can still be hit, usually loudly and with an
  obvious fix.
- **Bh**, behavioral: callers compile, and results change because the
  author meant them to (a new default value, a new error message).
- **Bs**, silent break: callers compile, and existing calls quietly go
  somewhere else.
- **Bl**, loud break: some callers stop compiling or type-checking.

**Allowances** (the contract's rules behind **A**): implementors of an
open interface must not rely on a member name the interface doesn't
have staying free; host code must not subclass Temper classes or
implement sealed interfaces; wildcard imports and host extension
methods may become ambiguous; a qualified call fixes any ambiguity.

The contract is source compatibility plus behavior. Binary
compatibility (JVM, .NET, a C++ ABI) is a backend exception, not part
of the contract (Q1).

| Change | Temper | Contract | Reason |
|---|---|---|---|
| **Exports and modules** | | | |
| Add an export or module | C | A | Host wildcard imports can clash (Java `.*`, C# `using`, Python `*`) |
| Remove or rename an export | Bl | Bl | |
| Move a declaration to another module | Bl | Bl | Module paths are host packages; re-exports don't reach every host |
| Split or merge modules, same exports and paths | C | C | |
| Rename the library or its package names | Bl | Bl | A different package to every host |
| **Types** | | | |
| Add a class or interface | A | A | A Temper object literal may match two imported classes (loud); host wildcard imports as above |
| Add a supertype to a class | C | A | Host overloads taking both types can become ambiguous |
| Remove a supertype | Bl | Bl | |
| Class to interface, or back | Bl | Bl | `new`, literals, or implementors break |
| Add `sealed` to an interface | Bl | Bl | Outside implementors break |
| Remove `sealed` | Bl | Bl | `when` exhaustiveness and `is` checks rely on it |
| Add a subtype to a sealed interface (errors included) | Bl | Bl | A `when` without `else` stops compiling (Q4) |
| Add a static instance (enum-like) | C | C | |
| Change or rename a `@fun` interface | Bl | Bl | Function types are nominal |
| **Members** | | | |
| Add a method, getter, or field to a class | Bs | C | Temper: a same-named `@extension` silently loses to it *(checked)*; Q3 would make it C |
| Add a default member to an open interface | Bs | A | Same-signature implementor members silently become overrides; other signatures error; diamonds error at call sites *(checked)* |
| Add an abstract member to an open interface | Bl | Bl | Implementors break |
| Add any member to a sealed interface | C | C | Implementors are the library's own (O2) |
| Add a static member | C | C | |
| Remove or rename a public member | Bl | Bl | |
| Remove an abstract interface member | Bl | Bl | Callers through the interface break |
| Field to computed getter, or back | C | C | Equivalent by O3 |
| Interface property to `get`/`set`, or back | C | C | Equivalent spellings (note N1) |
| Read-only to `var`, or add a setter | C | C | Classes only; on an interface, Bl for implementors |
| `var` to read-only, or remove a setter | Bl | Bl | |
| Private to public | C | C | Needs O7 |
| Public to private | Bl | Bl | |
| Reorder members | C | C | Needs O7 |
| **Constructors** | | | |
| Add an optional property (with a default) | A | C | Literals may match two classes (loud); needs O4 |
| Add a required property | Bl | Bl | |
| Add a body field (not a parameter) | Bh | Bh | Only on `@auto("==")`, `@data`, `@json`, and error classes (default message); otherwise C |
| Reorder constructor parameters | Bs | Bs | Positional `new` calls swap silently when the types match |
| Rename a constructor property | Bl | Bl | Literal names, host keywords, builders |
| Add a custom constructor, same parameters | C | C | Not allowed on `@data` |
| **Functions and methods** | | | |
| Add a trailing parameter with a default | C | C | Needs O4 |
| Add a required parameter | Bl | Bl | |
| Reorder parameters | Bs | Bs | Silent when the types match |
| Rename a parameter | C | Bl | Host named arguments (C#, Swift, PHP 8, Python constructors); Q2 |
| Change a default's value | Bh | Bh | Defaults live in the callee |
| Remove a default | Bl | Bl | |
| Make a function generic, callers inferring | C | Bl | Host explicit type arguments break |
| Function to method, to static, or back | Bl | Bl | |
| Body-only change | Bh | Bh | Needs O8 so host signatures don't move |
| **Types in signatures** | | | |
| Widen a parameter (`T` to `T?`, class to its interface) | C | Bl | Rust `T` to `Option<T>`, Java `int` to `Integer` (Q5); implementors break in Temper too |
| Narrow a result (`T?` to `T`) | C | Bl | Rust `Option<T>` to `T`; Java `== null` checks stop compiling *(checked for Temper: `??` on non-null is accepted)* |
| Narrow a parameter, widen a result | Bl | Bl | |
| Change a numeric type | Bl | Bl | JS and Lua see only behavior |
| Sync to `async` | Bl | Bl | |
| **Generics** | | | |
| Add, remove, or tighten type parameters or bounds | Bl | Bl | |
| Loosen a bound | C | Bl | Implementors' overrides; C# and Rust nullable kinds under #684 |
| Variance, generic interface methods | n/a | n/a | Everything is invariant; overridable methods can't be generic |
| **Errors and `throws`** | | | |
| Add or widen `throws` | Bl | Bl | Callers need `try` or a handler |
| Remove or narrow `throws` | Bl | Bl | Temper: C to remove *(checked)*, but narrowing makes `is Other` an error; hosts: `Result<T, E>` to `T` |
| Add a public field to an error class | Bh | Bh | The default `message` lists public fields |
| Give an error its own `message`, change its cause | Bh | Bh | |
| A panic becomes an error, or back | Bl | Bl | Different handling and host exception types |
| **Decorators** | | | |
| Add a property to an `@auto("==")` class | Bh | Bh | `==` compares it too |
| Add a property to `@data` | C | Bl | Needs a default; spreads copy it (#694). Host: last and defaulted keeps positional callers working except Rust's; anywhere else breaks them (N5) |
| Add a property to `@json` | Bh | Bh | Old payloads decode only if it's nullable or defaulted; `@jsonName` changes are wire breaks |
| Add or remove `@json`, `@data`, `@auto` | Bl | Bl | Generated members appear or vanish |
| Add or remove `@connected` | C | Bh | Host code may differ in rounding, order, or errors |
| Add a member to an `@overload` set | Bs | Bs | Best fit moves existing calls *(checked)*; generated host overloads too (O10) |
| Remove a member from an `@overload` set | Bs | Bl | Calls fitting another member move silently |
| Add an `@extension` named like a member | C | C | The member wins |
| Add `@testonly` (#685) | Bl | C | Hosts don't see it |
| **Everything else** | | | |
| Doc comments, tests, private code | C | C | |
| Speed, allocation, laziness | Bh | Bh | Only timing; needs O8 |
| Log output, `toString`, message wording | Bh | Bh | |
| Raise host minimums (MSRV, Java, .NET, C++, Lua, Python) | C | Bl | Users below the minimum; announce it |
| Raise the Temper compiler version | n/a | n/a | The compiler's own promise (section 4) |

### Notes from checks

- **N1: property and `get`/`set` are equivalent, except for a bug.**
  In an interface, `public x: String;` and `public get x(): String;`
  give identical output on every backend, as do `public var x` and a
  `get`/`set` pair (only the setter's parameter name differs, which no
  host treats as API). A class may implement either with a field, a
  `var` field, or accessors. But the missing-member check
  (`check_supertypes`) skips an interface's abstract properties: an
  implementor lacking `x` compiles and panics "Abstract property" at
  run time, and `public var x` doesn't require a setter (Java then
  lacks `setX` and won't compile). Fix: treat an abstract property as
  an abstract getter, plus a setter when it's a `var` (t1715).
- **N2: C++ `const` is decided by member name, from bodies.** A member
  is `const` unless any member of that name anywhere in the library
  mutates, so a body edit in one class can change another's host
  signature (t1716; obligation O8).
- **N3: Rust's sealed error enums.** Only an exported error root's
  enum is `#[non_exhaustive]`, so a new error class under a non-root
  sealed error interface breaks host `match`es (t1718; O6).
- **N4: the `when` message.** A `when` without `else` that no longer
  covers a sealed type reports "Cannot assign to Int32 from Void"; it
  should name the missing subtype (t1717).
- **N5: new `@data` properties and host callers** (checked on #694's
  goldens, 2026-12-11). A new last property with a default keeps
  positional host callers working: Java and C++ get overloads, JS and
  Lua accept missing trailing arguments, Python and C# have defaults.
  Rust's constructors still take `None` for it, so they break. A new
  property anywhere else, or without a default, breaks positional
  callers everywhere; Python and C# named arguments, JS `.new`, and
  Java's `Builder` still cope. The provisional host spread forms
  (Java `Builder.from(old)`, JS `with(changes)`) pick new properties up, and
  vanish if `@data` is removed, already a loud break in the table.
  Host-facing work (RFC 676) could close the Rust gap and settle
  positional versus named construction for data classes (O4).

## 2. Backend obligations

What every backend must do so that a change the contract calls C or A
stays so for its hosts. A backend that can't meet one documents an
exception (below).

- **O1. Seal classes.** Host code can't subclass a Temper class.
- **O2. Seal sealed interfaces.** Host code can't implement them.
- **O3. Private fields.** Hosts see properties only through accessors,
  so fields and getters look the same.
- **O4. Optional parameters stay optional.** A call omitting trailing
  optional parameters keeps compiling when one is added: host
  defaults, telescoping overloads, or builders. Named construction
  (keywords, builders, an options object) beside positional `new`.
- **O5. Defaults for interface members.** Temper's default bodies reach
  host implementors, so an added default member doesn't break them.
- **O6. Non-exhaustive sealed hierarchies.** Where a host checks
  exhaustiveness (Rust, Swift, Java 21 `switch`), exported sealed
  hierarchies force a default arm, uniformly, not just for error roots.
- **O7. Stable host names.** A host name is a function of the
  declaration's own Temper name (and any explicit host-name decorator),
  never of declaration order or of other members. Two declarations
  whose styled names collide, or a name the host owns (`getClass`,
  `GetHashCode`), is a build error naming both, never a suffix.
- **O8. Signatures from declarations.** Host signatures (constness,
  callback interface, `Result`, builders) follow from the declaration's
  summary entry alone, never from bodies or from other declarations.
- **O9. Errors are typed consistently.** `throws` maps to host types
  the same way for every function, so the contract's `throws` rows hold.
- **O10. Overload generation.** Where a backend makes host overloads
  (telescoping, and later `@overload` sets under one host name), it
  generates them from the summary's overload sets, in the summary's
  order, only where the host resolves every existing call the same way
  after a contract-compatible change: overloads must differ in arity,
  or in types no single host value fits (watch `null`, boxing, and
  numeric widening in Java and C#). Otherwise it uses distinct names.

**Status today.** "done", "gap" (no to-do yet), or a to-do id; "n/a"
where the host can't express the hazard.

| | C++ | C# | Java | JS | Lua | Python | Rust |
|---|---|---|---|---|---|---|---|
| O1 seal classes | gap (`final`) | gap (`sealed`) | done | gap (`new.target` guard) | doc | gap (`@final`, `__init_subclass__`) | done |
| O2 seal sealed interfaces | doc | gap (internal member) | gap (`sealed … permits`; Java 8?) | doc | doc | gap (`__init_subclass__`) | gap (sealed trait) |
| O3 private fields | gap | done | gap (public fields) | done | doc (table keys) | done | done |
| O4 optional parameters | done (overloads) | done (binary exception) | done (telescoping) | done | gap (`nil` vs `temper.null`) | done | gap (`Option<T>` required) |
| O5 interface defaults | done | done | done | done | done | done | done |
| O6 non-exhaustive sealed | n/a | n/a | n/a (no `sealed` yet) | n/a | n/a | n/a | t1718 |
| O7 stable names | gap (members suffix by order; modules done) | same | same | same | same | same | same |
| O8 per-declaration signatures | t1716 | done | done | done | done | done | done |
| O9 typed errors | done | done | done | done | done | done | done |
| O10 overloads | done for telescoping | n/a (optional params) | done for telescoping | n/a | n/a | n/a | n/a |

O7's member naming is shared code in tmpl; each backend supplies its
styles and reserved words. Rust's O4 gap also makes widening a
parameter to `T?` a break (Q5).

**Documenting an exception.** Each backend keeps a short table in its
own docs: the obligation, why the host can't meet it, and which
contract rows therefore differ for its hosts. Examples:

- **Go:** interfaces have no defaults (O5), so adding any member to an
  open interface breaks Go implementors.
- **PHP:** the same, and a same-named member with another signature is
  a fatal error at class load.
- **C#:** optional parameters are source-compatible but binary-breaking
  (O4).
- **C++:** source compatibility only; no ABI promise.
- **Lua, JS:** sealing (O1, O2) is documentation, not enforcement.

The checker asks each enabled backend for its exception list (the
backend owns it, per the pluggable-backends rule), and reports a change
that hits one, as A under standard and lenient, and as a break under
strict.

## 3. Tolerance levels

The checker compares the kept summary with the new one, classifies each
difference once (section 1), and adds backend exceptions. Levels only
filter that list; users pick one per project (or per release), and the
report always shows everything with its class. A change counts by the
worse of its two classes (Temper and contract).

| Level | Counts as breaking | Notes |
|---|---|---|
| **strict** (default) | Everything not C: A, Bh from summary changes, Bs, Bl, and any backend exception hit | Nothing that might break is called safe |
| **standard** | The contract's breaks: Bs and Bl | A and Bh are reported as minor |
| **lenient** | Only Bl, for Temper or host callers | Silent changes are warnings; the author vouches for behavior |

Strict is the right default for recommendations: a recommended version
is only worth following if "minor" really means nothing breaks.
Standard suits libraries whose users accept the usual ecosystem rules
(Rust's RFC 1105 counts new methods as minor though they can cause
ambiguity). Lenient suits early, fast-moving work.

**Version recommendations,** after filtering:

| Result | 1.x and later | 0.x |
|---|---|---|
| Summary unchanged | patch | patch |
| Changes, none counted as breaking | minor | patch |
| Anything counted as breaking | major | minor |

Body-only changes never reach the summary, so they're patch at every
level; behavior changes there are the author's call, as everywhere.
A release may accept a break deliberately: the new summary is kept, and
the version must follow the recommendation.

**Stats help decisions.** Running the checker over the showcase
libraries' histories would show how often each class occurs, which
rows cause most strict-only majors, and so which language fixes (Q3) or
obligations pay off first.

## 4. What temper.keep stores

Only a Temper-level API summary, the same for every backend: no host
names, no host signatures, no per-backend files. Host shapes follow
from the summary through the obligations, so a backend that meets them
needs nothing more. This replaces the earlier idea of pinning host
names per backend: O7 makes host names a pure function of Temper names,
and deliberate host names are decorators in the source, so they appear
in the summary too.

One small sorted text file per library, one line per public
declaration, keyed by qualified Temper name. For obligations to be
checkable it must include:

- **Names as Temper sees them,** with kind and visibility (O7 derives
  host names from these alone).
- **Signatures:** parameter types, result type, `throws`, and type
  parameters with bounds (and nullable kinds under #684). Parameter
  names, since some hosts treat them as API, and which parameters have
  defaults (not the values).
- **Constructor shape:** properties in order, which have defaults,
  `@noProperty` inputs, and whether a custom constructor exists (O4).
- **Members:** each interface member as abstract or default (O5);
  properties normalized to getter and optional setter (N1); `var` or
  read-only, per declaration (O8).
- **Sealed hierarchies:** each sealed type with its subtypes (O2, O6).
- **Overload sets:** the set's name and its members in order (O10).
- **Decorators that affect shape or behavior:** `@data`, `@json` with
  key names, `@auto`, `@fun`, `@connected`, `@extension` and
  `@staticExtension` targets, `@testonly`, and any host-name decorator.
- **The library version** the summary was released as.

No bodies, default values, private declarations, or declaration order.

**Compiler upgrades.** With no host data kept, the checker can't see a
compiler that changes host shapes for an unchanged summary. That's the
compiler's own promise, held by each backend's golden tests: a host
shape change for the same summary is a breaking compiler release, with
release notes, not something libraries discover.

## 5. Open questions

- **Q1. Binary compatibility.** Keep it out of the contract (backend
  exceptions only), or offer a strict-binary level for JVM and .NET
  libraries?
- **Q2. Parameter names.** Treat them as API everywhere (simple, and
  what C#, Swift, and Python constructors need), or only for
  constructors, with backends not exposing function parameter names for
  named calls?
- **Q3. Members against extensions.** Today a new member silently beats
  an `@extension` in Temper callers. If an extension in scope beat the
  member (lexical first, as #660 proposes for implicit `this`), adding a
  class member would be C at every level. #660 should cover class
  bodies too, so new interface defaults don't capture implementors'
  bare names.
- **Q4. Sealed hierarchies that may grow.** Should a sealed type be
  able to say "more subtypes may come", requiring `else` in `when`, so
  adding an error type is C? Rust's non-exhaustive error root is that
  idea for hosts.
- **Q5. Widening parameters.** Rust could take `impl Into<Option<T>>`
  so `T` to `T?` stays source-compatible. Worth it, or leave the row Bl?
- **Q6. `@overload`.** Best fit makes additions silent breaks. Options,
  lightest first: no best fit (a call must match exactly one member);
  a clearer name than `@overload("append")`; closed sets, which the
  summary already tracks; or distinct names only.
- **Q7. Required `@override`.** It would make accidental overrides
  loud, but adds weight to every override and turns removing an
  interface member into a break. A cheaper path: the checker reports a
  new default that matches an implementor's member, across versions.
- **Q8. Java 8 and `sealed`.** O2 needs Java 17; does Java 8 output
  document the exception instead?
- **Q10. Dependents' referents** (Shaw's idea). The summary is the
  producer's view: it classes adding an overload or an inherited member
  as a silent break for *any* caller. A dependent could also keep, in
  its own `temper.keep`, what each of its cross-library references
  resolved to. Recompiling against a new dependency version then names
  exactly which of its own uses now resolve elsewhere, the one kind of
  break that still compiles. It says nothing about whether a release is
  compatible in general, and nothing for host code, which Temper never
  sees; hosts rely on the obligations (O1–O10) instead. To keep it small
  and its diffs quiet, record only references whose resolution can
  shift (overload sets, inherited members, extensions), not every
  reference. They'd go in their own files, say `temper.keep/uses/MODULE`
  for each of the dependent's modules, apart from its `api` files, so a
  dependency upgrade's diff shows only there.
- **Q9. Names of the levels,** and whether a project can lower the
  level for some declarations (an `@unstable` marker) rather than all.

## Related RFCs

[#660](../../660-what-is-this/README.md) (Q3),
[#664](../../664-structs/)/[#668](../../668-value-types/) (value types
would make adding a field a binary break),
[#671](../../671-core-cleanup/) (list types in signatures),
[#676](../../676-host-facing-names/tom/claude-initial-thoughts.md)
(most obligations: sealing, private fields, named construction, name
clashes as errors), [#684](../../684-flat-options/README.md) (nullable
kinds in bounds), [#685](../../685-testonly/README.md),
[#686](../../686-object-building/tom/claude-initial-thoughts.md)/[#694](../../694-object-spread/README.md)
(prefer named patterns, so adding a property stays C), and
[#50](../../50-enum-types/README.md) (enum variants follow O6).
