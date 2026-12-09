By Claude Code (Claude Opus 5.5), 2026-12-07, for Tom.

# Review of the binary layouts draft

**What changed:** Shaw's commit replaced Mike's stub with a built proposal,
renamed "Binary layouts": `@layoutBe`/`@layoutLe` on a `@data` class,
width decorators on its parameters, explicit padding, and a generated
codec (`byteSize`, `encodeTo`, `decode`, `decodeExact`, `encode`) that
expands to ordinary Temper over RFC 663's `Bytes`.

## Points, most important first

1. **It bends RFC 694's `@data` promise.** L6 rounds `@f32` properties
   at construction (README.md:200), so `new Wide(…, 1.0 / 3.0, …).c`
   isn't `1.0 / 3.0`, and the layout writes its own constructor, which
   694's S8 forbids for `@data` and C5 would reject (line 434 asks C5 to
   bend). An alternative: add the core f32 rounding the open issue
   asks for (line 619), and panic when an `@f32` value isn't exactly
   representable, as other out-of-range values do. Then the stored
   value is always what was passed, and C5 needs only "checks before
   stores".
2. **Broken links:** `../694-object-spread/tom/claude-proposal.md`
   (lines 15 and 599) moved to `../694-object-spread/README.md` today.
3. **Generated panics are puzzling to read.** A failed range check
   calls `new BytesBuilder().appendU32Be(width)` to borrow 663's message
   (line 284); in Python that's `_bytes_builder_append_u8(bytearray(), a)`
   (line 335). Generated code is part of Temper's pitch, so a core
   `checkU8(v)`-style member, or a message on tmpl's `panic`, reads
   better on all seven backends.
4. **Failures assume `Bubble`.** `decode` `throws Bubble` until 164
   lands, then `BinaryError` (line 185), which presumes declared errors;
   under option 0 it returns `Ihdr?`. RFC 663 doesn't name
   `BinaryError` yet.
5. **Decorator count.** About 30 new names (`@u8` … `@f64Be`, `@pad`,
   `@checkedPad`, `@trailingPad`, `@checkedTrailingPad`, `@bytes`,
   `@count`, two class decorators). Could v1 drop per-field byte order
   overrides and checked padding (use `@bytes(n)` and check it), and
   take `@layout` plus one byte-order decorator? When in doubt, leave
   it out.
6. **Unrelated compiler changes ride along** (lines 499-551): rustfmt
   printer rules, crate-wide clippy allows (`too_many_arguments`), and
   the `orelse` spill fix. Those deserve their own PRs; the README
   should only say layouts needed no backend code.
7. **Session notes** ("this machine", "another agent", "the last
   session's", "by the previous implementer"; lines 443-569, 637) belong
   in `tom/`, not the public README. The byline credits Tom P. and the
   commit is Shaw's: worth confirming which credit is meant.

## Translation

Expanding to plain Temper is the right call: no backend code, and the
measured cost over a hand-written codec is under ten percent. A
`@count` list decodes through a `ListBuilder`; on Python and Lua that's
fine, but a fixed-size array on Rust and C++ might be worth a later
fast path (L10 already allows one).

## What looks good

Codecs instead of host structs (D11) is the right answer to "predictable
layout": the same bytes everywhere, no unsafe memory reads. Real formats
(PNG's IHDR, Wasm's preamble) as tests, L7's round-trip statement, and
L8's explicit "not in v1" list are all strong.

## Questions for the author

- Exact-or-panic for `@f32`, or rounding at construction?
- Would the author split the Rust printer and clippy changes out first?
- `BinaryCodec` (here), `ByteCodec` (665), or `ByteUnpacking` (670)?
