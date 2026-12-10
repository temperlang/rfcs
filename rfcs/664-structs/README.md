# Proposal: Binary layouts

Status: Draft. Every decision below is a proposal awaiting the team's sign-off (*Decisions*).

Discussion at https://github.com/temperlang/temper/issues/664

## Abstract

The issue asks for "fixed-size, predictable layout struct types". This proposal answers with a **layout**: decorators on a `@data` class ([RFC 694](../694-object-spread/README.md)) that declare how its properties are laid out as bytes, from which the compiler generates a codec over RFC 663's `Bytes` and `BytesBuilder`:

```temper
let { layout, be, u8, u32 } = import("std/binary");

@layout @be @data class Ihdr(
  @u32 public width: Int64,
  @u32 public height: Int64,
  @u8 public bitDepth: Int,
  @u8 public colorType: Int,
  @u8 public compressionMethod: Int,
  @u8 public filterMethod: Int,
  @u8 public interlaceMethod: Int,
) {}

Ihdr.byteSize                              // 13
let ihdr = Ihdr.decodeExact(chunk) orelse panic();
let bytes = ihdr.encode();                 // the same 13 bytes on every backend
```

It isn't a new kind of type and doesn't change how values are held in memory. "Predictable" means **declared and packed**: field order, widths, byte order, and padding are written in the source, and the bytes are the same on every backend and machine.

The goal, refined from the issue: **a library declares a fixed binary record once, and gets an encoder and decoder that produce and accept the same bytes on every backend**, which binary formats, messages between runtimes, and typed IPC need first.

## Background

### What layouts are for

- **Fixed headers in binary formats:** PNG's IHDR chunk is 13 bytes of big-endian fields [1]; a Wasm module starts with a 4-byte magic and a 4-byte version [2]; network protocols, archives, and file systems are full of such records.
- **Messages between runtimes:** [RFC 665](../665-actors/README.md)'s actors need encoders to bytes, possibly between backends; a layout is an encoding both sides compile from one declaration, for the fixed messages version 1 covers.
- **Typed IPC,** the issue's motivation, starts with an agreed encoding.

### Codecs, not struct types

The earlier note ([tom/claude-layout-structs.md](tom/claude-layout-structs.md)) left two shapes open: layout structs as a subset of value types ([RFC 668](../668-value-types/tom/claude-value-types.md)), host `struct`s with matching memory layout read straight from bytes; or codecs over bytes, encoders and decoders of ordinary values. This takes codecs:

- **Memory layout isn't predictable across hosts.** Alignment, padding, and byte order of a host `struct` depend on the platform, so bytes read by reinterpreting memory would differ between machines unless every field were packed and swapped anyway, which is a codec with extra unsafety.
- **Layout and value semantics are separate concerns.** RFC 668 already says dense in-memory storage needs no explicit byte layout.
- **It works on every backend at once.** Layouts expand to ordinary Temper over RFC 663's API, and no backend has code for them.

So 664 is retitled "Binary layouts", and the "struct type" framing goes (a sign-off this needs).

### Prior art

- **Kaitai Struct** [3]: declarative binary formats compiled to nearly Temper's set of backends. Kaitai has far more (variable-length fields, conditionals, switch types); this is its fixed-size core, as a language feature.
- **Python's `struct`** [4] and **Lua's `string.pack`** [5]: a whole record as one format; the fast paths of L10.
- **Haxe's `haxe.io.Bytes`** [6] has fixed little-endian accessors, which is why layouts carry byte order.

## Proposal

### Decisions

