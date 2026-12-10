# Inlining in RFC 675's typing draft

By Claude Code (Claude Opus 5.5), 2026-12-10; a draft for Tom.

[675's typing and inlining draft](../../675-single-settle-loop/tom/claude-typing-and-inlining.md)
places inlining after typing, as a translation of typed code:

- **Typing first (E1, T2):** code is typed as written; no value,
  fold, or inlined body ever decides whether it type-checks.
- **Rewrites preserve types (E2, E3):** inlining, folding, and
  lowerings keep each node's type, order, effects, and failures;
  turning evaluation off changes no diagnostic.
- **Folding into output is opt-in (E5):** generated code keeps the code
  written, so a test's `assert(1 + 1 == 2)` adds on every backend (M2).
  The concern here, tests that boil down to `assert(true)`, can't arise,
  and no warning is needed.
- **Inlining is declared (E6, T12):** a call is inlined only where its
  callee's declaration asks, today only core's `forEach` with a block
  whose `break`, `continue`, and `return` reach past the call. Typing
  reads that from the declaration, not from the inlining.

Left open for this RFC: which decorations, if any, beyond that
jump-transparent block (675's Q6; the earlier notes' call counts for
blocks and `@inlineDefault` among them), and a per-test report of
assertions reached on backends ([tests on backends](claude-tests-on-backends.md);
675's Q7).
