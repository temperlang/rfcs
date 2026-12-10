# Proposal: Binary data

Status: Draft. Every decision below is a proposal awaiting the team's sign-off (*Decisions*).

Discussion at https://github.com/temperlang/temper/issues/663

## Abstract

A Temper library can't read or write bytes today. This proposal adds:

- **`Bytes`**, one immutable byte sequence in core, held as each host's own bytes type (`byte[]`, `Uint8Array`, `bytes`, a Lua string, ...);
- **`BytesBuilder`**, its builder, as `StringBuilder` is `String`'s;
- **typed reads and writes at `Int` offsets**, the width (u8 to u64, f32, f64) and byte order in the member's name, the value in an existing numeric type, so Temper gains no new numeric types;
- **UTF-8** between `String` and `Bytes`, strict and lossy, with the same output on every backend;
- **`hex"..."` literals**, checked at compile time;
- **copies at the host boundary** where host code could otherwise change bytes a library keeps;
- **`std/binary`**: a reader that treats short or bad input as data, hex, base64, LEB128 and zigzag varints, and unsigned `Int64` helpers;
- two core additions it needs: **`Float64`'s bit members** (binary64 and binary32 bits, and rounding to binary32) and **`panic(message)`**.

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

| | Question | Proposed | Main alternative |
|---|---|---|---|
| D1 | Name | `Bytes`, `BytesBuilder` | `Blob`, as RFC 670 writes; in JavaScript, `Blob` is a different, asynchronous Web API type |
| D2 | Where | core, connected like `String`; the rest in `std/binary` | all of it in std |
| D3 | Fixed-width numbers | widths on the accessors; values in `Int`, `Int64`, `Float64`; u32 and u64 in `Int64` on every backend | new types `UInt8` ... `UInt64`, `Float32`; u32 as `Float64` or `Int` bits on JavaScript |
| D4 | A slice type | none: `slice` returns `Bytes`, clamped as `List.slice` | `BytesSlice`, as RFC 670's `BlobSlice` |
| D5 | Byte order | paired names, `getU16Be`/`getU16Le`, permanently | an `Endian` enum argument |
| D6 | Failures | misuse panics; bad input fails as data (`throws Bubble` today) | everything panics, or everything is data |
| D7 | Mutable host arrays | copies at the host boundary, only where escape analysis says one is needed (B14) | trust host code; or copy on every exported call |
| D8 | Equality | `==` compares contents; not a `MapKey` | identity |
| D9 | UTF-8 | strict and lossy; lone surrogates as U+FFFD; output identical everywhere | each host's own behavior |
| D10 | Literals | `hex"de ad"`, a builtin tag, checked at compile time, built once per module | `fromHex` at run time only |

Sign-offs this needs from the team:

- **D1, `Blob` to `Bytes`,** which RFC 670 would follow.
- **D5, paired names for good,** with no `Endian` enum later; RFC 664's `@be`/`@le` spelling follows from it.
- **D3, u32 as `Int64`,** with its JavaScript cost documented rather than a second accessor.
- **D7, the boundary rule** and its interim exceptions (B14), which RFC 676 would share for `List`.
- **D6's mapping** onto whichever RFC 164 candidate is chosen (*Dependencies*).
- From RFC 664: **"struct types" become codecs**, and **its decorator spelling**.

### Specification

Each rule names its tests: settle cases in the compiler's `crates/temper-frontend/tests/settle/bytes.cases`, quoted by name; the testkit programs in `crates/temper-be-testkit/programs/` (`bytes`, `bytes-matrix`, `bytes-host`, `binary-std`, `core-numbers`, `errors`), which every backend's functional test translates and runs against one expected log; and the tests named.

#### B1. `Bytes`

An immutable sequence of bytes, each an `Int` from 0 to 255, declared in `lib/core/bytes.temper.md` as `@connected @imu @mayDowncastTo(false)`, extending `Equatable<Bytes>`, with a private constructor. Members: `length`, `get(index)` (also `b[index]`), `slice(begin, end)`, the static `Bytes.concat(parts: Listed<Bytes>)`, `==`, and B3's reads. `slice` clamps (D4); an end before the begin gives empty bytes. Bytes are made by a builder, a literal (B8), a conversion (B7), or a host.

*Tests:* "Bytes has no public constructor", "length, get, slice, concat, and == by content"; `bytes`' first two lines.

#### B2. `BytesBuilder`

Appends and overwrites: `length`, `append(bytes)`, `appendUtf8(text)`, `toBytes()`, and B3's appends and sets. `toBytes()` is a snapshot: later changes don't reach it, and the builder stays usable. There's no `clear`.

*Tests:* "builder snapshots, and stays usable"; `bytes` "Builder snapshots, and backfilling a length".

#### B3. Width and order are in the name; the value is an existing type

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

u64 values of 2^63 and above read as negative `Int64`s with the same bits; `std/binary` compares, divides, and prints them as unsigned (B15).

