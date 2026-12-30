# Notes on translation hazards and undefined behaviour

Mike S.'s notes, written up by Claude Code (Claude Opus 5.5) on
2026-12-30. A working doc for Temper RFC 663, from a read of this
README, [host-boundary.md](shaw/host-boundary.md),
[tom/claude-review.md](tom/claude-review.md), and the C++, Rust, JS, and
Lua runtimes on temper's `rfc-664-and-663` branch (4902fcad0). Claims
about the runtimes cite their code. Claims about Go, Swift, Dart, OCaml,
PHP, and Ruby are from those languages' documentation and haven't been
run; the tests below would confirm them.

## The standard: Temper code alone never causes undefined behaviour

A Temper library MUST NOT reach undefined behaviour (UB) in any backend
through anything Temper code does. That includes values host code can
legitimately pass: a 3 GiB buffer, or a string its own language allows.
Where Temper panics, as on an out-of-bounds index or a zero divisor,
the translation MUST panic too, on every backend. It MUST NOT rely on
the host doing something that is UB on another host.

Host code that breaks an obligation the docs state, such as B14's, is
outside the standard. On C++ and Go, though, breaking B14 concurrently
is memory-unsafe, not just inconsistent, and the host docs SHOULD say
so.

### What follows for runtimes and translators

- **Checks are explicit, and survive the consumer's build flags.**
  Swift's `-Ounchecked` removes `precondition` and array bounds checks,
  turning out-of-bounds access and overflow into UB; `fatalError`
  stays. OCaml's `-unsafe` removes the checks on `s.[i]` and `a.(i)`;
  explicit comparisons and the `String.get` function stay. Go's
  `-gcflags=-B` removes bounds checks. A runtime MUST check spans
  itself, with a panic that survives these flags, not rely on the
  host's implicit check.
- **Checks are written so they can't overflow.** `width > length - start`
  after checking `0 <= start <= length`, as C++'s `span` and Rust's
  `span_of` do, not `start + width > length`, which wraps near 2³¹ in
  32-bit arithmetic. (JS's `(offset >>> 0) + size` is safe because it's
  a double.)
- **No hoisted or elided checks without a proof.** *Proposed, not
  built* leaves hoisting a check out of a read loop to the translator.
  On JS a wrong hoist gives a wrong value; in C++, or on any backend
  using unchecked access, it's UB. Hoisting MUST be proven, and MUST NOT
  use unchecked access where the proof could be wrong.
- **No type-punned or unaligned loads.** `*reinterpret_cast<uint32_t*>(p)`
  in C++ and `ptr::read` of an unaligned pointer in Rust are UB, and
  Swift's `load(as:)` traps on a misaligned address. Use shifts,
  `memcpy`, `from_be_bytes`, or `loadUnaligned`, as the runtimes do now.
- **Private primitives check their preconditions.** C++'s
  `fromValidUtf8(bytes, begin, end)` doesn't check its range
  (`bytes.hpp`, `at + begin`, `end_pos - begin`); Rust's panics on a bad
  one. Only validated core bodies call it today, but an off-by-one in a
  future body would be an out-of-bounds read in C++. Two comparisons
  make it a panic.

### Temper panics that are UB, or differ, on some host

| Temper panics on | C / C++ | Rust | Swift | Go | OCaml | PHP | Ruby | Dart |
|---|---|---|---|---|---|---|---|---|
| Out-of-bounds index | UB on raw access | panic (UB via `get_unchecked`) | trap; UB under `-Ounchecked` | panic; unchecked under `-B` | exception; UB under `-unsafe` | silent; see below | silent; see below | `RangeError` |
| Zero divisor | UB | panic | trap | panic | exception | `DivisionByZeroError` | `ZeroDivisionError` | exception (native) |
| `Int64.MIN / -1` | UB | panic, in release too | trap | wraps to `MIN` | `min_int` | `intdiv` throws | 2⁶³ (bignum) | wraps (native) |

