# Fun types inside the compiler

By Claude Code (Claude Opus 5.5), 2026-11-30, for
[#667](https://github.com/temperlang/temper/issues/667). It answers one
question about the [distilled spec](claude-distilled-spec.md): if
Temper drops structural function types from the language, keeping only
named, strictly nominal `@fun interface`s, how hard is the compiler's
side? Paths are in temperlang/temper at `f1464917` (2026-11-30) unless
they say Kotlin Temper. Suggestions only; nothing here is decided.

## Answer

**Moderate, and mostly done already.** The Rust compiler uses one
structural type, `TypeData::Fn` (`crates/temper-frontend/src/types.rs:55`),
for two jobs: the *signature* of every declared function, method,
constructor, and literal, and the *type of a function value*. Nominal
only needs the second job to go. The first stays as an internal
signature type that source code can't write. Java's compiler works the
same way: it has method types internally but no function types in the
language.

- Of the frontend's 73 code sites that match `TypeData::Fn`, **49 are
  signatures**, 11 are shared plumbing (substituting, display, tmpl
  translation), 4 are the boundary between interfaces and signatures,
  1 is compiler-made, and only **8 treat it as a value's type**
  (table below). Those 8 are the work.
- **Target typing is already nominal-ready.** A literal or reference
  starts with its signature and takes the `@fun` interface its place
  wants (`target_fun`, `typing/fun_interfaces.rs:23`). Generic calls
  solve an interface's type arguments through its `apply`
  (`unify`, `types.rs:455`; `literal_params`,
  `typing/generic_calls.rs:257`). RFC 164's results-from-bodies works
  through the same path.
- **tmpl already has the split.** Its `Function` entry is "how
  signatures are stored" and is meant to stay
  (`notes/tmpl/types.md`, Level 3). Values of `@fun` interfaces are
  `Nominal` types marked `FUN`. When no value has a `Function` type,
  the `ToFun`/`FromFun` conversions (`temper-tmpl/src/schema.rs:598`)
  shrink to one interface-to-interface conversion (F6).
- **No backend uses fun-interface names yet.** All seven backends
  turn a `FUN` nominal into the host function type of its signature
  (Java into `java.util.function` or a synthesized interface, C# into
  `Func`/`Action`). C++ and Lua also emit an interface declaration
  that nothing uses. So nominal-only doesn't break backends. It lets
  Java and C# start using the names (F9).
- **The real work is in four places:** names for core's and std's
  callback parameters and the compiler's internal callbacks (listed
  below), an error wherever a literal's place has no interface
  (type-parameter targets in particular), references to generic
  functions, and rewriting tests and messages that print `fn (…)`
  types.

