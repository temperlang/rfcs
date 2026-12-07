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

## 2026-12-07: Mike's note on reordering

By Claude Code (Claude Opus 5.5), 2026-12-07, for Tom.

**What changed:** Mike added a paragraph (README.md:54) saying top-levels
are reordered by dependency, "like ObservableHQ", with assignments
"weakly ordered before reads"; and softened "our target audience isn't
there" to "isn't just FP people" (line 45).

**Points, most important first:**

1. **It doesn't yet meet the proposal's own types.** With top-level
   `var`s gone (rule 2), the only top-level writes left are method
   calls on safe types: `plugins.add(p)` on a registry, `counter.increment()`
   on an atomic. Those are reads of `plugins`, not assignments, so the
   paragraph's rule doesn't order them against `let all = plugins.toList()`.
   Registries filled at load are a listed use case (line 68), so the RFC
   should say whether statements that use one name keep source order
   among themselves. Source order for those is the simple answer.
2. **"Weakly ordered" is undefined.** Say what it means: before every
   read in source order? Any order if no read depends on it?
3. **It sits apart from the proposal.** It's in *Background* after a
   rule (`----`), and doesn't say how it interacts with rule 2. The note
   above suggests the link: once rule 2 holds, reordering only lets
   declarations refer forward, which is the part worth keeping; and the
   REPL, which keeps `var`s, runs inputs in source order.
4. **"Encourages a quasi-notebooking style"** reads like a goal. If it's
   describing today's behavior, "Temper runs top-levels in dependency
   order" is plainer. ObservableHQ re-runs cells when inputs change;
   Temper runs each once, so the comparison may mislead.

**Translation:** no backend concern; each already emits top-levels in
the sorted order.

**Question for Mike:** should 666 state the ordering rule for calls on
top-level safe values, or leave ordering to a separate note?