The core bodies (`float-bits`' f32 members, the UTF-8 helpers) depend
on `Int32` arithmetic that wraps and shifts that mask their count, as
Java and JS do. B17's "the same on every backend" holds only because
each backend lowers those operations to wrapping helpers, as C++'s
`int.hpp` does. The planned backends differ by default:

| Host | Overflow | Shift by ≥ width | What to lower to |
|---|---|---|---|
| Swift | traps; UB under `-Ounchecked` | gives 0 ("smart shift") | `&+`, `&<<` |
| Rust | panics in debug, wraps in release | panics in debug, masks in release | `wrapping_*`, `wrapping_shl` |
| Go | wraps | gives 0 | mask the count |
| OCaml | `Int32` wraps; `int` is 63 bits | unspecified | mask the count; `Int32` ops |
| PHP | becomes a float | gives 0; negative throws | emulate |
| Ruby | grows (bignum) | grows | mask after each op |
| Dart | wraps at 64 bits (native); doubles (web) | 0 (native) | emulate on the web |

**double to float, out of range, is UB in ISO C** unless the
implementation follows Annex F. B13's evidence already sends Lua (5.4's
`string.pack`) and C++ to the Temper bodies for f32. Anything else
implemented by a C cast belongs on that list: OCaml's
`Int32.bits_of_float`, PHP's `pack('g')` and `pack('G')`, and a future
C backend. Those MUST NOT be connected for the f32 members.

## Maximum sizes

**Found:** nothing caps a `Bytes` or `BytesBuilder` length, though
`length` and every offset are `Int`s of 32 bits. Temper code alone can
make a 3 GiB `Bytes` with a builder loop or `Bytes.concat`; host code
can pass one on JS, Python, Rust, and C++.

- **C++, UB:** `Bytes::length` and `Bytes::slice` compute
  `static_cast<int32_t>(bytes->size())`, which goes negative. `slice`
  then clamps `begin` to it and builds `bytes->begin() + begin`, an
  iterator before the vector's start, so `b.slice(0, 10)` is UB.
  `BytesBuilder::length` goes negative the same way.
- **Rust:** `bytes.len() as i32` wraps negative; `out_of_span`'s
  `start.max(len) as i32` gives a wrong message. Not UB.
- **JS:** `length` is a number outside int32, which Temper's `Int`
  doesn't expect. And a negative offset maps to `(offset >>> 0)`, at
  least 2³¹, which passes the check if the array is longer than that,
  reading far from the offset given instead of panicking.
- **Python:** a large `int`. **Java and C#:** arrays can't get that big;
  growing a builder past the host limit throws the host's own error
  (`OutOfMemoryError` on Java), not Temper's.

**Proposal:** a documented maximum length for `Bytes` and
`BytesBuilder`, no larger than the smallest host limit (C#'s
`Array.MaxLength` is 0x7FFFFFC7; Java's practical limit is a little
under `Integer.MAX_VALUE`). Appending or concatenating past it panics
with one message on every backend, and so does copying in a larger host
value at the boundary (`host-boundary.md`'s H1).

What it buys:

- the C++ UB above is gone, and `length` always fits an `Int`;
- the same failure on every backend, instead of each host's own
  allocation error;
- runtimes can do span arithmetic in 32 bits with an overflow-free check
  and no 64-bit special cases;
- RFC 664's `byteSize`, which must already fit an `Int` (L8), has the
  same bound;
- precedent: Protocol Buffers caps a message at 2 GiB for the same
  reason.

## Strings that aren't UTF-8, or aren't scalar values

B7 says that on "UTF-8 hosts (Lua, C++, Rust, the interpreter) a Temper
string can't" hold a lone surrogate, so `toUtf8` "is the string's own
bytes". That holds for Rust only, whose `str` is always valid UTF-8.
Two kinds of host string can hold what a Temper `String` shouldn't:

- **Byte strings that needn't be UTF-8:** Lua strings, C++
  `std::string`, and, among planned backends, Go `string`, PHP strings,
  OCaml `string`, and Ruby strings tagged UTF-8 (`valid_encoding?` can
  be false). `toUtf8` then returns invalid UTF-8, where JS and Java
  would write U+FFFD, and `String.fromUtf8(s.toUtf8())` throws.
- **Code-unit strings that needn't be Unicode scalar values (USVs):**
  JS, Java, C#, Dart (UTF-16), and Python (which can hold surrogates,
  as `surrogateescape` produces). B7 already covers these: a lone
  surrogate writes as U+FFFD. Swift's `String` always holds valid
  Unicode, repairing on construction.