| | Question | Proposed | Main alternative |
|---|---|---|---|
| D11 | What a layout is | decorators generating a codec for a `@data` class | a struct type held by value with host memory layout |
| D12 | Scope of version 1 | fixed size; packed; declared order; explicit padding; one byte order per layout, overridable per field | variable-length fields, C alignment, views |
| D13 | Field widths | decorators on constructor parameters (`@u8`, `@f32`, ...), values in existing types, as RFC 663's D3 | new numeric types |
| D14 | Range checks | at construction | at encode |
| D15 | Generated members | statics, which RFC 670's supporters can wrap, and `encode()` | instance methods only |
| D16 | Spelling | 16 composable names: `@layout` with one of `@be`/`@le` on the class; widths `@u8 @i8 @u16 @i16 @i32 @u32 @i64 @u64 @f32 @f64`; `@be`/`@le` on a field; `@pad(n)`, `@checkedPad(n)`; `@count(n)`; imported from `std/binary` | one decorator per combination (`@layoutBe`, `@u16Le`, `@trailingPad`, `@bytes(n)`), or `@layout(Endian.Big)` |
| D17 | Decode failures | data failures (`throws Bubble` today), each reason through one private helper | a result value |

Sign-offs this needs from the team:

- **D11, "struct types" become codecs,** and the retitling.
- **D16, the decorator spelling,** which follows RFC 663's paired byte order names (its D5): no `Endian` enum.
- **D17's mapping** onto whichever RFC 164 candidate is chosen (*Dependencies*).
- **From RFC 694: no copy of a layout skips its constructor,** and its C5 allows checks and conversions before the stores (*Effect on other RFCs*, 694). Without it a spread builds a layout value that can't encode, on the backends with native copies.
- **Whether `std/binary` exports the decorator names at all** (*Open issues*).

### Specification

Syntax is a proposal until signed off. Each rule names its tests: settle cases in the compiler's `crates/temper-frontend/tests/settle/layouts.cases` (trees and diagnostics) and `settle-std/layouts.cases` (runs, some ending in panics), quoted by name, and the testkit program `crates/temper-be-testkit/programs/layouts.temper.md`, which every backend runs against one expected log, quoted by its log lines.

#### L1. A layout is a `@data` class with `@layout` and one byte order

`@layout` and exactly one of `@be`/`@le` on a class marked `@data` whose every property is a constructor parameter with a field layout (L2), which declares no constructor and no other instance property, as RFC 694's S7 and S8 say. The layout checks this shape itself, since `@data` isn't implemented yet. The encoding is the properties in declaration order, each as its field layout says, with nothing between them but declared padding (L4). The names are recognized by their text, and only on a class marked `@layout`; written as imports from `std/binary` (`let { layout, be, u32 } = import("std/binary")`) or through a namespace (`@binary.layout`).

*Tests:* "L1: a layout needs @data", "L1: a layout needs a byte order", "L1: a property without a field layout is an error naming it", "L8: type parameters, an interface, a constructor, and other properties"; settle-std "the decorators through a namespace".

#### L2. Field layouts

Each property's type decides which it may take:

