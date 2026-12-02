# Failure handling: a guide for deciding

By Claude Code (Claude Opus 5.5), for the meeting of 2026-12-02 on
[#164](https://github.com/temperlang/temper/issues/164). Read top to
bottom; each section ends with the question it asks. Details are a link
away.

## 1. What we built

Two complete prototypes, each in the compiler, core, std, all seven
backends, and all six showcase libraries:

| | Declared errors | Option 0 |
|---|---|---|
| Idea | A function says what it may fail with (`throws E`); callers handle (`orelse`, `catch`) or declare | No failures: what may be missing is `T?`; bugs panic |
| Spec | [claude-distilled-spec.md](claude-distilled-spec.md) | [claude-option-zero-spec.md](claude-option-zero-spec.md) |
| Compiler | [`error-custom-kinds`](https://github.com/temperlang/temper/compare/9672d646...5cc60393) | [`error-option-zero`](https://github.com/temperlang/temper/compare/9672d646...48b9c46b) |

Both share the "common ground": bugs (division by zero, a failed cast,
an index out of range) panic, and no handler ever catches a panic or a
host's own exception.

Plus three experiments measured on the same libraries: required `try`
(declared errors), checked results and a trailing `?` (option 0).

## 2. The same code, both ways

Each does the same four things: declare, propagate, fall back, and
handle.

```temper
// Declared errors
export let parse(text: String): Color throws InvalidColor { … }

let load(text: String): Color throws InvalidColor {
  let c = Color.parse(text);          // propagate: InvalidColor goes up
  …
}
let a = Color.parse(text) orelse defaultColor;                         // fall back
let b = Color.parse(text) catch (e) { log(e.message); defaultColor };  // handle, with a reason
```

```temper
// Option 0
export let parse(text: String): Color? { … }

let load(text: String): Color? {
  let c = Color.parse(text)?;         // propagate: return null
  …
}
let a = Color.parse(text) ?? defaultColor;                             // fall back
let b = Color.parse(text) ?? do { log("bad color"); defaultColor };    // handle, no reason to give
```

With required `try`, declared errors mark the propagating call, much as
option 0's `?` does; handled calls need no mark:

```temper
let load(text: String): Color throws InvalidColor {
  let c = try Color.parse(text);      // propagate, visibly
  let d = try do {                    // one mark for a block whose
    let base = Color.parse(text);     // calls all propagate
    base.mix(Color.parse(other))
  };
  …
}
```

Hosts see, for `parse`: declared errors give Python and Java an
`InvalidColor` exception and Rust a `Result<Color, InvalidColor>`;
option 0 gives `Color | None`, `@Nullable Color`, `Option<Color>`. More
in [the comparison](claude-options-comparison.md#what-host-code-sees).

**Question:** which would you rather call, from Temper and from a host?

## 3. What the libraries taught us

Each library migrated both ways; tests pass on all seven backends either
way. Diffs against each library's `main`:

| Library | Declared errors | Option 0 | Required `try` (on declared) |
|---|---|---|---|
| Ordable | [diff](https://github.com/temperlang/ordable/compare/bcba637...56cca74) | [diff](https://github.com/temperlang/ordable/compare/bcba637...9adb6bc) | [diff](https://github.com/temperlang/ordable/compare/56cca74...ad9a9ad) |
| Chromarite | [diff](https://github.com/temperlang/chromarite/compare/a529ffd...299e15a) | [diff](https://github.com/temperlang/chromarite/compare/a529ffd...aee3b2c) | [diff](https://github.com/temperlang/chromarite/compare/299e15a...c233338) |
| Hrefine | [diff](https://github.com/temperlang/hrefine/compare/deeb920...b9f59f1) | [diff](https://github.com/temperlang/hrefine/compare/deeb920...1a46dc9) | [diff](https://github.com/temperlang/hrefine/compare/b9f59f1...7db51da) |
| Wherewith | [diff](https://github.com/temperlang/wherewith/compare/7bc14fc...b2bd41d) | [diff](https://github.com/temperlang/wherewith/compare/7bc14fc...580f30a) | [diff](https://github.com/temperlang/wherewith/compare/b2bd41d...0a1619f) |
| Argmas | [diff](https://github.com/temperlang/argmas/compare/670f98b...c368383) | [diff](https://github.com/temperlang/argmas/compare/670f98b...206b1b4) | [diff](https://github.com/temperlang/argmas/compare/c368383...582dc53) |
| Kelpto | [diff](https://github.com/temperlang/kelpto/compare/4fc8413...8b76c07) | [diff](https://github.com/temperlang/kelpto/compare/4fc8413...1ca5f8f) | [diff](https://github.com/temperlang/kelpto/compare/8b76c07...fecb156) |

(The declared-errors diffs include today's merge of each library's
`main`; the option 0 diffs include its checked-results and trailing-`?`
commits.)

The findings that matter most:

1. **Option 0 let failures through silently.** In Hrefine, five failures
   compiled cleanly but were dropped: a failed host parse stored into
   `url.host` (201 web-platform-tests cases then parsed that should
   fail), and a refused allowlist entry that became a null allowlist,
   which the policy reads as "any host": a security bug, found only by
   reading callers. In Kelpto, 13 ignored `Boolean` results. Declared
   errors can't compile either kind.
2. **Checked results catch ignored results, not stored nulls.** Option 0
   now makes a dropped result an error unless `ignore(…)`d or the callee
   is `@ignoredResult`; it flags all 13 Kelpto sites. Hrefine's stored
   nulls *are* used, so nothing flags them; sometimes storing a null is
   exactly what's meant, sometimes it's a dropped failure, and only the
   author knows.
3. **Propagation by hand is heavy in parsers:** Wherewith's SQL parser
   needs about 330 explicit sites under option 0. A trailing `?` makes
   116 of them one character (`let s = statement()?;`); the
   `|| return false` ones stay.
4. **Reasons:** declared errors carry a message, a cause, and (on five
   backends) a host stack trace. A null carries nothing; all six
   libraries managed with outputs they already had (problem fields), but
   most code won't have those.
5. **Both options agree on the rest:** misuse panics (bad heading
   levels, out-of-range reads), nullable results where absence is
   ordinary (`getOrNull`), factories instead of failing constructors.

Numbers and snippets: [the comparison](claude-options-comparison.md#library-migrations).

**Question:** how much do silently dropped failures worry us, given
Temper's libraries lean on correctness (Hrefine is a security library)?

## 4. What each costs

| | Declared errors | Option 0 |
|---|---|---|
| Compiler | about +7,900 net lines (about 750 identified as removable) | about −2,900 |
| Generated code | core+std 2–12% larger, almost all in the one-time `temper-core` runtime; std's own code is flat | smaller |
| Language | `throws`, `orelse`, `catch`, error types and roots, error parameters, joins, causes | `T?`, `??`, `?.`, plus `@ignoredResult`, `ignore`, and `?` to be comfortable |
| Host APIs | exceptions or `Result`/`Expected`, typed per library | nullable returns everywhere |

**Question:** is the language and compiler weight of declared errors
worth what it buys?

## 5. The experiments

- **Required `try`** (declared errors, opt-in): 468 `try`s across the
  six libraries, 351 of them in Wherewith's parser; only 3% cover more
  than one failing call, so each marks exactly the call that can fail.
  Helpful where a call's name doesn't say it fails, and in tests;
  dense in recursive-descent parsers. Where that density is noise, an
  author can write one `try do { … }` around a function body: `try`
  covers the expression to its right and `do { … }` is one, so it's a
  `try` block with no new syntax, coarse and a little ugly, which keeps
  it an escape hatch. Tried on Wherewith: 44 dense functions wrapped
  this way take its 351 `try`s down to 112. It covers nested blocks and
  loops, but not function literals inside, whose calls may run later.
  (It only propagates: a function that throws its own error type still
  wraps others' with `catch (e) { throw new … }`.)

  What this shows: a whole-body `try do` says what the signature's
  `throws` already says, so per-call marks earn their keep in sparse
  code, where a reader wouldn't guess which call fails. Required `try`
  with `try do` gives both: precise by default, coarse by choice. Leaving
  `try` out entirely gives only coarse.
  Library diffs: the last column of the table in section 3. Details in
  [the comparison](claude-options-comparison.md#declared-errors-with-required-try-measured).
- **Checked results** (option 0): described above.
- **Trailing `?`** (option 0): 173 sites rewritten, identical generated
  code; `a?.b` stays null-chaining, `a?.b?` and `(a?).b` propagate then
  access.
- **`_ = f();`** (option 0) as the same as `ignore(f());`: 20 library
  sites, 4 characters shorter each, identical generated code. `_`
  becomes reserved: reading or declaring it is an error.

**Question:** if declared errors, required `try` (with `try do` for
dense code), or no `try` at all? Optional `try` isn't on the table: a
mark that may or may not be there tells a reader nothing. Tom leans
required, for the escape hatch.

## 6. The decision

The candidates, in Claude's ranking (reasoning in
[claude-retrospective.md](claude-retrospective.md)):

1. **Declared errors**, with required `try` and `try do`: the compiler
   prevents silent drops, and failures carry reasons.
2. **Common ground alone** (`Bubble` kept, demoted): handle-or-declare
   with one opaque failure. The smallest language that still prevents
   silent drops, but without reasons.
3. **Option 0 with checked results and a trailing `?`:** the simplest
   language; stored nulls left to discipline; failures without reasons
   unless libraries build their own.
4. **`main` today:** handlers swallow panics and host bugs on JS and Lua.

Tom's view: stored nulls are often what people want when they're in the
groove, though other times they aren't thinking about it; and nullables
still make sense under declared errors, so a null can be stored by
mistake there too.

**Questions to settle today:**

1. Declared errors, common ground, or option 0?
2. If declared errors: required `try`, or no `try` at all?
3. Whichever wins: checked results on `main` as their own PR (likely
   wanted either way), and `_ =` versus `ignore`?
4. What happens to the other branch: archived, with its lessons
   (misuse panics, `getOrNull`, factories) carried over?
