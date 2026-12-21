# Proposal: Binary data

Status: Draft. Every decision below is a proposal awaiting the team's sign-off (*Decisions*). Built on the temper repository's `rfc-664-and-663` branch, but for the rules and parts marked *proposed, not built*; in particular the branch's failures are still `throws Bubble`, and the declared errors this text specifies (`failures`) wait on RFC 164's `error-custom-kinds` branch reaching `main`.

Discussion at https://github.com/temperlang/temper/issues/663

## Motivation

A library written in Temper can't read a PNG header, compute a checksum, or send a protobuf message today, because Temper has no bytes. Every host language does, but each holds them differently: Java's bytes are signed, JavaScript has no 64-bit integers outside `bigint`, Lua's bytes are strings, and the hosts disagree on how to decode bad UTF-8. A library that does binary work has to give the same bytes on every backend, or the backends stop being interchangeable. This proposal gives Temper one bytes type that every backend holds in its own native form, typed reads and writes that give the same bits everywhere, and the small standard library that binary formats need.

## Abstract

This proposal adds:

- **`Bytes`**, one immutable byte sequence in core, held as each host's own bytes type (`byte[]`, `Uint8Array`, `bytes`, a Lua string, ...);
- **`BytesBuilder`**, its builder, as `StringBuilder` is `String`'s;
- **typed reads and writes at `Int` offsets**, the width (u8 to u64, f32, f64) and byte order in the member's name, the value in an existing numeric type, so Temper gains no new numeric types;
- **UTF-8** between `String` and `Bytes`, strict and lossy, with the same output on every backend;
- **`hex"..."` literals**, checked at compile time;
- **`std/binary`**: a reader that throws on short or bad input, hex, base64, LEB128 and zigzag varints, and unsigned helpers;
- **declared errors** for bad input, under RFC 164: core's `InvalidUtf8`, and `std/binary`'s `BinaryError`;
- two core additions it needs: **`Float64`'s bit members** (binary64 and binary32 bits, and rounding to binary32) and **`panic(message)`**.

Host code must not change bytes it passed in or got back. The copies that keep a library's bytes safe even when host code does are a companion draft, [Copies at the host boundary](host-boundary.md), meant to become an RFC of its own that RFC 676's list copies share.

The goal, refined from the issue: **a Temper library produces and consumes binary data that is identical, byte for byte, on every backend, and host code passes and receives its own native bytes type.** Binary layouts declared once ([RFC 664](../664-structs/README.md)) build on it.

## Background

### Who needs bytes

- **Binary formats** in SDKs, the issue's first use: file formats, network protocols, wire encodings (CBOR, MessagePack, protobuf).
- **Hashing and checksums:** CRC32, SHA-256, HMAC. All take bytes.
- **Networking:** `std/net` request and response bodies that aren't text.
- **Randomness:** [RFC 691](../691-random/tom/claude-initial-thoughts.md)'s secure source draws bytes, for tokens and keys.
- **Text at the edge:** UTF-8 is what files and sockets carry; strings are held as UTF-8, UTF-16, or code points depending on the host.
- **Messages between runtimes:** [RFC 665](../665-actors/README.md)'s actors encode messages to bytes (`ByteCodec`).

[RFC 670](../670-type-associated-operators/README.md)'s `ByteUnpacking` takes a `BlobSlice`, and its `Unpacker` a `Blob`; [RFC 668](../668-value-types/tom/claude-value-types.md) leaves explicit byte layout to RFC 664.

### What earlier notes said, and one correction

The team's earlier notes ([tom/claude-history.md](tom/claude-history.md)) answered "do we have a bytes type?" with no: read input buffers and write output buffers left to right, with cursors, because random access into strings is O(n) on some hosts. That holds for strings and not for bytes: every host reads the byte at an offset in constant time, so `Bytes` takes plain `Int` offsets. `std/binary`'s reader gives left-to-right reading on top. Streams that arrive over time belong with I/O.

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

What differs:

- **Mutability.** Java's and C#'s `byte[]` and JavaScript's `Uint8Array` can be changed by whoever holds them; Python's `bytearray` can be passed where `bytes` is typed.
- **Integers.** JavaScript has no 64-bit integers outside `bigint`; Lua 5.1 numbers are doubles only [11]; Java has no unsigned types.
- **Floats at the edges.** Converting an out-of-range `double` to `float` is undefined in C++ [8]; Lua 5.4's `string.pack` does exactly that conversion, a plain C cast [10]; Java's narrowing and C#'s explicit conversion round to nearest and overflow to infinity [3, 18]; ECMAScript lets the engine choose a NaN's bits when writing one [6].
- **UTF-8 replacement.** Hosts disagree on what a lone surrogate encodes to and how many U+FFFD a bad sequence decodes to (*Evidence from hosts*).

### Prior art

- **Haxe's `haxe.io.Bytes` and `BytesBuffer`** [12]: one bytes type across nearly Temper's set of targets, with fixed little-endian accessors. This proposal takes its shape and adds byte order.
- **Host accessors** typed reads translate to: JavaScript's `DataView`, .NET's `BinaryPrimitives`, Python's `struct` and `int.from_bytes`, Rust's `from_le_bytes`/`from_be_bytes` [5, 6, 1, 9].
- **Kaitai Struct** [12]: declarative binary formats compiled to most of Temper's targets; the closest model for RFC 664.
- **Unicode's maximal subparts** and the WHATWG Encoding Standard [7, 13]: how to decode bad UTF-8 the same way everywhere.

## Proposal

### Decisions

RFC 664's decisions are its own, cited as "RFC 664's D1". *Rationale* gives each one's reasons. Nothing here is decided yet; each row's status says what deciding it takes: *open* needs the team's sign-off, *proposed* is uncontested and taken unless someone objects, and *conditional* waits on another RFC.