Backend implementors need advice the RFC doesn't give yet. Proposed:

- Each backend's docs MUST say which of the two kinds its strings are,
  and what happens to a string from host code that isn't a sequence of
  USVs.
- `toUtf8` SHOULD give the same bytes on every backend for the same host
  input, so on byte-string hosts it SHOULD replace each maximal subpart
  of invalid UTF-8 with U+FFFD, as `fromUtf8Lossy` does, after a fast
  validity check. The alternative, documenting that `toUtf8` can return
  invalid UTF-8 there, breaks `same-bits`' goal.
- Whether to validate host strings once at the boundary, instead of in
  every member, is wider than this RFC: string length, indexing, and
  comparison have the same question. It belongs with RFC 676's boundary
  work, and these notes only flag it.
- A host's own lossy decoder MUST pass B16's corpus before it's
  connected. Go's don't follow maximal subparts: `strings.ToValidUTF8`
  writes one U+FFFD per run of bad bytes, and `range` over a string one
  per bad byte. Go should use the core body, as Java's lossy decoding
  does.

## JS: detaching and resizing are B14 hazards

JS's `slice` shares the parent's buffer (`bytes.js`,
`b.subarray(…)`). D4 says nobody can tell a shared slice from a copy,
but host code can:

- **Exposure:** a slice's `.buffer` and `.byteOffset` give the whole
  parent buffer, including bytes outside the slice.
- **Detaching:** transferring a buffer, with `postMessage(…, [buf])`,
  `structuredClone(…, { transfer })`, or `ArrayBuffer.prototype.transfer()`,
  detaches every view on it. If a library returns a shared slice and the
  host transfers it, the library's own `Bytes` over the same buffer
  becomes length 0.
- **Resizing:** a length-tracking `Uint8Array` over a resizable
  `ArrayBuffer` changes length when host code resizes the buffer.
- **Sharing:** a view over a `SharedArrayBuffer` can change from another
  thread at any time.

B14 says host code "must not change" bytes; it SHOULD name detaching,
transferring, and resizing as changes, and say that a `Bytes` given out
may share its buffer with others. host-boundary.md's copies would close
most of it; until they're built, `slice` could copy (`b.slice`, not
`b.subarray`) when the result can escape.

## Out-of-bounds semantics, by host

| Language | Read past end | Negative index | Write past end | Catchable? |
|---|---|---|---|---|
| Rust | panic | not possible (`usize`) | panic | `catch_unwind` |
| Go | panic | panic | panic | `recover`; `-gcflags=-B` removes checks |
| Swift | trap | trap | trap | no; `-Ounchecked` removes checks, giving UB |
| Dart | `RangeError` | `RangeError` | `RangeError` | yes, any `catch` |
| OCaml | `Invalid_argument` | same | same | yes; `-unsafe` removes checks on `s.[i]` |
| PHP | warning, gives `""` (`ord("")` is 0) | counts from the end | pads with spaces | n/a |
| Ruby | `getbyte` gives `nil` | counts from the end | `setbyte` raises `IndexError` | yes |
| Lua (today) | `string.byte` gives `nil` | counts from the end | n/a | runtime checks explicitly |

PHP and Ruby need what Lua's runtime already does (`init.lua`,
`temper.bytes_get` checks `byte == nil or index < 0`): explicit checks
on the sign and the length before every access. On PHP, a naive
`ord($s[$i])` reads 0 silently.