| Property type | Field layout | Bytes |
|---|---|---|
| `Int` | `@u8`, `@i8`, `@u16`, `@i16`, `@i32` | 1, 1, 2, 2, 4 |
| `Int64` | `@u32`, `@i64`, `@u64` (as bits, RFC 663's B3) | 4, 8, 8 |
| `Float64` | `@f32`, `@f64` | 4, 8 |
| `Boolean` | none: one byte, 0 or 1 | 1 |
| another layout of the same library | none: its own encoding | its `byteSize` |
| `Bytes` | `@count(n)`: exactly `n` | `n` |
| `List<T>` | `@count(n)`, and beside it `T`'s field layout if `T` takes one (`@count(3) @u16 public xs: List<Int>`) | `n` times `T`'s |

Each type has one set of widths, so a value has one representation: u32 is on `Int64` only, as `Int` can't hold all of it. A width that doesn't fit the type is an error naming both and what fits; so is a second width, a second `@count`, a property with none, `@count` on anything else, and a width or `@count` written on the class. `n` (of `@count` and `@pad`) is a non-negative `Int` literal. The types are core's, named directly: one through an alias, or a class of the library named like core's, is an error.

*Tests:* "L2: each width fits its type, and nothing else" (`@u32 doesn't fit property a of type Int in layout P; @u32 needs Int64`), "L2: two widths on one property", "L2: @count and @pad need a non-negative constant", "L2: Bytes and List need @count, and List its elements' width", "L2: a property typed through an alias is an error", "L2: a property whose type is named like core's must be core's"; testkit `Ints 22: ...` and `Wide 36: ...`.

#### L3. Byte order

The class's `@be` or `@le` sets it for every multi-byte field. `@be` or `@le` on a property overrides it for that property, or for a list's elements; it's an error on a one-byte width or a Boolean (one byte, which has no byte order), on `Bytes` (no byte order), or on a nested layout (which keeps its own byte order), each message saying which, and so is a second one.

*Tests:* "L3: one byte order, and none on a nested layout's property or one byte", "L3: a field's byte order overrides the layout's"; testkit `Ints` (`@i16 @le`, `@i32 @le`, `@u32 @le` in an `@be` layout), `Wide` (`@f64 @be` and an `@f32 @be` list in an `@le` one), and `Point` (`@le`) inside `Shape` (`@be`).

#### L4. Padding is written

`@pad(n)` before a property puts `n` zero bytes before it, ignored when decoding; `@checkedPad(n)` makes non-zero padding a decode failure. On the class, either is trailing padding. A property or class takes padding once: a second `@pad` or `@checkedPad` is an error. There's never implicit alignment. A field layout or padding name on a class that isn't a layout is left alone.

*Tests:* "L5: the generated members, with sizes and offsets in place" (a class's `@checkedPad(1)`, a property's `@pad(2)` and `@checkedPad(1)`), "field decorators outside a layout are left alone"; testkit `Shape 30: ...`, "checked padding: failed", "checked trailing padding: failed", "unchecked padding: ...".

#### L5. Generated members

```temper
public static byteSize: Int;
public static encodeTo(value: Ihdr, out: BytesBuilder): Void;
public static decode(bytes: Bytes, offset: Int): Ihdr throws Bubble;
public static decodeExact(bytes: Bytes): Ihdr throws Bubble;
public encode(): Bytes;
```

`byteSize` is a literal, or for a layout with nested layouts a sum with their `byteSize`s. `decode` reads `byteSize` bytes from `offset`, which may be from 0 to `bytes.length`, as a slice's end may: at the end, a layout of no bytes decodes and any other runs short. An offset outside that is a bug and panics with core's message, `index 4 out of bounds for length 3`. Running short, a Boolean byte other than 0 or 1, and non-zero checked padding are data failures (`throws Bubble` today: *Dependencies*), and so, for `decodeExact`, are bytes left over. Each failure is a private static helper (`truncated`, `extraBytes`, `badBoolean`, `badPadding`), generated only where the layout can fail that way. A member named like a generated one, any of the four helpers included whether or not this layout generates it, is an error naming the generated signature.

*Tests:* "L5: the generated members, with sizes and offsets in place", "L5: a member named like a generated one"; settle-std "L5: an offset outside the bytes panics; one at the end fails as data", "L5: a negative offset panics with core's message", "L5: nested Point offsets as byteSize, declared after the layout using it"; testkit "point at 2: 1,2", "short: failed", "at the end: failed", "bad Boolean: failed", "exact, extra byte: failed", "prefix of longer: 1027", "no bytes, at the end: 0 decoded".

#### L6. Values that can't encode are rejected at construction

The constructor checks each integer against its width's range, each `@count(n)` value's length, and each `@count(n)` list's elements' ranges, and panics on the first that fails, with a message (RFC 663's B18): `value 256 out of range for u8`, as RFC 663's appends say, and `P.tag needs length 3, not 2`. `@i32`, `@i64`, `@u64`, and `@f64` need no check. `@f32` properties, and `@f32` lists' elements, are rounded to the nearest f32 as they're stored (`roundToFloat32()`, RFC 663's B17: ties to even, overflow to infinity); rounding again changes nothing, so a decoded value equals what was encoded. So every layout value encodes, and a bad one panics where it's made.

*Tests:* settle-std "L6: values in range construct; a u8 out of range panics where it's made", "L6: a u16 below 0 panics", "L6: a u32 past its range panics with core's message", "L6: Bytes of the wrong length panics, naming the property", "L6: a @count list of the wrong length panics, naming the property", "L6: a @count list's element out of range panics"; testkit `layouts`' last section, which ends in the panic `value 4294967296 out of range for u32` on every backend, and its `Wide` lines (1/3 rounded at construction, so `wide.c == 1.0 / 3.0` is false; a value past the largest finite f32 by half its last place becomes infinity).

#### L7. Decoding constructs

`decode` reads every field, then calls the constructor, so a decoded value is one Temper code could have made. Every value that decodes passes L6's checks (the widths' ranges are exactly what the bytes can hold). `decode(encode(x))` equals `x` field by field. The other way, `encode(decode(b))` is `b` when `b`'s unchecked padding is zero and its NaNs have RFC 663's canonical bits, `7FC00000` and `7FF8000000000000`; otherwise padding encodes as zeros and NaNs as the canonical ones.

*Tests:* testkit `Ints`' and `Wide`'s round trips, the NaN lines (`7FC00001` and `7FF0000000000001` decode and encode as the canonical bits, and so do NaNs made in Temper), "again: true", "unchecked padding: ...".

#### L8. Not in version 1

Each an error naming what's wrong: nullable properties; `var` properties, which could be set past L6's checks; type parameters; `String`, `Map`, and other variable-length types; a nested type that isn't a layout of the same library; a layout on an interface or on a class without `@data`; a constructor; another instance property; a layout containing itself, directly or through others, naming the chain once; a `byteSize` beyond `Int`'s range, however large. Each problem is one error: a nested type that isn't a layout, a nested layout with errors of its own, a property type that isn't core's, and a too-large nested layout turn the generated code's uses of them into error nodes, so nothing else is reported about them. Enum fields are left out: Temper has no enums yet, and RFC 50's declaration-order ordinals can't express the sparse codes real formats use.

*Tests:* "L8: nullable, var, String, and other variable-length properties", "L8: type parameters, an interface, a constructor, and other properties", "L8: a layout containing itself, directly or not" (`Layout A contains itself: A.b is B, B.a is A`; `Layout C contains itself: C.cs is C`), "a nested property's type must be a layout".

#### L9. A layout is API (proposed, not built)

Field order, widths, byte order, padding, and `byteSize` are recorded in `temper.keep` ([RFC 677](../677-temper-keep/tom/claude-initial-thoughts.md)), and a change to any of them is reported as breaking, since data written by an older version stops decoding.

*Tests:* once 677 lands, "changing a field's width is reported".

#### L10. Fast paths never change bytes (proposed, not built)

A backend may emit faster code for a layout (a precompiled Python `struct.Struct` [4], one Lua `string.pack` format on 5.3 and later [5], .NET's `BinaryPrimitives`, Rust's `from_be_bytes` on subslices), each measured and producing exactly the generated code's bytes, never by reinterpreting host memory. f32 fields keep RFC 663's rounding and NaN rules, so a fast path over a host routine that doesn't (Lua's `string.pack` casts in C [7]) rounds first. Measuring shows no need yet (*Benchmarks*).

#### L11. Members that keep variable-length fields additive (proposed, not built)

Two more generated members, `public static encodedSize(value: Ihdr): Int`, which is `byteSize` for every version 1 layout, and `public static read(reader: BytesReader): Ihdr throws Bubble`, which decodes at the reader's position and moves it past what it read, leaving it where it was on a failure, as `BytesReader`'s own reads do (RFC 663's B15). `byteSize` is a constant and `decode(bytes, offset)` gives only the value, so a layout with one length-prefixed field fits neither: its size depends on the value, and the caller must learn where decoding stopped. With these two in version 1, a version 2 that takes such fields adds no member to the ones callers already use. `read` is also what code around a layout writes by hand, since a layout nearly always sits in a stream beside other data. The generated `read` names `std/binary`'s `BytesReader` as `@json`'s members name `std/json`'s exports (`fragment.rs`'s `Sub::Std`).

*Tests:* once built, "L11: read moves the reader by byteSize, and leaves it on a failure", "L11: encodedSize is byteSize".

### What the decorators generate

The class macro writes the members as Temper and lowers them as written members, as `@json` does. The header's parameters become plain fields, set by a generated constructor. For `Ihdr`, abridged from what settling gives ("L5: the generated members, with sizes and offsets in place" shows whole ones):

```temper
class Ihdr {
  public width: Int64;
  // ...
  public static byteSize: Int = 13;

  public constructor(width: Int64, /* ... */ interlaceMethod: Int) {
    if (width < 0i64 || width > 4294967295i64) { panic("value ${width} out of range for u32"); }
    this.width = width;
    // ...
  }

  public static encodeTo(value: Ihdr, out: BytesBuilder): Void {
    out.appendU32Be(value.width);
    // ...
    out.appendU8(value.interlaceMethod);
  }

  public static decode(bytes: Bytes, offset: Int): Ihdr throws Bubble {
    if (offset < 0 || offset > bytes.length) {
      panic("index ${offset} out of bounds for length ${bytes.length}");
    }
    if (bytes.length - offset < 13) { Ihdr.truncated(); }
    let width2 = bytes.getU32Be(offset);
    // ...
    let interlaceMethod2 = bytes.getU8(offset + 12);
    new Ihdr(width2, /* ... */ interlaceMethod2)
  }

  public static decodeExact(bytes: Bytes): Ihdr throws Bubble {
    if (bytes.length > 13) { Ihdr.extraBytes(); }
    Ihdr.decode(bytes, 0)
  }

  public encode(): Bytes {
    let out = new BytesBuilder();
    Ihdr.encodeTo(this, out);
    out.toBytes()
  }

  private static truncated(): Void throws Bubble { bubble(); }
  private static extraBytes(): Void throws Bubble { bubble(); }
}
```

The rest: a Boolean is `appendU8(if (b) { 1 } else { 0 })`, and a read that fails through `badBoolean` past 1; padding is `appendU8(0)` (in a loop past one byte), checked padding a read that fails through `badPadding`; a nested layout calls its class's `encodeTo` and `decode`, its offsets in `Inner.byteSize` terms; a `@count` list is a `for ... of` when encoding and a `ListBuilder` filled by a counted loop when decoding; `@count(n)` `Bytes` are `append` and `slice`. An `@f32` property stores `x.roundToFloat32()`, an `@f32` list `xs.map { e => e.roundToFloat32() }`.

Each backend translates this as it translates any class, the panics in its own form. Python's constructor, from the `layouts` golden:

```python
def __init__(self, /, a: int, b: int, c: int, d: int, e: int, f: int, g: int, h: int) -> None:
    if a < 0 or a > 255:
        raise BaseException(f'value {a} out of range for u8')
    self._a = a
    ...
```

Java's is `throw new AssertionError("value " + ... + " out of range for u32")`, C#'s `Environment.FailFast(...)`. Host code calls the members by each backend's names (RFC 663, *What host code writes*): `Ihdr.decode` and `encode()` in JavaScript and Java, `Ihdr.Decode` and `Encode()` in C#, `Ihdr.decode`, `encode_to`, and `byte_size` in Python.

### Real formats

PNG's IHDR (third edition, 11.2.1 [1]): the testkit decodes the 13 data bytes of `docs/images/lang-icons/py.png`'s IHDR chunk, 64 by 78, bit depth 8, color type 6 (RGBA), and encodes them back to the same bytes, equal to a hand-written encoder's (testkit `IHDR 13: 64 x 78, ...`).

Wasm's preamble [2]: `00 61 73 6D` then version `01 00 00 00`, decoded at the start of a longer module, the magic compared with `Bytes`' `==`, and a preamble encoded back (testkit `wasm true false version 1`):

```temper
@layout @le @data class WasmPreamble(
  @count(4) public magic: Bytes,
  @u32 public version: Int64,
) {}

let isWasm(b: Bytes): Boolean {
  b.length >= WasmPreamble.byteSize &&
    (WasmPreamble.decode(b, 0) orelse panic()).magic == wasmMagic
}
```

The magic is checked by hand; constant fields are an open issue.

### With RFC 670

L5's statics are what RFC 670's supporters delegate to, so a codec interface needs nothing new from layouts (proposed):

```temper
meta interface BinaryCodec<T> {
  encodeTo(value: T, out: BytesBuilder): Void;
  decode(bytes: Bytes, offset: Int): T;
}
```

Whether a layout adds the `supports` clause by itself waits on RFC 670.

## Rationale

**D11, a codec.** The bytes must not depend on the host, so host memory layout can't be the encoding; the codec runs on every backend with no backend code for it; value types stay about semantics. A backend can still pick a host `struct` for a layout class that's also a value type, without changing the bytes.

**D12, a small version 1.** Fixed records cover headers and fixed messages, with no length fields, conditions, or versions, where schema languages grow complicated. Variable-length data is easy to write by hand with RFC 663's builder and reader, and every such field is an error today (L8), so a version 2 can add them compatibly.

**D13, widths on constructor parameters.** RFC 663's D3 again: widths matter at the byte boundary only. The parser and decorator machinery take decorators on constructor parameters, so no class-level list is needed.

**D14, construction.** A value that can't encode is a bug; finding it where it's made beats finding it where it's written out, possibly in another library. The cost is a few comparisons per construction. f32 values are rounded where they're stored, so a decoded value equals the one encoded.

**D15, statics.** RFC 670 dispatches on statics, and decoding has no instance to call a method on. `encode()` stays as the obvious call for one value.

**D16, composed names.** One name per idea: byte order is `@be` or `@le` wherever it's written, `@count(n)` sizes both `Bytes` and lists, and padding on the class is trailing padding. One decorator per combination would need 34 names. It's the same `Be`/`Le` choice RFC 663's accessors make, so a layout and its hand-written equivalent read alike. They're imported like any library's names, which keeps them out of every scope that doesn't want them.

**D17, a helper per reason.** One place per kind of failure, so whichever RFC 164 candidate lands changes one line per reason, and a reason can be given a message or an error type later.

**Offsets as literals and `byteSize` terms.** Nothing in the generated members changes after expansion, and a nested layout may be declared after the one that uses it.

**Alternatives not proposed:** C-compatible layout by default (varies by platform; an opt-in for FFI is an open issue); mutable views over bytes (conflicts with `Bytes` being immutable; `BytesBuilder`'s `set` methods cover patching); a schema language in separate files (Kaitai exists, and a decorator keeps the declaration beside the code that uses it).

## Compatibility

New names in `std/binary` only. A layout's generated members become host API like any class's, and its encoding is API (L9).

## Implementation

As the team would split it (RFC 663's *Pull requests*): RFC 663's `Float64` bit members, `panic(message)`, `Bytes`, and `std/binary` first, then this RFC's layouts as one pull request. Layouts need one compiler fix, its own pull request: decorators on constructor parameters were dropped before the class macro, and L2's widths are written there.

### Where things are

- `crates/temper-frontend/src/layouts.rs`: `layout_decoration`, which the `@` macro calls to record `@layout`, `@be`, `@le`, `@data`, and a class's padding; `layout_class`, which the `class` macro calls to check L1 to L4 and L8 and generate L5's members; and `settle_layouts`, which runs after expansion. Messages are `Message::Layout` with a `LayoutProblem` (`library.rs`).
- The members are Temper text with placeholders (`__genN`, from `fragment.rs`, which `@json` shares) for names, copied types and defaults, nested layouts' types, and builtins, which are resolved before the text is parsed, so a user's own `panic` or `Bytes` doesn't change generated code.
- The widths (name, size, value type, range) are one table in `widths.rs`, which the interpreter's `Bytes` also uses.
- `lib/std/binary/binary.temper.md`'s Layouts section exports the 16 names as string constants.

### Sizes after expansion

Offsets are written into the generated code as literals plus `Inner.byteSize` terms, so no fact changes after expansion. `settle_layouts` only checks: it sizes each layout to report one containing itself and one too large, and checks each property's type is core's. One kind of rewrite is left: where a nested type resolves to no layout, a nested layout fails, or a property's type isn't core's, the generated code's uses of it become error nodes, so typing adds nothing beside L8's message (*Effect on other RFCs*, 675).

### Without `@data`

The compiler has no `@data` yet, so a layout requires the `@data` mark and checks RFC 694's shape itself, and there's no C5 validator rule to change: the header's parameters become plain fields set by the generated constructor.

### Benchmarks

`benchmarks/layouts/` holds three libraries: `layout-codec`, a loop of IHDR constructions, encodes, and decodes through the layout; `hand-codec`, the same loop through a hand-written codec over the same `Bytes` API without range checks; and `startup`, which does nothing, to subtract. `crates/temper-driver/tests/bench_layouts.rs` (ignored; `BENCH_BACKENDS`, `BENCH_ROUNDS`) builds them for each backend, runs each whole-process once to warm up, then for each round runs the two codecs alternating which goes first, then `startup`. The generated codec takes about 0 to 8% longer than the hand-written one on every backend measured, Java about equal, which the construction checks and decode's offset check account for. The baseline is Temper code over RFC 663's API, not native host code, so it says the generator adds little, not that layouts match a host's own packing. So L10's fast paths aren't built. A host-native baseline isn't measured: decoding IHDR through the generated code is a runtime call per field, where Python's `struct.unpack` [4] and Lua's `string.pack` [5] take the record as one format, and L10 for a backend waits on that number.

## Testing

- **Settle cases** in `layouts.cases` and `settle-std/layouts.cases`, one per rule and per L8 error.
- **Testkit `layouts`:** every field kind in both byte orders, padding, nested layouts (one declared after its user), `@count` `Bytes` and lists, decode failures, NaN payloads, PNG and Wasm, run on the interpreter and every backend against one log; since every backend must log the same hex and decode the same literal bytes, each encodes what the others decode for these inputs.
- **Not yet:** a cross-backend matrix of layouts as RFC 663's `bytes-matrix` is for core; random bytes decoded on every backend, comparing each one's values and failures; a spread of a layout that puts a property out of range, which must panic on every backend, once RFC 694 lands; and `temper.keep` once RFC 677 lands.

## Documentation

- **`std/binary`'s Layouts section,** which has no prose yet: each name, L2's table, the generated members, and the IHDR and Wasm examples as checked examples ([RFC 689](../689-doc-fragments/README.md)).
- **RFC 663's "Binary formats" how-to** (proposed there): when a layout fits (fixed records) and when to write code with the builder and `BytesReader` (anything variable).
- **`@data`'s docs,** once RFC 694 lands: a layout adds checks and f32 rounding to the constructor.
- **Host docs per backend:** the generated members' host names, that construction may panic, that an `@f32` property holds the rounded value and not the one passed (L6), and what a decode failure is on that backend.

## Effect on other RFCs

- **[663](../663-blobs/README.md):** the base; layouts use its public names, its `roundToFloat32` (B17), and `panic(message)` (B18).
- **[694](../694-object-spread/README.md):** `@data` isn't implemented yet; layouts check its shape themselves (L1). When it lands, its validator rule C5 ("a `@data` class's constructor only stores each parameter in its field") must allow a layout's checks and f32 rounding before the stores; and its native copies (Rust's struct update, C++'s copy then field assignments), which skip the constructor, must be off for layouts or run the layout constructor's checks, so a spread of a layout can't hold a value L6 rejects.
- **[164](../164-exceptions/README.md):** see *Dependencies* below.
- **[665](../665-actors/README.md):** an actor's inbox is a sealed interface of messages; layouts version 1 can't encode one (no strings, variable-length lists, or tagged unions), so actors' codecs need version 2 or hand-written code.
- **[675](../675-single-settle-loop/tom/claude-distilled-spec.md):** its S6 says facts are only added. Layouts add no fact after expansion (sizes are `byteSize` terms, not patched); the one rewrite left, a nested type that's no layout turning its generated uses into error nodes, becomes under 675 a generated member that asks for the nested type's facts and waits (S7).
- **[698](../698-semi-after-block/tom/claude-distilled-spec.md):** under R8, generated layout code drops no non-`Void` result: every dropped call is an append, a builder's `add`, or a failure helper, all `Void`.
- **[671](../671-core-cleanup/README.md):** its open issue that core decorators are matched by name applies here too, and the `std/binary` constants are the stopgap (*Open issues*).
- **[668](../668-value-types/tom/claude-value-types.md):** close "layout structs as a subset?" by pointing here.
- **[670](../670-type-associated-operators/README.md):** `BinaryCodec<T>` as a worked example, over `Bytes` rather than `Blob`.
- **[50](../50-enum-types/README.md):** enums with explicit values would let layouts take enum fields; byte order stays `@be`/`@le` (D16).
- **[677](../677-temper-keep/tom/claude-initial-thoughts.md):** record layouts (L9).

### Dependencies

- **RFC 164.** Decode failures are `throws Bubble`, which both RFC 164 candidates remove. Under **declared errors**, `decode` and `decodeExact` would declare a `std/binary` error root (RFC 663's *Dependencies*), each helper throwing its own (`Truncated`, `ExtraBytes`, `BadBoolean`, `BadPadding`). Under **option 0**, they'd return `Ihdr?`, each helper's call becoming `return null`. Either is a change to the four helpers and two signatures in the generator. The panics (L5's offset, L6) stay panics under both. What each failure would carry is *Failures under RFC 164*, below.
- **RFC 694** for `@data` (above).

### Failures under RFC 164

A layout knows its own structure, so its failures can say where: the generator has each field's name and offset where it writes the helper's call.

| Failure | Declared errors: fields | Option 0 |
|---|---|---|
| `Truncated` | `offset`, `needed` (the layout's `byteSize`), `available` | `null` |
| `ExtraBytes` | `expected` (the layout's `byteSize`), `length` | `null` |
| `BadBoolean` | `field`, `offset` | `null` |
| `BadPadding` | `field`, or none for trailing padding, and `offset` | `null` |

Under option 0 the field and offset are lost with the reason, as RFC 663's are (its *Failures under RFC 164*).

## Open issues

- **The sign-offs** under *Decisions*.
- **Exporting decorator names.** A library can't yet export a name that is only a decorator, so `std/binary` exports the 16 as string constants, which can also be used as strings. And since layouts recognize the names by text, a class with `@layout` works without importing them (the settle cases import nothing). Both go away once decorators are declarations (RFC 671's open issue). Until then the constants are host API: every backend's `std/binary` gets 16 exported strings (`export let u8: String` in tmpl) that mean nothing to host code, take 16 short names, and can't be taken back once a library reads one. The alternative is to export nothing and have the examples drop their import line, which changes no layout; this proposal would take it, and it's a sign-off.
- **What formats need next,** most wanted first:
  - **Constant fields:** magic numbers and versions checked on decode (`@expect(hex"00 61 73 6d")`), which every format has, and the Wasm example checks by hand.
  - **Enum fields** with explicit wire values, so sparse codes fit: either RFC 50 allows explicit values or a layout maps an `@u8` field through a declared table, which the two RFCs should settle together.
  - **Bit fields,** common in network headers.
  - **A tag byte selecting a sealed variant,** the shape of most binary messages, and what RFC 665's inboxes need.
- **Variable-length fields** as a version 2, or left to code (L11 keeps the generated members ready for them).
- **Nested layouts from other libraries,** as a shared `Uuid` or `Timestamp`: L2 keeps them out because another library's encoding can change under its user, which L9's record in `temper.keep` would check.
- **C-compatible alignment** (`@layout(c)` or similar) for FFI.
- **Reading one field without decoding all,** for large records.
- **Shared memory between runtimes,** the issue's IPC goal, after RFC 665.
- **Rust:** reach treats a class as one unit, so unused generated members are written and allowed as dead code.

## Sources

1. [PNG, third edition](https://www.w3.org/TR/png-3/#11IHDR), IHDR (section 11.2.1) and network byte order (section 3).
2. [WebAssembly binary modules](https://webassembly.github.io/spec/core/binary/modules.html#binary-module).
3. [Kaitai Struct](https://kaitai.io/).
4. [Python struct](https://docs.python.org/3/library/struct.html).
5. [Lua 5.3 manual, 6.4.2](https://www.lua.org/manual/5.3/manual.html#6.4.2).
6. [Haxe Bytes](https://api.haxe.org/haxe/io/Bytes.html).
7. [Lua 5.4 lstrlib.c](https://www.lua.org/source/5.4/lstrlib.c.html), `Kfloat`.
