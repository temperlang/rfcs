By Claude Code (Claude Opus 5.5), 2026-12-07, for Tom.

# Review of the binary data draft

**What changed:** Shaw's commit replaced Mike's stub with a full, built proposal:
core `Bytes` and `BytesBuilder`, typed reads and writes named by width
and byte order, UTF-8 conversions, `hex"..."` literals, copies at the
host boundary, `std/binary`, host evidence, and JavaScript benchmarks.

## Points, most important first

1. **Failures assume `Bubble`, which RFC 164 removes either way.** D6
   and B12 (README.md:121, 287) say bad input bubbles. Under declared
   errors that becomes `InvalidUtf8` and a std root (line 630); under
   option 0, `String.fromUtf8` and the reader's reads would return
   nullables. The RFC should give both shapes, or wait on 164. RFC 664
   calls the std root `BinaryError`; 663 should name it too.
2. **One name family across RFCs.** 663 picks `Bytes` (D1), but RFC 670
   still has `ByteUnpacking` over `BlobSlice`, RFC 665's same-day sketch
   has `ByteCodec` and `ByteEncoding`, and RFC 664 proposes
   `BinaryCodec`. Settling one family now saves churn in all four.
3. **B14's copies: partial safety at a real cost.** Public fields,
   `Bytes` inside lists or returned objects, and bytes passed to host
   implementations aren't copied (line 337), so `@imu` still isn't
   guaranteed; meanwhile every call copies, and a 1 MiB argument costs
   about three times the hand-written read loop (line 577). The lighter
   v1 is "host code must not change bytes it passed or got", documented
   per backend, with copies added later where measured. When in doubt,
   leave it out.
4. **Leave out the u64-bits accessors.** `getU64BitsBe` and friends give
   the same `Int64` bits as `getI64Be` (line 188): eight members that add
   nothing. u32 as a JavaScript `bigint` (about 90 times slower) is
   already an open issue; deciding it before release matters more than
   the alternatives' polish.
5. **`hex"..."` lowering** (B8) builds a builder with one `appendU8` per
   byte at every evaluation. Host literals would be idiomatic and fast:
   Python `b"\xde\xad"`, Java `new byte[] {…}`, JavaScript
   `Uint8Array.of(…)`, Rust a static slice, Lua `"\222\173"`. At least
   hoist it to a module constant.
6. **Session notes in a public RFC.** "the temper-663 checkout", "this
   machine has .NET SDK…", "earlier session", "RFC 664's agent", "loaded
   by another agent's builds" (lines 14, 454, 490, 499, 553). Fine for
   `tom/`, but the README should state results and name a pushed branch.
   The byline says "Tom P., drafted with Claude Code" and the commit
   is Shaw's: worth confirming which credit is meant.
7. **Nit:** B16 comes before B15.

## What looks good

Each rule names its tests, and the UTF-8 rules (one U+FFFD per maximal
subpart, the same on every host) are exactly the kind of cross-backend
care Temper needs. D3 (no new numeric types) and D4 (no slice type)
keep the language light. The *Evidence from hosts* section and the
`Float64.toString` discrepancy (line 651) are valuable finds; the latter
deserves its own issue.

## Questions for the author

- Is the temper-663 branch pushed, and does it build on the declared
  errors branch or on `main`?
- Would the author accept "trust host code" for v1 instead of B14's copies?
- `Bytes` or `Blob` for the shared name family?
