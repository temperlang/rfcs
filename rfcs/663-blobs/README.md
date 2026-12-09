# Proposal: Binary data

Author(s): Tom P., drafted with Claude Code (Claude Opus 5.5)

Last updated: 2026-12-07

Status: Draft

Discussion at https://github.com/temperlang/temper/issues/663

## Abstract

A Temper library can't read or write bytes today. This proposal adds,
and the temper-663 checkout implements:

- **`Bytes`**, one immutable byte sequence in core, held as each host's
  own bytes type (`byte[]`, `Uint8Array`, `bytes`, a Lua string, ...);
- **`BytesBuilder`**, its builder, as `StringBuilder` is `String`'s;
- **typed reads and writes at `Int` offsets**, the width (u8 to u64,
  f32, f64) and byte order in the member's name, the value in an
  existing numeric type, so Temper gains no new numeric types;
- **UTF-8** between `String` and `Bytes`, strict and lossy, with the
  same output on every backend;
- **`hex"..."` literals**, checked at compile time;
- **`std/binary`**: a reader that treats short or bad input as data,
  hex, base64, LEB128 and zigzag varints, and unsigned `Int64` helpers.

The goal, refined from the issue: **a Temper library produces and
consumes binary data that is identical, byte for byte, on every backend,
and host code passes and receives its own native bytes type.** Binary
layouts declared once ([RFC 664](../664-structs/README.md)) build on it.

What's verified and what's still proposal are kept apart: the
*Specification* states each rule as built, naming its tests and the
backends they ran on; *Proposed, not built* lists the rest.

## Background

### Who needs bytes

- **Binary formats** in SDKs, the issue's first use: file formats,
  network protocols, wire encodings (CBOR, MessagePack, protobuf).
- **Hashing and checksums:** CRC32, SHA-256, HMAC. All take bytes.
- **Networking:** `std/net` request and response bodies that aren't
  text.
- **Randomness:** [RFC 691](../691-random/tom/claude-initial-thoughts.md)'s
  secure source draws bytes, for tokens and keys.
- **Text at the edge:** UTF-8 is what files and sockets carry; strings
  are held as UTF-8, UTF-16, or code points depending on the host.
- **Messages between runtimes:**
  [RFC 665](../665-actors/README.md)'s actors encode messages to bytes.

Other RFCs already assume a bytes type: [RFC
670](../670-type-associated-operators/README.md)'s `ByteUnpacking` takes
a `Blob` or `BlobSlice`; [RFC 665](../665-actors/README.md) needs
"encoders to bytes"; [RFC 668](../668-value-types/tom/claude-value-types.md)
leaves explicit byte layout to RFC 664; [RFC
691](../691-random/tom/claude-initial-thoughts.md) draws bytes.

### What earlier notes said, and one correction

The team's earlier notes ([tom/claude-history.md](tom/claude-history.md))
answered "do we have a bytes type?" with no: read input buffers and write
output buffers left to right, with cursors, because random access into
strings is O(n) on some hosts. That holds for strings and not for bytes:
every host reads the byte at an offset in constant time, so `Bytes`
takes plain `Int` offsets. `std/binary`'s reader gives left-to-right
reading on top. Streams that arrive over time belong with I/O.

### How hosts hold bytes

| Host | Native bytes | Mutable? | Content equality |
|---|---|---|---|
| C++ | `std::vector<uint8_t>` | yes, unless `const` | `==` on vectors |
| C# | `byte[]` | yes | `MemoryExtensions.SequenceEqual` [5] |
| Java | `byte[]` (bytes are signed) | yes | `Arrays.equals(byte[], byte[])` [4] |
| JavaScript | `Uint8Array`; Node's `Buffer` is a subclass [2] | yes | none built in |
| Lua | strings, which are byte strings | no | `==` |
| Python | `bytes`; `bytearray` and `memoryview` | `bytes` isn't | `==` |
| Rust | `&[u8]`, `Vec<u8>`, `Arc<[u8]>` | by ownership | `==` |

What differs, and what the implementation had to handle:

- **Mutability.** Java's `byte[]`, C#'s `byte[]`, and JavaScript's
  `Uint8Array` can be changed by whoever holds them.
- **Integers.** JavaScript has no 64-bit integers outside `bigint`; Lua
  5.1 numbers are doubles only [11]; Java has no unsigned types.
- **Floats at the edges.** Converting an out-of-range `double` to
  `float` is undefined in C++ [8]; Lua 5.4's `string.pack` does exactly
  that conversion, a plain C cast [10]; Java's narrowing and C#'s
  explicit conversion round to nearest and overflow to infinity [3,
  18]; ECMAScript lets the engine choose a NaN's bits when writing one
  [6].
- **UTF-8 replacement.** Hosts disagree on what a lone surrogate encodes
  to and how many U+FFFD a bad sequence decodes to (*Evidence from
  hosts*, below).

### Prior art

- **Haxe's `haxe.io.Bytes` and `BytesBuffer`** [12]: one bytes type
  across nearly Temper's set of targets, with fixed little-endian
  accessors. This proposal takes its shape and adds byte order.
