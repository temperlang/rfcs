# Non-goal: protobuf messages as layouts

Mike S.'s notes, written up by Claude Code (Claude Opus 5.5) on
2026-12-30. A working doc for Temper RFC 664.

Temper RFC 664's fixed-size struct types, which the README calls
layouts, MUST NOT try to represent protocol buffer messages. The two
are different kinds of thing. A layout is a record of known size whose
every field sits at an offset known when the layout is compiled. A
protobuf message is a run of tagged, self-delimiting fields that can
only be understood by reading it from left to right.

Protobuf interop may be a goal for Temper's meta-programming. If it
is, it has to be built on consuming bytes from a stream left to right.
It can't be built on copying bytes into a buffer of known size and
reading fields at fixed offsets, which is what layouts do.

## Two different things

| | Layout (Temper RFC 664) | Protobuf message |
|---|---|---|
| Size | `byteSize`, a literal or a sum of nested layouts' sizes (L5) | Known only once the enclosing length prefix, or the end of input, is reached |
| Where a field is | A fixed offset | Wherever the previous fields' encodings end |
| Field order | Declared order, always | Any order. A field may appear more than once: the last value wins for a scalar, messages merge, and repeated fields accumulate |
| Presence | Every field, every time. No nullable properties (L8) | Fields may be absent. Proto3 `optional`, message fields and `oneof` track presence, and a proto3 field holding its default isn't written at all |
| Unknown data | Rejected: bad padding, a bad Boolean, extra bytes for `decodeExact` (L12) | Skipped or kept, so old readers accept new writers' messages |
| Integers | A width and a byte order (`@u32`, `@be`) | An encoding as well as a range: `int32` is a varint (10 bytes when negative), `sint32` is zigzag, and `fixed32` is 4 little-endian bytes |
| Variable-length data | None: no `String`, `Map` or unbounded lists (L8) | Strings, bytes, maps, nested messages, and packed and unpacked repeated fields, which decoders must both accept |
| Recursion | A layout containing itself is an error (L8) | Common, as in trees |
| Nesting | Layouts from the same library only (L8) | Messages from other files and packages, including the well-known types such as `Timestamp` |
| Encode then decode | `decode(encode(x))` equals `x`, and `encode` writes exactly `byteSize` bytes (L7) | Many encodings decode to the same message, and encoding a nested message means knowing its size first, to write its length prefix |

Each row is a property layouts guarantee. Each would have to go for
layouts to cover protobuf, and with them the reason to have layouts: a
record whose bytes are fixed by its declaration, the same on every
backend, checked at construction, and decoded with one bounds check.

## Blitting versus streaming

A layout's codec works on a block of known size. `decode(bytes,
offset)` checks once that `byteSize` bytes follow `offset`, then reads
each field at its offset. Any field can be read without reading the
others, and the encoder writes exactly `byteSize` bytes. That's
blitting in the sense meant here: a block of known size goes in, and
fields come out of known places. It isn't reinterpreting host memory,
which 664's *Codecs, not struct types* already rules out.

A protobuf decoder can't work that way. It loops:

1. Read a varint tag, and split it into a field number and a wire type.
2. Look up the field number. If it's known, read the value as its
   wire type and its declared type say. If it isn't, skip the value by
   its wire type, or keep it.
3. For a length-delimited value, read a varint length, then decode the
   next that-many bytes as a string, bytes, a packed list or a nested
   message, which is the same loop over a sub-range.
4. Stop at the end of the range.

Nothing about a field's position is known until everything before it
has been read. An encoder has the mirror problem: a nested message's
length prefix comes before its bytes, so the encoder needs a size pass
first, or must write the bytes and patch the prefix afterwards.

## What protobuf interop would take

If the team takes protobuf interop on, it belongs to meta-programming,
as a class macro (as `@json` and `@layout` are) or as a `protoc`
plugin that emits Temper. Either way, the generated code would read
from a `BytesReader` and write to a `BytesBuilder`. It would need:

- varint and zigzag reads and writes, in `std/binary` or written in
  Temper over byte reads;
- a reader limited to a sub-range for length-delimited fields, which
  is Temper RFC 663's unbuilt `BytesReader.slice`;
- nullable fields for presence, and something for `oneof`;
- open enums with explicit values, which need Temper RFC 50 to allow
  them;
- strings decoded as UTF-8 with validation (Temper RFC 663's rules
  apply);
- recursive types, maps, and a place to keep unknown fields.

It could share some of 664's machinery: generating Temper members from
decorators, the generated-errors design and its open question (D8),
checks at construction (`checked-construction`), and above all the
stream convention 664 proposes in L11, `read(reader)` and
`encodedSize(value)`. L11 is already the left-to-right shape: `read`
starts at the reader's position and leaves the reader just past what
it read. If protobuf messages and layouts both offer it, one stream
can hold both, and code around them reads each in turn.

## Where they meet

A protobuf `bytes` field can carry a fixed binary record, such as an
embedded header or a packed sample. Protobuf decoding extracts the
bytes, and then a layout decodes them. That's composition, and it
needs nothing from either side beyond what each already offers.

## Suggested text for the README

Under *Background*, after *Codecs, not struct types*:

> **Not protobuf.** Layouts don't represent protocol buffer messages
> or other tag-length-value formats. Those formats have variable size,
> fields in any order, optional and unknown fields, and recursion, and
> can only be decoded by reading left to right. Each of those breaks a
> rule layouts rely on (L5, L7, L8). Interop with such formats, if
> wanted, belongs to meta-programming over `BytesReader`, and can share
> L11's `read` and `encodedSize` convention so that it composes with
> layouts in one stream. See [protobuf-non-goal.md](protobuf-non-goal.md).