| | Question | Proposed | Main alternative | Status |
|---|---|---|---|---|
| D1 | Name | `Bytes`, `BytesBuilder` | `Blob`, as RFC 670 writes; in JavaScript, `Blob` is a different, asynchronous Web API type | open, with one codec name for RFCs 664, 665, and 670 (`BinaryCodec<T>` or `ByteCodec`) |
| D2 | Where | core, connected like `String`; the rest in `std/binary` | all of it in std | proposed |
| D3 | Fixed-width numbers | widths on the accessors; values in `Int`, `Int64`, `Float64`; u32 in `Int64` on every backend | new types `UInt8` ... `UInt64`, `Float32`; u32 as `Float64` or `Int` bits on JavaScript | open, with its JavaScript cost |
| D4 | A slice type | none: `slice` returns `Bytes`, clamped as `List.slice`, the one member that clamps | `BytesSlice`, as RFC 670's `BlobSlice`; or a `slice` that panics past the end | proposed |
| D5 | Byte order | paired names in core, `getU16Be`/`getU16Le`, with no `Endian` enum | an `Endian` enum argument | open; RFC 664's `@be`/`@le` follows from it |
| D6 | Failures | misuse panics; bad input throws a declared error | everything panics, or everything throws | conditional on RFC 164 reaching `main`; open for the error types of `failures` |
| D7 | Mutable host arrays | host code must not change bytes it passed or got back; the copies that enforce it are their own RFC, with RFC 676's lists | trust host code, undocumented; or copy on every exported call | open |
| D8 | Equality | `==` compares contents; not a `MapKey` | identity | proposed |
| D9 | UTF-8 | strict and lossy; lone surrogates as U+FFFD; output identical everywhere | each host's own behavior | proposed |
| D10 | Literals | `hex"de ad"`, a builtin tag, checked at compile time, built once per module | `fromHex` at run time only | proposed |
| D11 | u64 accessors | none: u64 values read and write through the i64 accessors | `getU64BitsBe` and the like, six members connected to the i64 ones' functions | open |

### Specification

Each rule has a number, for reading order, and a name, which stays put when rules are added or reordered: cite rules by name, as `same-bits`. A rule, or the part of one, marked *proposed, not built* isn't on the branch yet. Each names its tests: settle cases in the compiler's `crates/temper-frontend/tests/settle/bytes.cases`, quoted by name; the testkit programs in `crates/temper-be-testkit/programs/` (`bytes`, `bytes-matrix`, `bytes-host`, `binary-std`, `core-numbers`, `errors`), which every backend's functional test translates and runs against one expected log; and the tests named.

#### B1. `Bytes` (`bytes-type`)

An immutable sequence of bytes, each an `Int` from 0 to 255, declared in core as `@connected @imu @mayDowncastTo(false)`, extending `Equatable<Bytes>`, with a private constructor. Members: `length`, `get(index)` (also `b[index]`), `slice(begin, end)`, the static `Bytes.concat(parts: Listed<Bytes>)`, `==`, and `width-in-name`'s reads. `slice` clamps both ends to `0` through `length`, as `List.slice` does, and an end before the begin gives empty bytes: it's the one member of `Bytes` that neither panics nor throws on a span outside the bytes (D4), so a parser takes exact spans with `BytesReader.readBytes`, which throws. Bytes are made by a builder, a literal (`hex-literals`), a conversion (`utf8-conversions`), or a host.

*Tests:* "Bytes has no public constructor", "length, get, slice, concat, and == by content"; `bytes`' first two lines.

#### B2. `BytesBuilder` (`bytes-builder`)

Appends and overwrites: `length`, `append(bytes)`, `appendUtf8(text)`, `toBytes()`, and `width-in-name`'s appends and sets. `toBytes()` is a snapshot: later changes don't reach it, and the builder stays usable. There's no `clear`.

*Tests:* "builder snapshots, and stays usable"; `bytes` "Builder snapshots, and backfilling a length".

#### B3. Width and order are in the name; the value is an existing type (`width-in-name`)

| Width | On `Bytes` | Value | On `BytesBuilder` |
|---|---|---|---|
| u8 | `getU8(offset)` | `Int`, 0 to 255 | `appendU8(v)`, `setU8(offset, v)` |
| i8 | `getI8` | `Int`, -128 to 127 | `appendI8`, `setI8` |
| u16 | `getU16Be`, `getU16Le` | `Int`, 0 to 65535 | `appendU16Be`, `setU16Be`, ... |
| i16 | `getI16Be`, `getI16Le` | `Int` | `appendI16Be`, ... |
| i32 | `getI32Be`, `getI32Le` | `Int`, all of it | `appendI32Be`, ... |
| u32 | `getU32Be`, `getU32Le` | `Int64`, 0 to 2^32 - 1 | `appendU32Be`, ... |
| i64, and u64 as its bits (D11) | `getI64Be`, `getI64Le` | `Int64` | `appendI64Be`, ... |
| f32 | `getF32Be`, `getF32Le` | `Float64`, exactly | `appendF32Be`, ... (`same-bits`) |
| f64 | `getF64Be`, `getF64Le` | `Float64` | `appendF64Be`, ... |

u64 values of 2^63 and above read as negative `Int64`s with the same bits; `std/binary` compares, divides, and prints them as unsigned (`std-binary`).

On JavaScript an `Int64` is a `bigint`, so each u32, i64, and u64 read allocates one, about 90 times the cost of a plain read (*Benchmarks*). Code that reads 32 bits at a time in a loop, as a checksum does, reads `getI32Be` and works on the bits as unsigned with `std-binary`'s `Int` helpers.

*Tests:* `bytes` "Every width, both byte orders, at their bounds" and "Reads give the same values back".

#### B4. Byte order is always written (`order-written`)

In the name: `Be` or `Le` on every multi-byte member, none on one-byte ones. There's no default and no native order in core; a byte order chosen at run time, as TIFF's and ELF's headers choose theirs, is `std/binary`'s reader's (`std-binary`).

*Tests:* "a multi-byte read names its byte order" (`appendU16` doesn't exist; that it's a run-time failure, not a typing error, is a bug: *Open issues*); `bytes`' mirrored lines (`12343412`, `ffffffff04030201`).

#### B5. The same bits on every backend (`same-bits`)