- **Host accessors** typed reads translate to: JavaScript's `DataView`,
  .NET's `BinaryPrimitives`, Python's `struct` and `int.from_bytes`,
  Rust's `from_le_bytes`/`from_be_bytes` [5, 6, 1, 9].
- **Kaitai Struct** [12]: declarative binary formats compiled to most of
  Temper's targets. The closest model for RFC 664.
- **Unicode's maximal subparts** and the WHATWG Encoding Standard [7,
  13]: how to decode bad UTF-8 the same way everywhere.

## Decisions

| | Question | As built | Main alternative |
|---|---|---|---|
| D1 | Name | `Bytes`, `BytesBuilder` | `Blob`, as RFC 670 writes; in JavaScript, `Blob` is a different, asynchronous Web API type |
| D2 | Where | core, connected like `String` | all of it in std |
| D3 | Fixed-width numbers | widths on the accessors; values in `Int`, `Int64`, `Float64` | new types `UInt8` ... `UInt64`, `Float32` |
| D4 | A slice type | none: `slice` returns `Bytes`, clamped as `List.slice` | `BytesSlice`, as RFC 670's `BlobSlice` |
| D5 | Byte order | paired names, `getU16Be`/`getU16Le` | an `Endian` enum (RFC 50), once enums exist |
| D6 | Failures | misuse panics; bad input bubbles (`throws Bubble`) | declared errors, once RFC 164 lands |
| D7 | Mutable host arrays | copy at exported boundaries (B14) | trust host code |
| D8 | Equality | `==` compares contents; not a `MapKey` | identity |
| D9 | UTF-8 | strict and lossy; lone surrogates as U+FFFD; output identical everywhere | each host's own behavior |
| D10 | Literals | `hex"de ad"`, a builtin tag, checked at compile time | `Bytes.fromHex` at run time only |

**Decisions whose reasoning changed while building:**

- **D5.** The draft recommended an `Endian` enum, with paired names as
  the fallback if RFC 50 wasn't ready. The compiler has no enums (its
  builtins have no `enum` macro), so paired names are what's built. They
  turned out to read well: every call names its order, there's no
  argument to get wrong, and each name maps to one host call with no
  branch on the order. Moving to an enum later would change every call;
  keeping paired names is now the recommendation.
- **D4.** The draft had `slice` panic out of range. As built it clamps
  both ends to `0` through `length`, as `List.slice` and `String.slice`
  do; an end before the begin gives empty bytes. One rule for every
  `slice` in core beat a stricter one for bytes alone.