*Tests:* `bytes` "Every width, both byte orders, at their bounds" and "Reads give the same values back".

#### B4. Byte order is always written

In the name: `Be` or `Le` on every multi-byte member, none on one-byte ones. There's no default and no native order.

*Tests:* "a multi-byte read names its byte order" (`appendU16` doesn't exist; that's a run-time failure, not a typing error: *Open issues*); `bytes`' mirrored lines (`12343412`, `ffffffff04030201`).

#### B5. The same bits on every backend

- **Out of range is a bug, and panics** with core's messages: an access whose span isn't within `length` says `index N out of bounds for length M` (`N` the offset if it's negative or past the end, else `M`); a value outside its width's range says `value 300 out of range for u8`. Every runtime checks the span before the value, so a set with both wrong panics with the index message.
- **f32 writes round to nearest, ties to even,** and values past binary32's range become infinities of the same sign (B17).
- **NaN writes as `7FC00000` (f32) and `7FF8000000000000` (f64),** so NaN payloads don't round-trip; every other value does.
- **-0.0 keeps its sign; reads are exact.**

*Tests:* "a read past the end panics with core's message", "a value outside its width panics"; `bytes` "f32 writes round to nearest, ties to even, and overflow to infinity", the f64 lines, and its last section, which ends in `index 5 out of bounds for length 1` for `setU8(5, 300)` on one byte.

#### B6. Valid UTF-8 is Unicode's Table 3-7

[13] (RFC 3629's [14]): no overlong forms, no encoded surrogates, nothing above U+10FFFF.

#### B7. Converting

`text.toUtf8(): Bytes`, `String.fromUtf8(bytes): String throws Bubble` (strict), and `String.fromUtf8Lossy(bytes)`.

- `toUtf8` writes a lone surrogate as U+FFFD (`EF BF BD`). Only hosts whose strings are UTF-16 units or code points (JavaScript, Java, C#, Python) can hold one. On UTF-8 hosts (Lua, C++, Rust, the interpreter) a Temper string can't, so `toUtf8` is the string's own bytes.
- `fromUtf8` fails as data on anything B6 rejects.
- `fromUtf8Lossy` writes one U+FFFD per maximal subpart, Unicode's best practice [13].
- No byte order mark is added or removed.

Both decoders have Temper bodies in `strings.temper.md`, over private `utf8ValidUntil` and `utf8SequenceLength` (Table 3-7), and one bodiless primitive, `fromValidUtf8(bytes, begin, end)`, that copies an already validated range with the host's own decoder (*Implementation*).

*Tests:* "strict UTF-8 fails as data, lossy replaces"; `bytes`' UTF-8 lines: 1- to 4-byte forms round-trip; `C0 AF`, `ED A0 80`, `F4 90 80 80`, and `E2 82` fail strictly and decode lossily to two, three, four, and one U+FFFD; Table 3-11's `E1 80 E2 F0 91 92 F1 BF 41` decodes to four U+FFFD and then `A`; the `String.fromUtf8` and `fromUtf8Lossy` cases of `crates/temper-frontend/tests/core_bodies.rs`.

#### B8. `hex"..."` is a constant `Bytes`

Pairs of hexadecimal digits, either case, with spaces between pairs, as a builtin tag (`hex` in `language.temper.md`). A digit without its pair, a space inside a pair, any other character, or an interpolation is a compile error at that character or interpolated expression. The interpreter builds each literal once as well. Settled, it's `hex` applied to its digits; tmpl holds it as a bytes literal, which each backend hoists to one module-level constant in its own form, so it's never rebuilt per evaluation (JavaScript `Uint8Array.of(1, 2)`, Python `bytes([1, 2])`, Java `new byte[] { 1, 2 }` in the module's static initializer, Lua a string literal of decimal escapes, split into `table.concat` pieces when long). A library's own `hex` shadows the tag, as any builtin's name.

*Tests:* "hex literals: digits of either case, spaces between pairs", "hex literal error: an odd count of digits", "... a space splitting a pair", "... a character that's no hex digit", "... interpolation"; `bytes` "A hex literal equals the bytes built"; the `bytes-host` goldens.

#### B9. Equality is by content

`a == b` is core's `Bytes.eq`, connected to the host's comparison (`Arrays.equals`, `SequenceEqual`, a loop in JavaScript, vector `==` in C++). `Bytes` isn't a `MapKey`.

*Tests:* "Bytes isn't a map key"; `bytes`' second line.

#### B10. Connected, and not downcast

`x is Bytes` from `AnyValue` is an error, as for `String` (a Lua string can't be told from one).

*Tests:* "x is Bytes from AnyValue is an error".

#### B11. Deeply immutable

`Bytes` is `@imu`; `BytesBuilder` isn't. Top-level safety ([RFC 666](../666-top-level-safety/README.md)) isn't implemented, so nothing checks it yet; B14 keeps host code from breaking it, but for its known gaps.

#### B12. Bugs panic; bad input fails as data

Core's accessors panic on misuse (B5). Input from outside (invalid UTF-8, a truncated read, a bad digit, bad padding, a varint too long, a zero divisor) fails as data, which is `throws Bubble` today. `std/binary` fails through one private helper per reason (B15), so changing what a failure is touches one place per reason (*Dependencies*).

*Tests:* B5's panics; `binary-std`'s failing reads and decoders.

#### B13. Host types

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

#### B14. Copies at the host boundary

Where host code could change bytes a library keeps, or bytes it was given back, it gets a copy. The guarantee, which the known gaps below fall short of: no host code can change a `Bytes` value that Temper code holds, except by changing an array during the very call that passes it. One tmpl lowering, `temper_tmpl::boundary::lower`, does it before naming, driven by each backend's `BOUNDARY` table of host-mutable types in its `connected.rs`:

| Backend | Copy in | Copy out |
|---|---|---|
| JavaScript | `bytesCopy` (`new Uint8Array(x)`) | the same |
| Java | `x.clone()` | the same |
| C# | `BytesSupport.Copy` (`Clone()`) | the same |
| Python | `bytes(x)`, which takes a `bytearray` or `memoryview`; every `Bytes` member also takes any bytes-like object as given | none: `bytes` can't change |
| C++ | `Bytes::fromHost`, a new vector | none: a `const` vector can't be changed through the pointer it gets |
| Lua, Rust | none: host bytes are immutable | none |

- **Only where needed,** by escape analysis in the model of [RFC 693](../693-escaping-fns/tom/claude-thoughts.md#how-its-checked): a flow-insensitive graph of locals, results, the heap, and "escapes". A value escapes when it's stored in a field, a module value or static, yielded, captured by a function literal, put into a container that may be kept state, or passed to a call the analysis can't follow: virtual, connected, a function value, or a call into another library, std included. A core member's `Bytes` argument keeps nothing; its other arguments are contained in its receiver, and a function literal or reference given to a core member receives what that member contains. Results of calls the analysis can't follow, of function values, and of `await`, and bytes literals, count as kept state. A parameter is copied in only if it may escape. A result is copied out only if it may alias kept state (the heap, or an escaping parameter). An export that only reads its argument, or gives it straight back, copies nothing.
- **Host-facing wrappers.** An exported function, or a public method of an exported class or interface, that needs a copy becomes a wrapper under its own name, which copies and calls the body, now `nameInner` and no longer exported. Calls within the library, from other modules too, still go to the body and never copy.
- **Public fields** of exported classes become a private `nameStored` field with a getter that copies out, and for a `var`, a setter that copies in; the library's own reads elsewhere go through them.
- **Lists:** a `List<Bytes>` or `Listed<Bytes>` (and `Bytes?`) is copied element by element (`listedMap`).
- **Calls into exported interfaces,** which host code may implement, copy `Bytes` arguments out, each where it is, in order.
- **Interim exception:** constructors, generic functions, and interface members copy in their own bodies (the parameter reassigned first thing, each returned value copied), so calls of them from inside the library copy too. Interface members aren't wrapped, so implementations override the member the library calls.
- **Known gaps:** a body called from another module stays exported; a method's body stays public if anything outside its class calls it (`bytesInner` in the JavaScript golden); virtual calls to the library's own implementations of its exported interfaces copy; `Map<K, Bytes>` isn't covered; an exported module `let` or `var` of type `Bytes`, and a public static, reaches host code uncopied (`boundary.rs`'s `plans` and `public_fields` look at functions, methods, and instance fields only), and since a hex literal is one constant per module (B8), a host write to one changes every use of that literal in its module; the results of host-implemented interface methods aren't copied in. The analysis is context-insensitive, so a helper that both stores and returns its argument makes every caller's argument escape: safe, but it can copy where nothing is kept.
- **Not covered by design:** host code changing an array during the very call it passed it to is the host's bug (*Documentation*).

*Tests:* `crates/temper-be-testkit/tests/boundary.rs`, each validating the lowered program: `calls_between_modules_copy_nothing` (two modules: the wrapper copies once, the call between modules goes to the body, a read-only export gets no wrapper), `a_returned_literal_is_copied_out`, `what_a_kept_builder_holds_is_copied_in`, `what_std_is_given_is_copied_in`, `what_a_lambda_keeps_of_a_list_is_copied_in`, `an_interface_method_copies_in_its_body`, `nested_host_calls_copy_each_argument`, `a_nullable_argument_is_copied_in_its_place`; the `bytes-host` program, whose exports keep, give back, and pass on bytes (`keep`, `keepMaybe`, `held`, `heldIf`, `same`, `keepAll`, `decoded`, `Box`, `Packet`'s public field, `Sink`), with host code that changes what it passed and was given and checks the library's bytes: JavaScript `tests/host/bytes.mjs`, Java `tests/host/BytesHost.java`, Python `tests/host/host_bytes.py`, C# `tests/host/BytesHost.cs` (by `tests/host_bytes.rs`), and C++ `tests/host/bytes.cpp` (with AddressSanitizer and UndefinedBehaviorSanitizer, by `tests/host_bytes.rs`); and each backend's goldens.

#### B15. `std/binary`

`lib/std/binary/binary.temper.md`, all Temper, no connected members:

- `BytesReader(bytes, position = 0)`, its bytes private: `position`, `remaining`, `readU8()` ... `readF64Le()` as B3, `readBytes(count)`, `skip(count)`, `readUleb128()`, `readZigzag()`. A read past the end fails as data and leaves `position` where it was; a negative count or a position outside the bytes panics.
- Hex: `toHex(bytes)` (lower case, from a digit table), `fromHex(text)` (either case, no spaces, an even count).
- Base64, RFC 4648 [15], in one pass: `toBase64`/`fromBase64` (standard alphabet, padded) and `toBase64Url`/`fromBase64Url` (URL alphabet, unpadded). Decoders are strict: they reject characters outside the alphabet, whitespace, padding other than encoding gives, and leftover bits that aren't zero (which RFC 4648 section 3.5 lets a decoder do).
- Varints: `appendUleb128(builder, v)`, `appendZigzag(builder, v)`, `zigzagEncode`, `zigzagDecode`, on `Int64` bits. A varint longer than ten bytes, or whose tenth byte holds more than one bit, fails.
- Unsigned `Int64`: `compareUnsigned`, `divUnsigned`, `remUnsigned` (both fail on a zero divisor), `toUnsignedString`.
- Failures through private helpers, one per reason: `truncated`, `badDigit`, `badPadding`, `varintTooLong`, `zeroDivisor`.
- RFC 664's decorator names, exported as string constants (a stopgap: RFC 664's open issues).

*Tests:* `binary-std`: RFC 4648 section 10's base64 and base16 vectors for every prefix of "foobar" [15]; strict base64 rejecting whitespace, short and long padding, data after padding, non-zero leftover bits, the URL alphabet's `_` in standard input, and one leftover character; `FF FE` as `//4=` and `__4`; LEB128's 624485 as `E5 8E 26` [16] and protobuf's 150 as `96 01` [17]; all-ones as ten bytes; zigzag's table [17]; a varint too long and one truncated, each leaving the reader where it was; a short typed read leaving the position; and the unsigned helpers at 0xFFFFFFFFFFFFFFFF.

#### B16. One encoding everywhere

The `bytes-matrix` program writes every width, both byte orders, at the edges of each range, f32 and f64 at zero, -0.0, one third, the largest finite, the least normal and subnormal values, the infinities, and NaN, and a UTF-8 corpus from U+0000 to U+10FFFF around each length's bounds and the surrogate gap, logging each group as hex; checks them against the same bytes as hex literals; reads those back, integers by value and floats by writing them again bit for bit; and logs `toFloat32Bits` and `roundToFloat32` at B5's edges. Every backend's log is compared with one expected log, so each writes what every other writes and reads what each writes.

#### B17. `Float64`'s bits

`toBits(): Int64` and `Float64.fromBits(bits: Int64)` (binary64, exact; every NaN's bits are `7FF8000000000000`, as B5 writes them); `toFloat32Bits(): Int`, the binary32 bits B5's rounding gives (NaN as `7FC00000`); `Float64.fromFloat32Bits(bits: Int)`, exact; and `roundToFloat32()`, the nearest binary32 value as a `Float64`. The last three have Temper bodies in `numbers.temper.md` that use only `Float64` and `Int32` arithmetic, so they're the same on every backend and need no host float32 conversion; the f32 accessors of B3 have bodies over the i32 ones and these.

*Tests:* `core-numbers` "`Float64.toBits` and `fromBits`" (1.5, -0.0, the least subnormal, infinity, NaN); `bytes-matrix`' last two lines; the `Float64.toFloat32Bits`, `roundToFloat32`, `fromFloat32Bits`, and f32 accessor cases of `core_bodies.rs`, over 19 edge values and 13 bit patterns.

#### B18. `panic(message)`

`panic` takes an optional `String` message, which a backend's panic carries in its own form (Java `AssertionError(message)`, Python `BaseException(message)`, C# `Environment.FailFast(message)`). tmpl's `Panic` has an optional message for it. RFC 664's checks use it.

*Tests:* `errors` "A panic with a message ends the run, saying it" (`stopped: 3 reasons`); `builtins.cases` "panic takes an optional String message".

### Proposed, not built

- **B14's rest:** closing its known gaps, those a library is likeliest to meet first: `Map<K, Bytes>` (a cache keyed by name), exported module values and statics, copying in results of host-implemented methods, then the over-copying ones (inner functions private across modules, methods' bodies always private, constructors and generic functions as wrappers, devirtualized calls to own implementations not copying, per-call-site results); and the same lowering for `List` (*Effect on other RFCs*, 676).
- **JavaScript reads within 2 times of hand-written code:** the gap left is a call and a bounds check per read; inlining reads into the loop, or one check hoisted out of it, is the translator's work.
- **Unsigned 32-bit values in an `Int`:** `std/binary` helpers that read an `Int`'s bits as a u32 (`toUnsigned64(i: Int): Int64`, `compareUnsigned32`, `divUnsigned32`, `remUnsigned32`, as B15's are for `Int64`), so a checksum or hash reads `getI32Be` and never makes an `Int64`, which on JavaScript is a `bigint` per value (D3).
- **Members real formats reach for first:** `BytesBuilder.appendBetween(bytes, begin, end)`, a range without a `slice` first, as `StringBuilder.appendBetween` is; `Bytes.indexOf(needle, from)`, `startsWith(prefix)`, and a lexicographic `compare(other): Int`; `BytesReader.peekU8()`, and `BytesReader.slice(count)`, a reader over the next `count` bytes that moves this one past them, for chunked formats (PNG's chunks, RIFF, protobuf's submessages); and a capacity hint, `new BytesBuilder(capacity)`, which a backend may ignore.
- **First consumers:** `std/net` byte bodies, RFC 691's `nextBytes`, a CRC32 or SHA-256 in Temper.

### An example

A length-prefixed record: write a header, backfill its length, read it back.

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
  let length = r.readU16Be();            // fails if short
  r.skip(length - 4);
  r.readI32Be()
}
```

### What host code writes

From the host tests and goldens named in B14 (the `bytes-host` program's `keep(data: Bytes)`, `held(): Bytes`, and class `Box`), and RFC 664's `layouts` goldens for a layout `Ihdr`:

| Backend | Bytes in | Bytes out | A builder | A layout |
|---|---|---|---|---|
| JavaScript | `keep(new Uint8Array([1, 2, 3]))` | `held()` is a `Uint8Array`, a copy | the runtime's `BytesBuilder`: `b.append(u8)`, `b.toBytes()` | `Ihdr.decode(bytes, 0)`, `ihdr.encode()`, `Ihdr.byteSize`; a failure throws |
| Java | `BytesHostGlobal.keep(new byte[] {1, 2, 3})` | `byte[]`, a copy | `Core.BytesBuilder` | `Ihdr.decode(bytes, 0)`, `ihdr.encode()`, `Ihdr.byteSize`, `ihdr.getWidth()` |
| C# | `BytesHostGlobal.Keep(new byte[] { 1, 2, 3 })` | `byte[]`, a copy | `new BytesBuilder()`, `Append(span)`, `ToArray()` | `Ihdr.Decode(bytes, 0)`, `ihdr.Encode()`, `Ihdr.ByteSize`, `ihdr.Width` |
| Python | `keep(b"...")`, or a `bytearray` or `memoryview`, copied | `bytes`, uncopied | `bytearray` | `Ihdr.decode(b, 0)`, `ihdr.encode()`, `Ihdr.byte_size`, `encode_to(value, out)` |
| C++ | `bytes_host::keep(std::make_shared<std::vector<uint8_t>>(...))`, copied | `std::shared_ptr<std::vector<uint8_t> const>` | `std::shared_ptr<std::vector<uint8_t>>` | as any class's statics (`layouts.cpp` golden) |
| Rust | `Arc<[u8]>` | `Arc<[u8]>` | `Arc<RwLock<Vec<u8>>>` | as any class's (`layouts.rs` golden) |
| Lua | a string | a string | the runtime's | as any class's (`layouts.lua` golden) |

A layout's decode failure reaches host code as the backend's failure for `throws Bubble`, and its range checks as the backend's panic (B18).

## Rationale

**D1, `Bytes`.** Python, Rust, Kotlin, and Haxe say bytes. In JavaScript, `Blob` is a Web API type for file-like, asynchronous data.

**D2, core.** A literal's type (B8) and `String.toUtf8` must be in core; everything a library could write itself (reader, hex, base64, varints) is in std.

**D3, no new numeric types.** Each new numeric type costs literals, operators, conversions, overflow rules, and host mappings on seven backends, and JavaScript and Lua have no native unsigned or narrow integers. The cost is no unsigned arithmetic, which B15's helpers cover, and a `bigint` per u32 read on JavaScript (*Benchmarks*). One representation per width on every backend beats a faster JavaScript-only shape; code doing bulk 32-bit work reads `getI32` and masks.

**D4, no slice type.** An immutable `Bytes` can share storage on `slice` or copy, and nobody can tell: JavaScript's `slice` shares (`subarray`), Java's and C#'s copy. It clamps both ends to `0` through `length`, as `List.slice` and `String.slice` do: one rule for every `slice` in core.

**D5, paired names.** Every call names its order, there's no argument to get wrong, and each name maps to one host call with no branch on the order. An enum argument would add a branch per call on hosts whose accessors are per order, and moving to one later would change every call.

**D6, two kinds of failure.** The caller can always avoid misuse, so it's a bug; input from outside can always be bad, so the caller must be able to handle it.

**D7, copies at the boundary.** `Bytes` promises immutability; a `byte[]` or `Uint8Array` held from a caller breaks that silently. Copying on every exported call would make a read-only export copy a whole argument to take its length, so only what may be kept is copied. RFC 676 proposes the same rule for `List`. C# passes `byte[]`, not `ReadOnlyMemory<byte>`: `byte[]` converts implicitly where host code wants a `ReadOnlyMemory<byte>` [5].

**D8, content equality, and no `MapKey` yet.** Two `Bytes` with the same bytes are the same value to a library, whichever host array holds each. *How hosts hold bytes* shows why that doesn't make `Bytes` a `MapKey`: Java and C# compare contents only through a named routine and JavaScript has none, so a host map keyed by the host's bytes compares identity there, and content keys need a key conversion or a wrapper on those backends, which waits on RFC 670's hashing (*Open issues*).

**D9, identical text.** Hosts disagree, as *Evidence from hosts* shows, so leaving it to them would make output depend on the backend.

**D10, literals.** A tag gets its string's raw text, one line, so a literal is pairs and spaces only. It's one constant per module, never rebuilt per evaluation.

**One implementation per algorithm.** Seven runtimes restating UTF-8 validation or float rounding means seven copies to keep in step (RFC 671 lists `near` and `reduceFromIndex`, restated seven times each). A Temper body is checked against the interpreter's natives, translated where no host routine exists, and replaceable by a host primitive where one is faster.

## Compatibility

New names only: `Bytes`, `BytesBuilder`, the builtin tag `hex` (a library's own `hex` shadows it), `String`'s three members, `Float64`'s five, `panic`'s optional message, and `std/binary`. The host types (B13) and B14's wrapper shapes become API, so they belong in each backend's appendix of [RFC 676](../676-host-facing-names/) and in `temper.keep` ([RFC 677](../677-temper-keep/tom/claude-initial-thoughts.md)).

## Implementation

### Where things are

- **Core:** `lib/core/bytes.temper.md`; `String`'s members and the private UTF-8 helpers in `strings.temper.md`; `Float64`'s in `numbers.temper.md`; `hex` and `panic` in `language.temper.md`.
- **Interpreter:** `crates/temper-frontend/src/interp/bytes.rs`.
- **std:** `lib/std/binary/binary.temper.md`.
- **Runtimes:** C++ `runtime/temper-core/bytes.hpp`, C# `Bytes.cs`, Java `Core.java`, JavaScript `bytes.js`, Lua `init.lua`, Python `temper_core`, Rust `src/bytes.rs`; each backend's `connected.rs` table and, for B14, its `BOUNDARY`.
- **B14:** `crates/temper-tmpl/src/boundary.rs`.
- **Core bodies:** `crates/temper-frontend/src/to_tmpl_bodies.rs` (translates core's bodies to a tmpl program once) and `crates/temper-tmpl/src/core_bodies.rs` (copies them into a program).

### One implementation per algorithm

Core members with Temper bodies (`fromUtf8` and `fromUtf8Lossy` over `utf8ValidUntil` and `utf8SequenceLength`; `toFloat32Bits`, `fromFloat32Bits`, `roundToFloat32`; the f32 accessors over the i32 ones) are translated to tmpl once (`to_tmpl::bodies::core_bodies`). The `core_bodies` pass copies a body into a program wherever the program calls a member its backend doesn't connect to a host primitive, and only the bodies reachable from those calls, each module its own copies, then points the calls at the copies. Core's bodies are translated only when a program needs one. `fromValidUtf8(bytes, begin, end)` is the one bodiless primitive the UTF-8 bodies need, connected on every backend to the host's own decode of an already valid range, so valid input runs at host speed.

| Backend | UTF-8 decoders | f32 members |
|---|---|---|
| C++, Lua | bodies | bodies |
| Java | strict connected; lossy body (Java's own lossy decoder gives one U+FFFD where Table 3-8 gives three) | connected |
| JavaScript, Python, C#, Rust | connected | connected |

A build can ask for a body in place of a connection (`host.core_bodies`); the testkit's `-core-bodies` cases do so for every backend, so the bodies run everywhere (goldens `bytes-core-bodies`, `bytes-matrix-core-bodies`, `core-numbers-core-bodies`). No runtime has its own port of these algorithms.

*Tests:* tmpl's `tests/core_bodies.rs` (`only_reachable_unconnected_bodies_are_copied`, `a_build_may_ask_for_bodies_in_place_of_connections`, `nothing_changes_where_every_body_called_is_connected`); the frontend's `tests/core_bodies.rs` (`bodies_agree_with_natives`, `bodies_translate_to_tmpl`, `unconnected_bodies_are_listed`).

### Runtimes

Every runtime checks an access's span before its value. JavaScript checks a span with one unsigned compare (`(offset >>> 0) + size > length`) in plain exported functions; Rust's sets take the builder's write lock once and panic only after releasing it, so a host that catches the panic still has a usable builder.

### Pull requests

Each with its tests:

1. `Float64`'s bit members (B17), bodies and connections.
2. The `core_bodies` pass and the `-core-bodies` cases.
3. `panic(message)` (B18): tmpl, typing, every backend.
4. `Bytes`, `BytesBuilder`, and UTF-8 (B1 to B7, B9 to B13, B16), on 1 and 2.
5. `hex` literals (B8), on 4.
6. The boundary lowering (B14), on 4.
7. `std/binary` (B15), on 4.
8. RFC 664's layouts, on 1, 3, and 7.
9. The benchmark harnesses.

### Benchmarks

Harnesses: `benchmarks/bytes/bytes.temper.md` (typed reads, u32 reads, builder and f32 appends, UTF-8 round trips, lossy decoding of valid and invalid input, hex and base64 round trips, and exports that only read or that keep 1 MiB) with a hand-written host program per backend (`bench.mjs`, `Bench.java`, `Bench.cs`, `bench.py`, `bench.lua`, `bench.rs`, `bench.cpp`), each run by its backend's ignored `tests/bench.rs`. Each workload runs once each way to warm up and to check both give the same value, then for several rounds alternating which side goes first, so background load hits both alike; the comparison is of medians.

- **JavaScript i32 reads** are about 3.4 times hand-written `DataView` code, short of a 2 times goal; the gap is the call and check per read (*Proposed, not built*).
- **JavaScript u32 reads** are about 90 times, a `bigint` each (D3).
- **Read-only exports** don't copy (B14), so their cost is the call's.
- **The core bodies** run within 1.5 times the hand-written runtime code they replace on Lua, LuaJIT, and C++ for valid UTF-8, and within 3 times for invalid input. C++'s f32 body is about 35% slower than an earlier formulation that used `Int64`: open.
- **UTF-8 where connected** runs at the host's speed.

## Testing

- **Settle cases** in `bytes.cases`, one per rule and error.
- **Testkit programs** on the interpreter and every backend, one expected log each: `bytes`, `bytes-matrix`, `bytes-host`, `binary-std`, `core-numbers`, `errors`, and the `-core-bodies` cases.
- **Host tests** of B14 in five backends (B14).
- **Core bodies against natives** (`core_bodies.rs`, both crates).
- **Not yet:** a host test of B14 for Lua and Rust (nothing to copy).
- **Not yet, B14's guarantee as a property:** generated libraries that store, return, pass on, and wrap bytes in lists, each run under a host harness that changes every array it passed or was given once the calls return, checking the library's bytes are as they were; B14's tests today are one per construct.
- **Not yet, differential runs:** random bytes through `fromUtf8Lossy`, the base64 and hex decoders, and the varint reads, and random bit patterns through `toFloat32Bits` and `fromFloat32Bits`, on every backend, comparing each one's output; every case today is picked by hand, and *Evidence from hosts* is where hosts differed.

## Documentation

- **Core's literate docs,** shown on hover: `bytes.temper.md` (each member, the builder example), `strings.temper.md` (the UTF-8 members), `numbers.temper.md` (`Float64`'s bit members, which have no doc comments yet), `language.temper.md` (`hex`, and `panic`, whose doc doesn't mention its message yet).
- **`slice`'s doc:** that it clamps (D4), so a parser that slices past the end gets fewer bytes and no failure, and that `BytesReader.readBytes` is the call that fails.
- **`std/binary`'s literate docs:** each section's prose; its Layouts section has none yet (RFC 664).
- **A how-to, "Binary formats"** (proposed): reading and writing a format with the builder and `BytesReader`, failures, and when an RFC 664 layout fits instead.
- **Host docs per backend** (each backend's docs and RFC 676's appendices): the host types (B13); that bytes passed in may be copied and bytes returned are copies where the host can change them (B14); that changing an array during the call it's passed to is the host's bug; on JavaScript, that u32 and 64-bit values are `bigint`s, about 90 times a plain read, so bulk 32-bit work should read `getI32` and mask; the builder's host members where it's a runtime class.
- **Release notes:** the new names.

## Effect on other RFCs

- **[664](../664-structs/README.md)** builds layouts on B3's names, B17's `roundToFloat32`, and B18's messages.
- **[164](../164-exceptions/README.md):** see *Dependencies* below.
- **[670](../670-type-associated-operators/README.md)** still writes `Blob` and `BlobSlice`; its examples would take `Bytes` and an `Int` offset (D1, D4), as RFC 664's `BinaryCodec<T>` sketch does.
- **[50](../50-enum-types/README.md):** no `Endian` enum (D5).
- **[671](../671-core-cleanup/README.md):** its open issue "Runtimes restating core's bodies" waited on tmpl translating core's bodies; the `core_bodies` pass does, so `near` and `reduceFromIndex` could follow.
- **[676](../676-host-facing-names/tom/claude-backend-studies-summary.md#defensive-copies-at-the-boundary):** B14 is the first built boundary pass, shaped for `List`'s defensive copies to reuse (its types come from a table, and list shapes are already handled); B13 goes in each backend's appendix; and `BytesBuilder` is a runtime type in the JavaScript, Java, and C# host APIs, which 676's "the runtime is never named" principle would weigh.
- **[693](../693-escaping-fns/tom/claude-thoughts.md):** B14's escape rules are its five, applied to values; a callee's non-escaping marks would let B14 follow more calls.
- **[698](../698-semi-after-block/tom/claude-distilled-spec.md):** under R8, `std/binary`'s `skip` drops `take(count)`'s `Int` and would write `_ = take(count);`; the core bodies this RFC adds drop no non-`Void` result.
- **[657](../657-tempest/tom/claude-issue-pr-triage.md):** issue #554 (`Float64.toString` differs by backend), which `bytes-matrix` avoids by comparing floats' bits.
- **[691](../691-random/tom/claude-initial-thoughts.md):** `nextBytes(n): Bytes`.
- **[665](../665-actors/README.md):** its `ByteCodec` and RFC 664's `BinaryCodec<T>` name one thing, an encoder and decoder over `Bytes`; one name should go, so 663, 664, 665, and 670 share one family (D1).

### Dependencies

- **RFC 164.** Data failures here are `throws Bubble`, which both of RFC 164's candidates remove. Under **declared errors**, `String.fromUtf8` would throw a core error (an `InvalidUtf8` under `CoreError`) and `std/binary` its own root (as `BinaryError`, with `Truncated`, `BadDigit`, `BadPadding`, `VarintTooLong`, `ZeroDivisor`), each helper becoming `throw new X()`. Under **option 0**, each would return null: `fromUtf8` and the decoders `T?`, the reader's reads `T?` too. Either is mechanical: each failure is one call of one private helper per reason. Misuse stays a panic under both. What each failure would carry is *Failures under RFC 164*, below.
- **RFC 666** would check B11's `@imu`.

### Failures under RFC 164

A bare failure says the input is bad and not where, which is what a caller parsing 40 KB needs first. Each failure knows its position when it fails (`utf8ValidUntil` returns it; the reader holds `position`), and a position is no part of the input, so an error may carry it without echoing data.

| Failure | From | Declared errors: fields | Option 0 |
|---|---|---|---|
| `InvalidUtf8` | `String.fromUtf8` | `offset` of the first bad sequence | `String?` |
| `Truncated` | `BytesReader`'s reads | `offset`, `needed`, `available` | `T?` for each read |
| `BadDigit` | `fromHex`, the base64 decoders | `offset` | `Bytes?` |
| `BadPadding` | the base64 decoders | `offset` | `Bytes?` |
| `VarintTooLong` | `readUleb128`, `readZigzag` | `offset` | `Int64?` |
| `ZeroDivisor` | `divUnsigned`, `remUnsigned` | none | `Int64?` |

Under option 0 the position is lost with the reason, and every typed read's result is nullable, checked at each call of a parser's inner loop. Binary parsing is a case RFC 164's decision should weigh on its own, not only a consequence of it.

## Open issues

- **The sign-offs** under *Decisions*.
- **B14's gaps** (*Proposed, not built*), and whether a library should be able to mark a parameter as only read where analysis can't tell. Closing the exported-value gap is a host API question: a copying accessor makes what host code read as a value a function, and other libraries read it as a value too (RFC 676).
- **The `U64Bits` accessors,** six members (`get`, `append`, and `set`, in both orders) that every runtime connects to the i64 member's own function (each backend's `connected.rs`). Dropping them would have RFC 664's `@u64` use the i64 accessors; keeping them has the name say the value is unsigned bits.
- **A strict `toUtf8`:** `toUtf8` writes a lone surrogate as U+FFFD without a word (B7); a variant that fails as data instead, for the hosts whose strings can hold one.
- **Size of the core bodies:** each module that calls an unconnected member gets its own copy of the body and what it calls (C++'s `core-numbers` golden holds the three f32 bodies as statics); *Benchmarks* measures their speed only.
- **JavaScript reads:** i32 short of 2 times hand-written; u32 a `bigint` each (D3).
- **C++'s f32 body** about 35% slower than the `Int64` formulation.
- **Bugs:** JavaScript's `orelse` is a bare `catch`, so it catches panics, including B5's and B18's, where Java, C#, and Python let them pass; `Float64.toString` differs across backends at extreme values (#554 above); C#'s hoisting can move a read of a module `var` past a write in an `orelse`; typing doesn't report a misspelled member of a builtin class (`b.appendU16(1)`), which fails only when run.
- **Unsigned 64-bit arithmetic** beyond B15's helpers, which rely on `Int64`'s `+`, `-`, and `*` wrapping modulo 2^64 (now stated in `numbers.temper.md`, with `core-numbers` lines).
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
