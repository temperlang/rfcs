# Proposal: Binary layouts

Status: Draft. Every decision below is a proposal awaiting the team's sign-off (*Decisions*). Built on the temper repository's `rfc-664-and-663` branch, but for the rules and parts marked *proposed, not built*; in particular the branch's decode failures are still `throws Bubble`, and the declared errors this text specifies (`decode-errors`) wait on RFC 164's `error-custom-kinds` branch reaching `main`. Version 1 is meant to ship with `stream-members` and `constant-fields`, which real formats need first.

Discussion at https://github.com/temperlang/temper/issues/664

## Motivation

Most binary formats start with a fixed record: PNG's 13-byte image header, a Wasm module's magic and version, a network packet's header. Written by hand with RFC 663's builder and reader, each record is two functions, an encoder and a decoder, that must agree field by field, offset by offset, and byte order by byte order, and nothing checks that they do. This proposal lets a library declare the record once, as decorators on a class, and has the compiler write the encoder and decoder, which give and take the same bytes on every backend.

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
let ihdr = Ihdr.decodeExact(chunk) catch (e) { console.log(e.message); panic() };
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
- **Python's `struct`** [4] and **Lua's `string.pack`** [5]: a whole record as one format; the fast paths of `fast-paths`.
- **Haxe's `haxe.io.Bytes`** [6] has fixed little-endian accessors, which is why layouts carry byte order.

## Proposal

### Decisions

RFC 663's decisions are its own, cited as "RFC 663's D3". *Rationale* gives each one's reasons. Nothing here is decided yet; each row's status says what deciding it takes: *open* needs the team's sign-off, *proposed* is uncontested and taken unless someone objects, and *conditional* waits on another RFC.

| | Question | Proposed | Main alternative | Status |
|---|---|---|---|---|
| D1 | What a layout is | decorators generating a codec for a `@data` class | a struct type held by value with host memory layout | open, and the retitling |
| D2 | Scope of version 1 | fixed size; packed; declared order; explicit padding; one byte order per layout, overridable per field; with `stream-members` and `constant-fields` | variable-length fields, C alignment, views | proposed |
| D3 | Field widths | decorators on constructor parameters (`@u8`, `@f32`, ...), values in existing types, as RFC 663's D3 | new numeric types | proposed |
| D4 | Range checks | at construction | at encode | proposed |
| D5 | Generated members | statics, which RFC 670's supporters can wrap, and `encode()` | instance methods only | proposed |
| D6 | Spelling | 16 composable names: `@layout` with one of `@be`/`@le` on the class; widths `@u8 @i8 @u16 @i16 @i32 @u32 @i64 @u64 @f32 @f64`; `@be`/`@le` on a field; `@pad(n)`, `@checkedPad(n)`; `@count(n)`; declared in `std/binary` as bodiless declarations, as RFC 671 declares core's builtins, and imported | one decorator per combination (`@layoutBe`, `@u16Le`, `@trailingPad`, `@bytes(n)`), or `@layout(Endian.Big)`; names matched by their text, as the branch does, which also exports them as string constants | open; follows RFC 663's D5 |
| D7 | Decode failures | declared errors (RFC 164), each saying where | panics; a nullable result | conditional on RFC 164 reaching `main` |
| D8 | The errors' types | one sealed `LayoutError` root and four classes, generated once per library that declares a layout | a root per layout, `IhdrError`, which a nested layout's decode must wrap; or one `LayoutError` in `std/binary`, which needs RFC 164 to let generated code throw another library's errors | open, and conditional on RFC 164's answer on generated code |
| D9 | `@f32` values not exactly binary32 | rounded where they're stored (`roundToFloat32()`), but a finite value that would round to an infinity panics | rounding to infinity; or a panic for any inexact value, the caller rounding first | open |

Also needed, from RFC 694: **no copy of a layout skips its constructor,** and its C5 allows a layout's checks and D9's conversion before the stores (*Effect on other RFCs*, 694). Without it a spread builds a layout value that can't encode, on the backends with native copies.

### Specification

Syntax is a proposal until signed off. Each rule has a number, for reading order, and a name, which stays put when rules are added or reordered: cite rules by name, as `field-layouts`. A rule, or the part of one, marked *proposed, not built* isn't on the branch yet. Each names its tests: settle cases in the compiler's `crates/temper-frontend/tests/settle/layouts.cases` (trees and diagnostics) and `settle-std/layouts.cases` (runs, some ending in panics), quoted by name, and the testkit program `crates/temper-be-testkit/programs/layouts.temper.md`, which every backend runs against one expected log, quoted by its log lines.

#### Where each rule stands

Whether each rule is built, and whether it holds up merging the `rfc-664-and-663` branch:

| Rule | Status | Holds up the merge? |
|---|---|---|
| `layout-shape` to `not-in-v1` (L1 to L8) | built, but `layout-shape`'s declared names (D6) | no |
| `stream-members`, `constant-fields` (L11, L13) | proposed for version 1, not built | no: they add members, so they can follow |
| `decode-errors` (L12) | conditional on RFC 164; the branch throws `Bubble` | no: the branch merges with `Bubble`, and moves to declared errors with the rest of core and std |
| `layout-is-api`, `fast-paths` (L9, L10) | later | no |

#### The contract in one place

Constructing a layout value, and so encoding one, panics on a value its fields can't hold: that's the caller's bug (`checked-construction`). Decoding throws a declared error for bytes that aren't a valid encoding: that's bad input (`decode-errors`). Every value that constructs encodes, and every encoding decodes to an equal value (`decode-constructs`). The other way is lossy by design: unchecked padding comes back as zeros and NaN payloads as the canonical NaN, so bytes that decode don't always encode back to themselves.

#### L1. A layout is a `@data` class with `@layout` and one byte order (`layout-shape`)

`@layout` and exactly one of `@be`/`@le` on a class marked `@data` whose every property is a constructor parameter with a field layout (`field-layouts`), which declares no constructor and no other instance property, as RFC 694's S7 and S8 say. The layout checks this shape itself, since `@data` isn't implemented yet. The encoding is the properties in declaration order, each as its field layout says, with nothing between them but declared padding (`padding`). The names are `std/binary`'s declarations, imported (`let { layout, be, u32 } = import("std/binary")`) or through a namespace (`@binary.layout`), so they have docs and hover (D6; proposed, not built: the branch recognizes them by their text, on a class marked `@layout`, whether imported or not).

The branch's text matching has sharp edges, which D6's declarations remove: a library's own `be` or `count` doesn't change what `@be` or `@count` means on a layout; outside a class marked `@layout`, a field layout is left alone, so `@u8` on a class missing its `@layout` does nothing and says nothing; on a layout's property, a misspelled one (`@u18`) isn't a field layout, so the property is reported as needing one; and the names have no declaration, so an editor shows nothing on hover and can't go to one.

*Tests:* "layout-shape: a layout needs @data", "layout-shape: a layout needs a byte order", "layout-shape: a property without a field layout is an error naming it", "not-in-v1: type parameters, an interface, a constructor, and other properties"; settle-std "the decorators through a namespace".

#### L2. Field layouts (`field-layouts`)

Each property's type decides which it may take:

| Property type | Field layout | Bytes |
|---|---|---|
| `Int` | `@u8`, `@i8`, `@u16`, `@i16`, `@i32` | 1, 1, 2, 2, 4 |
| `Int64` | `@u32`, `@i64`, `@u64` (as bits, RFC 663's `width-in-name`) | 4, 8, 8 |
| `Float64` | `@f32`, `@f64` | 4, 8 |
| `Boolean` | none: one byte, 0 or 1 | 1 |
| another layout of the same library | none: its own encoding | its `byteSize` |
| `Bytes` | `@count(n)`: exactly `n` | `n` |
| `List<T>` | `@count(n)`, and beside it `T`'s field layout if `T` takes one (`@count(3) @u16 public xs: List<Int>`) | `n` times `T`'s |

Each type has one set of widths, so a value has one representation: u32 is on `Int64` only, as `Int` can't hold all of it. A width that doesn't fit the type is an error naming both and what fits; so is a second width, a second `@count`, a property with none, `@count` on anything else, and a width or `@count` written on the class. `n` (of `@count` and `@pad`) is a non-negative `Int` literal. The types are core's, named directly: one through an alias, or a class of the library named like core's, is an error.

*Tests:* "field-layouts: each width fits its type, and nothing else" (`@u32 doesn't fit property a of type Int in layout P; @u32 needs Int64`), "field-layouts: two widths on one property", "field-layouts: @count and @pad need a non-negative constant", "field-layouts: Bytes and List need @count, and List its elements' width", "field-layouts: a property typed through an alias is an error", "field-layouts: a property whose type is named like core's must be core's"; testkit `Ints 22: ...` and `Wide 36: ...`.

#### L3. Byte order (`byte-order`)

The class's `@be` or `@le` sets it for every multi-byte field. `@be` or `@le` on a property overrides it for that property, or for a list's elements; it's an error on a one-byte width or a Boolean (one byte, which has no byte order), on `Bytes` (no byte order), or on a nested layout (which keeps its own byte order), each message saying which, and so is a second one. A layout's byte order is fixed; a format that picks its order at run time declares the layout twice, once in each order, or reads with RFC 663's reader.

*Tests:* "byte-order: one byte order, and none on a nested layout's property or one byte", "byte-order: a field's byte order overrides the layout's"; testkit `Ints` (`@i16 @le`, `@i32 @le`, `@u32 @le` in an `@be` layout), `Wide` (`@f64 @be` and an `@f32 @be` list in an `@le` one), and `Point` (`@le`) inside `Shape` (`@be`).

#### L4. Padding is written (`padding`)

`@pad(n)` before a property puts `n` zero bytes before it, ignored when decoding; `@checkedPad(n)` makes non-zero padding a decode error (`decode-errors`). On the class, either is trailing padding. A property or class takes padding once: a second `@pad` or `@checkedPad` is an error. There's never implicit alignment. A field layout or padding name on a class that isn't a layout is left alone.

*Tests:* "generated-members: the generated members, with sizes and offsets in place" (a class's `@checkedPad(1)`, a property's `@pad(2)` and `@checkedPad(1)`), "field decorators outside a layout are left alone"; testkit `Shape 30: ...`, "checked padding: failed", "checked trailing padding: failed", "unchecked padding: ...".

#### L5. Generated members (`generated-members`)

```temper
public static byteSize: Int;
public static encodeTo(value: Ihdr, out: BytesBuilder): Void;
public static decode(bytes: Bytes, offset: Int): Ihdr throws LayoutError;
public static decodeExact(bytes: Bytes): Ihdr throws LayoutError;
public encode(): Bytes;
```

`byteSize` is a literal, or for a layout with nested layouts a sum with their `byteSize`s. `decode` reads `byteSize` bytes from `offset`. A negative offset is a bug and panics with core's message, `index -1 out of bounds for length 3`. Any other offset may come from the input, as a file's directory of offsets does, so one with fewer than `byteSize` bytes after it throws `LayoutTruncated` (`decode-errors`), at the end and past it alike. A Boolean byte other than 0 or 1 and non-zero checked padding throw too, and so, for `decodeExact`, do bytes left over. A member named like a generated one is an error naming the generated signature. The signatures above are `decode-errors`'; on the branch, `decode` and `decodeExact` are `throws Bubble`.

*Tests:* "generated-members: the generated members, with sizes and offsets in place", "generated-members: a member named like a generated one"; settle-std "generated-members: an offset at or past the end fails as data", "generated-members: a negative offset panics with core's message", "generated-members: nested Point offsets as byteSize, declared after the layout using it"; testkit "point at 2: 1,2", "short: failed", "at the end: failed", "bad Boolean: failed", "exact, extra byte: failed", "prefix of longer: 1027", "no bytes, at the end: 0 decoded".

#### L6. Values that can't encode are rejected at construction (`checked-construction`)

The constructor checks each integer against its width's range, each `@count(n)` value's length, and each `@count(n)` list's elements' ranges, and panics on the first that fails, with a message (RFC 663's `panic-message`): `value 256 out of range for u8`, as RFC 663's appends say, and `P.tag needs length 3, not 2`. `@i32`, `@i64`, `@u64`, and `@f64` need no check. `@f32` properties, and `@f32` lists' elements, are rounded to the nearest f32 as they're stored (`roundToFloat32()`, RFC 663's `float-bits`: ties to even); rounding again changes nothing, so a decoded value equals what was encoded. A finite value that would round to an infinity panics, `value 3.4028235677973366e+38 out of range for f32` with the value as the backend prints it, as an integer past its width does (D9); an infinity is stored as itself. So every layout value encodes, and a bad one panics where it's made.

*Tests:* settle-std "checked-construction: values in range construct; a u8 out of range panics where it's made", "checked-construction: a u16 below 0 panics", "checked-construction: a u32 past its range panics with core's message", "checked-construction: Bytes of the wrong length panics, naming the property", "checked-construction: a @count list of the wrong length panics, naming the property", "checked-construction: a @count list's element out of range panics", "checked-construction: an f32 rounds, keeps an infinity, and panics on a finite value that rounds to one"; testkit `layouts`' last section, which ends in the panic `value 4294967296 out of range for u32` on every backend, and its `Wide` lines (1/3 rounded at construction, so `wide.c == 1.0 / 3.0` is false).

#### L7. Decoding constructs (`decode-constructs`)

`decode` reads every field, then calls the constructor, so a decoded value is one Temper code could have made. Every value that decodes passes `checked-construction` (the widths' ranges are exactly what the bytes can hold, and an f32 read is already binary32). `decode(encode(x))` equals `x` field by field. The other way, `encode(decode(b))` is `b` when `b`'s unchecked padding is zero and its NaNs have RFC 663's canonical bits, `7FC00000` and `7FF8000000000000`; otherwise padding encodes as zeros and NaNs as the canonical ones.

*Tests:* testkit `Ints`' and `Wide`'s round trips, the NaN lines (`7FC00001` and `7FF0000000000001` decode and encode as the canonical bits, and so do NaNs made in Temper), "again: true", "unchecked padding: ...".

#### L8. Not in version 1 (`not-in-v1`)

Each an error naming what's wrong: nullable properties; `var` properties, which could be set past `checked-construction`; type parameters; `String`, `Map`, and other variable-length types; a nested type that isn't a layout of the same library; a layout on an interface or on a class without `@data`; a constructor; another instance property; a layout containing itself, directly or through others, naming the chain once; a `byteSize` that doesn't fit in an `Int`. Each problem is reported once: when a nested type isn't a layout, has errors of its own, isn't core's, or is too large, the generated code that uses it becomes error nodes, so typing reports nothing further. Enum fields are left out: Temper has no enums yet, and RFC 50's declaration-order ordinals can't express the sparse codes real formats use.

Each is out because version 1 is fixed-size records only, and allowing any later breaks nothing. What to do meanwhile:

- **A nullable property:** a `Boolean` flag beside it, and a value that's ignored when the flag is off; or a property the caller maps to `null`.
- **A `var` property:** construct a new value, as a `@data` class's copy does.
- **A type parameter:** one layout per type.
- **`String`, `Map`, and other variable-length data:** RFC 663's `BytesReader` and `BytesBuilder` for that part, beside layouts for the fixed parts; `stream-members`' `read` lets them share one reader.
- **A nested layout of another library:** declare the same layout in this one; or decode the other library's with its own `decode`, between this library's layouts.
- **A layout containing itself:** a count and a loop by hand, which `not-in-v1`'s fixed size can't express.
- **An enum field:** an `Int` field of the width, compared with constants.

*Tests:* "not-in-v1: nullable, var, String, and other variable-length properties", "not-in-v1: type parameters, an interface, a constructor, and other properties", "not-in-v1: a layout containing itself, directly or not" (`Layout A contains itself: A.b is B, B.a is A`; `Layout C contains itself: C.cs is C`), "a nested property's type must be a layout".

#### L9. A layout is API (`layout-is-api`; proposed, not built)

Field order, widths, byte order, padding, and `byteSize` are recorded in `temper.keep` ([RFC 677](../677-temper-keep/tom/claude-initial-thoughts.md)), and a change to any of them is reported as breaking, since data written by an older version stops decoding.

*Tests:* once 677 lands, "changing a field's width is reported".

#### L10. Fast paths never change bytes (`fast-paths`; proposed, not built)

A backend may emit faster code for a layout (a precompiled Python `struct.Struct` [4], one Lua `string.pack` format on 5.3 and later [5], .NET's `BinaryPrimitives`, Rust's `from_be_bytes` on subslices), each measured and producing exactly the generated code's bytes, never by reinterpreting host memory. f32 fields keep RFC 663's rounding and NaN rules, so a fast path over a host routine that doesn't (Lua's `string.pack` casts in C [7]) rounds first. Measuring against the generated code shows no need yet (*Benchmarks*); measuring against host-native packing is still to do.

#### L11. Members that keep variable-length fields additive (`stream-members`; proposed, not built)

Two more generated members, `public static encodedSize(value: Ihdr): Int`, which is `byteSize` for every version 1 layout, and `public static read(reader: BytesReader): Ihdr throws LayoutError`, which decodes at the reader's position and moves it past what it read, leaving it where it was on an error, as `BytesReader`'s own reads do (RFC 663's `std-binary`). `byteSize` is a constant and `decode(bytes, offset)` gives only the value, so a layout with one length-prefixed field fits neither: its size depends on the value, and the caller must learn where decoding stopped. With these two in version 1, a version 2 that takes such fields adds no member to the ones callers already use. `read` is also what code around a layout writes by hand, since a layout nearly always sits in a stream beside other data. The generated `read` checks what's left itself, so it throws the layout's own `LayoutTruncated`, not the reader's `Truncated`.

*Tests:* once built, "stream-members: read moves the reader by byteSize, and leaves it on an error", "stream-members: encodedSize is byteSize".

#### L12. Decode errors say where (`decode-errors`; proposed, not built)

Under RFC 164 a function throws its own library's errors (its `error-types` and `one-type-per-throws`), and a layout's generated members are its library's. So the first layout a library declares generates, once for the library, a root and four classes, exported if any layout is:

```temper
export sealed interface LayoutError extends Error {}
export class LayoutTruncated(public layout: String, public offset: Int, public needed: Int, public available: Int) extends LayoutError {}
export class LayoutExtraBytes(public layout: String, public expected: Int, public length: Int) extends LayoutError {}
export class LayoutBadBoolean(public layout: String, public field: String, public offset: Int) extends LayoutError {}
export class LayoutBadPadding(public layout: String, public field: String?, public offset: Int) extends LayoutError {}
```

- `LayoutTruncated`: `offset` is `decode`'s, `needed` the layout's `byteSize`, `available` the bytes from `offset` on, 0 at or past the end.
- `LayoutExtraBytes`, from `decodeExact`: `expected` is `byteSize`, `length` the bytes'.
- `LayoutBadBoolean` and `LayoutBadPadding`: the property, or none for trailing padding, and the offset of the byte that's wrong.

Each echoes no input: a layout's and a field's name, and positions, are none of it (164's `core-std-errors`). Messages are 164's defaults (`message-and-cause`): `layout bad boolean (layout: Flags, field: on, offset: 3)`. A nested layout, being the same library's, passes its errors on with `try`. A declaration of the library named like the root or a class is an error, as `generated-members` says for members. Two libraries' `LayoutTruncated`s are unrelated types, to Temper and to host code, as any two libraries' errors are (D8).

*Tests:* once built, "decode-errors: each decode error says where, and a nested layout's passes through", "decode-errors: a declaration named like a generated error"; testkit `layouts`' failure lines, logging each message.

#### L13. Constant fields (`constant-fields`; proposed, not built)

`@expect(hex"00 61 73 6d")` on a `Bytes` property, or `@expect(1)` on an integer one, is a constant the encoding always holds: the constructor takes no value for it, `encodeTo` writes it, and `decode` throws `LayoutBadConstant(layout, field, offset)`, a fifth class under `LayoutError`, where the bytes differ. Every format has a magic number or a version, and the Wasm example below checks its own by hand.

*Tests:* once built, "constant-fields: a constant field is written, checked, and not constructed".

### What the decorators generate

The class macro writes the members as Temper and lowers them as written members, as `@json` does. The header's parameters become plain fields, set by a generated constructor. For `Ihdr`, abridged, with `decode-errors`' throws in place of the branch's `throws Bubble` helpers:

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

  public static decode(bytes: Bytes, offset: Int): Ihdr throws LayoutError {
    if (offset < 0) {
      panic("index ${offset} out of bounds for length ${bytes.length}");
    }
    let available = if (offset < bytes.length) { bytes.length - offset } else { 0 };
    if (available < 13) {
      throw new LayoutTruncated("Ihdr", offset, 13, available);
    }
    let width2 = bytes.getU32Be(offset);
    // ...
    let interlaceMethod2 = bytes.getU8(offset + 12);
    new Ihdr(width2, /* ... */ interlaceMethod2)
  }

  public static decodeExact(bytes: Bytes): Ihdr throws LayoutError {
    if (bytes.length > 13) { throw new LayoutExtraBytes("Ihdr", 13, bytes.length); }
    try Ihdr.decode(bytes, 0)
  }

  public encode(): Bytes {
    let out = new BytesBuilder();
    Ihdr.encodeTo(this, out);
    out.toBytes()
  }
}
```

The rest: a Boolean is `appendU8(if (b) { 1 } else { 0 })`, and a read that throws `LayoutBadBoolean` past 1; padding is `appendU8(0)` (in a loop past one byte), checked padding a read that throws `LayoutBadPadding`; a nested layout calls its class's `encodeTo` and `try` its `decode`, its offsets in `Inner.byteSize` terms; a `@count` list is a `for ... of` when encoding and a `ListBuilder` filled by a counted loop when decoding; `@count(n)` `Bytes` are `append` and `slice`. An `@f32` property stores `x.roundToFloat32()`, an `@f32` list `xs.map { e => e.roundToFloat32() }`, each after a check that panics if a finite value rounded to an infinity.

Each backend translates this as it translates any class, the panics in its own form (RFC 663's `panic-message`) and the errors as RFC 164 shows any declared error: an exception class on C#, Java, JavaScript, Lua, and Python, `Expected` on C++, and `Result` on Rust. Python's constructor, from the `layouts` golden:

```python
def __init__(self, /, a: int, b: int, c: int, d: int, e: int, f: int, g: int, h: int) -> None:
    if a < 0 or a > 255:
        raise BaseException(f'value {a} out of range for u8')
    self._a = a
    ...
```

Host code calls the members by each backend's names (RFC 663, *What host code writes*): `Ihdr.decode` and `encode()` in JavaScript and Java, `Ihdr.Decode` and `Encode()` in C#, `Ihdr.decode`, `encode_to`, and `byte_size` in Python. A host that constructs a layout from values it hasn't checked gets the backend's panic on a bad one (*Open issues*).

### Real formats

PNG's IHDR (third edition, 11.2.1 [1]): the testkit decodes the 13 data bytes of `docs/images/lang-icons/py.png`'s IHDR chunk, 64 by 78, bit depth 8, color type 6 (RGBA), and encodes them back to the same bytes, equal to a hand-written encoder's (testkit `IHDR 13: 64 x 78, ...`).

Wasm's preamble [2]: `00 61 73 6D` then version `01 00 00 00`, decoded at the start of a longer module, the magic compared with `Bytes`' `==`, and a preamble encoded back (testkit `wasm true false version 1`):

```temper
@layout @le @data class WasmPreamble(
  @count(4) public magic: Bytes,
  @u32 public version: Int64,
) {}

let isWasm(b: Bytes): Boolean {
  let preamble = WasmPreamble.decode(b, 0) orelse return false;
  preamble.magic == wasmMagic
}
```

With `constant-fields`, `@expect(hex"00 61 73 6d")` on `magic` would make the check the decoder's own.

### With RFC 670

`generated-members`' statics are what RFC 670's supporters delegate to, so a codec interface needs nothing new from layouts (proposed):

```temper
meta interface BinaryCodec<T> {
  encodeTo(value: T, out: BytesBuilder): Void;
  decode(bytes: Bytes, offset: Int): T;
}
```

Whether a layout adds the `supports` clause by itself waits on RFC 670, and so does how `decode`'s `throws LayoutError` appears in the interface.

### Proposed, not built

- **`decode-errors`:** the branch's decode failures are `throws Bubble`, each through a private helper (`truncated`, `extraBytes`, `badBoolean`, `badPadding`), so the change is the generated root and classes, one `throw` per helper, and two signatures, once RFC 164's branch is on `main`.
- **D6's declarations:** `std/binary` declaring the 16 names as bodiless declarations, which needs a library to be able to export a name that's only a decorator, and the text matching and string constants going.
- **`layout-is-api`, `fast-paths`, `stream-members`, and `constant-fields`.**
- **Enum fields** with explicit wire values, settled with RFC 50: either it allows explicit values, or a layout maps an `@u8` field through a declared table.

## Rationale

**D1, a codec.** The bytes must not depend on the host, so host memory layout can't be the encoding; the codec runs on every backend with no backend code for it; value types stay about semantics. A backend can still pick a host `struct` for a layout class that's also a value type, without changing the bytes.

**D2, a small version 1.** Fixed records cover headers and fixed messages, with no length fields, conditions, or versions, where schema languages grow complicated. Variable-length data is easy to write by hand with RFC 663's builder and reader, and every such field is an error today (`not-in-v1`), so a version 2 can add them compatibly, `stream-members` keeping the generated members ready. `constant-fields` is in version 1 because nearly every format starts with one.

**D3, widths on constructor parameters.** RFC 663's D3 again: widths matter at the byte boundary only. The parser and decorator machinery take decorators on constructor parameters, so no class-level list is needed.

**D4, construction.** A value that can't encode is a bug; finding it where it's made beats finding it where it's written out, possibly in another library. The cost is a few comparisons per construction.

**D5, statics.** RFC 670 dispatches on statics, and decoding has no instance to call a method on. `encode()` stays as the obvious call for one value.

**D6, composed names, declared.** One name per idea: byte order is `@be` or `@le` wherever it's written, `@count(n)` sizes both `Bytes` and lists, and padding on the class is trailing padding. One decorator per combination would need 34 names. It's the same `Be`/`Le` choice RFC 663's accessors make, so a layout and its hand-written equivalent read alike. RFC 671 makes what core declares all it enables, with bodiless declarations for builtins so each has docs and hover; matching 16 short names by their text breaks that rule and leaves `@be` or `@count` with no hover, and exporting them as string constants gives every backend's `std/binary` 16 host-facing strings that mean nothing to host code. Declared in `std/binary` rather than core, they're in scope only where imported, so a library's own `count` or `pad` never meets them.

**D7 and D8, declared errors from one generated root.** A caller decoding a 40 KB file needs to learn which record, which field, and where, and a layout knows all three where it writes each check. Under RFC 164 the errors must be the layout's library's own; one root per library lets a layout nest another and pass its errors on with `try`, where a root per layout would need a handler per nested decode. It costs five generated names per library, which its own declarations can't take, and gives each library's host code its own unrelated `LayoutTruncated`. One `LayoutError` in `std/binary` that every library's generated code throws would avoid both, and is the better design, but RFC 164 allows it only with an exception for generated code, which belongs to 164 to decide.

**D9, rounding, but not to infinity.** A computed float is rarely exactly binary32, so a panicking constructor would make nearly every caller round first; rounding where it's stored keeps that one call in the generated code, and a decoded value equals the one encoded. But a finite value past binary32's range is out of range as an integer past its width is, so it panics as that does, rather than becoming an infinity no caller asked for. The cost is that the stored value isn't always the one passed (`wide.c == 1.0 / 3.0` is false), which the host docs say, and that RFC 694's C5 must allow the conversion.

**Offsets as literals and `byteSize` terms.** Nothing in the generated members changes after expansion, and a nested layout may be declared after the one that uses it.

**Offsets past the end throw.** Formats such as TIFF, ZIP, and ELF read offsets out of the file, so an offset past the end is bad input, not a bug. A negative one still panics: formats store offsets unsigned, so a negative offset means the parser read a field as the wrong width or sign, which is its own bug.

**Alternatives not proposed:** C-compatible layout by default (varies by platform; an opt-in for FFI is an open issue); mutable views over bytes (conflicts with `Bytes` being immutable; `BytesBuilder`'s `set` methods cover patching); a schema language in separate files (Kaitai exists, and a decorator keeps the declaration beside the code that uses it).

## Compatibility

New names: the 16 decorator declarations in `std/binary` (D6), and, in each library that declares a layout, the generated `LayoutError` and its classes (`decode-errors`), which a declaration of that library named like one of them now conflicts with. A layout's generated members become host API like any class's, and its encoding is API (`layout-is-api`).

## Implementation

Built on the `rfc-664-and-663` branch, but for what *Proposed, not built* lists. Layouts need one compiler fix: decorators on constructor parameters were dropped before the class macro, and `field-layouts`' widths are written there.

### Sizes after expansion

Offsets are written into the generated code as literals plus `Inner.byteSize` terms, so no fact changes after expansion. After expansion, each layout is only checked: sized, to report one containing itself and one too large, and its properties' types checked to be core's. One kind of rewrite is left: where a nested type resolves to no layout, a nested layout fails, or a property's type isn't core's, the generated code's uses of it become error nodes, so typing adds nothing beside `not-in-v1`'s message (*Effect on other RFCs*, 675).

### Without `@data`

The compiler has no `@data` yet, so a layout requires the `@data` mark and checks RFC 694's shape itself, and there's no C5 validator rule to change: the header's parameters become plain fields set by the generated constructor.

### Benchmarks

A loop of IHDR constructions, encodes, and decodes through the layout, against the same loop through a hand-written codec over the same `Bytes` API without range checks (*Appendix: where things are*). The generated codec takes about 0 to 8% longer than the hand-written one on every backend measured, Java about equal, which the construction checks and decode's offset check account for. The baseline is Temper code over RFC 663's API, not native host code, so it says the generator adds little, not that layouts match a host's own packing. A host-native baseline isn't measured: decoding IHDR through the generated code is a runtime call per field, where Python's `struct.unpack` [4] and Lua's `string.pack` [5] take the record as one format, and `fast-paths` for a backend waits on that number.

## Testing

- **Settle cases** in `layouts.cases` and `settle-std/layouts.cases`, one per rule and per `not-in-v1` error.
- **Testkit `layouts`:** every field kind in both byte orders, padding, nested layouts (one declared after its user), `@count` `Bytes` and lists, decode failures, NaN payloads, PNG and Wasm, run on the interpreter and every backend against one log; since every backend must log the same hex and decode the same literal bytes, each encodes what the others decode for these inputs.
- **Not yet:** a cross-backend matrix of layouts as RFC 663's `bytes-matrix` is for core; random bytes decoded on every backend, comparing each one's values and errors; a spread of a layout that puts a property out of range, which must panic on every backend, once RFC 694 lands; and `temper.keep` once RFC 677 lands.

## Documentation

- **`std/binary`'s Layouts section** and the std module's page: the names, each with its own doc (D6), `field-layouts`' table, padding, the generated members, the errors, what construction and decoding reject, and the IHDR and Wasm examples as checked examples ([RFC 689](../689-doc-fragments/README.md)).
- **RFC 663's "Binary formats" how-to** (proposed there): when a layout fits (fixed records) and when to write code with the builder and `BytesReader` (anything variable).
- **`@data`'s docs,** once RFC 694 lands: a layout adds checks and f32 rounding to the constructor.
- **Host docs per backend:** the generated members' and errors' host names, that construction may panic, that an `@f32` property holds the rounded value and not the one passed (`checked-construction`), that an `@u32` property is an `Int64` and so a `bigint` on JavaScript, and how a `LayoutError` reaches host code.

## Effect on other RFCs

- **[663](../663-blobs/README.md):** the base; layouts use its names (`width-in-name`), its `roundToFloat32` (`float-bits`), and `panic(message)` (`panic-message`).
- **[164](../164-exceptions/README.md):** `decode-errors` follows its rules, and is why the errors are generated in the layout's library (D8). The question for it: whether code the compiler generates, as a layout's, may throw errors of the library that generates it, `std/binary`'s, so that one `LayoutError` serves every library. Its open issue "Early users" can go once this text is the one reviewed.
- **[671](../671-core-cleanup/README.md):** D6 follows its "what core declares is all it enables", for std's names; it needs a library to be able to export a name that's only a decorator, which 671's bodiless declarations do for core.
- **[694](../694-object-spread/README.md):** `@data` isn't implemented yet; layouts check its shape themselves (`layout-shape`). When it lands, its validator rule C5 ("a `@data` class's constructor only stores each parameter in its field") must allow a layout's checks and D9's conversion before the stores; and its native copies (Rust's struct update, C++'s copy then field assignments), which skip the constructor, must be off for layouts or run the layout constructor's checks, so a spread of a layout can't hold a value `checked-construction` rejects.
- **[665](../665-actors/README.md):** an actor's inbox is a sealed interface of messages; layouts version 1 can't encode one (no strings, variable-length lists, or tagged unions), so a tag byte selecting a sealed variant is version 2's headline, and actors' codecs need it or hand-written code.
- **[675](../675-single-settle-loop/tom/claude-distilled-spec.md):** its S6 says facts are only added. Layouts add no fact after expansion (sizes are `byteSize` terms, not patched); the one rewrite left, a nested type that's no layout turning its generated uses into error nodes, becomes under 675 a generated member that asks for the nested type's facts and waits (S7).
- **[698](../698-semi-after-block/tom/claude-distilled-spec.md):** under R8, generated layout code drops no non-`Void` result: every dropped call is an append or a builder's `add`, both `Void`.
- **[668](../668-value-types/tom/claude-value-types.md):** close "layout structs as a subset?" by pointing here.
- **[670](../670-type-associated-operators/README.md):** `BinaryCodec<T>` as a worked example, over `Bytes` rather than `Blob`; the codec family's one name is RFC 663's D1 sign-off.
- **[50](../50-enum-types/README.md):** enum fields need explicit wire values, settled with it; byte order stays `@be`/`@le` (D6).
- **[677](../677-temper-keep/tom/claude-initial-thoughts.md):** record layouts (`layout-is-api`).

## Open issues

- **The sign-offs** under *Decisions*, and RFC 164's answer on generated code's errors (D8).
- **Construction panics reach host callers.** A host that builds a layout from values it hasn't checked, as a C# caller passing a user's width, gets the backend's panic, which on C# today ends the process (RFC 663's `panic-message`). A generated factory that throws a declared error for an out-of-range value would give such callers a safe path; whether it's worth five more generated names per layout is open.
- **`@u32` on JavaScript** is a `bigint`, as RFC 663's D3 makes every u32, so a layout of u32 fields reads at `bigint` speed and gives JavaScript hosts `bigint`s; RFC 663's `Int` helpers don't reach a layout's fields.
- **Version 2, most wanted first:**
  - **A tag byte selecting a sealed variant,** the shape of most binary messages, and what RFC 665's inboxes need.
  - **Enum fields** with explicit wire values (*Proposed, not built*).
  - **Bit fields,** common in network headers.
  - **Variable-length fields,** or left to code (`stream-members` keeps the generated members ready for them).
  - **A byte order chosen at run time,** as TIFF's and ELF's, without declaring the layout twice (`byte-order`).
- **Nested layouts from other libraries,** as a shared `Uuid` or `Timestamp`: `field-layouts` keeps them out because another library's encoding can change under its user, which `layout-is-api`'s record in `temper.keep` would check, and because its errors are another library's (`decode-errors`).
- **C-compatible alignment** (`@layout(c)` or similar) for FFI.
- **Reading one field without decoding all,** for large records.
- **Shared memory between runtimes,** the issue's IPC goal, after RFC 665.
- **Rust:** reach treats a class as one unit, so unused generated members are written and allowed as dead code.

## Appendix: where things are

- `crates/temper-frontend/src/layouts.rs`: `layout_decoration`, which the `@` macro calls to record `@layout`, `@be`, `@le`, `@data`, and a class's padding; `layout_class`, which the `class` macro calls to check `layout-shape` to `padding` and `not-in-v1` and generate `generated-members`; and `settle_layouts`, which runs after expansion. Messages are `Message::Layout` with a `LayoutProblem` (`library.rs`).
- The members are Temper text with placeholders (`__genN`, from `fragment.rs`, which `@json` shares) for names, copied types and defaults, nested layouts' types, and builtins, which are resolved before the text is parsed, so a user's own `panic` or `Bytes` doesn't change generated code.
- The widths (name, size, value type, range) are one table in `widths.rs`, which the interpreter's `Bytes` also uses.
- `lib/std/binary/binary.temper.md`'s Layouts section exports the 16 names as string constants on the branch (*Proposed, not built*).
- Benchmarks: `benchmarks/layouts/` holds three libraries: `layout-codec`, `hand-codec`, and `startup`, which does nothing, to subtract. `crates/temper-driver/tests/bench_layouts.rs` (ignored; `BENCH_BACKENDS`, `BENCH_ROUNDS`) builds them for each backend, runs each whole-process once to warm up, then for each round runs the two codecs alternating which goes first, then `startup`.

## Sources

1. [PNG, third edition](https://www.w3.org/TR/png-3/#11IHDR), IHDR (section 11.2.1) and network byte order (section 3).
2. [WebAssembly binary modules](https://webassembly.github.io/spec/core/binary/modules.html#binary-module).
3. [Kaitai Struct](https://kaitai.io/).
4. [Python struct](https://docs.python.org/3/library/struct.html).
5. [Lua 5.3 manual, 6.4.2](https://www.lua.org/manual/5.3/manual.html#6.4.2).
6. [Haxe Bytes](https://api.haxe.org/haxe/io/Bytes.html).
7. [Lua 5.4 lstrlib.c](https://www.lua.org/source/5.4/lstrlib.c.html), `Kfloat`.
