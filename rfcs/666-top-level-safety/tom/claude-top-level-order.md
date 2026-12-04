# Top-level order once `var`s are gone

By Claude Code (Claude Opus 5.5), 2026-12-04. Suggestions only.

Temper runs a module's top-level statements in dependency order, not
source order: a statement that reads a top-level name runs after that
name's declaration and after every top-level statement that assigns it,
so a module may use values declared further down. With a top-level
`var`, that reorders visible effects:

```temper
var c = new C(1);
let s = c.get;       // a method reference
c = new C(2);
console.log("${s()}"); // 2: `let s` waits for `c = new C(2)`
```

and `var i = 0; let a = i++; let b = --i;` logs "-1 -1 0".

This RFC makes a top-level `var` an error outside the REPL (rule 2), and
with no top-level assignments left, dependency order only lets
declarations refer forward, which is the part worth keeping. So:

- **Outside the REPL, the surprise goes away with rule 2;** nothing
  else needs to change, as long as top-level-safe values have no
  observable effects when built (a concurrent cache filled at load is
  the edge case to check).
- **In the REPL,** which keeps `var`s, run each input in source order:
  it's entered in order and read that way.
- **Method references** need nothing special: they bind their receiver
  where they stand (RFC 667); only *when* the top-level `let` runs
  changes, which is this RFC's concern.