- **D6.** RFC 164 isn't in this checkout, so data failures are `throws
  Bubble`. `String.fromUtf8` and `std/binary`'s readers and decoders
  bubble; nothing carries a reason yet.
- **D10.** The draft allowed line breaks between pairs. Tagged strings
  hand a tag their raw, undecoded text, one line in a `"..."` string, so
  the rule as built is pairs and spaces only.

## Specification

Each rule names its tests: settle cases in
`crates/temper-frontend/tests/settle/bytes.cases` (quoted by name), the
testkit programs `crates/temper-be-testkit/programs/bytes.temper.md` and
`binary-std.temper.md`, which every backend's functional test translates
and, where its toolchain is installed, runs against one expected log.
Where each ran is under *Implementation notes*.

### The types

- **B1. `Bytes`** is an immutable sequence of bytes, each an `Int` from
  0 to 255, declared in `lib/core/bytes.temper.md` as `@connected @imu
  @mayDowncastTo(false)`, extending `Equatable<Bytes>`, with a private
  constructor. Members: `length`, `get(index)` (also `b[index]`),
  `slice(begin, end)`, the static `Bytes.concat(parts: Listed<Bytes>)`,
  `==`, and B3's reads. `slice` clamps (D4). Bytes are made by a
  builder, a literal (B8), a conversion (B7), or a host. *Tests:* settle
  "Bytes has no public constructor", "length, get, slice, concat, and ==
  by content"; `bytes`' first two lines.

- **B2. `BytesBuilder`** appends and overwrites: `length`,
  `append(bytes)`, `appendUtf8(text)`, `toBytes()`, and B3's appends and
  sets. `toBytes()` is a snapshot: later changes don't reach it, and the
  builder stays usable. There's no `clear`. *Tests:* settle "builder
  snapshots, and stays usable"; `bytes` "Builder snapshots, and
  backfilling a length".

### Typed access

- **B3. Width and order are in the name; the value is an existing
  type.**

  | Width | On `Bytes` | Value | On `BytesBuilder` |
  |---|---|---|---|
  | u8 | `getU8(offset)` | `Int`, 0 to 255 | `appendU8(v)`, `setU8(offset, v)` |
  | i8 | `getI8` | `Int`, -128 to 127 | `appendI8`, `setI8` |
  | u16 | `getU16Be`, `getU16Le` | `Int`, 0 to 65535 | `appendU16Be`, `setU16Be`, ... |
  | i16 | `getI16Be`, `getI16Le` | `Int` | `appendI16Be`, ... |
  | i32 | `getI32Be`, `getI32Le` | `Int`, all of it | `appendI32Be`, ... |
  | u32 | `getU32Be`, `getU32Le` | `Int64`, 0 to 2^32 - 1 | `appendU32Be`, ... |
  | i64 | `getI64Be`, `getI64Le` | `Int64` | `appendI64Be`, ... |
  | u64 | `getU64BitsBe`, `getU64BitsLe` | `Int64`, the same 64 bits | `appendU64BitsBe`, ... |
  | f32 | `getF32Be`, `getF32Le` | `Float64`, exactly | `appendF32Be`, ... (B5) |
  | f64 | `getF64Be`, `getF64Le` | `Float64` | `appendF64Be`, ... |

  u64 values of 2^63 and above read as negative `Int64`s with the same
  bits; `std/binary` compares, divides, and prints them as unsigned
  (B15). *Tests:* `bytes` "Every width, both byte orders, at their
  bounds" (0, 255, -128, 127, 65535, `Int` min and max, 2^32 - 1,
  `Int64` min and max, all ones as -1) and "Reads give the same values
  back".

- **B4. Byte order is always written,** in the name: `Be` or `Le` on
  every multi-byte member, none on one-byte ones. There's no default and
  no native order. *Tests:* settle "a multi-byte read names its byte
  order" (`appendU16` without a suffix fails); `bytes`' mirrored lines
  (`12343412`, `ffffffff04030201`).

- **B5. The same bits on every backend.**
  - **Out of range is a bug, and panics** with core's message: a read
    or set whose span isn't within `length` says `index N out of bounds
    for length M`, `N` the offset where it starts if that's past the
    end, else `M`; a value outside its width's range says `value 300
    out of range for u8`.
  - **f32 writes round to nearest, ties to even,** and values past
    binary32's range become infinities of the same sign. No runtime
    hands an out-of-range value to a conversion that's undefined there:
    C++ computes the bits from the double's bits.
  - **NaN writes as `7FC00000` (f32) and `7FF8000000000000` (f64),**
    so NaN payloads don't round-trip; every other value does.
  - **-0.0 keeps its sign; reads are exact.**

  *Tests:* settle "a read past the end panics with core's message", "a
  value outside its width panics"; `bytes` "f32 writes round to nearest,
  ties to even, and overflow to infinity" (1/3, 1 + 2^-24 and 1 + 3 *
  2^-24, the largest finite value plus a quarter and a half of its last
  place, -0.0, the infinities, NaN) and the f64 lines.

### Text

- **B6. Valid UTF-8 is Unicode's Table 3-7** [13] (RFC 3629's [14]):
  no overlong forms, no encoded surrogates, nothing above U+10FFFF.

- **B7. Converting:** `text.toUtf8(): Bytes`, `String.fromUtf8(bytes):
  String throws Bubble` (strict), and `String.fromUtf8Lossy(bytes)`.
  - `toUtf8` writes a lone surrogate as U+FFFD (`EF BF BD`). Only hosts
    whose strings are UTF-16 units or code points (JavaScript, Java, C#,
    Python) can hold one; there the runtime or `TextEncoder` replaces
    it. On UTF-8 hosts (Lua, C++, Rust, the interpreter) a Temper
    string can't hold one: the frontend's strings are Rust strings, and
    `fromCodePoint` rejects D800 to DFFF, so `toUtf8` is the string's
    own bytes.
  - `fromUtf8` bubbles on anything B6 rejects.
  - `fromUtf8Lossy` writes one U+FFFD per maximal subpart, Unicode's
    best practice [13].
  - No byte order mark is added or removed.

  *Tests:* settle "strict UTF-8 fails as data, lossy replaces"; `bytes`'
  UTF-8 lines: 1- to 4-byte forms round-trip; `C0 AF`, `ED A0 80`, `F4
  90 80 80`, and `E2 82` fail strictly and decode lossily to two, three,
  four, and one U+FFFD (the counts Tables 3-8 to 3-11 [13] give for
  those forms); Table 3-11's `E1 80 E2 F0 91 92 F1 BF 41` decodes to four
  U+FFFD and then `A`.

### Literals

- **B8. `hex"..."` is a constant `Bytes`:** pairs of hexadecimal digits,
  either case, with spaces between pairs, as a builtin tag. Settling
  rewrites it into a block that builds the bytes (`new BytesBuilder()`,
  an `appendU8` per byte, `toBytes()`), so no backend needed anything
  new. A digit without its pair, a space inside a pair, any other
  character, or an interpolation is a compile error at that character.
  A library's own `hex` shadows the tag, as any builtin's name. *Tests:*
  settle "hex literals: digits of either case, spaces between pairs",
  "hex literal error: an odd count of digits", "... a space splitting a
  pair", "... a character that's no hex digit", "... interpolation";
  `bytes` "A hex literal equals the bytes built".

### Equality and the type system

- **B9. Equality is by content.** `a == b` reaches every backend as
  core's `Bytes.eq`, connected to the host's comparison (`Arrays.equals`,
  `SequenceEqual`, a loop in JavaScript, vector `==` in C++). `Bytes`
  isn't a `MapKey`. *Tests:* settle "Bytes isn't a map key"; `bytes`'
  second line (equal from different builders, a concatenation, not a
  prefix).

- **B10. Connected, and not downcast.** `x is Bytes` from `AnyValue` is
  an error, as for `String` (a Lua string can't be told from one).
  Typing let a type marked `@mayDowncastTo(false)` through silently when
  it couldn't place it from `AnyValue`; `typing/rtti.rs` reports it now.
  *Tests:* settle "x is Bytes from AnyValue is an error"; core's
  capability matrix has both rows.

- **B11. Deeply immutable.** `Bytes` is `@imu`; `BytesBuilder` isn't.
  Top-level safety (RFC 666) isn't in this checkout, so nothing checks
  it yet.

### Failures

- **B12. Bugs panic; bad input bubbles.** Core's accessors panic on
  misuse (B5). Input from outside (invalid UTF-8, a truncated read, a
  bad digit, a varint too long) bubbles. *Tests:* the panics in B5;
  `binary-std`'s failing reads and decoders.

### Hosts

- **B13. Host types,** as built:

  | Backend | `Bytes` | `BytesBuilder` | Typed access |
  |---|---|---|---|
  | C++ | `std::shared_ptr<std::vector<uint8_t> const>` | `std::shared_ptr<std::vector<uint8_t>>` | shifts (`bytes.hpp`) |
  | C# | `byte[]` | `TemperLang.Core.BytesBuilder` | `BinaryPrimitives` |
  | Java | `byte[]` | `temper.core.Core.BytesBuilder` | shifts |
  | JavaScript | `Uint8Array` | the runtime's `BytesBuilder`, a growable `Uint8Array` with a `DataView` | byte arithmetic for integers, `DataView` for floats |
  | Lua | a Lua string | a table of byte values | arithmetic, on every Lua version |
  | Python | `bytes` | `bytearray` | `int.from_bytes`, precompiled `struct.Struct`s |
  | Rust | `Arc<[u8]>` | `Arc<RwLock<Vec<u8>>>`, as `StringBuilder` is held | `from_le_bytes`, `from_be_bytes` |
  | Interpreter | `Rc<[u8]>` | `Rc<RefCell<Vec<u8>>>` | `from_be_bytes` |

  C#'s `ReadOnlyMemory<byte>`, which the draft proposed, isn't used:
  `byte[]` is what the rest of the C# runtime passes, and it converts
  implicitly where host code wants a `ReadOnlyMemory<byte>` [5].

- **B14. Copies at the boundary.** Where host code passes a `Bytes` to
  an exported function, or takes one from it, it gets a copy, on the
  backends whose bytes type host code can change. The shared lowering
  `temper_tmpl::boundary::copy_bytes` does it, before naming, for the
  backends that call it (JavaScript, Java, C#, Python, C++):
  - An exported top-level function with a `Bytes` or `Bytes?` parameter
    or result becomes a wrapper under its name, which copies such
    arguments in, calls the body, now a function of its own that isn't
    exported (`keepInner`), and copies such a result out. Calls in the
    function's own module go to the body and never copy; calls from the
    library's other modules go to the wrapper, which is what they can
    import, and copy.
  - Public members of exported classes and interfaces (methods,
    getters, setters, constructors, static functions), and generic
    exported functions, copy in their own bodies: each such parameter
    first thing, and each value returned. Calls of them from within the
    library copy too.
  - The copies are core's `bytesFromHost` and `bytesToHost`, which the
    lowering declares, as the coroutine lowering declares its helpers,
    and each backend connects: Java `x.clone()`, C# `(byte[])x.Clone()`
    (`BytesSupport.Copy`), JavaScript `new Uint8Array(x)` (a plain
    array even from a Node `Buffer`), Python `bytes(x)` in (taking a
    `bytearray` or `memoryview`) and nothing out (`bytes` can't change),
    C++ a new vector in and nothing out (a `const` vector can't be
    changed through the pointer it gets). Lua, Rust, and the
    interpreter hold immutable bytes and don't call it.
  - Not covered: a public field (a property declared in a class's
    header, `class Packet(public payload: Bytes)`) is read by host code
    through the backend's own getter, which returns the library's array
    uncopied; `Bytes` inside other values (`List<Bytes>`, a field of a
    returned object) aren't copied; nor is a `Bytes` the library passes
    to host code's implementation of an interface.

  *Tests:* the shared program `bytes-host`, whose exported `keep`,
  `keepMaybe`, `held`, `heldIf`, and class `Box` keep and give back
  bytes, with host code that changes the arrays it passed and was
  given, then checks the library's bytes: JavaScript
  `tests/host/bytes.mjs`, Java `tests/host/BytesHost.java`, Python
  `tests/host/host_bytes.py` (a `bytearray` and a `memoryview` in,
  `bytes` out), each run by its backend's `runs`; and the goldens show
  each backend's wrappers.

- **B16. One encoding everywhere.** The shared program `bytes-matrix`
  writes every width, both byte orders, at the edges of each range
  (0, 1, the type's minimum and maximum, -1 as all ones, a pattern of
  distinct bytes), f32 and f64 at zero, -0.0, one third, the largest
  finite, the least normal and subnormal values, the infinities, and
  NaN, and a UTF-8 corpus from U+0000 to U+10FFFF around each length's
  bounds and the surrogate gap, logging each group as hex; then it
  reads the same bytes back from hex literals (the interpreter's
  output), checking integers by value and floats by writing them again,
  bit for bit. Every backend's log is compared with one expected log,
  so each writes the same bytes as every other and reads what each
  writes.

### `std/binary`

- **B15. `std/binary`** (`lib/std/binary/binary.temper.md`), all
  Temper, no connected members:
  - `BytesReader(bytes, position = 0)`: `position`, `remaining`,
    `readU8()` ... `readF64Le()` as B3, `readBytes(count)`,
    `skip(count)`, `readUleb128()`, `readZigzag()`. A read past the end
    bubbles and leaves `position` where it was; a negative count or a
    position outside the bytes panics.
  - Hex: `toHex(bytes)` (lower case), `fromHex(text)` (either case, no
    spaces, an even count).
  - Base64, RFC 4648 [15]: `toBase64`/`fromBase64` (standard alphabet,
    padded) and `toBase64Url`/`fromBase64Url` (URL alphabet, unpadded).
    Decoders are strict: they reject characters outside the alphabet,
    whitespace, padding other than encoding gives, and leftover bits
    that aren't zero (which RFC 4648 section 3.5 lets a decoder do).
  - Varints: `appendUleb128(builder, v)`, `appendZigzag(builder, v)`,
    `zigzagEncode`, `zigzagDecode`, on `Int64` bits. A varint longer
    than ten bytes, or whose tenth byte holds more than one bit, bubbles.
  - Unsigned `Int64`: `compareUnsigned`, `divUnsigned`, `remUnsigned`
    (both bubble on a zero divisor), `toUnsignedString`.

  *Tests:* `binary-std`: RFC 4648 section 10's base64 and base16 vectors
  for every prefix of "foobar" [15]; strict base64 rejecting whitespace,
  short and long padding, data after padding, non-zero leftover bits,
  the URL alphabet's `_` in standard input, and one leftover character;
  `FF FE` as `//4=` and `__4`; LEB128's 624485 as `E5 8E 26` [16] and
  protobuf's 150 as `96 01` [17]; all-ones as ten bytes; zigzag's table
  (0, -1, 1, -2, 2^31 - 1, -2^31 to 0, 1, 2, 3, 2^32 - 2, 2^32 - 1) [17];
  a varint too long and one truncated, each leaving the reader where it
  was; a short typed read leaving the position; and the unsigned helpers
  at 0xFFFFFFFFFFFFFFFF.