**Recommended design:** keep `TypeData::Fn` (and tmpl's `Function`) as
an internal `Signature`, never a value's type after typing. Every value
is a `@fun` interface. Core gets the F3 role names plus three internal
ones. Estimate: one or two focused chunks for the frontend and core, a
small tmpl cleanup, and per-backend work only where names become
visible (Java, C#).

## 1. Where the frontend makes or reads `TypeData::Fn`

These are the 80 matches in `temper-frontend` (73 in code, 6 in unit
tests, 1 in a doc comment) and 3 in `temper-analysis`. Line numbers
are where each match is.

| Kind | Sites | Where |
|---|---:|---|
| **Signature** (call checking, overloads, member lookup, generic solving, literal types before targeting) | 49 | `typing.rs:746` (`fn_signature`, the maker), `:1524`, `:1664`, `:1688`; `typing/generic_calls.rs` (all 17); `typing/members.rs:312`, `:714`, `:720`, `:910`, `:926`, `:1243`, `:1256`, `:1311`; `typing/targets.rs:415`, `:503`–`:538`, `:570`, `:584` (7); `typing/failing.rs:383`, `:553`; `typing/instance_extensions.rs:104`, `:241`; `typing/signatures.rs:247`; `typing/overloads.rs:63`; `typing/resolve.rs:270`; `autoescape.rs:467`; `to_tmpl_classes.rs:408`; `to_tmpl.rs:855`; `temper-analysis/src/lib.rs:792`, `:839`, `:847` (hovers) |
| **Shared plumbing** | 11 | `types.rs` `substitute` (2), `mentions`, `is_generic`, `call_pass`, `fails_with`, `is_known`, `display` (2); `to_tmpl.rs:692` (translation), `:779` (diagnostic) |
| **Boundary** (an interface seen as its signature) | 4 | `types.rs` `is_fun_pair`, `is_functional`, `as_fn`; `typing/fun_interfaces.rs:30` |
| **Compiler-made** | 1 | `typing/targets.rs:492`, `doPure`'s block |
| **Value's type** | 8 | `typing.rs:909` (source `fn (A): R`); `typing/members.rs:1345` (core's `CoreType::Fn` parameters); `types.rs` `fn_subtype` (2: function value against function value); `types.rs` `is_definite`; `typing/members.rs:1190` (no `toString`); `typing/resolve.rs:337` (`==` compares identity); `typing/exports.rs:269` (exported inferred types) |

What changes for the 8:

- `eval_type`'s `FnType` arm becomes an error ("use a `@fun`
  interface"), or a shorthand allowed only where a target gives the
  name (the spec's Open question).
- `core_type`'s `CoreType::Fn` becomes core's named interfaces once
  `core.temper` uses them. The 12 `fn` types in tmpl's core fixture
  (`temper-tmpl/tests/fixtures/core.tmpl:89`–`:216`) follow.
- `fn_subtype` stays only as the "does this signature fit that
  `apply`" check that `target_fun` and the adapter hint
  (`fun_adaptable`) already use. Its Fn-to-Fn value case and its
  open variance question (notes/typing.md, "Function types") go away.
- `is_definite`, `has_to_string`, `identity_reason`, and
  `check_inferred` move their function-type rule onto `@fun`
  interfaces. Mostly that means deleting the arm, since interfaces are
  `Class` types.

The value type also leaks wherever `target_fun` finds no interface and
returns the signature unchanged (`typing/fun_interfaces.rs:37`–`:45`).
For a method read as a value (`member_type`, `typing/members.rs:1217`),
or a function reference typed by `fn_type` (`typing.rs:709`), that
fallback becomes "needs a `@fun` interface type here". That's a
generalization of the existing untargeted-`let` error. The compiler's
own uses, below, are exempt because they never reach tmpl as values.

## 2. Compiler-made function values

| What | Today | Nominal-only |
|---|---|---|
| `for … of` bodies and `forEach` blocks (`macros.rs:2177`, `FN_LOOP_BODY`) | Inlined as loops (`to_tmpl_functions.rs:210`) | Internal signature is enough. `forEach`'s *parameter* needs a name (`Consumer<T, E>`, and `Consumer<Int, E>` for `String.forEach`, `core.temper:728`) for when a value is passed |
| `doPure { … }` | Typed `fn (): R` (`typing/targets.rs:483`–`:495`) and inlined (`to_tmpl.rs:3288`) | Internal signature is enough |
| Macro-made `==` methods and other lowered declarations (`classes.rs:351`, `macros.rs:1311`, `:1468`) | Declarations | Signatures. No change |
| Generator literals (`extends GeneratorFn`) | Factory typed `fn (T): SafeGenerator<Y>` (`typing.rs:756`; `to_tmpl_functions.rs:41`). Untargeted by design (`wanted_fn`, `typing/targets.rs:460`) | A declared generator stays a signature. A factory passed as a value (to `async`, or to a user's parameter) needs a name: core's `Supplier<SafeGenerator<Y>, E>`, or a dedicated `GeneratorFactory<Y>` |
| `async { … }` | Calls core's `connected fn async(generatorFactory: fn (): SafeGenerator<Empty>)` (`to_tmpl_functions.rs:113`; `core.tmpl:195`) | Parameter typed with the factory's name. Runtime-connected, so hosts see their own function type |
| Generator state machines | tmpl makes a step lambda typed `fn (Generator<Y>): GeneratorResult<Y>` (`temper-tmpl/src/coroutines.rs:267`) and passes it to connected `safeAdaptGeneratorFn`/`adaptGeneratorFn` (`core.tmpl:196`, `:216`) | Needs a tmpl type for a value. Either an internal, unexported core interface `GeneratorStep<Y, E>`, or a documented exception that lets tmpl type compiler-made lambdas by signature. The name is cleaner |
| Core's `GeneratorFnWrapper` fields (`core.temper:352`–`:389`) | `fn (): GeneratorResult<Y> throws Error` | The same internal name, or `Supplier<GeneratorResult<Y>, Error>` |
| Tests | The `test` macro makes `new Pair(name, fn (test: Test): Void throws Error { … })`. tmpl turns it into a `Test` declaration with that signature (`to_tmpl.rs:1420`–`:1450`, checked at `temper-tmpl/src/validate.rs:1032`) | Backends see a declaration, so no change there. std's alias `TestFun = fn (Test): Void throws Error` (`testing.temper.md:162`) becomes `@fun interface TestFun(test: Test): Void throws Error`. The macro's literal needs a target, so the macro writes `Pair<TestName, TestFun>`; Pair's `T` alone gives none |
| RFC 164 widening adapter (`wider_failing_ref`, `to_tmpl_classes.rs:827`) | Already a literal of the wanted interface | No change |
| Core and std callbacks (`@connected` or not) | 17 `fn` types in core, 7 in std | F3's names: `map`→`Mapper`, `filter`→`Predicate`, `reduce`/`reduceFrom`/`reduceFromIndex`→`Accumulator`, `join`→`Mapper<T, String, E>`, `sorted`/`sort`→`Comparator`, `forEach`→`Consumer`/`EntryConsumer`, `toListWith`/`toListBuilderWith`→`EntryMapper`; std's `assert`/`assertHard` message→`Supplier<String>`, `panics`/`assertPanics`→`Supplier<Void>` or `Runnable`-like, `reportTestResults`'s `writeLine`→`Consumer<String>`, regex `replace`→`Replacer` |

**Internal names core needs:** the F3 set, plus a `TestFun` in std, plus
three internal ones: a generator factory (or `Supplier` reused), a
generator step (`GeneratorStep<Y, E>`, unexported), and the wrapper
field's type (the step's name or `Supplier`). Nothing else the compiler
makes reaches tmpl as a value.

## 3. tmpl and backends

- **tmpl:** `TypeData::Function` (`temper-tmpl/src/types.rs:76`) is the
  type of every function, method, constructor, getter, setter, and
  lambda declaration (`validate.rs:655`–`:697`), and today also a bare
  value's type. After the change, validate can require that no
  *expression* has a `Function` type except a declaration's own. Then
  `ToFun`/`FromFun` go, and F6's conversion becomes one node (or a
  wrapping `FunctionLiteral`, which `fit` already builds for widening).
  `fun_signature` (`analysis.rs:942`, `builder.rs:769`) already gives
  each `FUN` interface its signature, and every `@fun` interface type
  is interned at `Builder::finish`. Generic fun interfaces already
  translate (`temper-frontend/tests/to_tmpl.rs:1256`,
  `tests/to_tmpl/functions-locals.tmpl:156`). The spec's note that
  they don't, "not yet in tmpl: a type parameter", looks stale for
  tmpl itself.
- **Backends today:** each has a `ty()` arm that turns a `FUN` nominal
  into its signature's host function type, plus an arm for `Function`.
  That's 18 `TypeData::Function` matches across the seven backends,
  and each one treats `ToFun`/`FromFun` as a no-op except Java, which
  adapts with a method reference (`temper-be-java/src/translate/functions.rs:381`).

  | Backend | `@fun` value type today | Where |
  |---|---|---|
  | C++ | `std::function<…>`; interface also declared, unused | `temper-be-cpp/src/translate.rs:611` |
  | C# | `Func<…>`/`Action<…>`; interface skipped | `temper-be-csharp/src/translate.rs:666`, `:995` |
  | Java | `java.util.function` by shape, else a synthesized interface; interface skipped | `temper-be-java/src/translate.rs:295`; `translate/functions.rs:84` |
  | JS | JSDoc function type; interface skipped | `temper-be-js/src/translate.rs:415` |
  | Lua | LuaLS `fun(…)`; interface also declared, unused | `temper-be-lua/src/translate.rs:526` |
  | Python | `Callable[…]`; interface skipped | `temper-be-py/src/translate.rs:446` |
  | Rust | `Arc<dyn Fn(…) + Send + Sync>`; interface skipped | `temper-be-rust/src/translate.rs:538`, `:839` |

  After the change, the `Function` arms only write declarations'
  signatures, which backends do in their own syntax anyway. The `FUN`
  arm is the only one that writes a value's type. That's where F9
  lands: Java and C# write the name (or a meaning-matched JDK or .NET
  type), and the others stay as they are. Kotlin Temper's backends do
  the same today (`FunctionTypeStrategy.ToFunctionType` everywhere).

