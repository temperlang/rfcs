## TODO FOR MIKE

From Tom's [initial thoughts](tom/claude-initial-thoughts.md), 2026-11-23.
- Decide on Tom's positions for the open issues, then fold them in or answer them:
  - `<T, W extends T>`: an error for now, since allowing it later is compatible.
  - `V?` for a nullable `V`: allowed, with a hint that it's redundant.
  - Signature narrowing: keep exact override matching.  His draft rule could replace the TODO under *Signature narrowing in overrides*.
- Add an *Impact* paragraph, perhaps under *Compatibility*, with his census.  Seven `T?` uses on agnostic formals in five declarations (std's `OrNullJsonAdapter` and four in Argmas), plus one nullable binding (`Promise<String?>` in std net).
- Show the bug is real today: `firstOrNull` on `[null]` gives `null` in Python but `Some(None)` in Rust, and a null check on a bare `T` doesn't compile in C#.
- Cover interactions the RFC doesn't mention yet:
  - A default on a parameter of agnostic type is `T?` in disguise.  Make it an error?
  - `f() orelse null`, `x ?? null`, and `if (…) { x } else { null }` on an agnostic `T` should get the same error as writing `T?`, pointing at the `orelse` or `if`.
  - RFC 164: state the implicit range of an agnostic formal, "any value type, nullable or not", which still excludes `Void` and results.
  - Invariance: say that assignable-to (`X <~: X?`) applies only at the top level, never through type arguments, so rule 7 is moot while type parameters are invariant.
- Under *Core and std types*, decide whether `Promise`'s and `PromiseBuilder`'s `R` (and the generator types) become agnostic.
- Under *Implementation*, consider Tom's tmpl lowering: `<V extends Foo?>` becomes `<V extends Foo>` with each use as `V?`, plus a validator rule that `Nullable(TypeParam p)` needs a non-nullable `p`.  Then no backend sees nested options.
- Under *Effect on Backends*, C# could emit `where U : notnull` for non-nullable formals.
- Add his extra tests to *Testing and examples*: a cross-backend `firstOrNull` functional test, the `orelse null` and default-parameter rejections, `OrNullJsonAdapter<String?>`, `Promise<String?>`, override nullability, and a negative tmpl validator test.
- Add a *Migration* note: an automatic fix that adds `extends AnyValue` and propagates it, with one release of warnings if there are outside users.
