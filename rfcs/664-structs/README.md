# Proposal: Binary layouts

Author(s): Tom P., drafted with Claude Code (Claude Opus 5.5)

Last updated: 2026-12-07

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/664

## Abstract

The issue asks for "fixed-size, predictable layout struct types". This
proposal answers with a **layout**: a decorator on a `@data` class
([RFC 694](../694-object-spread/tom/claude-proposal.md)) that declares how
its properties are laid out as bytes, and generates a codec over RFC
663's `Bytes` and `BytesBuilder`:

```temper
@layoutBe @data class Ihdr(
  @u32 public width: Int64,
  @u32 public height: Int64,
  @u8 public bitDepth: Int,
  @u8 public colorType: Int,
  @u8 public compressionMethod: Int,
  @u8 public filterMethod: Int,
  @u8 public interlaceMethod: Int,
) {}

Ihdr.byteSize                              // 13
let ihdr = Ihdr.decode(chunk, 0) orelse panic();
let bytes = ihdr.encode();                 // the same 13 bytes on every backend
```

It isn't a new kind of type and doesn't change how values are held in
memory. "Predictable" means **declared and packed**: field order,
widths, byte order, and padding are written in the source, and the bytes
are the same on every backend and machine.

The goal, refined from the issue: **a library declares a fixed binary
record once, and gets an encoder and decoder that produce and accept the
same bytes on every backend**, which binary formats, messages between
runtimes, and typed IPC need first.

Everything below is built in the compiler's `temper-663` checkout, which
holds RFC 663's `Bytes` too, and its rules' tests pass there on the
interpreter and on Python, JavaScript, Lua, Java, C++, and Rust. C#
translates but wasn't run (Implementation notes say why). What's
proposed but not built is marked *(proposed)*.

## Background

### What layouts are for

- **Fixed headers in binary formats:** PNG's IHDR chunk is 13 bytes of
  big-endian fields [1]; a Wasm module starts with a 4-byte magic and a
  4-byte version [2]; network protocols, archives, and file systems are
  full of such records.
- **Messages between runtimes:** [RFC 665](../665-actors/README.md)'s
  actors need encoders to bytes, possibly between backends; a layout is
  an encoding both sides compile from one declaration.
- **Typed IPC,** the issue's motivation, starts with an agreed encoding.

### Codecs, not struct types

The earlier note ([tom/claude-layout-structs.md](tom/claude-layout-structs.md))
left two shapes open: layout structs as a subset of value types
([RFC 668](../668-value-types/tom/claude-value-types.md)), host `struct`s
with matching memory layout read straight from bytes; or codecs over
bytes, encoders and decoders of ordinary values. This takes codecs:

- **Memory layout isn't predictable across hosts.** Alignment, padding,
  and byte order of a host `struct` depend on the platform, so bytes
  read by reinterpreting memory would differ between machines unless
  every field were packed and swapped anyway, which is a codec with
  extra unsafety.
- **Layout and value semantics are separate concerns.** RFC 668 already
  says dense in-memory storage needs no explicit byte layout.
- **It works on every backend at once.** The implementation proved it:
  layouts expand to ordinary Temper over RFC 663's API, and no backend
  has code for them.

So 664 is renamed "Binary layouts", and the "struct type" framing goes.

### Prior art

- **Kaitai Struct** [3]: declarative binary formats compiled to nearly
  Temper's set of backends. Kaitai has far more (variable-length fields,
  conditionals, switch types); this is its fixed-size core, as a
  language feature.
- **Python's `struct`** [4] and **Lua's `string.pack`** [5]: a whole
  record as one format; the fast paths of L10.
- **Haxe's `haxe.io.Bytes`** [6] has fixed little-endian accessors, which
  is why layouts carry byte order.

## Proposal

### Decisions