## 4. Hard spots

- **A literal against a generic interface's `apply`:** solved. `unify`
  compares an interface with a signature through `as_fn`, and
  literals' parameter types come from the partly solved call
  (notes/typing.md, "Function literals' results from their bodies").
  Nominal-only removes one case, Fn-to-Fn unification between two
  value types, and changes nothing else.
- **References to generic functions:** `to_tmpl_functions.rs:151`
  refuses "a generic function as a value". Typing erases the
  function's own type parameters to unknown (`fn_type`,
  `typing.rs:709`). A target makes this easier, not harder: unify the
  generic signature with the wanted `apply` and record the solution as
  the reference's type arguments, as javac infers a method
  reference's. Today it's not yet built either way.
  `function_ref` also requires the signature to match exactly
  (`:154`), so a reference that fits only through variance, or by
  dropping optional parameters, gets an adapter literal, as
  `wider_failing_ref` builds.
- **Polymorphic function values:** Kotlin's `Fn` shapes carry type
  formals, so `<T>(T?) -> Boolean` can be a value
  (`sigForFunInterfaceType`'s comment). F1 forbids type parameters on
  `apply`, so such a value can't exist (Java has the same rule for
  lambdas). Tempest never supported it.
- **Overloads:** `@overload` methods (`typing/overloads.rs`) are chosen
  by argument types at calls. A reference to an overloaded name would
  need the target's `apply` to choose, as Java does. That's new but
  small, and could stay an error ("refer to `appendInt`").