- **Out of range is a bug, and panics,** as an out-of-bounds list index does (RFC 164's `bugs-panic`). An access whose span isn't within `length` panics with `index N out of bounds for length M`: `N` is the offset when the offset itself is out of range, and the length when only the end of the span is. A value outside its width's range panics with `value 300 out of range for u8`. Every runtime checks the span before the value, so a set with both wrong panics with the index message. Offsets that come from untrusted input go through `std/binary`'s reader, which throws instead (`failures`).
- **f32 writes round to nearest, ties to even,** and values past binary32's range become infinities of the same sign (`float-bits`).
- **NaN writes as `7FC00000` (f32) and `7FF8000000000000` (f64),** so NaN payloads don't round-trip; every other value does.
- **-0.0 keeps its sign; reads are exact.**

*Tests:* "a read past the end panics with core's message", "a value outside its width panics"; `bytes` "f32 writes round to nearest, ties to even, and overflow to infinity", the f64 lines, and its last section, which ends in `index 5 out of bounds for length 1` for `setU8(5, 300)` on one byte.

#### B6. Valid UTF-8 is Unicode's Table 3-7 (`valid-utf8`)

[13] (RFC 3629's [14]): no overlong forms, no encoded surrogates, nothing above U+10FFFF.

#### B7. Converting (`utf8-conversions`)

`text.toUtf8(): Bytes`, `String.fromUtf8(bytes): String throws InvalidUtf8` (strict), and `String.fromUtf8Lossy(bytes)`.

- `toUtf8` writes a lone surrogate as U+FFFD (`EF BF BD`). Only hosts whose strings are UTF-16 units or code points (JavaScript, Java, C#, Python) can hold one. On UTF-8 hosts (Lua, C++, Rust, the interpreter) a Temper string can't, so `toUtf8` is the string's own bytes.
- `fromUtf8` throws `InvalidUtf8` (`failures`) on anything `valid-utf8` rejects.
- `fromUtf8Lossy` writes one U+FFFD per maximal subpart, Unicode's best practice [13].
- No byte order mark is added or removed.

Both decoders have Temper bodies in core, over private `utf8ValidUntil` and `utf8SequenceLength` (Table 3-7), and one bodiless primitive, `fromValidUtf8(bytes, begin, end)`, that copies an already validated range with the host's own decoder (*Implementation*).

```temper
let name = String.fromUtf8(bytes) orelse "?";
let text = String.fromUtf8(bytes) catch (e) { console.log(e.message); "" };
// logs: invalid utf8
```

*Tests:* "strict UTF-8 fails as data, lossy replaces"; `bytes`' UTF-8 lines: 1- to 4-byte forms round-trip; `C0 AF`, `ED A0 80`, `F4 90 80 80`, and `E2 82` fail strictly and decode lossily to two, three, four, and one U+FFFD; Table 3-11's `E1 80 E2 F0 91 92 F1 BF 41` decodes to four U+FFFD and then `A`; the `String.fromUtf8` and `fromUtf8Lossy` cases of `crates/temper-frontend/tests/core_bodies.rs`.

#### B8. `hex"..."` is a constant `Bytes` (`hex-literals`)

Pairs of hexadecimal digits, either case, with spaces between pairs, as a builtin tag (`hex`). A digit without its pair, a space inside a pair, any other character, or an interpolation is a compile error at that character or interpolated expression. The interpreter builds each literal once as well. Settled, it's `hex` applied to its digits; tmpl holds it as a bytes literal, which each backend hoists to one module-level constant in its own form, so it's never rebuilt per evaluation (JavaScript `Uint8Array.of(1, 2)`, Python `bytes([1, 2])`, Java `new byte[] { 1, 2 }` in the module's static initializer, Lua a string literal of decimal escapes, split into `table.concat` pieces when long). A library's own `hex` shadows the tag, as any builtin's name.

*Tests:* "hex literals: digits of either case, spaces between pairs", "hex literal error: an odd count of digits", "... a space splitting a pair", "... a character that's no hex digit", "... interpolation"; `bytes` "A hex literal equals the bytes built"; the `bytes-host` goldens.

#### B9. Equality is by content (`content-equality`)

`a == b` is core's `Bytes.eq`, connected to the host's comparison (`Arrays.equals`, `SequenceEqual`, a loop in JavaScript, vector `==` in C++). `Bytes` isn't a `MapKey`.

Content equality holds in Temper code only. Host code comparing two `byte[]`s or `Uint8Array`s with its own `==`, or keying a host map by them, compares identity on Java, C#, and JavaScript, so two equal `Bytes` a library gives it may look different there.

*Tests:* "Bytes isn't a map key"; `bytes`' second line.

#### B10. Connected, and not downcast (`no-downcast`)

`x is Bytes` from `AnyValue` is an error, as for `String` (a Lua string can't be told from one).

*Tests:* "x is Bytes from AnyValue is an error".

#### B11. Deeply immutable (`deeply-immutable`)

`Bytes` is `@imu`; `BytesBuilder` isn't. Top-level safety ([RFC 666](../666-top-level-safety/README.md)) isn't implemented, so nothing checks it yet. Within Temper, nothing can change a `Bytes`; from host code, `host-obligation` says what holds.

#### B12. Bugs panic; bad input throws (`failures`; the errors proposed, not built)

Core's accessors panic on misuse (`same-bits`), as RFC 164's `bugs-panic` has integer division by zero and an index out of bounds panic. So do `std/binary`'s on misuse: a negative position or count, and a zero divisor for the unsigned helpers. Input from outside throws a declared error ([RFC 164](../164-exceptions/README.md)), which no handler mistakes for a panic (164's `typed-handlers`):

- **Core's,** under `CoreError` (164's `core-std-errors`): `String.fromUtf8` throws `InvalidUtf8`, which, as core's errors do, has no fields: its message is `invalid utf8`.
- **`std/binary`'s,** under its own root, each carrying where the input went wrong, which is no part of the input, so it echoes nothing (164's `core-std-errors`):

```temper
export sealed interface BinaryError extends Error {}
export class Truncated(public offset: Int, public needed: Int, public available: Int) extends BinaryError {}
export class BadDigit(public offset: Int) extends BinaryError {}
export class BadPadding(public offset: Int) extends BinaryError {}
export class VarintTooLong(public offset: Int) extends BinaryError {}
```

`Truncated` means the input ended inside a unit it had started: `offset` is where the unit starts, and `needed` and `available` count the unit's whole size and what was there, in the input's own units, bytes for the reader and characters for hex and base64.

| Thrown by | Declares | Throws |
|---|---|---|
| `BytesReader`'s typed reads, `readBytes`, `skip` | `throws Truncated` | `Truncated`, at the reader's `position`, which may be past the end |
| `readUleb128`, `readZigzag` | `throws BinaryError` | `Truncated`, or `VarintTooLong` at the varint's first byte |
| `fromHex` | `throws BinaryError` | `BadDigit` at the first character that isn't a digit; `Truncated` for an odd count (`needed` 2, `available` 1) |
| `fromBase64`, `fromBase64Url` | `throws BinaryError` | `BadDigit` at a character outside the alphabet; `BadPadding` at the first bad padding character, or at the character holding non-zero leftover bits; `Truncated` for one character left over (`needed` 2, `available` 1) |

A read that throws leaves the reader's `position` where it was. Messages are 164's defaults (`message-and-cause`): `truncated (offset: 4, needed: 2, available: 1)`.

*Tests:* `same-bits`' panics; `binary-std`'s failing reads and decoders, which log that each failed and, once the errors are declared, its message.

#### B13. Host types (`host-types`)

| Backend | `Bytes` | `BytesBuilder` |
|---|---|---|
| C++ | `std::shared_ptr<std::vector<uint8_t> const>` | `std::shared_ptr<std::vector<uint8_t>>` |
| C# | `byte[]` | `TemperLang.Core.BytesBuilder`: `Length`, `Append(ReadOnlySpan<byte>)`, `ToArray()` |
| Java | `byte[]` | `temper.core.Core.BytesBuilder` |
| JavaScript | `Uint8Array` | the runtime's `BytesBuilder`: private fields, with `length`, `append`, `appendUtf8`, `toBytes` |
| Lua | a Lua string | the runtime's |
| Python | `bytes` | `bytearray` |
| Rust | `Arc<[u8]>` | `Arc<RwLock<Vec<u8>>>`, as `StringBuilder` is held |

*Tests:* each backend's `tables` test and goldens.

#### B14. Host code doesn't change bytes it passed or got (`host-obligation`)

On the backends whose host bytes can change (JavaScript, Java, C#, and Python's `bytearray` passed for `bytes`), host code must not change an array after passing it to a library, nor one a library gave it, as the library may keep it. Each backend's host docs say so (*Documentation*).

What breaks when host code does: the library's `Bytes` changes under it, which Temper code assumes can't happen (`deeply-immutable`). A header it parsed and kept no longer matches the bytes it holds, two values that were `==` stop being so, and, since a `hex` literal is one constant per module (`hex-literals`), a write to bytes the library gave out from one changes that literal everywhere it's used. [Copies at the host boundary](host-boundary.md) proposes copying where a library keeps such bytes, so that a host that breaks this rule can't change them; it's built on the same branch, and its own sign-off is D7.

#### B15. `std/binary` (`std-binary`)

All Temper, no connected members:

- `BytesReader(bytes, position = 0)`, its bytes private: `position`, `remaining`, `readU8()` ... `readF64Le()` as `width-in-name`, `readBytes(count)`, `skip(count)`, `readUleb128()`, `readZigzag()`, each throwing as `failures` says. A negative position or count panics. A position past the end is accepted, with no bytes `remaining`, and every read from it throws `Truncated`, so a parser can seek to an offset read from its input, as TIFF's and ZIP's are, without checking it first.
- Hex: `toHex(bytes)` (lower case, from a digit table), `fromHex(text)` (either case, no spaces, an even count).
- Base64, RFC 4648 [15], in one pass: `toBase64`/`fromBase64` (standard alphabet, padded) and `toBase64Url`/`fromBase64Url` (URL alphabet, unpadded). Decoders are strict: they reject characters outside the alphabet, whitespace, padding other than encoding gives, and leftover bits that aren't zero (which RFC 4648 section 3.5 lets a decoder do).
- Varints: `appendUleb128(builder, v)`, `appendZigzag(builder, v)`, `zigzagEncode`, `zigzagDecode`, on `Int64` bits. A varint longer than ten bytes, or whose tenth byte holds more than one bit, throws `VarintTooLong`.
- Unsigned `Int64`: `compareUnsigned`, `divUnsigned`, `remUnsigned` (both panic on a zero divisor, as integer `/` does), `toUnsignedString`.
- Unsigned 32-bit arithmetic on an `Int`'s bits (proposed, not built): `toUnsigned64(i: Int): Int64`, `compareUnsigned32`, `divUnsigned32`, `remUnsigned32`. These are operations, not a second way to read a u32: `getU32Be` still gives an `Int64`, and `getI32Be` the same 32 bits as an `Int`, which these read as unsigned. Checksums and hashes that work on 32 bits at a time use them and never make an `Int64`, a `bigint` per value on JavaScript (D3).
- The error types of `failures`.

*Tests:* `binary-std`: RFC 4648 section 10's base64 and base16 vectors for every prefix of "foobar" [15]; strict base64 rejecting whitespace, short and long padding, data after padding, non-zero leftover bits, the URL alphabet's `_` in standard input, and one leftover character; `FF FE` as `//4=` and `__4`; LEB128's 624485 as `E5 8E 26` [16] and protobuf's 150 as `96 01` [17]; all-ones as ten bytes; zigzag's table [17]; a varint too long and one truncated, each leaving the reader where it was; a short typed read leaving the position; a reader starting past the end; and the unsigned helpers at 0xFFFFFFFFFFFFFFFF.

#### B16. One encoding everywhere (`one-encoding`)

The `bytes-matrix` program writes every width, both byte orders, at the edges of each range, f32 and f64 at zero, -0.0, one third, the largest finite, the least normal and subnormal values, the infinities, and NaN, and a UTF-8 corpus from U+0000 to U+10FFFF around each length's bounds and the surrogate gap, logging each group as hex; checks them against the same bytes as hex literals; reads those back, integers by value and floats by writing them again bit for bit; and logs `toFloat32Bits` and `roundToFloat32` at `same-bits`' edges. Every backend's log is compared with one expected log, so each writes what every other writes and reads what each writes.

#### B17. `Float64`'s bits (`float-bits`)

`toBits(): Int64` and `Float64.fromBits(bits: Int64)` (binary64, exact; every NaN's bits are `7FF8000000000000`, as `same-bits` writes them); `toFloat32Bits(): Int`, the binary32 bits `same-bits`' rounding gives (NaN as `7FC00000`); `Float64.fromFloat32Bits(bits: Int)`, exact; and `roundToFloat32()`, the nearest binary32 value as a `Float64`. The last three have Temper bodies in core that use only `Float64` and `Int32` arithmetic, so they're the same on every backend and need no host float32 conversion; the f32 accessors of `width-in-name` have bodies over the i32 ones and these.

*Tests:* `core-numbers` "`Float64.toBits` and `fromBits`" (1.5, -0.0, the least subnormal, infinity, NaN); `bytes-matrix`' last two lines; the `Float64.toFloat32Bits`, `roundToFloat32`, `fromFloat32Bits`, and f32 accessor cases of `core_bodies.rs`, over 19 edge values and 13 bit patterns.

#### B18. `panic(message)` (`panic-message`)

`panic` takes an optional `String` message, which the panic carries: a panic as RFC 164's `bugs-panic` and its implementation notes define it on each backend, which no handler catches and which fails a test alone. On `main` today, Java's is `AssertionError(message)`, Python's `BaseException(message)`, and C#'s `Environment.FailFast(message)`, which ends the process; on 164's branch C#'s is its runtime's `Panic`, so a C# test that panics fails alone there too. tmpl's `Panic` has an optional message for it. RFC 664's checks use it.

*Tests:* `errors` "A panic with a message ends the run, saying it" (`stopped: 3 reasons`); `builtins.cases` "panic takes an optional String message".

### Proposed, not built

- **Declared errors** (`failures`): the branch's failures are `throws Bubble`, one private helper per reason, so moving to RFC 164 is one `throw new X(…)` per helper and the signatures in the table, once 164's branch is on `main`.
- **The u32 helpers over `Int`** (`std-binary`).
- **D11:** dropping the `U64Bits` accessors, and RFC 664's `@u64` using the i64 ones.
- **JavaScript reads within 2 times of hand-written code:** the gap left is a call and a bounds check per read; inlining reads into the loop, or one check hoisted out of it, is the translator's work.
- **Members real formats reach for first:** `BytesBuilder.appendBetween(bytes, begin, end)`, a range without a `slice` first, as `StringBuilder.appendBetween` is; `Bytes.indexOf(needle, from)`, `startsWith(prefix)`, and a lexicographic `compare(other): Int`; `BytesReader.peekU8()`, and `BytesReader.slice(count)`, a reader over the next `count` bytes that moves this one past them, for chunked formats (PNG's chunks, RIFF, protobuf's submessages); and a capacity hint, `new BytesBuilder(capacity)`, which a backend may ignore.
- **First consumers:** `std/net` byte bodies, RFC 691's `nextBytes`, a CRC32 or SHA-256 in Temper.

### An example

A length-prefixed record: write a header, backfill its length, read it back.

```temper
let { BytesReader, Truncated } = import("std/binary");

let encode(name: String, score: Int): Bytes {
  let out = new BytesBuilder();
  out.append(hex"54 4d 50 31");          // "TMP1"
  out.appendU16Be(0);                    // length, filled in below
  out.appendUtf8(name);
  out.appendI32Be(score);
  out.setU16Be(4, out.length - 6);       // panics past 65535
  out.toBytes()
}

let decodeScore(b: Bytes): Int throws Truncated {
  let r = new BytesReader(b, 4);
  let length = try r.readU16Be();        // throws Truncated if short
  try r.skip(length - 4);
  try r.readI32Be()
}

let score = decodeScore(record) catch (e) { console.log(e.message); 0 };
// for a record of an empty name cut short after one byte of its score, logs:
// truncated (offset: 6, needed: 4, available: 1)
```

### What host code writes

From the host tests and goldens (the `bytes-host` program's `keep(data: Bytes)`, `held(): Bytes`, and class `Box`), and RFC 664's `layouts` goldens for a layout `Ihdr`:

| Backend | Bytes in | Bytes out | A builder | A layout |
|---|---|---|---|---|
| JavaScript | `keep(new Uint8Array([1, 2, 3]))` | `held()` is a `Uint8Array` | the runtime's `BytesBuilder`: `b.append(u8)`, `b.toBytes()` | `Ihdr.decode(bytes, 0)`, `ihdr.encode()`, `Ihdr.byteSize` |
| Java | `BytesHostGlobal.keep(new byte[] {1, 2, 3})` | `byte[]` | `Core.BytesBuilder` | `Ihdr.decode(bytes, 0)`, `ihdr.encode()`, `Ihdr.byteSize`, `ihdr.getWidth()` |
| C# | `BytesHostGlobal.Keep(new byte[] { 1, 2, 3 })` | `byte[]` | `new BytesBuilder()`, `Append(span)`, `ToArray()` | `Ihdr.Decode(bytes, 0)`, `ihdr.Encode()`, `Ihdr.ByteSize`, `ihdr.Width` |
| Python | `keep(b"...")`, or a `bytearray` or `memoryview` | `bytes` | `bytearray` | `Ihdr.decode(b, 0)`, `ihdr.encode()`, `Ihdr.byte_size`, `encode_to(value, out)` |
| C++ | `bytes_host::keep(std::make_shared<std::vector<uint8_t>>(...))` | `std::shared_ptr<std::vector<uint8_t> const>` | `std::shared_ptr<std::vector<uint8_t>>` | as any class's statics (`layouts.cpp` golden) |
| Rust | `Arc<[u8]>` | `Arc<[u8]>` | `Arc<RwLock<Vec<u8>>>` | as any class's (`layouts.rs` golden) |
| Lua | a string | a string | the runtime's | as any class's (`layouts.lua` golden) |

An error `failures` names reaches host code as RFC 164 shows any declared error: an exception class on C#, Java, JavaScript, Lua, and Python, `Expected` on C++, and `Result` on Rust; a panic, as `panic-message` says.

## Rationale

**D1, `Bytes`.** Python, Rust, Kotlin, and Haxe say bytes. In JavaScript, `Blob` is a Web API type for file-like, asynchronous data.

**D2, core.** A literal's type (`hex-literals`) and `String.toUtf8` must be in core; everything a library could write itself (reader, hex, base64, varints) is in std.

**D3, no new numeric types.** Each new numeric type costs literals, operators, conversions, overflow rules, and host mappings on seven backends, and JavaScript and Lua have no native unsigned or narrow integers. One representation per width on every backend beats a faster JavaScript-only shape, so a u32 is an `Int64` everywhere. The cost is a `bigint` per u32 read on JavaScript, about 90 times a plain read (*Benchmarks*), which falls on checksums and hashes; `std-binary`'s unsigned operations on an `Int`'s bits let that code read `getI32Be`, as fast as any `Int` read, without a second representation of what `getU32Be` gives.

**D4, no slice type, and a clamping `slice`.** An immutable `Bytes` can share storage on `slice` or copy, and nobody can tell: JavaScript's `slice` shares (`subarray`), Java's and C#'s copy. It clamps as `List.slice` and `String.slice` do, so every `slice` in core has one rule; it's the named exception to `same-bits`, and parsing, where a short span is a failure, goes through the reader, whose `readBytes` throws.

**D5, paired names.** Every call names its order, there's no argument to get wrong, and each name maps to one host call with no branch on the order. An enum argument would add a branch per call on hosts whose accessors are per order. Formats that choose their order at run time get it in std's reader (*Open issues*), not in core's accessors.

**D6, two kinds of failure.** The caller can always avoid misuse, so it's a bug; input from outside can always be bad, so the caller must be able to handle it, and with RFC 164 learn why and where. An error carries the offset because "invalid somewhere in 40 KB" is what a caller debugging a parser can't use. A zero divisor is a bug the caller can check for, so it panics, as RFC 164 has integer `/` do.

**D7, the boundary split.** `Bytes` promises immutability, and a `byte[]` or `Uint8Array` held from a caller can break that. Stating the host's obligation needs nothing built, and holds now. Enforcing it takes an escape analysis, generated wrappers, and accessors, whose guarantee still has gaps; RFC 676 wants the same pass for `List`. One RFC for the pass decides it once, for both types.

**D8, content equality, and no `MapKey` yet.** Two `Bytes` with the same bytes are the same value to a library, whichever host array holds each. *How hosts hold bytes* shows why that doesn't make `Bytes` a `MapKey`: Java and C# compare contents only through a named routine and JavaScript has none, so a host map keyed by the host's bytes compares identity there, and content keys need a key conversion or a wrapper on those backends, which waits on RFC 670's hashing (*Open issues*).

**D9, identical text.** Hosts disagree, as *Evidence from hosts* shows, so leaving it to them would make output depend on the backend.

**D10, literals.** A tag gets its string's raw text, one line, so a literal is pairs and spaces only. It's one constant per module, never rebuilt per evaluation.

**D11, no u64 accessors.** They read and write exactly what the i64 accessors do, under another name, and cost six members, host names, and docs. A u64 is the same 64 bits as an `Int64`, which `std-binary`'s unsigned helpers read as unsigned.

**One implementation per algorithm.** Seven runtimes restating UTF-8 validation or float rounding means seven copies to keep in step (RFC 671 lists `near` and `reduceFromIndex`, restated seven times each). A Temper body is checked against the interpreter's natives, translated where no host routine exists, and replaceable by a host primitive where one is faster.

## Compatibility

New names only: `Bytes`, `BytesBuilder`, `InvalidUtf8`, the builtin tag `hex` (a library's own `hex` shadows it), `String`'s three members, `Float64`'s five, `panic`'s optional message, and `std/binary`. The host types (`host-types`) become API, so they belong in each backend's appendix of [RFC 676](../676-host-facing-names/) and in `temper.keep` ([RFC 677](../677-temper-keep/tom/claude-initial-thoughts.md)).

## Implementation

Built on the `rfc-664-and-663` branch, but for what *Proposed, not built* lists.

### One implementation per algorithm

Core members with Temper bodies (`fromUtf8` and `fromUtf8Lossy` over `utf8ValidUntil` and `utf8SequenceLength`; `toFloat32Bits`, `fromFloat32Bits`, `roundToFloat32`; the f32 accessors over the i32 ones) are translated to tmpl once. A tmpl pass copies a body into a program wherever the program calls a member its backend doesn't connect to a host primitive, and only the bodies reachable from those calls, each module its own copies, then points the calls at the copies. Core's bodies are translated only when a program needs one. `fromValidUtf8(bytes, begin, end)` is the one bodiless primitive the UTF-8 bodies need, connected on every backend to the host's own decode of an already valid range, so valid input runs at host speed.

| Backend | UTF-8 decoders | f32 members |
|---|---|---|
| C++, Lua | bodies | bodies |
| Java | strict connected; lossy body (Java's own lossy decoder gives one U+FFFD where Table 3-8 gives three) | connected |
| JavaScript, Python, C#, Rust | connected | connected |

A build can ask for a body in place of a connection; the testkit's `-core-bodies` cases do so for every backend, so the bodies run everywhere. No runtime has its own port of these algorithms.

*Tests:* tmpl's `tests/core_bodies.rs` (`only_reachable_unconnected_bodies_are_copied`, `a_build_may_ask_for_bodies_in_place_of_connections`, `nothing_changes_where_every_body_called_is_connected`); the frontend's `tests/core_bodies.rs` (`bodies_agree_with_natives`, `bodies_translate_to_tmpl`, `unconnected_bodies_are_listed`).

### Runtimes

Every runtime checks an access's span before its value. JavaScript checks a span with one unsigned compare (`(offset >>> 0) + size > length`) in plain exported functions; Rust's sets take the builder's write lock once and panic only after releasing it, so a host that catches the panic still has a usable builder.

### Benchmarks

Each workload is timed against hand-written host code doing the same work, in alternating rounds, comparing medians (*Appendix: where things are*).

- **JavaScript i32 reads** are about 3.4 times hand-written `DataView` code, short of a 2 times goal; the gap is the call and check per read (*Proposed, not built*).
- **JavaScript u32 reads** are about 90 times, a `bigint` each (D3).
- **Read-only exports** don't copy (*Copies at the host boundary*), so their cost is the call's.
- **The core bodies** run within 1.5 times the hand-written runtime code they replace on Lua, LuaJIT, and C++ for valid UTF-8, and within 3 times for invalid input. C++'s f32 body is about 35% slower than an earlier formulation that used `Int64`: open.
- **UTF-8 where connected** runs at the host's speed.

## Testing

- **Settle cases** in `bytes.cases`, one per rule and error.
- **Testkit programs** on the interpreter and every backend, one expected log each: `bytes`, `bytes-matrix`, `bytes-host`, `binary-std`, `core-numbers`, `errors`, and the `-core-bodies` cases.
- **Core bodies against natives** (`core_bodies.rs`, both crates).
- **Not yet, differential runs:** random bytes through `fromUtf8Lossy`, the base64 and hex decoders, and the varint reads, and random bit patterns through `toFloat32Bits` and `fromFloat32Bits`, on every backend, comparing each one's output and errors; every case today is picked by hand, and *Evidence from hosts* is where hosts differed.

## Documentation

- **Core's literate docs,** shown on hover: `Bytes` and `BytesBuilder` (the types, the shared rules for the typed members, the builder example), `String`'s UTF-8 members, `Float64`'s bit members, `hex`, and `panic` with its message.
- **`slice`'s doc:** that it clamps (D4), so a parser that slices past the end gets fewer bytes and no error, and that `BytesReader.readBytes` is the call that throws.
- **`std/binary`'s literate docs:** each section's prose, its errors, and its Layouts section (RFC 664).
- **The language reference:** `Bytes` and `BytesBuilder` (`width-in-name`'s table), `String`'s UTF-8 members, `Float64`'s bit members, `InvalidUtf8` among core's errors, `hex`, and `panic`.
- **The module's page,** `std/binary`: the reader, hex and base64, varints, the unsigned helpers, the errors, and layouts, each with a checked example.
- **A how-to, "Binary formats"** (proposed): reading and writing a format with the builder and `BytesReader`, handling `BinaryError`, offsets read from the input, and when an RFC 664 layout fits instead.
- **Host docs per backend:** the host types (`host-types`); `host-obligation`'s rule, and what the copies of *Copies at the host boundary* do where it's built; and that on JavaScript u32 and 64-bit values are `bigint`s, so bulk 32-bit work should use the `Int` helpers. Proposed, with RFC 676's appendices: the builder's host members where it's a runtime class.
- **Release notes:** the new names.

## Effect on other RFCs

- **[664](../664-structs/README.md)** builds layouts on `width-in-name`'s names, `float-bits`' `roundToFloat32`, and `panic-message`.
- **[164](../164-exceptions/README.md):** `failures` follows its rules: `InvalidUtf8` joins core's errors under `CoreError` (its `core-std-errors`), `std/binary` adds a root, `BinaryError`, and the unsigned helpers' zero divisor panics as its `bugs-panic` has integer division do. Its open issue "Early users" can go once this text is the one reviewed.
- **[670](../670-type-associated-operators/README.md)** still writes `Blob` and `BlobSlice`; its examples would take `Bytes` and an `Int` offset (D1, D4), as RFC 664's `BinaryCodec<T>` sketch does.
- **[665](../665-actors/README.md):** its `ByteCodec` and RFC 664's `BinaryCodec<T>` name one thing, an encoder and decoder over `Bytes`; one name should go, so 663, 664, 665, and 670 share one family (D1).
- **[50](../50-enum-types/README.md):** no `Endian` enum (D5).
- **[671](../671-core-cleanup/README.md):** its open issue "Runtimes restating core's bodies" waited on tmpl translating core's bodies; this RFC's pass does, so `near` and `reduceFromIndex` could follow.
- **[676](../676-host-facing-names/tom/claude-backend-studies-summary.md#defensive-copies-at-the-boundary):** shares *Copies at the host boundary* (D7); `host-types` goes in each backend's appendix; and `BytesBuilder` is a runtime type in the JavaScript, Java, and C# host APIs, which 676's "the runtime is never named" principle would weigh.
- **[698](../698-semi-after-block/tom/claude-distilled-spec.md):** under R8, `std/binary`'s `skip` drops `take(count)`'s `Int` and would write `_ = take(count);`; the core bodies this RFC adds drop no non-`Void` result.
- **[657](../657-tempest/tom/claude-issue-pr-triage.md):** issue #554 (`Float64.toString` differs by backend), which `bytes-matrix` avoids by comparing floats' bits.
- **[691](../691-random/tom/claude-initial-thoughts.md):** `nextBytes(n): Bytes`.
- **RFC 666** would check `deeply-immutable`'s `@imu`.

## Open issues

- **The sign-offs** under *Decisions*.
- **A byte order chosen at run time.** TIFF, ELF, and pcap read theirs from a header byte, so each read would be an `if` on it. A reader constructed with an order, whose `readU16()` and the like read in it, covers them in std without an `Endian` enum in core; how its order is given (a Boolean, two reader classes, or an enum of std's own) is open.
- **`InvalidUtf8`'s offset.** RFC 164's `core-std-errors` gives core's errors no fields, so `InvalidUtf8` can't say where the bad sequence starts, though `utf8ValidUntil` knows and an offset echoes no input. Either 164 lets core's errors carry positions, or callers that need one decode with `std/binary`'s help.
- **Wrapping at a library's edge.** Under 164's `one-type-per-throws`, a parser that reads with `BytesReader` and throws its own errors writes `try` only where its own error type is `Truncated`'s, else `r.readU16Be() orelse throw new MyError(…)`, one handler per read. Whether a reader that throws the caller's errors is worth having is open.
- **A misspelled member of a builtin class isn't a typing error:** `new BytesBuilder().appendU16(1)` settles and fails only when run (`order-written`); filed on its own.
- **A strict `toUtf8`:** `toUtf8` writes a lone surrogate as U+FFFD without a word (`utf8-conversions`); a variant that throws instead, for the hosts whose strings can hold one.
- **Size of the core bodies:** each module that calls an unconnected member gets its own copy of the body and what it calls (C++'s `core-numbers` golden holds the three f32 bodies as statics); *Benchmarks* measures their speed only.
- **C++'s f32 body** about 35% slower than the `Int64` formulation.
- **Unsigned 64-bit arithmetic** beyond `std-binary`'s helpers, which rely on `Int64`'s `+`, `-`, and `*` wrapping modulo 2^64.
- **`Bytes` as a `MapKey`,** once RFC 670 decides hashing: either a backend converts keys where its bytes compare by identity (D8's rationale), or `Bytes` stays out and std gets a map keyed by bytes; **ordering** (`<` on `Bytes`, over the proposed `compare`).
- **Streams,** with I/O and [RFC 674](../674-pluggable-effects/)'s effects.
- **Shared memory between runtimes,** after RFC 665.
- **Text encodings besides UTF-8:** a std module if a library needs one.

## Evidence from hosts

- **Java (JDK 21):** Java's lossy decoder gives one U+FFFD for `ED A0 80` where maximal subparts give three, so Java runs core's lossy body; its strict decoder matches every case. Java's narrowing rounds to nearest and overflows to infinity [3].
- **Python (CPython 3.12):** `bytes.decode(..., "replace")` matches maximal subparts on every case in `bytes`; `struct` raises when packing a value past binary32's range as `'f'`.
- **Lua (5.4, LuaJIT 2.1):** `string.pack` is 5.3 and later [9], LuaJIT and 5.1 lack it [10], and 5.4's `"f"` is a plain C cast [10], so typed access is arithmetic.
- **.NET:** since .NET Core 3.0, `UTF8Encoding` substitutes U+FFFD per maximal subpart [19]; the C# spec says `double` to `float` rounds to nearest and overflows to infinity [18].
- **Rust and the interpreter:** `String::from_utf8_lossy` gives Table 3-11's four U+FFFD.
- **JavaScript (Node 18):** `TextDecoder` matches maximal subparts; `TextEncoder` replaces lone surrogates.

## Appendix: where things are

- **Core:** `lib/core/bytes.temper.md`; `String`'s members and the private UTF-8 helpers in `strings.temper.md`; `Float64`'s in `numbers.temper.md`; `hex` and `panic` in `language.temper.md`.
- **Interpreter:** `crates/temper-frontend/src/interp/bytes.rs`.
- **std:** `lib/std/binary/binary.temper.md`.
- **Runtimes:** C++ `runtime/temper-core/bytes.hpp`, C# `Bytes.cs`, Java `Core.java`, JavaScript `bytes.js`, Lua `init.lua`, Python `temper_core`, Rust `src/bytes.rs`; each backend's `connected.rs` table.
- **Core bodies:** `crates/temper-frontend/src/to_tmpl_bodies.rs` (translates core's bodies to a tmpl program once) and `crates/temper-tmpl/src/core_bodies.rs` (copies them into a program); a build asks for bodies in place of connections through `host.core_bodies`.
- **Docs:** the language reference's `docs/language/types.md` and `builtins.md`, `docs/std/binary.md` and its row in `docs/std/README.md`, `docs/backends/README.md`'s "Binary data", and `docs/release-notes/unreleased.md`.
- **Benchmarks:** `benchmarks/bytes/bytes.temper.md` (i32, u32, i64, and f64 reads, builder appends and sets, f32 and f64 appends, a concat of slices, UTF-8 appends and round trips, lossy decoding of valid and invalid input, hex and base64 round trips, and exports that only read or that keep 1 MiB) with a hand-written host program per backend (`bench.mjs`, `Bench.java`, `Bench.cs`, `bench.py`, `bench.lua`, `bench.rs`, `bench.cpp`), each run by its backend's ignored `tests/bench.rs`. Every host program times eleven workloads: i32 and u32 reads, the two exports, builder and f32 appends, UTF-8 round trips, the two lossy decodes, and hex and base64; JavaScript's and Lua's also time f64 and i64 reads and UTF-8 appends, Lua's f64 appends, and Rust's builder sets and the concat of slices. Each workload runs once each way to warm up and to check both give the same value, then for several rounds alternating which side goes first, so background load hits both alike.

## Sources

1. Python: [struct](https://docs.python.org/3/library/struct.html), [codecs error handlers](https://docs.python.org/3/library/codecs.html), [int.from_bytes](https://docs.python.org/3/library/stdtypes.html).
2. [Node Buffer](https://nodejs.org/api/buffer.html).
3. Java: [JLS 5.1.3](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html#jls-5.1.3), [Float](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Float.html), [CharsetEncoder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/charset/CharsetEncoder.html).
4. Java: [Arrays](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html).
5. .NET: [BinaryPrimitives](https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary.binaryprimitives), [ReadOnlyMemory](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1), [SequenceEqual](https://learn.microsoft.com/en-us/dotnet/api/system.memoryextensions.sequenceequal).
6. ECMAScript: [ArrayBuffer and DataView](https://tc39.es/ecma262/multipage/structured-data.html), NumericToRawBytes.
7. [WHATWG Encoding](https://encoding.spec.whatwg.org/).
8. C++: [implicit conversions](https://en.cppreference.com/w/cpp/language/implicit_conversion).
9. Rust: [f32](https://doc.rust-lang.org/std/primitive.f32.html), [String::from_utf8_lossy](https://doc.rust-lang.org/std/string/struct.String.html#method.from_utf8_lossy); Lua: [5.3 manual 6.4.2](https://www.lua.org/manual/5.3/manual.html#6.4.2).
10. Lua: [lstrlib.c](https://www.lua.org/source/5.4/lstrlib.c.html), `str_pack`'s `Kfloat` case; [LuaJIT extensions](https://luajit.org/extensions.html).
11. Lua: [5.1 manual 2.2](https://www.lua.org/manual/5.1/manual.html#2.2).
12. [Haxe Bytes](https://api.haxe.org/haxe/io/Bytes.html); [Kaitai Struct](https://kaitai.io/).
13. Unicode 18.0, [chapter 3](https://www.unicode.org/versions/Unicode18.0.0/core-spec/chapter-3/), Table 3-7 and Tables 3-8 to 3-11, U+FFFD substitution of maximal subparts.
14. [RFC 3629](https://www.rfc-editor.org/rfc/rfc3629).
15. [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648): Tables 1 and 2, section 3.5, section 10's vectors.
16. [LEB128](https://en.wikipedia.org/wiki/LEB128): 624485 is `E5 8E 26`.
17. [Protocol Buffers encoding](https://protobuf.dev/programming-guides/encoding/): varints (150 is `96 01`, at most ten bytes) and ZigZag's table.
18. C#: [explicit numeric conversions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/conversions#1033-explicit-numeric-conversions).
19. [dotnet/docs#13547](https://github.com/dotnet/docs/issues/13547), .NET Core 3.0's UTF-8 U+FFFD substitution change.