## An example

A length-prefixed record: write a header, backfill its length, read it
back.

```temper
let { BytesReader } = import("std/binary");

let encode(name: String, score: Int): Bytes {
  let out = new BytesBuilder();
  out.append(hex"54 4d 50 31");          // "TMP1"
  out.appendU16Be(0);                    // length, filled in below
  out.appendUtf8(name);
  out.appendI32Be(score);
  out.setU16Be(4, out.length - 6);       // panics past 65535
  out.toBytes()
}

let decodeScore(b: Bytes): Int throws Bubble {
  let r = new BytesReader(b, 4);
  let length = r.readU16Be();            // bubbles if short
  r.skip(length - 4);
  r.readI32Be()
}
```

## Evidence from hosts

The runtimes below pass `bytes` on the versions named, which pins the
outputs; the host behaviors behind their choices were observed by the
session that wrote them (same machine and date) and are marked so:

- **Java (JDK 21.0.8):** Java's own lossy decoder gave one U+FFFD for
  `ED A0 80` where maximal subparts give three (earlier session), so
  the Java runtime decodes by Table 3-7 itself; its strict decoder
  matched every case. Java's narrowing rounds to nearest and overflows
  to infinity [3].
- **Python (CPython 3.12.3):** `bytes.decode(..., "replace")` matched
  maximal subparts on every case in `bytes`; `struct` raised when
  packing a value past binary32's range as `'f'` (earlier session), so
  the runtime rounds and handles overflow and NaN before packing.
