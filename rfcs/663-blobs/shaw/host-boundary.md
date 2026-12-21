# Proposal: Copies at the host boundary

Status: Draft, split from [RFC 663](README.md)'s boundary rule so that it and [RFC 676](../676-host-facing-names/tom/claude-backend-studies-summary.md#defensive-copies-at-the-boundary)'s list copies are one pass, decided once; it takes a number of its own when an issue is filed for it. Built for `Bytes` on the temper repository's `rfc-664-and-663` branch.

## Motivation

RFC 663's `Bytes` is immutable, but on JavaScript, Java, and C# it's held as the host's own array (`Uint8Array`, `byte[]`), which whoever holds it can change. A library that keeps bytes host code gave it, or gives host code bytes it keeps, can have them changed under it. RFC 663's `host-obligation` tells host code not to; this proposal makes the library safe even when host code does, copying only where the library keeps what crosses, so a read-only export costs nothing.

## Proposal

### The guarantee

No host code can change a value of a host-mutable type that Temper code holds, except by changing an array during the very call that passes it, which is the host's bug. The rules below fall short of it where *Known gaps* says.

### Rules

#### H1. One lowering, from a table (`boundary-table`)

One tmpl lowering, `temper_tmpl::boundary::lower`, runs before naming, driven by each backend's `BOUNDARY` table of host-mutable types in its `connected.rs`, each with the connected functions that copy one coming in and going out:

| Backend | Copy in | Copy out |
|---|---|---|
| JavaScript | `bytesCopy` (`new Uint8Array(x)`) | the same |
| Java | `x.clone()` | the same |
| C# | `BytesSupport.Copy` (`Clone()`) | the same |
| Python | `bytes(x)`, which takes a `bytearray` or `memoryview`; every `Bytes` member also takes any bytes-like object as given | none: `bytes` can't change |
| C++ | `Bytes::fromHost`, a new vector | none: a `const` vector can't be changed through the pointer it gets |
| Lua, Rust | none: host bytes are immutable | none |

`List`'s copies (RFC 676) would be rows of the same table.

#### H2. Only where needed (`copy-where-kept`)

