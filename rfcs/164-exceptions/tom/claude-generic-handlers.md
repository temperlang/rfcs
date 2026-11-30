# Generic handlers: host error or panic?

By Claude Code (Claude Opus 5.5), 2026-11-30, for
[#164](https://github.com/temperlang/temper/issues/164). A minimal
example of one open question. Suggestions only.

## The rule elsewhere

A handler catches the error types it declares. Anything else passes it,
like a panic: a host's own exception (say, a `TypeError` from a bug in
host code) is no declared Temper error, so no Temper handler swallows it.

```temper
export let parseAll(xs: List<String>, f: fn (String): Int throws ParseError): Int {
  var sum = 0;
  for (let x of xs) {
    sum += f(x) orelse 0;   // catches ParseError only
  }
  sum
}
```

Host code (Python) passing a callback with a bug:

```python
parse_all(["1", "x"], lambda s: s.nope())   # AttributeError
```

The `AttributeError` isn't a `ParseError`, so it passes `orelse` and
reaches the host, on every backend.

## The question: the same code, made generic

```temper
export let tryAll<E>(xs: List<String>, f: fn (String): Int throws E): Int {
  var sum = 0;
  for (let x of xs) {
    sum += f(x) orelse 0;   // catches E
  }
  sum
}
```

```python
try_all(["1", "x"], lambda s: s.nope())   # AttributeError
```

What does `orelse` do with the `AttributeError` now?

| Backend | `E` at run time | Today's result |
|---|---|---|
| Rust, C++ | real (monomorphized) | passes: it isn't `E` |
| C# | real (reified generics) | **caught** today (`when (Core.IsError(e))`), though `catch (E)` could check `E` exactly |
| Python, Java, JS, Lua | erased | **caught**: the handler can't tell what `E` is, so it catches any error but Temper's panics |

So one host bug is caught or passes depending on whether the Temper
function happened to be generic, and on the backend.

## Ways to make it uniform

1. **Recognize Temper's errors.** Every Temper error type carries an
   internal marker on erasing hosts (a mixin, a marker interface, a
   symbol, a table field). A generic handler catches only marked
   errors, so the `AttributeError` passes everywhere. Host signatures
   still use the standard types (`Exception`, `RuntimeException`,
   `Error`). Cost: one marker per error root.
2. **Reify `E`.** Generic functions that handle `E` take its runtime type
   as a hidden argument and check it exactly. Exact everywhere, but an
   exported generic function's host API gains a type argument
   (`Class<E>` in Java).
3. **Accept the difference.** Whatever a callback throws is `E` from the
   call's view, so catching it is defensible; document that generic
   handlers on erasing backends catch host errors.

Generic handlers are rare: none of the showcase libraries has one, and
core's callback methods pass `E` on rather than handle it.

## For now, and later

**For now (proposed): forbid them.** A handler whose caught type includes
an erased error parameter is an error ("declare `throws E` and let it
pass"), on every backend, so code stays portable and no host error is
ever swallowed. Generator and promise boundaries likewise wrap only
statically known error types.

**Later: reify the check.** The handler needs one operation on `E`, "is
this an `E`?", which [RFC 670](../../670-type-associated-operators/README.md)'s
reified supporters could pass as a hidden input
([claude-error-checks.md](../../670-type-associated-operators/tom/claude-error-checks.md)):

```temper
// HYPOTHETICAL
export let tryAll<E supports ErrorCheck<E>>(xs: List<String>, f: fn (String): Int throws E): Int { … }
```

Allowing generic handlers then is backward compatible.