- **Lua (5.4.6, LuaJIT 2.1):** typed access is arithmetic on every
  version: `string.pack` is 5.3 and later [9], LuaJIT and 5.1 lack it
  [10], and 5.4's `"f"` is a plain C cast [10].
- **.NET (read from Microsoft's docs, not run):** since .NET Core 3.0,
  `UTF8Encoding` substitutes U+FFFD per maximal subpart, giving three
  for `ED A0 90` where earlier versions gave two [19]; the C# spec says
  `double` to `float` rounds to nearest and overflows to infinity [18].
- **Rust and the interpreter:** `String::from_utf8_lossy` gave Table
  3-11's four U+FFFD.
- **JavaScript (Node 18.19.1):** `TextDecoder` matched maximal subparts;
  `TextEncoder` replaces lone surrogates.

## Implementation notes

The temper-663 checkout, 2026-12-07.

- **Where things are.** Core: `lib/core/bytes.temper.md`, `String`'s
  three members in `strings.temper.md`. Interpreter:
  `crates/temper-frontend/src/interp/bytes.rs`. `hex"..."`:
  `Function::Hex` in `builtins.rs`, `Settle::hex_literal` in
  `macros.rs`, `Message::InvalidHex`/`HexProblem` in `library.rs`.
  std: `lib/std/binary/`, in `stdlib.rs`'s `FILES` and `MODULES`.
  Runtimes: C++ `runtime/temper-core/bytes.hpp`, C# `Bytes.cs`, Java
  `Core.java`, JavaScript `bytes.js`, Lua `init.lua` (with
  `temper.int64_halves` in `intnew.lua`/`intold.lua`), Python's
  runtime, Rust `src/bytes.rs`; each backend's `connected.rs` table.
  B14: `crates/temper-tmpl/src/boundary.rs`, called in the JavaScript,
  Java, C#, Python, and C++ backends' pipelines after `nevers` (before
  `cells`, so a parameter it makes `var` and a closure captures gets
  its cell); `bytesFromHost` and `bytesToHost` in `core.tmpl`'s fixture
  among the compiler's builtins, and in those five tables; the copies
  in JavaScript's `bytes.js` (`bytesCopy`), C#'s `Bytes.cs`
  (`BytesSupport.Copy`), and C++'s `bytes.hpp` (`Bytes::fromHost`,
  `Bytes::toHost`).
