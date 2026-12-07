By Claude Code (Claude Opus 5.5), 2026-12-07, for Tom.

# Review of the 2026-12-07 drafting

**What changed:** Mike filled in *Rationale* (boxing failed, so decide at
compile time), *Compatibility*, a ten-step *Implementation* plan, and
*Effect on Backends*, and split *Open Issues* into headings.

## Points, most important first

1. **"No additional runtime cost" (README.md:290) isn't quite true.** A
   supporter is a value passed as an extra argument and called through
   an interface, and the sketch allocates one per call site
   (`Int32.supporter()` returning `new CSupporter()`, line 124). Cheap,
   but not free. Two fixes: say "a small, predictable cost, no
   monomorphization", and have `supporter()` return one shared instance
   for supporters without delegates.
2. **Hidden parameters become host API.** An exported generic function
   with `elementStringifier: Stringification<T> supports T` gets a real
   parameter in Java, C#, Python, and so on, which host callers must
   fill in by hand, and whose name is API in C#. *Effect on Backends*
   should say what host code sees, and whether exported functions may
   have such parameters at all.
3. **Supporter names are API too.** The `supporter_0_1` mangling (line
   279) and up to 2^n generated classes per generic type are exported
   names that break if a type parameter is inserted. Worth a line on
   what goes in `temper.keep` (RFC 677).
4. **A lighter first step?** The pain cases are `==`, `<`, and
   stringification. Blessing just those three meta interfaces, with
   auto-wiring, and no user-declared `meta` interfaces yet, would test
   the mechanism with far less surface; the open issue *Meta keyword or
   no meta keyword* (line 334) leans this way. When in doubt, leave it
   out.
5. **Idiom per backend.** Rust readers expect `T: Display` bounds, and
   C++ readers templates, not a vtable object passed along. Fine for
   v1, but *Effect on Backends* could note that Rust and C++ may later
   lower supporters to their native traits.
6. **Name the binary interface with RFC 663.** Line 94's `ByteUnpacking`
   takes a `BlobSlice`; RFC 663 settled on `Bytes` and `Int` offsets,
   RFC 664 proposes `BinaryCodec<T>`, and RFC 665's sketch uses
   `ByteCodec` and `ByteEncoding`. One name family would help all four.

## Small fixes

- `equal` (line 90) vs `equals` (lines 111, 129); `ByteUnpacking<T>`
  (line 102) should be `<C>`; "word that a." (line 99); "unpasses"
  (line 117); `@operation` (line 67) vs `@extension` (line 138).
- Line 343's TODO is answered by *Supporters and intersection types*.
- *Last updated* is still 2026-11-23.

## What looks good

The rationale's boxing story is concrete and convincing, the plan's
first steps (parse `supports` and ignore it) let core change gradually,
and lowering to plain classes and interfaces keeps every backend's work
small. It's also what [claude-error-checks.md](claude-error-checks.md)
needs for generic handlers in RFC 164.

## Questions for Mike

- Can exported functions take supporter parameters, and if so what do
  host callers pass?
- Should `Equatable` go before `supports` lands, or after core has
  moved?