| | Question | As built | Main alternative |
|---|---|---|---|
| D11 | What a layout is | a decorator generating a codec for a `@data` class | a struct type held by value with host memory layout |
| D12 | Scope of version 1 | fixed size; packed; declared order; explicit padding; one byte order per layout, overridable per field | variable-length fields, C alignment, views |
| D13 | Field widths | decorators on constructor parameters (`@u8`, `@f32`, ...), values in existing types, as RFC 663's D3 | new numeric types |
| D14 | Range checks | at construction | at encode |
| D15 | Generated members | statics, which RFC 670's supporters can wrap, and `encode()` | instance methods only |
| D16 | Byte order's spelling | paired names, `@layoutBe` and `@layoutLe`, `@u16Le` per field, as RFC 663's `getU16Be` | `@layout(Endian.Big)`, once RFC 50's enums exist |

### Specification

Syntax is hypothetical until reviewed. Each rule names its tests: settle
cases in the compiler's `crates/temper-frontend/tests/settle/layouts.cases`
(trees and diagnostics) and `tests/settle-std/layouts.cases` (runs ending
in panics), and the testkit program
`crates/temper-be-testkit/programs/layouts.temper.md`, which every backend
runs, quoted by its sections. All are new.

- **L1. A layout is declared on a `@data` class.** `@layoutBe` or
  `@layoutLe` on a class marked `@data` whose every property is a
  constructor parameter with a field layout (L2), and which declares no
  constructor and no other instance property, as RFC 694's S7 and S8
  say. The layout checks this shape itself, since `@data` isn't built
  yet (Implementation notes). The encoding is the properties in
  declaration order, each as its field layout says, with nothing between
  them but declared padding (L4). *Tests:* "L1: a layout needs @data",
  "L1: a property without a field layout is an error naming it", "L8:
  type parameters, an interface, a constructor, and other properties".

