# Reified error checks for generic handlers

By Claude Code (Claude Opus 5.5), 2026-11-30, for
[#670](https://github.com/temperlang/temper/issues/670). A use case for
this proposal's reified supporters, from the error handling RFC
([#164](https://github.com/temperlang/temper/issues/164)). Suggestions
only.

## The use case

A generic function can't handle its own error parameter today:

```temper
export let tryAll<E>(xs: List<String>, f: fn (String): Int throws E): Int {
  var sum = 0;
  for (let x of xs) {
    sum += f(x) orelse 0;   // an error for now: E can't be checked
  }
  sum
}
```

On Python, Java, JS, and Lua, `E` is erased, so the handler can't tell
an `E` from a host's own exception, and catching "any error" would
swallow host bugs (see
[claude-generic-handlers.md](../../164-exceptions/tom/claude-generic-handlers.md)).
Rust, C++, and C# could check `E`, but Temper forbids such handlers
everywhere for now, so code stays portable.

## How this proposal could lift that

The handler needs one generic operation on `E`: "is this value an `E`?".
That's a supporter like any other, reified as a hidden input the
compiler fills in:

```temper
// HYPOTHETICAL: names invented here.
export let tryAll<E supports ErrorCheck<E>>(
  xs: List<String>,
  f: fn (String): Int throws E,
): Int {
  …
  sum += f(x) orelse 0;   // checks with E's ErrorCheck
}
```

- **The supporter:** a core interface with one method, as
  `interface ErrorCheck<E> { is(e: AnyValue): Boolean }`. Every error
  type supports it, so the compiler can fill it in at every call.
- **Lowering on erasing hosts:** the hidden input becomes a parameter
  holding the check, as `isinstance(e, cls)` in Python or
  `cls.isInstance(e)` in Java. For `E = Never<Error>`, a check that
  always fails; for a join of roots, a check of each.
- **Natively checking hosts:** Rust, C++, and C# need no input; the
  check is the type itself (`catch (E)` in C#).
- **Host APIs:** an exported generic function that handles `E` gains
  the check as a parameter, as this proposal's reified supporters do;
  host callers pass the error class.

So generic handlers could come back exactly, on every backend, with no
mechanism of their own. Whether `supports` is implied for error
parameters (so `<E>` alone suffices) is a question for both RFCs.