- **Public names, for RFC 664,** are B1 to B3's; nothing was renamed.
  B14 adds no Temper names: the body of a wrapped function is
  `NAMEInner` in generated code, not exported.
- **Programs:** `bytes`, `binary-std`, `bytes-host` (B14), and
  `bytes-matrix` (B16) are in the testkit's `PROGRAMS` (Python lists
  its own, with all four). `NOT_YET_ON_BACKENDS` is gone. The `bytes`
  program's hex helper is `toHex`, so the `hex` tag is reachable there.
- **Where it ran (verified, this checkout):** the interpreter
  (`programs_log_as_the_interpreter_does`); `runs` on Lua 5.4.6 and
  LuaJIT 2.1 (`LUA=luajit`), Node, CPython, the JDK (javac
  `-Xlint:all -Werror`), and g++ with AddressSanitizer and
  UndefinedBehaviorSanitizer, all with `bytes-host` and
  `bytes-matrix`, and the three host tests of B14; JavaScript's
  goldens and source maps; every backend's `tables` test; tmpl's
  tests. The earlier session ran `bytes` and `binary-std` on the same
  tools.
- **What didn't run, and why:** C#: this machine has .NET SDK 8.0.133
  and no .NET 6 runtime, so the functional tests' `runs` skips; the
  goldens are written. The SDK does build `net6.0` projects: tempest's
  `test_a_library_in_csharp` builds std, `binary` included, and stops
  only at running the tests. That build found the one C# bug here:
  `BytesSupport` wasn't in the translator's `NAMESPACES`, so a module
  using no other `TemperLang.Core` class (std's `binary`) lacked the
  `using`; fixed. Rust: `runs_and_lints` stops at clippy 0.1.94
  (CI pins 1.85) on lints in other programs' output, `zero = zero` (now
  `dead_code`) and `unnecessary_unwrap`, which RFC 664's agent is
  addressing; std's `binary` module gave one clippy error of its own
  (`result = result | ...`, `assign_op_pattern`), avoided by adding
  groups that don't overlap. Not installed here: Lua 5.1, LuaLS, tsc,
  Mocha, mypy, pyright. B14 has no host test in C# (its `runs` can't
  run here, so one couldn't be checked) or C++ (whose copy in is
  covered by `bytes-host` running under the sanitizers, but not by
  host code changing its vector).
- **Rust layout:** `bytes` stays in `LAYOUT_GAPS`: rustfmt doesn't
  overflow a closure that's the last argument of `Arc::new(...)` inside
  `built(...)` inside `hex(...)` inside `println!`, where the printer
  does; the same class of gap as `functions`' and `callback-changes`'.
