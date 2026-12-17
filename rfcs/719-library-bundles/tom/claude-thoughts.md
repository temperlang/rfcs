# Thoughts on RFC 719, library bundles

By Claude Code (Claude Opus 5.5), 2026-12-17, on Mike's draft of
2026-12-15. Notes, roughly in order of how much they matter.

## What's strong

- **Content apart from signatures.** Digests of unsigned content, with
  signatures and attestations as separate statements about them, is the
  right split: anyone can rebuild and compare, and any number of parties
  can sign later.
- **`dirHash` per part.** Identity that ignores compression and tar
  encoding avoids the 2023 GitHub archive breakage by design, and a
  per-backend digest lets a translation published to npm or PyPI be tied
  back to its bundle.
- **The compiler makes bundles.** One implementation of the format,
  shared with the registry, with `bundle.py` kept as an independent
  reference for test vectors, is a good arrangement.
- **Test and build in separate jobs,** with tokens only where no library
  code runs. The incident write-ups are well chosen and the workflow
  follows their lessons.
- **Release facts stay outside the bundle** (notes, who published,
  whether tests ran), so two builds of one commit can match.

## `temper.keep` belongs in every bundle

Without it, a registry can't hold a release to its compatibility
promise, and Temper's promise is that what callers learned keeps working.
RFC 677's drafts (`677-temper-keep/tom/`) make `temper.keep/` a
committed, Temper-level summary of the public API, with a pending bump
that a release must honor (`release-check`). That fits bundles well:

- **It's committed source, so it's already in `source/`.** A separate
  top-level `temper.keep/` part would duplicate it, and could disagree
  with it. I'd drop the separate part and have `bundle.json` give
  `temper.keep/`'s `dirHash`, as for the other parts. It's several files,
  one per module (in 677, for easier review), so a `dirHash` suits it.
- **The registry can run the release check itself.** It has the
  previous release's bundle, so it can compare that summary with the new
  one and refuse a version that bumps too little, rather than trusting
  the header a contributor committed. Publishing is where the promise
  gets enforced.
- **The format can come later,** as long as the slot is fixed now: a
  library's summary, at a known path, with a format version inside, which
  a registry ignores if it doesn't know it. 719 can defer its contents to
  677 without leaving it out.
- **Host names don't need per-backend records.** 677 has host names
  follow only from Temper names and host-name decorators
  (`stable-names`), with clashes as errors, and keeps nothing per host
  (`compiler-promise`); backends' golden tests hold the rest. So the
  bundle needs no per-backend name pinning either.

## `temper.out` and pluggable backends

Backends are an open set, but a published version is immutable. If
translations are inside the bundle, a backend added later, or a third
party's, can't add its translation to an existing version, and a backend
fix can't republish a translation without a new library version. I'd
split them:

- **The library bundle:** source (with `temper.keep`) and `.tempermeta`.
  Immutable, identified by its digests. This is what a version *is*.
- **One translation artifact per backend,** naming the library bundle's
  digest, the compiler's version, and the backend's, with its own
  `dirHash` and its own attestation. A registry can add translations to
  an existing version, or supersede one with a revision, which is a new
  artifact, never a change to an old one.

The first cut can still make both in one run, and the per-backend
`dirHash` the draft already has is exactly the translation's identity.

## Library names and organizations

There's no way to say a library belongs to an organization yet; a name is
just `export let name = "…"`. Vale's notes expect a namespace per
organization (against dependency confusion on private registries) mapped
to each host registry's scheme: npm scopes, Maven groupIds, NuGet prefix
reservation. The syntax belongs in RFC 679, not here. What matters for
719 is only that a name may later contain a separator: carry the full
name as data in `bundle.json`, and define one encoding from a name to a
file name and a tag, so `NAME-VERSION.tar.gz`, `NAME-VERSION/`, and
`NAME@VERSION` tags survive `org/name`.

## Things to settle in the format now

These are cheap now and breaking later.

1. **Name the bundle's identity.** The registry's "same version with the
   same digests is a no-op" needs to say *which* digests. Tarball bytes
   can differ between `bundle.py` and `temper bundle`, or between two
   compiler versions writing tar headers differently, while the content
   is the same. I'd make the identity the set of part `dirHash`es (or one
   `dirHash` over all parts, `.tempermeta` aside) and treat the tarball's
   SHA-256 only as the signature's subject.
2. **`bundle.json` written canonically.** It's excluded from `files.txt`,
   but two rebuilds should still give identical `bundle.json` bytes:
   sorted keys, fixed number formats, no whitespace choices, UTF-8, one
   final newline. Say so in the format.
3. **Name rules that extract everywhere.** NFC, no case collisions, no
   links, and no newlines are good. Add what Windows refuses, since
   `temper bundle` runs there and users unpack there: reserved names
   (`CON`, `NUL`, `COM1`, … with any extension), trailing dots or spaces,
   `:` and the other characters Windows forbids, and perhaps a total path
   length limit. Also forbid `.tempermeta` as a name inside a part.
4. **Modes.** `dirHash` ignores them, and the bundle says no owners, but
   what about the executable bit? A backend's output can contain scripts
   (a Gradle wrapper, say). Either declare that bundles carry no modes
   and every file extracts as 0644, or record executable files in
   `files.txt` some other way. Deciding now keeps the tarball
   reproducible.