- **L2. Field layouts.** Each property's type decides which it may take:

  | Property type | Field layout | Bytes |
  |---|---|---|
  | `Int` | `@u8`, `@i8`, `@u16`, `@i16`, `@i32` | 1, 1, 2, 2, 4 |
  | `Int64` | `@u32`, `@i64`, `@u64` (as bits, RFC 663's B3) | 4, 8, 8 |
  | `Float64` | `@f32`, `@f64` | 4, 8 |
  | `Boolean` | none: one byte, 0 or 1 | 1 |
  | another layout of the same library | none: its own encoding | its `byteSize` |
  | `Bytes` | `@bytes(n)`: exactly `n` | `n` |
  | `List<T>` | `@count(n)`, and beside it `T`'s field layout if `T` takes one (`@count(3) @u16 public xs: List<Int>`) | `n` times `T`'s |

  Each type has one set of widths, so a value has one representation:
  u32 is on `Int64` only, as `Int` can't hold all of it. A width that
  doesn't fit the type is an error naming both and what fits; so is a
  second width, a property with none, and `@bytes` or `@count` on
  anything else. `n` is a non-negative `Int` literal. *Tests:* "L2: each
  width fits its type, and nothing else" (`@u32 doesn't fit property a
  of type Int in layout P; @u32 needs Int64`), "L2: two widths on one
  property", "L2: @bytes and @count need a non-negative constant", "L2:
  Bytes needs @bytes, and List @count and its elements' width"; testkit
  "Every integer width at its bounds", "64-bit integers and floats".

- **L3. Byte order.** `@layoutBe` or `@layoutLe` sets it for every
  multi-byte field; a class takes one. A width with `Be` or `Le` after
  it (`@u16Le`, `@f64Be`), on multi-byte widths only, overrides it for
  one field. A nested layout keeps its own order, since its encoding
  belongs to its class; it takes no width, so an order on it is L2's
  error. *Tests:* "L3: one byte order, and none on a nested layout's
  property"; testkit "Every integer width at its bounds, in both byte
  orders", `Wide`'s `@f64Be` in a `@layoutLe`, and `Point` (`@layoutLe`)
  inside `Shape` (`@layoutBe`).

- **L4. Padding is written.** `@pad(n)` on a property puts `n` bytes
  before it, encoded as zeros and ignored when decoding; `@checkedPad(n)`
  makes non-zero padding a decode failure. Trailing padding goes on the
  class: `@trailingPad(n)` or `@checkedTrailingPad(n)`. There's never
  implicit alignment. A field layout or padding decorator on a class
  that isn't a layout is an error. *Tests:* "field layouts only in a
  layout"; testkit `Shape`'s bytes, "checked padding", "checked trailing
  padding", "unchecked padding".

- **L5. Generated members.**

  ```temper
  public static byteSize: Int;                                // a constant
  public static encodeTo(value: Ihdr, out: BytesBuilder): Void;
  public static decode(bytes: Bytes, offset: Int): Ihdr throws Bubble;
  public static decodeExact(bytes: Bytes): Ihdr throws Bubble; // also on a wrong length
  public encode(): Bytes;
  ```

  `decode` reads `byteSize` bytes from `offset`, which may be from 0 to
  `bytes.length`, as a slice's end may: at the end, a layout of no bytes
  decodes and any other runs short. Running short, a Boolean byte other
  than 0 or 1, and non-zero checked padding are data failures
  (`throws Bubble` until RFC 164 lands, then RFC 663's B12
  `BinaryError`); an offset outside 0 to `bytes.length` is a bug and
  panics with RFC 663's message, `index 4 out of bounds for length 3`,
  as its accessors do. A user member with a generated
  member's name is an error naming both. *Tests:* "L5: the generated
  members, with sizes and offsets in place", "L5: a member named like a
  generated one"; settle-std "L5: an offset outside the bytes panics; one
  at the end fails as data", "L5: a negative offset panics with core's
  message" (`index -1 out of bounds for length 1`); testkit "point at 2", "short", "at the end",
  "bad Boolean", "exact, extra byte", "prefix of longer", "no bytes, at
  the end".

- **L6. Values that can't encode are rejected at construction.** The
  constructor checks each integer against its width's range, each
  `@bytes(n)` value's length, and each `@count(n)` list's length and its
  elements' ranges, and panics on the first that fails. `@f32`
  properties, and `@f32` lists' elements, are rounded to the nearest
  f32 as they're stored, as RFC 663's B5 rounds f32 writes (ties to
  even, overflow to infinity, NaN canonical); rounding again changes
  nothing, so a decoded value equals what was encoded. So every layout
  value encodes, and a bad one panics where it's made. A value outside
  its width's range panics with RFC 663's message for that width, `value
  256 out of range for u8`, on every backend; a `@bytes(n)` value or
  `@count(n)` list of another length panics without one, as core has no
  message for it. *Tests:* settle-std "L6: values
  in range construct; a u8 out of range panics where it's made", "L6: a
  u16 below 0 panics", "L6: a u32 past its range panics with core's
  message", "L6: @bytes of the wrong length panics", "L6: a
  @count list of the wrong length panics", "L6: a @count list's element
  out of range panics"; testkit `layouts`' last section, whose run ends
  in `value 4294967296 out of range for u32`; testkit "64-bit integers and floats" (`1/3`
  rounded at construction, so `wide.c == 1.0 / 3.0` is false; a value
  past the largest finite f32 by half its last place becomes infinity).
  *(Proposed:* spreads run the constructor too, once RFC 694 lands.*)*

- **L7. Decoding constructs.** `decode` reads every field, then calls the
  constructor, so a decoded value is one Temper code could have made.
  Every value that decodes passes L6's checks (the widths' ranges are
  exactly what the bytes can hold), so they never panic on decoded
  values. `decode(encode(x))` equals `x` field by field. The other way,
  `encode(decode(b))` is `b` when `b`'s unchecked padding is zero and
  its f32 and f64 NaNs have RFC 663's canonical bits, `7FC00000` and
  `7FF8000000000000`; otherwise padding encodes as zeros and NaNs as the
  canonical ones. *Tests:* testkit "Ints", "64-bit integers and floats"
  (i64 and u64 at their bounds, f32 and f64 in both orders, `-0.0` and
  infinity in an f32 list), "NaNs encode with RFC 663's canonical bits"
  (`7FC00001` and `7FF0000000000001` decode and encode as the canonical
  bits, and so do NaNs made in Temper), `Shape` and "again: true",
  "unchecked padding".

- **L8. Not in version 1,** each an error naming what's wrong: nullable
  properties; `var` properties, which could be set past L6's checks;
  type parameters; `String`, `Map`, and other variable-length types; a
  nested type that isn't a layout of the same library (found after
  expansion, once names resolve; the generated members' uses of that
  type then become error nodes, so it's the one error); a layout on an
  interface or on a class without `@data`; a layout containing itself,
  directly or through others, naming the chain; a `byteSize` beyond
  `Int`'s range. Enum fields are left out: Temper has no enums yet, and
  RFC 50's declaration-order ordinals can't express the sparse codes
  real formats use. *Tests:* "L8: nullable, var, String, and other
  variable-length properties", "L8: type parameters, an interface, a
  constructor, and other properties", "L8: a layout containing itself,
  directly or not" (`Layout A contains itself: A.b is B, B.a is A`), "a
  nested property's type must be a layout".

- **L9. A layout is API.** *(Proposed.)* Field order, widths, byte order,
  padding, and `byteSize` are recorded in `temper.keep`
  ([RFC 677](../677-temper-keep/tom/claude-initial-thoughts.md)), and a
  change to any of them is reported as breaking, since data written by
  an older version stops decoding. *Tests:* once 677 lands, "changing a
  field's width is reported".

- **L10. Fast paths never change bytes.** *(Proposed; not built, as
  measuring showed no need: Implementation notes.)* A backend may emit
  faster code for a layout (a precompiled Python `struct.Struct` [4], one
  Lua `string.pack` format on 5.3 and later [5], .NET's
  `BinaryPrimitives`, Rust's `from_be_bytes` on subslices), each
  measured and producing exactly the generated code's bytes, never by
  reinterpreting host memory. f32 fields keep RFC 663's B5 rounding and
  NaN rules, so a fast path over a host routine that doesn't keep them
  (Lua's `string.pack` casts in C [7]) clamps first.

### What the decorator generates

The class macro writes the members as Temper and lowers them as written
members, as `@json` does; a pass after expansion fills in offsets and
sizes as literals. The header's parameters become plain fields, set by
a generated constructor. For `Ihdr`, abridged from the settled tree
("L5: the generated members, with sizes and offsets in place" shows a
whole one):

```temper
class Ihdr {
  public width: Int64;
  // ...
  public static byteSize: Int = 13;

  public constructor(width: Int64, /* ... */ interlaceMethod: Int) {
    if (width < 0i64 || width > 4294967295i64) { new BytesBuilder().appendU32Be(width); }
    this.width = width;
    // ...
  }

  public static encodeTo(value: Ihdr, out: BytesBuilder): Void {
    out.appendU32Be(value.width);
    // ...
    out.appendU8(value.interlaceMethod);
  }

  public static decode(bytes: Bytes, offset: Int): Ihdr throws Bubble {
    if (offset < 0 || offset > bytes.length) { bytes.getU8(offset); }
    if (bytes.length - offset < 13) { bubble(); }
    let width2 = bytes.getU32Be(offset + 0);
    // ...
    let interlaceMethod2 = bytes.getU8(offset + 12);
    new Ihdr(width2, /* ... */ interlaceMethod2)
  }

  public static decodeExact(bytes: Bytes): Ihdr throws Bubble {
    if (bytes.length != 13) { bubble(); }
    Ihdr.decode(bytes, 0)
  }

  public encode(): Bytes {
    let out = new BytesBuilder();
    Ihdr.encodeTo(this, out);
    out.toBytes()
  }
}
```

A failed check hands the value to what panics with RFC 663's message
for it: an append of the same width to a fresh builder, or a read at
the offset, either of which fails there; nothing runs on the path where
the value is in range. The rest: a Boolean is `appendU8(if (b) { 1 } else { 0 })` and a read
that bubbles past 1; padding is `appendU8(0)` in a loop, checked padding
a loop of reads; a nested layout calls its class's `encodeTo` and
`decode`; a `@count` list is a `for ... of` when encoding and a
`ListBuilder` filled by a counted loop when decoding; `@bytes(n)` is
`append` and `slice`. An `@f32` property stores
`do { let b = new BytesBuilder(); b.appendF32Be(x); b.toBytes().getF32Be(0) }`,
core's rounding, as core has no `Float64` to f32 conversion.

Each backend translates this as it translates any class. Python's
constructor, from the `layouts` golden:

```python
def __init__(self, /, a: int, b: int, c: int, d: int, e: int, f: int, g: int, h: int) -> None:
    if a < 0 or a > 255:
        _bytes_builder_append_u8(bytearray(), a)
    self._a = a
    ...
```

### Real formats

- **PNG's IHDR** (third edition, 11.2.1 [1]): the testkit decodes the
  13 data bytes of `docs/images/lang-icons/py.png`'s IHDR chunk, 64 by
  78, bit depth 8, color type 6 (RGBA), and encodes them back to the
  same bytes, equal to a hand-written encoder's; on every backend that
  ran (testkit "IHDR 13").
- **Wasm's preamble** [2]: `00 61 73 6D` then version `01 00 00 00`,
  decoded at the start of a longer module, the magic compared with
  `Bytes`' `==`, and a preamble encoded back (testkit "wasm true false
  version 1"):

```temper
@layoutLe @data class WasmPreamble(
  @bytes(4) public magic: Bytes,
  @u32 public version: Int64,
) {}

let isWasm(b: Bytes): Boolean {
  b.length >= WasmPreamble.byteSize &&
    (WasmPreamble.decode(b, 0) orelse panic()).magic == wasmMagic
}
```

The magic is checked by hand; constant fields are an open issue.

### With RFC 670

L5's statics are what RFC 670's supporters delegate to, so a codec
interface needs nothing new from layouts *(proposed)*:

```temper
meta interface BinaryCodec<T> {
  encodeTo(value: T, out: BytesBuilder): Void;
  decode(bytes: Bytes, offset: Int): T;
}
```

Whether a layout adds the `supports` clause by itself waits on RFC 670.

## Rationale

**D11, a codec.** The bytes must not depend on the host, so host memory
layout can't be the encoding; the codec ran on six backends with no
backend code for it; value types stay about semantics. A backend can
still pick a host `struct` for a layout class that's also a value type,
without changing the bytes.

**D12, a small version 1.** Fixed records cover headers and fixed
messages, with no length fields, conditions, or versions, where schema
languages grow complicated. Variable-length data is easy to write by
hand with RFC 663's builder and reads, and every such field is an error
today (L8), so a version 2 can add them compatibly.

**D13, widths on constructor parameters.** RFC 663's D3 again: widths
matter at the byte boundary only. The parser and decorator machinery
take decorators on constructor parameters (they reached the class macro
once a drop was fixed), so no class-level list
(`@layout(Endian.Big, u32, u32, u8, ...)`) is needed.

**D14, construction.** A value that can't encode is a bug; finding it
where it's made beats finding it where it's written out, possibly in
another library. The cost is a few comparisons per construction:
measured below at a few percent of a whole encode and decode.

**D15, statics.** RFC 670 dispatches on statics, and decoding has no
instance to call a method on. `encode()` stays as the obvious call for
one value.

**D16, paired names.** RFC 663 took paired names (`getU16Be`) while
there are no enums; layouts match it, so one record's spelling and its
hand-written equivalent's agree.

**Alternatives not proposed:** C-compatible layout by default (varies by
platform; an opt-in for FFI is an open issue); mutable views over bytes
(conflicts with `Bytes` being immutable; `BytesBuilder`'s `set` methods
cover patching); a schema language in separate files (Kaitai exists, and
a decorator keeps the declaration beside the code that uses it).

## Compatibility

New decorators only, matched by name, so they don't take value names
(RFC 671's open issue on core decorators). A layout's generated members
become host API like any class's.

## Implementation

1. **Settle (built):** one pass over layout classes checks L1 to L4 and
   L8, generates L5's members as Temper with L6's checks, and after
   expansion computes every `byteSize` and fills offsets.
2. **No backend code (held):** layouts run on the interpreter, Python,
   JavaScript, Lua, Java, C++, and Rust with nothing layout-specific in
   any backend. Rust needed general fixes for code of these shapes
   (Implementation notes), which any Temper code could have hit.
3. **When RFC 694 lands:** `@data` checks the shape L1 checks now, and
   its validator rule C5 ("a `@data` class's constructor only stores
   each parameter in its field") must allow a layout's checks and f32
   rounding before the stores; spreads then run the constructor, so L6
   covers them.
4. **Fast paths (L10),** per backend, only where measured worthwhile.

### Implementation notes

Built in the compiler's `temper-663` checkout, 2026-12-07, which also
holds RFC 663 (they share one tree). Observed by the sessions that
built it unless marked inferred; the panic messages, the orelse fix,
and the Rust layout fix are the last session's, verified by it.

- **Where:** `crates/temper-frontend/src/layouts.rs`, with hooks in the
  `@` macro (`macros.rs`: `layout_decoration` records `@layoutBe`,
  `@layoutLe`, `@data`, and trailing padding), the `class` macro
  (`classes.rs`: field layouts on header parameters, and
  `layout_class`), `settle.rs` (`settle_layouts` after expansion), and
  `library.rs` (`Message::Layout`, `LayoutProblem`, `set_value`).
  `json.rs`'s `fresh` is shared. The members are Temper text with
  placeholders (`__layoutN`) for names, copied types, nested layouts'
  types, and offsets, parsed by `add_fragment`; offsets and sizes start
  as `0` and are set by `place_layout`.
- **L1 without `@data`:** this checkout has no `@data` (unknown
  decorators are dropped), so the layout requires the `@data` mark and
  checks its shape itself, and there's no C5 to change: the header's
  parameters become plain fields set by the generated constructor.
- **A nested type that isn't a layout:** found by `nested_size` once
  names resolve; the generated code's uses of that type (`D.encodeTo`,
  `D.decode`) are then replaced by error nodes, as an undeclared type's
  are, so typing adds no "No member decode in D" beside L8's error.
- **Construction checks** are `if (x < lo || x > hi) { new
  BytesBuilder().appendU8(x); }` (the width's own append), literals
  suffixed `i64` for `Int64`; `@i32`, `@i64`, `@u64`, and `@f64` need
  none. Data failures are `bubble()`, as `@json`'s decoders.
- **Panic messages, and why this way:** tmpl's `Panic` node has no
  fields, so a message there would need a new field, its text format,
  validation, and its translation on seven backends and the
  interpreter. Every message layouts can give RFC 663's text for is
  already one core panics with: a value outside a width's range is what
  that width's append rejects, and an offset outside the bytes is what
  `getU8` there rejects. So a failed check calls that member, which
  panics with 663's message in each runtime's own panic form, and
  nothing changed in tmpl or any backend. It costs nothing when the
  value is in range (the builder is made only on failure). It reads as
  a check whose failure is delegated, which the generated-code section
  says; a `@bytes(n)` or `@count(n)` length mismatch has no 663 message,
  so it stays `panic()`. Verified: the settle-std cases on the
  interpreter, and testkit `layouts`' ending panic (`value 4294967296
  out of range for u32`), which every backend's `runs` checks as its
  panic (testkit `check_case`): Python, Node, Lua 5.4, Java, C++, and
  Rust passed; C# wasn't run.
- **Backends, run here through each one's testkit functional test
  (`runs`, which compares the program's log with the interpreter's):**
  interpreter (`programs_log_as_the_interpreter_does`), Python, Node,
  Lua (its `parses_on_lua51` passed too; whether that covers `layouts`
  wasn't checked), Java, C++ (`runs`
  and `strict`, g++), and Rust (built and ran in `runs_and_lints`).
  f32, f64, i64, and u64 fields, f32 rounding at construction, and NaN
  canonicalization ran on all of them. C# was translated and its
  goldens written but not compiled or run: this machine lacks the .NET 6
  targeting pack its tests use (inferred from 663's notes; the `runs`
  test reports ok by skipping). Type checkers (mypy, pyright, tsc, LuaLS)
  aren't installed here.
- **Rust's lint gate:** clippy `-D warnings` on the generated `layouts`
  crate now passes. The backend changed, not the generator: every crate
  allows `clippy::manual_range_contains` (std already did) and
  `clippy::too_many_arguments`, both about the Temper source's own shape
  (a range check written `x < lo || x > hi`, an eight-property record);
  an unread parameter of a function or method with a body, but not a
  constructor (whose names a builder's fields take), gets Rust's `_`
  prefix, as unread locals already did; and a public member of a class
  that isn't exported, with no host code, that nothing live reaches
  (traced from the modules' roots through the members they use) is
  `#[allow(dead_code)]`, as `new` and `clone_boxed` already were.
  temper-tmpl's `walk_but` and `named_but` became public for it. The
  workspace's clippy run still fails on other programs (this machine's
  nightly clippy on generated `a = a`, `unnecessary_unwrap`, and std's
  in-progress `binary` module), so `layouts` was linted on its own with
  the test's flags. In this session's `runs_and_lints`, every program
  ran as expected and clippy failed only on those same other programs
  (`a = a`, `unnecessary_unwrap`, a funtest's `neg_multiply`).
- **Rust layout (fixed):** `layouts` is off the Rust test's
  `LAYOUT_GAPS`, and its goldens are as rustfmt lays them out (the
  test's check, run). The printer (`tree.rs`) changed in four places,
  each from rustfmt's source read this session (`overflow.rs`,
  `pairs.rs`, `lists.rs`, `expr.rs`, `Configurations.md`): a
  `println!`'s arguments after its string go on one line only if they
  all fit there (rustfmt's `SpecialMacro` tactic, chosen only when
  they're simple and fit; else one per line, never packed); a tuple
  field `.0` after a call in a broken chain takes a line of its own; a
  comparison whose left side breaks, or whose right side would break
  after a left side wider than a tab, puts the operator at the start of
  the next line, 4 in (`rewrite_pairs_multiline`); and a `vec!` of
  simple items each at most 10 wide (`short_array_element_width_threshold`)
  packs them as many to a line as fit (`Mixed`). 663's `bytes` stays in
  `LAYOUT_GAPS`: what's left there is a closure overflowing as the last
  argument of a call three calls deep, the same class as `functions`'
  and `callback-changes`', which rustfmt doesn't overflow and the
  printer does; that's a change to overflow in general, beyond these.
- **orelse inside a template:** JavaScript ran an `orelse` in a string
  template before the template's earlier parts; its translator now
  keeps earlier parts that aren't constants in temporaries before what
  a later part hoists, as it already did for call arguments. tmpl's
  shared spill pass, which Lua, C#, and others use, spilled operands
  only before the first operand that hoists, so a part between two
  `orelse`s ran after both (Lua printed `0 -1 2 4 2`); it now spills
  every operand before the last that hoists, which also lets C#
  translate the construct instead of refusing it (`NotYet`). Tests:
  testkit `nullables`' last line, `${reader.position} ${reader.read(-1)
  orelse -1} ${reader.position} ...` logging `0 -1 1 4 2`, passed on
  the interpreter, Python, Node, Lua, Java, C++, and Rust; C#'s golden
  shows the order but wasn't run. tmpl's `spills_what_runs_between`.
  `binary-std` reads through its readers inside templates again, and
  passed on those backends. This touches no layout code, but L5's
  "at the end" line and anything a library writes with a decode in a
  template depend on it.
- **Shared program lists:** `layouts` is in the testkit's `PROGRAMS`
  (and Python's own list), so every backend runs it.
- **Speed, measured (`benchmarks/layouts/`):** two libraries run the same
  loop of 2,000,000 IHDR constructions, encodes, and decodes, one
  through the layout, one through a hand-written codec over the same
  `Bytes` API without range checks. Each ran whole-process with
  `temper run -b BACKEND -o target/bench-layouts`, after a warm-up,
  three times alternating, on a machine loaded by another agent. Both
  print the same checksum. On Python, JavaScript, and Lua the generated
  codec took a few percent to under ten percent longer than the
  hand-written one, consistently across runs, which the construction
  checks and decode's offset check account for; on Java both were
  dominated by startup and indistinguishable. So L10's fast paths aren't
  built: the generated codec is as fast as the code a person would write
  over the same API, and a fast path would compete with host packing,
  which is a per-backend project to measure on its own.
- **Not run:** C#, the type checkers, Lua 5.1 execution (parse only),
  Rust with CI's pinned toolchain.

## Testing

- **Settle cases** in `layouts.cases` and `settle-std/layouts.cases`, one
  per rule and per L8 error, named under each rule.
- **Testkit `layouts`:** every field kind in both byte orders, padding,
  nested layouts, `@bytes`, `@count`, decode failures, NaN payloads, PNG
  and Wasm, run on the interpreter and every backend with one log.
- **Not yet:** the cross-backend matrix (each backend decoding every
  other's bytes), and `temper.keep` once RFC 677 lands.

## Documentation

- Core's literate `bytes` topic gains layouts: each decorator, L2's
  table, and the IHDR and Wasm examples as checked examples
  ([RFC 689](../689-doc-fragments/README.md)).
- RFC 663's binary formats how-to: when a layout fits (fixed records)
  and when to write code with the builder and reads (anything variable).
- `@data`'s docs: a layout adds range checks to the constructor.

## Effect on backends

None required. Rust's fixes above are general. Fast paths are optional
and per backend (L10).

## Effect on other RFCs

- **[663](../663-blobs/README.md):** the base; layouts use exactly its
  public names.
- **[694](../694-object-spread/tom/claude-proposal.md):** C5 allows a
  layout's checks and f32 rounding before the stores (Implementation,
  step 3).
- **[668](../668-value-types/tom/claude-value-types.md):** close "layout
  structs as a subset?" by pointing here.
- **[670](../670-type-associated-operators/README.md):** `BinaryCodec<T>`
  as a worked example.
- **[50](../50-enum-types/README.md):** enums with explicit values would
  let layouts take enum fields; `@layout(Endian.Big)` can replace the
  paired names.
- **[677](../677-temper-keep/tom/claude-initial-thoughts.md):** record
  layouts (L9).
- **[164](../164-exceptions/README.md):** decode's failures become
  `BinaryError`.

## Open issues

- **Length mismatches' message:** a `@bytes(n)` or `@count(n)` value of
  the wrong length panics without a message; giving one needs either a
  message on tmpl's `panic` or a core member that checks a length.
- **f32 rounding's cost:** each `@f32` value goes through a builder and a
  read, as core has no `Float64` to f32 rounding of its own; a core
  member for it would make construction cheaper.
- **Enum fields,** once enums exist with explicit values, so sparse wire
  codes fit.
- **Constant fields:** magic numbers and versions checked on decode
  (`@expect(hex"00 61 73 6d")`), which every format has.
- **Variable-length fields** as a version 2, or left to code.
- **C-compatible alignment** (`@layout(c)`) for FFI.
- **Reading one field without decoding all,** for large records.
- **Bit fields,** common in network headers.
- **Shared memory between runtimes,** the issue's IPC goal, after RFC
  665 and RFC 663's open issue on mutable shared buffers.
- **Rust:** reach still treats a class as one unit, so unused members
  are written and only allowed.

## Sources

Read on 2026-12-07 (by the previous implementer; not refetched here):

1. [PNG, third edition](https://www.w3.org/TR/png-3/#11IHDR), IHDR
   (section 11.2.1) and network byte order (section 3).
2. [WebAssembly binary modules](https://webassembly.github.io/spec/core/binary/modules.html#binary-module).
3. [Kaitai Struct](https://kaitai.io/).
4. [Python struct](https://docs.python.org/3/library/struct.html).
5. [Lua 5.3 manual, 6.4.2](https://www.lua.org/manual/5.3/manual.html#6.4.2).
6. [Haxe Bytes](https://api.haxe.org/haxe/io/Bytes.html).
7. [Lua 5.4 lstrlib.c](https://www.lua.org/source/5.4/lstrlib.c.html), `Kfloat`.