- **Recursion:** easier when nominal. A recursive literal names a
  declared variable, whose type is written. Bodies only give results
  to unnamed literal arguments. No cycle arises that doesn't arise now.
- **Targets that are type parameters or `AnyValue`:**
  `id(fn (x: Int): Int { x })`, `[fn …]` with no element type, and
  `new Pair(name, fn …)` (the test macro). Today the literal keeps its
  structural type. Nominal-only makes each one an error that suggests
  type arguments (`new Pair<TestName, TestFun>(…)`). This is the main
  unknown. The cheap way to measure it: make `target_fun`'s fallback
  report a warning on a branch, then run the functional tests and the
  libraries.
- **Optional parameters:** a reference to `let f(x: Int, y: Int = 2)`
  has the signature `fn (Int32, _?: Int32)`. An `apply` has no
  defaults, so the reference fits a two-parameter interface only.
  Fitting a one-parameter interface needs an adapter, as Java requires.
- **Messages and display:** Kotlin-compatible messages print
  signatures as function types ("Expected subtype of fn (Int32):
  Int32"). Those become interface names. Signature-only messages ("…
  signature: (Int32, Int32) -> Int32") and hovers keep the internal
  form.

**How much source and test text says `fn`:**

| Where | `fn` types | Other |
|---|---:|---|
| Functional tests (`crates/temper-funtests/cases`, the same as Kotlin's suite) | 11 in 10 files | 2 `@fun` declarations, 8 `fn` literals, 122 block lambdas |
| Core and std | 24 (17 + 7) | Migration in the study's appendix |
| Six libraries | 14 | The [study](claude-fun-types-study.md)'s counts |
| User docs (`docs/`), hand-written | 19 in 9 files | The tutorial's types table, `syntax.md`, and others |
| User docs, generated `docs/language/types.md` | 150 lines | Method *signatures* written `fn(…)`. They'd render as signatures, not as types |
| Compiler tests | 681 mentions of `fn (` in 50 `temper-frontend/tests` files, about 700 more in backend and tmpl tests | Literals, types, and expected messages mixed together. Many expectations change wording only |

The functional-test and library numbers come from the study's
`claude-explore/count_fun_types.py`. The docs and compiler-test numbers
come from grep.

## 5. How others do it

- **Kotlin Temper (`type2`)** splits `Descriptor` into `Type2`, for
  values, and `Signature2`, for declarations
  (`fundamentals/.../type2/Type2.kt:280`, `:768`). That's the split
  recommended here. Bare `fn` types survive only as *ad hoc arrow
  types*: `AdHocArrowTypes` synthesizes one abstract `Fn` interface per
  shape. A shape is the type formals, whether it has `this`, the
  counts of required and optional inputs, and whether it can bubble.
  Each `Fn` has contravariant `I…` and covariant `O` parameters, the
  supertype `Function`, an `apply` method, and a
  `hackSynthesizedFunInterface` marker. That marker is what exempts
  them from export checks (`ExportChecker.kt:240`). Values convert
  back and forth (`definedTypeForSig`, `reverseToSig`). The file's own
  doc comment gives the plan: warn on ad hoc arrow types in inputs
  and declarations first, then remove them from temporaries and
  inference. About 56 references in 33 files depend on it.
- **Java:** javac has `MethodType` internally. The language has only
  functional interfaces, each with a "function type" derived from its
  single abstract method (JLS 9.9). Lambdas and method references are
  poly expressions typed by their target (JLS 15.27, 15.13), and with
  no target they're an error. Converting between interfaces is
  explicit, `f::apply`. A lambda can't implement a generic method, but
  a method reference can. Inference solves a generic method
  reference's type arguments against the target.
- **C#:** delegate types are nominal. `Func<…>` and `Action<…>` cover
  most shapes, alongside named delegates such as `Predicate<T>` and
  `Comparison<T>`. Lambdas and method groups convert to any compatible
  delegate. One delegate becomes another only through a method group,
  `new Func<…>(d.Invoke)` or just `d.Invoke`. Generic delegates have
  `in`/`out` variance for reference types. Since C# 10, a lambda with
  no target gets a *natural type*: `Func`/`Action`, or a synthesized
  anonymous delegate for shapes those can't express. That's the
  equivalent of Kotlin's `Fn`, and of the "`FnN` family" alternative
  the spec doesn't propose.

## 6. Suggested internal design

1. **Rename the role, not the code.** `TypeData::Fn` stays as the
   signature type (perhaps renamed `Sig`). An invariant, checked in
   tests: after typing, no expression or declaration's *value* type is
   one, except compiler-made loop bodies and `doPure` blocks, which are
   inlined.
2. **Every value is a `@fun` interface.** `target_fun`'s fallback
   becomes the error. `eval_type` stops accepting `fn (…)` types,
   or accepts them only as a target-given shorthand.
3. **Core and std use names:** F3's role names, std's `TestFun` and
   `Replacer`, and internal `GeneratorStep<Y, E>` (plus a factory name
   or `Supplier`) for the coroutine plumbing. The core fixture follows.
4. **tmpl:** `Function` stays only for declarations. Drop
   `ToFun`/`FromFun` for one conversion node. Validate that no
   expression has a `Function` type.
5. **Backends:** no change needed to keep working. Java and C# can
   then write names (F9). C++ and Lua stop emitting the unused
   interface.
6. **Before deciding,** measure the untargeted literals (section 4)
   with a warning on a branch. That count is what will most affect how
   the language feels.