**Panics a handler can catch.** Lua's `orelse` catches panics today
(`init.lua`, beside `index_out_of_bounds`; `notes/kotlin-differences.md`),
which B18 ("no handler catches") and D6 don't mention: a misused
accessor inside an `orelse` takes the fallback on Lua and stops the run
elsewhere. On Dart, OCaml, PHP, and Ruby, panics would be ordinary
exceptions, so a translated `orelse` MUST match declared errors only,
and panics need a type it never matches (in Ruby, outside
`StandardError`; in PHP, an `Error` that isn't an `Exception`). On
Swift, a trap can't be caught, so B18's "fails a test alone" needs a
process per test.

## Other per-host hazards

| Host | Immutable bytes | Mutable bytes | Other hazards |
|---|---|---|---|
| C++ | `vector<uint8_t> const`, through that pointer only | `vector<uint8_t>` | data races are UB |
| C# | none built in (`ReadOnlyMemory<byte>` is a view) | `byte[]` | |
| Java | none (`asReadOnlyBuffer()` is a view) | `byte[]` | |
| JS | none (`Object.freeze` on a non-empty typed array throws) | `Uint8Array` | detaching, resizing (above) |
| Lua | string | none | |
| Python | `bytes` | `bytearray`, writable `memoryview` | a `memoryview` whose format isn't `B`: `len` counts elements, and `[i]` gives an element, so `getU8` on `memoryview(array('i', [1000]))` gives 1000. Copy in with `bytes(x)`, or reject such views |
| Rust | `Arc<[u8]>`, `&[u8]` | `Vec<u8>`, `&mut [u8]` | |
| Go | `string` | `[]byte` | a builder snapshot made by reslicing aliases the builder, so a later `set` changes it: copy. Lossy decoding (above) |
| Swift | `[UInt8]` and `Data` held in a `let` (value types, copy on write) | the same in a `var` | `Data` and `ArraySlice` keep the parent's indices, so a slice's first byte isn't `[0]`: rebase. Traps can't be caught |
| Dart | none (`asUnmodifiableView()` is a view) | `Uint8List` | `dart:typed_data` has a `BytesBuilder` class whose `toBytes` and `takeBytes` differ from ours (RFC 676). On the web, `ByteData.getInt64` throws `UnsupportedError`, and ints are doubles |
| OCaml | `string` | `Bytes` | Temper's `Bytes` should be OCaml's `string`, while OCaml's own `Bytes` is the mutable type, a naming trap (D1). The builder MUST NOT hand out its buffer through `Bytes.unsafe_to_string`. `Int64` is boxed |
| PHP | string (value semantics) | none | 32-bit builds have 32-bit ints; `mbstring` is optional |
| Ruby | frozen `String`, binary encoding | `String` | binary data needs the `ASCII-8BIT` encoding: concatenating it with a UTF-8 string that has non-ASCII bytes raises `Encoding::CompatibilityError` |

## Additional test cases

A panic ends a testkit program, so today each backend runs one
out-of-range case (`setU8(5, 300)` on one byte). Proposed, as unit
tests in each runtime, or as one testkit program per case:

- For each accessor family (get, set, append, `getU16Be` through
  `getF64Le`, and `BytesReader`'s reads): offset -1, offset `length`,
  offset `length - width + 1`, and `Int`'s minimum and maximum. Each
  must panic, or for the reader throw, with core's message.
- `slice` with both ends negative, both past the end, and the end before
  the begin.
- Reaching the maximum length by appending and by `concat`, and a host
  value over it at the boundary, each panicking with one message.
- On byte-string hosts: `toUtf8` of a host string holding invalid UTF-8
  (`"\xff"`, a truncated sequence, an encoded surrogate) gives the same
  bytes as on JS.
- JS: a returned slice whose buffer the host transfers, and a
  length-tracking view over a resizable buffer.
- Python: a `memoryview` of `array('i')` passed for `Bytes`.
- C++: the functional tests already run under AddressSanitizer and
  UndefinedBehaviorSanitizer (`host_bytes.rs`); add the cases above
  there, the large-length one with an allocation that fits CI.
- Differential runs (*Testing*, "not yet") SHOULD include random offsets
  and lengths near the edges, not only random bytes.

## Suggested additions to the RFC

1. A maximum length, with the C++ `slice` fix (*Maximum sizes*).
2. Correct B7's sentence on UTF-8 hosts, and add the backend advice on
   strings that aren't USV sequences.
3. Extend B14 to name detaching, transferring, and resizing, and say
   that a `Bytes` given out may share its buffer.
4. Restrict Python's views to format `B`, or copy them in.
5. Note that Lua's `orelse` catches panics today, against B18 and D6.
6. A rule for runtimes: explicit, overflow-free checks that survive the
   consumer's build flags; no punned or unaligned loads; private
   primitives check their preconditions; hoisting needs a proof.
7. A table of these hazards per backend, current and planned, so new
   backends start from it.
8. The tests above, especially negative and at-`length` offsets on
   every accessor family, on every backend.
