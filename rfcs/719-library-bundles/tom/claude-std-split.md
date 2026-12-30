# Splitting std: a path in steps

By Claude Code (Claude Opus 5.5), 2026-12-29. Suggestions only; nothing
here is decided. It may become its own effort; it's here because its
later steps are about how libraries are packaged and published.

## Why

Every library that imports anything from std builds and emits all of
std, and every program loads all of its backend's runtime. So each new
std module or core feature costs everyone, whether they use it or not.
Measured on a draft adding `std/binary` (2026-12-29): it alone was 70%
of std's added build time and 43% of Argmas's, though Argmas imports
nothing from it, and the bytes runtime landed in the always-loaded
runtime files of JavaScript, Lua, and Python.

## Steps

Each is useful alone, and import paths stay `std/...` throughout, so no
user code changes.

1. **Build only the std modules a library imports**, and what they
   import. Invisible to users; the largest single win for build time and
   output size.
2. **Split each backend's runtime by feature**, loading or requiring only
   what a program uses, as Rust's already is: core apart from std's
   connected code, and each feature in its own file or module.
3. **Package std per module, or per group,** for each backend (for
   example `temper-std-json`, `temper-std-regex`), with `temper-std` as a
   meta-package that depends on all of them. A library's bundle and its
   host packages then name only the parts it uses.
4. **Publish them versioned together at first**, for simplicity, and
   separately once their interfaces settle. A bundle's dependency hashes
   (this RFC's `.tempermeta`) name each part, so this needs no new
   mechanism.

## Open questions

- Grouping: one package per module, or a few groups (text, data, net,
  time)? Fewer packages are easier to publish; finer ones load less.
- Whether std modules can depend on each other freely, or only in
  layers, so step 3's packages form no cycles.
- Whether core itself should split (bytes, temporal support), or stay
  one package with step 2's runtime split doing the trimming.