5. **Digest agility.** `dirHash` is pinned to SHA-256. Fine for years,
   but write digests as in-toto digest sets (`{"dirHash": "…"}`,
   `{"sha256": "…"}`) everywhere in `bundle.json`, so a later algorithm is
   a new key, not a new format.
6. **What `temper.out/BACKEND` contains.** The draft flags this; I'd
   define it as exactly the files in the compiler's manifest, generated
   or copied host code, and nothing else, so the manifest *is* the
   definition and there's no second list to drift.

## The publish workflow

- **"The run's conclusion is not failed" can't be checked at upload.**
  The attest-and-publish job is part of the run, so the run hasn't
  concluded when it uploads. In the TanStack case the malicious runs
  failed *after* publishing. Options: the registry checks that the run's
  *other* jobs (test, build) concluded successfully, through the API,
  before accepting; or it accepts into a pending state and makes the
  version visible only after the whole run concludes successfully. The
  second is stronger, since it also catches a later step failing, and
  it's cheap if versions already have a status.
- **Compile-time evaluation in the build job.** The draft notes the
  compiler may run library code. That code can then write anything into
  the bundle, but it could equally have been in the source, which the
  bundle attests anyway, so the risk is bounded by what's attested. Worth
  one sentence saying so, since readers will ask.
- **The compiler binary is part of the trust chain now.** `tools.json`
  wants the compiler's exact commit. Today a rebuilt `temper --version`
  can report a stale commit (to-do t1855: the build script doesn't rerun
  when HEAD moves). That has to be fixed before `tools.json` means
  anything.
- **Reproducibility is a compiler property to start testing early.** A CI
  job that builds the same commit twice (different directories,
  different machines if possible) and compares `files.txt` would find
  nondeterminism (hash iteration order, absolute paths in source maps,
  timestamps) long before anyone tries independent rebuilds.

## `temper bundle`

- **Committed bytes versus the working tree.** Bundling from the commit
  is right, but a maintainer who edits, runs `temper bundle`, and gets a
  bundle without their edits will be confused. Say so: warn (or refuse
  without a flag) when the working tree differs from the commit for any
  file that goes in the bundle.
- **Git attributes and LFS.** "As committed" sidesteps `eol` and filter
  attributes, good. But an LFS-tracked file's committed bytes are a
  pointer, not the content. Refuse LFS pointers in a bundled library
  rather than silently shipping pointers.
- **Submodules.** If a dependency is a submodule (as in Vale's work
  root), its "committed bytes" are at the submodule's commit. Worth
  stating how `temper bundle` follows a gitlink, since that's how
  dependencies are found today.
- **Reading Git.** Of the two options in Open issues, I'd use the `git`
  command for a first cut: it handles every repository format and object
  store, and shelling out to it is easy to test. A Git library is a large
  dependency for a read-only use.
- **Outside Git,** I'd refuse to bundle by default, since there's no
  commit to name, with a flag that bundles the working tree and records
  no `gitCommit`. Such a bundle can be tested but the workflow shouldn't
  publish it.
- **`sha2` and the MSRV.** SHA-256 in `.temper-manifest` and in
  `temper-bundle` is where Mike's `sha2` question comes from. Hashing
  every output with SHA-256 is fast (gigabytes a second with SHA
  instructions), so incremental builds won't notice.

## Versions and `temper bump`

- **Spelling.** I'd take `my-lib@1.0.1`. The quoted `'my-lib -> 1.0.1'`
  is dangerous when someone forgets the quotes: the shell silently
  creates a file named `1.0.1` and the command sees `my-lib -`. For the
  guarded form, a flag reads well and can't be mis-parsed:
  `temper bump my-lib@1.0.1 --from 1.0.0`.
- **Tags for several libraries in one repository.** `NAME@VERSION` works
  as a Git tag (`@` is allowed; only `@{` isn't) and matches the bump
  spelling, as Changesets does for JavaScript monorepos. Single-library
  repositories could keep `vX.Y.Z`; the workflow accepts either when
  the name matches.
- **The version builds write.** I'd write `0.0.0-unversioned` into
  package files too, so a translation and its bundle agree. Differing
  from Kotlin Temper here is fine now that tempest replaces it.
- **Bumping after publish** needs push rights the workflow otherwise
  never has. I'd leave it to the person, or a separate small workflow,
  rather than give the publishing workflow `contents: write` on
  branches.

## Scope

- **Libraries sharing a repository:** one bundle per library. The
  registry's unit is a library, versions are per library, and Kelpto's
  four can still be released together by bumping them together.
- **Two documents.** The format (paths, digests, name rules,
  `bundle.json`) should be stable soon and is what Vale and
  `temper bundle` both implement. The workflow, provenance, and registry
  policy will keep moving. Splitting them, or at least marking which
  sections are normative for the format, lets the format be accepted
  first.

## Hostile tarballs

For the registry's checks, beyond absolute paths, `..`, and links:
hard links, device and FIFO entries, duplicate entries for one path,
PAX and GNU long-name headers that override a path, entries whose names
differ only by Unicode normalization or case, decompressed-size and
entry-count limits (gzip bombs), directory depth, and a final check that
every extracted file is listed in `files.txt` and nothing listed is
missing. A shared test corpus for `temper-bundle` and `bundle.py` would
catch disagreements between them too.