By escape analysis in the model of [RFC 693](../693-escaping-fns/tom/claude-thoughts.md#how-its-checked): a flow-insensitive graph of locals, results, the heap, and "escapes". A value escapes when it's stored in a field, a module value or static, yielded, captured by a function literal, put into a container that may be kept state, or passed to a call the analysis can't follow: virtual, connected, a function value, or a call into another library, std included. A core member's `Bytes` argument keeps nothing; its other arguments are contained in its receiver, and a function literal or reference given to a core member receives what that member contains. Results of calls the analysis can't follow, of function values, and of `await`, and bytes literals, count as kept state. A parameter is copied in only if it may escape. A result is copied out only if it may alias kept state (the heap, or an escaping parameter). An export that only reads its argument, or gives it straight back, copies nothing.

#### H3. Host-facing wrappers (`host-wrappers`)

An exported function, or a public method of an exported class or interface, that needs a copy becomes a wrapper under its own name, which copies and calls the body, now `nameInner` and no longer exported. Calls within the library, from other modules too, still go to the body and never copy. Constructors, generic functions, and interface members copy in their own bodies instead (the parameter reassigned first thing, each returned value copied), so calls of them from inside the library copy too; interface members aren't wrapped, so implementations override the member the library calls.

#### H4. Fields, lists, and calls into host code (`copied-shapes`)

- **Public fields** of exported classes become a private `nameStored` field with a getter that copies out, and for a `var`, a setter that copies in; the library's own reads elsewhere go through them.
- **Lists:** a `List<Bytes>` or `Listed<Bytes>` (and `Bytes?`) is copied element by element (`listedMap`).
- **Calls into exported interfaces,** which host code may implement, copy their arguments out, each where it is, in order.

*Tests:* `crates/temper-be-testkit/tests/boundary.rs`, each validating the lowered program: `calls_between_modules_copy_nothing` (two modules: the wrapper copies once, the call between modules goes to the body, a read-only export gets no wrapper), `a_returned_literal_is_copied_out`, `what_a_kept_builder_holds_is_copied_in`, `what_std_is_given_is_copied_in`, `what_a_lambda_keeps_of_a_list_is_copied_in`, `an_interface_method_copies_in_its_body`, `nested_host_calls_copy_each_argument`, `a_nullable_argument_is_copied_in_its_place`; the `bytes-host` program, whose exports keep, give back, and pass on bytes (`keep`, `keepMaybe`, `held`, `heldIf`, `same`, `keepAll`, `decoded`, `Box`, `Packet`'s public field, `Sink`), with host code that changes what it passed and was given and checks the library's bytes: JavaScript `tests/host/bytes.mjs`, Java `tests/host/BytesHost.java`, Python `tests/host/host_bytes.py`, C# `tests/host/BytesHost.cs` (by `tests/host_bytes.rs`), and C++ `tests/host/bytes.cpp` (with AddressSanitizer and UndefinedBehaviorSanitizer, by `tests/host_bytes.rs`); and each backend's goldens.

### Known gaps

Likeliest first:

- **Exported values.** An exported module `let` or `var` of a host-mutable type, and a public static, reaches host code uncopied: the lowering looks at functions, methods, and instance fields only. Since a hex literal is one constant per module (RFC 663's `hex-literals`), a host write to one changes every use of that literal in its module. Closing it is a host API question: a copying accessor makes what host code read as a value a function, and other libraries read it as a value too (RFC 676).
- **`Map<K, Bytes>`** isn't copied, as a cache keyed by name would hold.
- **Results of host-implemented interface methods** aren't copied in.
- **Over-copying, safe:** a body called from another module stays exported; a method's body stays public if anything outside its class calls it (`bytesInner` in the JavaScript golden); virtual calls to the library's own implementations of its exported interfaces copy; constructors and generic functions copy in their bodies, not wrappers. The analysis is context-insensitive, so a helper that both stores and returns its argument makes every caller's argument escape, copying where nothing is kept.

## Rationale

`Bytes` promises immutability; a `byte[]` or `Uint8Array` held from a caller breaks that silently. Copying on every exported call would make a read-only export copy a whole argument to take its length, so only what may be kept is copied. C# passes `byte[]`, not `ReadOnlyMemory<byte>`: `byte[]` converts implicitly where host code wants a `ReadOnlyMemory<byte>`. A pass driven by a table of types serves `List` as well, which RFC 676 needs for the same reason.

## Compatibility

The wrappers' and accessors' shapes (`nameInner`, `nameStored`, getters and setters for public fields) are host API, so they belong in RFC 676's appendices and in `temper.keep` ([RFC 677](../677-temper-keep/tom/claude-initial-thoughts.md)).

## Implementation

`crates/temper-tmpl/src/boundary.rs`, and each backend's `BOUNDARY` table. Built for `Bytes`, but for *Known gaps*.

Benchmarks: a read-only export costs a call, as it copies nothing; RFC 663's harness times an export that keeps 1 MiB against one that only reads.

## Testing

- The host tests and `boundary.rs`, under `copied-shapes`.
- **Not yet:** a host test for Lua and Rust (nothing to copy).
- **Not yet, the guarantee as a property:** generated libraries that store, return, pass on, and wrap bytes in lists and maps, each run under a host harness that changes every array it passed or was given once the calls return, checking the library's bytes are as they were; the tests today are one per construct.

## Documentation

Each backend's host docs: that bytes passed in may be copied and bytes returned are copies where the host can change them, and that changing an array during the call it's passed to is the host's bug.

## Open issues

- **The exported-values gap's API** (*Known gaps*).
- **Whether a library may mark a parameter as only read,** where analysis can't tell.
- **`List`'s rows** of the table, and their host shapes, with RFC 676.
- **Per-call-site results** in place of the context-insensitive analysis.