- **Typing gap (general, not fixed):** a misspelled member of a builtin
  class (`b.appendU16(1)`, and `StringBuilder`'s too) gets no typing
  error; it fails when run.
- **Compiler bugs found, not fixed:** JavaScript evaluates an `orelse`
  inside a string interpolation before the interpolation's earlier
  parts (`"${r.position} ${r.readBytes(1) orelse x}"` read the position
  after the read); C# refuses such an `orelse` (`NotYet`: "an orelse or
  a block's value that can't run first"). `binary-std` binds those
  values first. The C++ printer names a local `bytes` in a library
  namespaced `bytes` and qualifies calls `bytes::f(bytes)`; g++ accepts
  it, as qualified lookup skips variables.

## Proposed, not built

- **B14's rest.** Copies only where they're needed: in only where an
  argument is stored (a field, a module value, a closure that outlives
  the call), out only where the result isn't freshly made, as the
  draft proposed; members as wrappers too, so calls within a library
  never copy (today a member's body copies, so internal calls of
  exported members copy too, and calls between a library's modules go
  through the wrapper); host-readable fields copied out, which needs
  each backend's generated getter; `Bytes` inside lists and returned
  objects; and the same rule for `List` (RFC 676's "Defensive copies
  at the boundary", which no backend builds yet), sharing the lowering.
- **First consumers:** `std/net` byte bodies, RFC 691's `nextBytes`,
  a CRC32 or SHA-256 in Temper.

## Benchmarks

Method: `crates/temper-be-js/tests/bench.rs` (ignored; `cargo test -p
temper-be-js --test bench -- --ignored --nocapture`) translates
`benchmarks/bytes/bytes.temper.md` and runs `benchmarks/bytes/bench.mjs`
under Node, which times each workload against hand-written JS doing the
same work: i32 reads at every 4-byte offset of 1 MiB; the same loop
written by hand around the runtime's `bytesGetI32Le`, to tell the
runtime's cost from the generated loop's; an exported function that
only takes the length of 1 MiB, so its time is B14's copy in; the
reads as u32 (`Int64`, so `bigint`); 149,796 records of a u8, a u16,
and an i32 appended; and 64 UTF-8 round trips of 64 KiB of mixed text.
The exported functions copy their `Bytes` arguments and results
(B14), so every Temper side includes those copies. Each of 9 rounds
runs both sides, alternating which goes first, after a warm-up run
that also checks both give the same value; the comparison is of the
medians, since the machine was loaded by another agent's builds, over
four runs (two of them with runtime changes, below). Only JavaScript
has a harness so far.

Conclusions:

- The first runtime allocated a `DataView` per typed read and per
  append, about 100 times the hand-written code's time on reads and 50
  times on appends. Integer reads by byte arithmetic, and a `DataView`
  kept on the builder, brought both to about 3 to 4 times, in three runs
  after the change (one run's builder median was 12 times, its rounds
  still falling as the JIT warmed under load). That's the one change a
  benchmark has asked for, and it's in the runtime, not a new
  connection. Neither is within the draft's 2x gate yet.
- The i32 gap is the runtime's read, not the generated loop: a
  hand-written loop calling `bytesGetI32Le` is about 4 times the
  `DataView` loop, and the generated loop, less its copy, takes no
  longer than that one. Two changes to the read made no clear
  difference and were taken back: a `DataView` kept for the last bytes
  read (which would also have held those bytes alive), and the bounds
  check written inline. What's left is the call per read and its check;
  removing it is the translation's work (reads inlined into the loop,
  or one check hoisted out of it), not a runtime change.
- B14's copy in of 1 MiB takes about three quarters of the time the
  generated loop takes to read every i32 of it, and nearly 3 times the
  hand-written `DataView` loop's; so the i32 workload, which now
  includes it, is about 6 times the hand-written loop where it was 3 to
  4. For small arguments it's an allocation per call. A loop inside the
  library over bytes passed in once pays it once.
- u32 reads as `bigint` stay far slower than reading into a number:
  each read allocates a `bigint`, about 90 times the hand-written loop
  in every run. Code that only needs 32 bits should read `getI32` and
  mask; the alternatives are under *Open issues*.
- UTF-8 round trips run at the host's speed: they are `TextEncoder` and
  `TextDecoder`.

## Rationale

**D1, `Bytes`.** Python, Rust, Kotlin, and Haxe say bytes. In
JavaScript, `Blob` is a Web API type for file-like, asynchronous data.

**D2, core.** A literal's type (B8) and `String.toUtf8` must be in core;
everything a library could write itself (reader, hex, base64, varints)
is in std.

**D3, no new numeric types.** Each new numeric type costs literals,
operators, conversions, overflow rules, and host mappings on seven
backends, and JavaScript and Lua have no native unsigned or narrow
integers. The cost is no unsigned arithmetic, which B15's helpers
cover, and, measured, a `bigint` per u32 read on JavaScript.

**D4, no slice type.** An immutable `Bytes` can share storage on
`slice` or copy, and nobody can tell: JavaScript's `slice` shares
(`subarray`), Java's and C#'s copy.

**D5, D6, D10** are under *Decisions*.

**D7, copies at the boundary.** `Bytes` promises immutability; a
`byte[]` or `Uint8Array` held from a caller breaks that silently.

**D9, identical text.** Hosts disagree, as *Evidence from hosts* shows,
so leaving it to them would make output depend on the backend.

## Compatibility

New names only: `Bytes`, `BytesBuilder`, the builtin tag `hex` (a
library's own `hex` shadows it), `String`'s three members, and
`std/binary`. The host bytes type per backend (B13) becomes API, so it
goes in each backend's appendix of [RFC 676](../676-host-facing-names/).

## Effect on other RFCs

- **[664](../664-structs/README.md)** builds layouts on B1 to B3's names.
- **[670](../670-type-associated-operators/README.md):** examples use
  `Bytes` and an `Int` offset instead of `Blob` and `BlobSlice`.
- **[50](../50-enum-types/README.md):** no `Endian` enum is needed (D5).
- **[164](../164-exceptions/README.md):** `InvalidUtf8` under
  `CoreError`, and a std root for `std/binary`'s failures, replacing
  `Bubble`.
- **[676](../676-host-facing-names/):** B13's table, and B14 beside the
  list rule, whose lowering it could share.
- **[691](../691-random/tom/claude-initial-thoughts.md):** `nextBytes(n):
  Bytes`.

## Open issues

- **D1's name,** if the team prefers `Blob`.
- **B14's rest** (under *Proposed, not built*), and whether its copy
  per call is the right default for large arguments, or a library
  should be able to mark a parameter as only read.
- **u32 on JavaScript (D3):** a `bigint` per read, about 90 times a
  hand-written read in every benchmark run. Alternatives, none tried:
  u32 reads as `Float64` (exact for every u32, no allocation, but a
  float where an integer is meant); a second accessor beside
  `getU32Be`, such as one giving the `Int` bits for code that masks;
  or `Int64` held as a JavaScript number where it's known to fit, which
  changes how every backend-facing `Int64` looks in JavaScript.
- **`Float64.toString` differs between backends** at the extremes
  (found writing B16, not this RFC's to fix): for 2^-1074 the
  interpreter prints `4.9e-324`, JavaScript `5.0e-324`, Lua
  `4.940656458412465e-324`; for the largest double Lua prints
  `1.797693134862316e+308` where the interpreter prints
  `1.7976931348623157e+308` (whether Lua's reads back as the same
  double wasn't checked). `bytes-matrix` checks floats by their bits
  instead.
- **Unsigned 64-bit arithmetic** beyond B15's helpers.
- **`Bytes` as a `MapKey`,** once RFC 670 decides hashing; **ordering**
  (`<` on `Bytes`).
- **Streams,** with I/O and [RFC 674](../674-pluggable-effects/)'s effects.
- **Shared memory between runtimes,** after RFC 665.
- **Text encodings besides UTF-8:** a std module if a library needs one.

## Sources

Read on 2026-12-07:

1. Python: [struct](https://docs.python.org/3/library/struct.html),
   [codecs error handlers](https://docs.python.org/3/library/codecs.html),
   [int.from_bytes](https://docs.python.org/3/library/stdtypes.html).
2. [Node Buffer](https://nodejs.org/api/buffer.html).
3. Java: [JLS 5.1.3](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html#jls-5.1.3),
   [Float](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Float.html),
   [CharsetEncoder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/charset/CharsetEncoder.html).
4. Java: [Arrays](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html).
5. .NET: [BinaryPrimitives](https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary.binaryprimitives),
   [ReadOnlyMemory](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1),
   [SequenceEqual](https://learn.microsoft.com/en-us/dotnet/api/system.memoryextensions.sequenceequal).
6. ECMAScript: [ArrayBuffer and DataView](https://tc39.es/ecma262/multipage/structured-data.html),
   NumericToRawBytes.
7. [WHATWG Encoding](https://encoding.spec.whatwg.org/).
8. C++: [implicit conversions](https://en.cppreference.com/w/cpp/language/implicit_conversion).
9. Rust: [f32](https://doc.rust-lang.org/std/primitive.f32.html),
   [String::from_utf8_lossy](https://doc.rust-lang.org/std/string/struct.String.html#method.from_utf8_lossy);
   Lua: [5.3 manual 6.4.2](https://www.lua.org/manual/5.3/manual.html#6.4.2).
10. Lua: [lstrlib.c](https://www.lua.org/source/5.4/lstrlib.c.html),
    `str_pack`'s `Kfloat` case; [LuaJIT extensions](https://luajit.org/extensions.html).
11. Lua: [5.1 manual 2.2](https://www.lua.org/manual/5.1/manual.html#2.2).
12. [Haxe Bytes](https://api.haxe.org/haxe/io/Bytes.html); [Kaitai Struct](https://kaitai.io/).
13. Unicode 18.0, [chapter 3](https://www.unicode.org/versions/Unicode18.0.0/core-spec/chapter-3/),
    Table 3-7 and Tables 3-8 to 3-11, U+FFFD substitution of maximal
    subparts.
14. [RFC 3629](https://www.rfc-editor.org/rfc/rfc3629).
15. [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648): Tables 1 and 2,
    section 3.5, section 10's vectors.
16. [LEB128](https://en.wikipedia.org/wiki/LEB128): 624485 is `E5 8E 26`.
17. [Protocol Buffers encoding](https://protobuf.dev/programming-guides/encoding/):
    varints (150 is `96 01`, at most ten bytes) and ZigZag's table.
18. C#: [explicit numeric conversions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#1033-explicit-numeric-conversions).
19. [dotnet/docs#13547](https://github.com/dotnet/docs/issues/13547),
    .NET Core 3.0's UTF-8 U+FFFD substitution change.
