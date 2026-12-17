# Proposal: What's in a published library

Author(s): Mike S.

Last updated: 2026-12-15

Status: Draft, notes stage

Discussion at https://github.com/temperlang/temper/issues/719

## Abstract

A published version of a Temper library needs to be a file: a tarball
with an internal structure, which a registry like Tempe Vale can store,
check, and hand out.  This proposal is about what's in that tarball, how
its contents are hashed, how it's signed and attested, and how a GitHub
action produces it, so that a library's users can learn which source,
toolchain, and dependencies a translation came from.

The structure needn't be final to start testing a publish flow.  Where a
bundle is placed, and how a registry is told about it, should stay
stable; what's inside can grow.  But it should be shaped from the start
to plug into software supply chain metadata (in-toto, SLSA, Sigstore,
and SBOMs), so these notes start with what others have done, and the
mistakes they've learned from.

## Background

### What #719 asks for

- A gzipped tarball, signed.
- A `.tempermeta` directory in it, with hashes of the tools, the
  dependencies, the workspace, and the source.
- `temper.out` as the payload, the translations.
- `temper.keep`, optionally, since it's useful.
- For a library whose source is in Git, the source hash is Git's own
  commit hash, SHA-1 for now.  Other files are hashed with a stronger
  algorithm, and what `.temperignore` ignores isn't hashed.
- The GitHub action that translates a library: what it takes as input
  (probably a semver), what it produces, and whether it can write
  releases.

### What a translation depends on

A `temper.out/<backend>` tree is a function of:

- the library's **source**, at a commit;
- the **toolchain**: the compiler binary, the commit it was built from,
  and its version;
- the **dependencies**: other Temper libraries, at versions with hashes,
  and each backend's host packages that the library's config names, as
  JS's `dependencies`;
- the **workspace**: the work root's settings and the options the build
  ran with, such as which backends.

Hand-written host code, like `_connected.js`, is part of the source, but
it ends up in the output.  Someone reviewing a translation wants to know
which files the compiler didn't write.

### Signatures and reproducibility

Signing needs a private key, so a signed artifact can't be reproduced by
anyone who doesn't have the key.  Whatever is meant to be reproducible
must be the **unsigned** content: the files and their digests.
Signatures and attestations are statements *about* those digests, kept
apart from them, so that anyone who rebuilds can compare digests, and
any number of parties (the builder, the registry, a rebuilder) can add
their own signatures without changing what's signed.

This is also why reproducibility isn't needed to trust a build: an
attestation says *who* built the bytes.  Reproducibility is the stronger
property that lets someone check that claim without trusting the
builder.  It's for later, and it depends on the compiler being
deterministic, which is worth fixing wherever it isn't.

## What others have done

### Trusted publishing

Most package registries now let a CI job publish without a stored
secret.  The job asks its CI platform for a short-lived OpenID Connect
token, signed by the platform, whose claims name the repository, the
workflow, the ref, and the commit.  The registry checks them against
what the package's maintainers registered as its *trusted publisher*.
PyPI started this in 2023
([announcement](https://blog.pypi.org/posts/2023-04-20-introducing-trusted-publishers/));
crates.io, npm, NuGet, Packagist, and RubyGems have followed.  The
OpenSSF's
[Trusted Publishers for All Package Repositories](https://repos.openssf.org/trusted-publishers-for-all-package-repositories)
is the cross-registry guide.  One point from it: a registry shouldn't
take the OIDC token as the credential for its publishing API, but
exchange it for a short-lived token of its own.

The spec for Vale has stored secrets instead (`LibraryAutomation`).
Trusted publishing avoids storing them at all, for hosts that issue
OIDC tokens.

### Attestations: in-toto, DSSE, Sigstore

The formats have settled:

- An **in-toto Statement** (v1) names its *subjects*, each a name and
  digests, and has a *predicate* with a type URI saying what's claimed.
  SLSA Provenance is one predicate type, saying how the subjects were
  built.
- It's signed as a **DSSE** envelope.
- **Sigstore** signs it without a long-lived key: the signer's OIDC
  identity gets a short-lived certificate, and the signature is recorded
  in a transparency log (Rekor), or timestamped.  A *Sigstore bundle* is
  one file with everything needed to verify.

[PEP 740](https://peps.python.org/pep-0740) shows how a registry uses
them ([spec](https://packaging.python.org/en/latest/specifications/index-hosted-attestations/),
[Trail of Bits' overview](https://blog.trailofbits.com/2024/11/14/attestations-a-new-generation-of-signatures-on-pypi/)):

- each attestation has exactly one subject, whose digest must match the
  uploaded file;
- PyPI accepts only attestations it can verify, at upload;
- it accepts two predicates per file: a *publish attestation*, saying a
  trusted publisher uploaded it, and SLSA Provenance, saying where it
  was built from;
- attestations are served alongside the files, and may be added later.

npm's `--provenance` is SLSA Build Level 2: built on a hosted platform,
with authenticated provenance.

### Isolating the build

SLSA Build Level 3 adds that a build can't influence other builds, or
reach the signing identity.  On GitHub, the
[slsa-github-generator](https://security.googleblog.com/2022/04/improving-software-supply-chain.html)
does it with a *reusable workflow*: a library calls it, and can only
pass its declared inputs.  The OIDC token's `job_workflow_ref` claim
names the reusable workflow, so a verifier knows the trusted workflow
built the artifact, not just that something in the repository asked
for it.  The trust then rests on whoever controls the shared workflow.

### Incidents, and what they teach

**Ultralytics, PyPI, December 2024**
([PyPI's analysis](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/)).
A known script injection in a GitHub Actions workflow let an attacker
poison the Actions cache that the release build restored.  The
malicious releases had valid provenance: it truthfully named the
repository and workflow that built them.  Later releases used a
leftover PyPI API token from before the project used trusted
publishing.

**TanStack and "mini Shai-Hulud", npm, May 2026**
([SLSA's analysis](https://slsa.dev/blog/2026/05/mini-shai-hulud-what-slsa-can-and-cannot-do)).
A `pull_request_target` workflow ran a fork's code with the base
repository's permissions; it poisoned a cache that the release workflow
restored, since cache scope is shared across triggers; and that code
read the job's OIDC token from the runner's memory and published
directly, skipping the workflow's own checks.  84 package versions
carried correct provenance.  Both malicious runs *failed*, yet had
published.

The lessons:

1. Provenance records what happened, not whether it was acceptable.
   It stops impostors, who can't get provenance for a repository they
   don't control, but not a compromised build in the right repository.
2. Caches are a trust boundary.  The build that's attested mustn't
   restore anything another workflow could have written.
3. Code from the library, its tests, and its dependencies must not run
   in a job that holds `id-token: write`, or `contents: write`.  Ask for
   them only in a job that runs no such code.
4. Pin actions by commit, and keep permissions least-privilege.
5. Registries should notice a publish whose workflow run failed.
6. Once trusted publishing works, revoke every older credential.
7. Bind a trusted publisher to a GitHub *environment* with required
   reviewers, if maintainers want a human to approve each release.
8. SLSA's *source track* (v1.2) is about how commits got in: review,
   branch protection.  Build provenance says nothing about it.

### Archives' bytes aren't stable

In January 2023, GitHub upgraded Git, whose `git archive` had switched to
its own gzip implementation.  Every generated source archive got a new
checksum, though the files were the same, and builds that pinned those
checksums broke, Bazel's most visibly
([Bazel's post](https://blog.bazel.build/2023/02/15/github-archive-checksum.html),
[GitHub's](https://github.blog/open-source/git/update-on-the-future-stability-of-source-code-archives-and-hashes/)).
GitHub's advice is to upload release archives, whose bytes don't change.

So the digest that identifies a bundle's *contents* shouldn't depend on
how it's compressed or archived.  Go's
[`dirhash`](https://pkg.go.dev/golang.org/x/mod/sumdb/dirhash) is one
answer: its `h1:` hash is the SHA-256 of a sorted list of each file's
SHA-256 and name, so a zip's encoding, compression, and timestamps don't
matter.  Go's checksum database then logs those hashes publicly, so a
module's contents can't quietly change.

### Private repositories

GitHub's artifact attestations for a *public* repository go to
Sigstore's public instance, and so into its public transparency log,
names and all.  For a *private* repository they need GitHub Enterprise
Cloud, and use GitHub's own Sigstore instance, which has no
transparency log, only a timestamp
([GitHub's docs](https://docs.github.com/en/actions/concepts/security/artifact-attestations)).
A private library, like secure-composition is now, either goes without
Sigstore attestations or would leak its name into a public log if made
on the public instance.

### Verification summaries

A registry that checks provenance at upload can say so in a signed
[Verification Summary Attestation](https://slsa.dev/spec/v1.1/verification_summary)
(VSA): which policy, which levels, passed or failed.  Consumers then
check one signature from a verifier they trust, rather than every
claim.  Vale could be such a verifier, and it works for private
libraries, whose attestations aren't public.

## Proposal

A first cut, enough to publish and test a flow, with a named place for each
kind of metadata that comes later.  Readers ignore what they don't know, so
filling those places in later doesn't change the format.

### Two files per release

```
NAME-VERSION.tar.gz                  the bundle
NAME-VERSION.tar.gz.sigstore.json    its public signature, later
```

The second file is a [Sigstore bundle](https://docs.sigstore.dev/about/bundle/):
one DSSE-signed in-toto statement, with the signing certificate and its
transparency log entry or timestamp, so it can be checked without anything
else but Sigstore's trust root.  The first cut doesn't make it.  A registry
records that a version has no signature, and shows it as uploaded, not
built.  A private library, without GitHub Enterprise Cloud, never has one.

### The bundle

```
NAME-VERSION/
  .tempermeta/
    bundle.json        now: the format version, the name, the version, and
                       each translation's digest
    files.txt          now: one line per file, as `sha256sum` writes them
    tools.json         now: the compiler's version, the full commit it was
                       built from, and whether its tree was modified;
                       later: its binary's digest
    source/dirhash     now: workroot-snapshot's digest
    source/git-head    now: the library's commit, if in Git
    dependencies.json  later: Temper libraries and host packages, by digest
    workspace.json     later: the work root's settings, the build's options
  readmes/             READMEs given with `--readme`, by their file names
  workroot-snapshot/   the files the build read, by their paths under the
                       work root
  temper.out/BACKEND/  each backend's translation
  temper.keep/         optional
```

- **A part's digest is a `dirHash`.**  in-toto registers
  [`dirHash`](https://github.com/in-toto/attestation/blob/main/spec/v1/digest_set.md)
  as Go's
  [`dirhash`](https://pkg.go.dev/golang.org/x/mod/sumdb/dirhash) `h1`
  without its prefix, in lower-case hex: the SHA-256 of the sorted lines
  `HEX-SHA-256  NAME\n`, one per regular file.  Timestamps, modes,
  directories, and how the tarball is encoded or compressed don't matter.
  `files.txt` is those lines, for the whole bundle but itself and
  `bundle.json`, so anyone can see what changed between two bundles.
  The parts are `source`, each `temper.out/BACKEND`, and `temper.keep`.
- **Temper's rules on top of Go's:** names are UTF-8 in NFC, no two names
  in a part differ only in case, no symbolic links, and no name holds a
  newline.  A file's bytes are as committed: checkouts mustn't convert line
  endings, which is why the source's identity is also its commit.
- **The source's identity is its commit**, `gitCommit`, SHA-1 or
  SHA-256 as the repository is.  `source`'s `dirHash` is of the exact bytes
  compiled, and lets a bundle be checked without Git.
- **The compiler makes bundles,** as `temper bundle`; see below.
- **What's in `temper.out/BACKEND`** needs defining: what the compiler
  wrote and the host code it copied, not what backend tools left there,
  like `node_modules`, `__pycache__`, or Cargo's `target`.  Host code is
  listed apart in `bundle.json`, later.
- **The tarball is written reproducibly** (sorted entries, the commit's
  time, no owners), but nothing depends on its bytes but its own SHA-256,
  which is what a signature's subject is.
- **Nothing about the release is inside.**  Release commentary, like
  "Some bug fixes; see the release notes at URL", and who published it,
  don't change a translation, so they'd only stop two builds of one commit
  from matching.  They go beside the bundle: in the request to the
  registry now, and in the signed provenance later.

### `temper bundle`

Bundles are made by the compiler, not by a separate tool:

```
temper bundle [--library NAME] [--version V] [-b BACKEND]... [-o DIR] [--no-test] [--prod]
```

- **It finds what the library uses.**  Only the library and the libraries
  it uses, directly or not, are copied, each as committed, so other
  libraries in the work root can't change or break the bundle, and no list
  of dependencies has to be given.
- **It tests, then builds.**  It puts the committed source, and the
  libraries it uses, in a fresh work root and runs the tests there.  Only
  if they pass does it make a second fresh work root and build in it, which
  is what's published.
- **`--prod` is wanted, not required.**  It's
  [RFC 685](../685-testonly/README.md)'s proposed mode: TmpL with only what
  production code reaches, so no tests, test items, or test init, and no
  `@testonly` code at all.  A bundle is a fine bundle without it; today's
  builds put translated tests in `temper.out` (as `test/` for JS, and
  `tests/` for C#, Lua, and Python), and a bundle just carries them.  So
  `temper build`, `temper test`, and `temper bundle` accept `--prod` from
  the start, doing nothing at first, and the publishing workflow always
  passes it.  As RFC 685's mode is built, published bundles shed test code
  without the workflow changing.  Whether a bundle was built with `--prod`
  is a build option, so it goes in `workspace.json`, and later the
  provenance, with the others.
- **`--no-test` is for an isolated build.**  Tests run the library's code
  in each backend's runtime, which can write anywhere the user can,
  including over a later build's outputs.  On a maintainer's machine that's
  their own code; in the publishing workflow, tests run in a job of their
  own, and the build job, which depends on it, runs
  `temper bundle --no-test`, so the library's code never runs where the
  bundle is made.
- **That tests passed isn't in the bundle.**  It's a fact about how the
  bundle was made, not about what's in it, like the release note, so a
  tested and an untested bundle of one commit are the same bytes.  It goes
  in the provenance later, with the test job's run.

- **It hashes what it compiled.**  The compiler reads every source file and
  writes every output, so it records the digests as it goes rather than a
  second program finding the files afterwards and agreeing, or not, about
  what's in `temper.out`.  It already writes
  `temper.out/BACKEND/.temper-manifest`, each file it generated with a
  64-bit hash of its text, for incremental builds; with SHA-256 there, the
  manifest is its record of its outputs, and it knows which files are host
  code it copied.
- **Source is as committed.**  The source's bytes and `dirHash` are what's
  committed at the commit being bundled, not the checkout's, which a
  line-ending conversion may have changed.  It builds the translations in a
  fresh work root made from those bytes and the libraries it uses, so
  nothing a checkout has accumulated gets in.
- **Anyone can run it.**  A maintainer sees exactly what would be
  published, on any platform `temper` runs on, without the action.

Doing it in Rust, in Temper's own toolchain, has knock-on benefits:

- **One release pipeline.**  The publish workflow already fetches a
  pinned `temper` and checks its digest; there's no second tool to build,
  pin, verify, and, later, attest.
- **One ecosystem to trust.**  Publishing depends on crates Temper already
  vets (`sha2`, `flate2`, `tar`), not on PyPI or npm too.
- **One implementation of the format.**  A small crate, shared by
  `temper bundle`, which writes bundles, and a registry's Rust code, which
  checks them, as Vale's server does, so they can't drift, and share a
  hostile-tarball test suite.
- **One reproducibility discipline.**  Fixes for nondeterminism in the
  compiler's output carry straight into bundles.

publish-action's `bundle.py` is a second, independent implementation, in
Python's standard library.  It's how bundles are made until `temper bundle`
exists, and afterwards a reference: two implementations written apart that
agree on `files.txt` and `dirHash` are good test vectors for the format.

### Versions, and `temper bump`

A bundle's version is `--version`'s, or else what `config.temper.md`
exports as `version`.  A config that gives none is `0.0.0-unversioned`:
valid SemVer, a pre-release, so it sorts before every version a library
gives itself.  Anyone can bundle a library without first deciding on a
version, and the name says plainly what it is.  A config that gives
`0.0.0` is `0.0.0`.  The publishing workflow refuses both: a registry's
versions are immutable, so a second, different unversioned bundle
couldn't be published anyway.

Changing a version by hand is easy to get wrong, and the workflow checks
that the release's tag matches the config, so the compiler should do it:

```
temper bump [--dry-run] NAME@SPEC [NAME@SPEC]…
```

A *bump specifier*, `SPEC`, is a list of changes separated by commas,
with any spaces around the commas ignored, applied in order to the
library's current version, or to `0.0.0` if it has none:

- A semantic version, as the first change only, replaces the version.
- `major`, `minor`, `patch` increment that number and zero those after
  it.  The pre-release and build are kept.
- `pre=IDS`, `build=IDS` replace the pre-release or build identifiers;
  `IDS` may be empty, which removes them.
- `pre+=IDS`, `build+=IDS` append identifiers.
- `pre-=IDS`, `build-=IDS` remove every identifier equal to one given;
  ones not present are ignored.
- Anything else is an error, as is a result that isn't a valid version.

`IDS` is a dot-separated list of identifiers, as SemVer's grammar has
them.  Identifiers are an ordered list, as SemVer's precedence rules
treat them, so `+=` appends even an identifier already present;
`pre-=wip, pre+=wip` gives exactly one `wip`, at the end.

```
temper bump my-lib@1.0.1
temper bump my-lib@minor                 # 1.4.3 to 1.5.0
temper bump my-lib@pre=                  # 1.0.1-wip to 1.0.1
temper bump 'my-lib@patch, pre+=wip'     # 1.0.1 to 1.0.2-wip
temper bump 'my-lib@major, pre=wip'      # 1.4.3 to 2.0.0-wip
temper bump my-lib@pre=rc.2              # 2.0.0-rc.1 to 2.0.0-rc.2
```

The rules are few on purpose, and nothing beyond them is blocked:
`minor,major,major` on `1.4.3` is `3.0.0`, which is silly but follows
from them.  Whether a version can be released isn't bump's concern
either: it will write `0.0.0` or a `wip` pre-release, and the workflow
refuses to publish them.

How to write a library with its specifier is still to be settled (see
[Open issues](#open-issues)).  `NAME@SPEC` is what's sketched here.

- **It edits the version's text, and nothing else.**  Config settling
  already keeps where each export's name is (`Config::keys`) and where each
  property's value is in an object literal; keeping the span of each
  top-level export's value too is small.  `temper bump` then splices the new
  version into that string literal, so the rest of the file, Markdown and
  all, is byte for byte the same.  A version that isn't a string literal
  (computed, say) is refused, saying where it is.  A config with no
  `version` gets `export let version = "…";` after its `name`'s export.
- **It succeeds or fails plainly.**  It writes a valid semantic version
  and exits with 0, or writes nothing, says why on stderr, and exits with
  1.  When several libraries are bumped, any error means none is written.
- **It says what it changed,** in the `path:line:` form editors link,
  the version's line as it was and as it is:

  ```
  $ temper bump 'my-lib@patch, pre+=wip'
  src/config.temper.md:7: export let version = "1.0.1";
  src/config.temper.md:7: export let version = "1.0.2-wip";
  ```

  A config without a version shows `(none)`, then the line inserted.
  Errors carry the same prefix when they're about a place in a config.
  Scripts that don't want the lines can discard them; if Temper's
  commands gain a quiet flag, bump respects it.
- **`--dry-run`** does everything but write: it parses the specifier,
  finds the version, and computes and checks the new one, then prints and
  exits as a real run would.  It's how to work out the specifier that does
  what's wanted, and a workflow can use it to check one beforehand.
- **It's the one place versions change,** so when libraries' configs
  name the versions of the libraries they use
  ([RFC 679](../679-library-config/README.md)), bumping one can update
  the others' requirements in the same work root, and bumping several at
  once keeps libraries released together in step.
- **It writes and checks, but doesn't commit or tag;** that's the
  person's, or a workflow's, with its own permissions.

#### Two ways projects branch

Projects branch in one of two ways, and both need to work without a
person editing versions by hand:

- **Releases cut from main.**  Work happens on main; each release is
  tagged on it, and a maintenance branch is made from a tag only if an
  old version needs a fix.  Either bump, then publish (`temper bump
  my-lib@patch`, commit, publish a release tagged with the new version),
  or keep main at a work-in-progress version: the config says `1.0.1-wip`
  while work goes on, so nothing built from main can be mistaken for a
  release; to release, `temper bump my-lib@pre=` (to `1.0.1`), commit,
  publish; then `temper bump 'my-lib@patch, pre+=wip'` (to `1.0.2-wip`)
  and commit.
- **Branching early for a new version.**  The next version is worked on in
  a branch of its own, made with `temper bump 'my-lib@major, pre=wip'`
  (`2.0.0-wip`), perhaps with published pre-releases from it
  (`my-lib@pre=beta.1`, `my-lib@pre=rc.1`), while main holds the latest
  stable version and gets its fixes (`1.4.3`).  When the branch is stable
  it merges into main, and `temper bump my-lib@pre=` there gives `2.0.0`.

What that asks of each part:

- **`temper bump`** works on whatever branch it's run on, and treats
  `wip` as just a pre-release identifier, so one command serves both
  styles.  Merging a branch at `2.0.0-wip` into main at `1.4.3` conflicts
  on the version line, or carries `-wip` into main; either way the bump
  after the merge settles it, and the workflow's refusal of `wip` catches
  a merge that forgot to.
- **The workflow** publishes from any branch or tag the library's owners
  allow, not only main.  It refuses `0.0.0`, and `unversioned` and `wip`
  pre-releases; `beta` and `rc` pre-releases from a version branch are
  publishable.  `0.0.0` is valid SemVer, so refusing it is Temper's
  policy, not SemVer's: it keeps badly versioned releases out of projects'
  GitHub releases.  If any step fails, the workflow logs why and does
  nothing after it; only when every step before has passed does it build
  the bundle, attach it to the GitHub release, and send it to Vale.
- **The registry** accepts versions in any order: `1.4.3` published after
  `2.0.0-beta.1`, or after `2.0.0`.  Its *latest* version is the highest
  by SemVer precedence that isn't a pre-release, not the one published
  most recently, so a maintenance release doesn't take over the library's
  page, and a pre-release never does.  (Vale already works this way:
  `latestRelease` in `model/semver.temper.md`.)

### Release commentary

The person starting a release writes a note for it.  It's the GitHub
release's body, the version's notes on the registry's page, and, later, an
external parameter in the provenance, so the text as it was at build time is
signed.  A release body can be edited on GitHub afterwards; the registry keeps
its own copy.

The workflow starts either way: from a published release, whose body is the
note; or by hand, with the version and the note as inputs, in which case its
last job makes the release.

### Where the metadata goes later

The provenance will be SLSA Provenance v1, in the signature file:

- `buildType`: a document of Temper's, for the publish-action workflow,
  saying what its parameters are and how to rebuild from them;
- `externalParameters`: the repository and tag, the library's directory,
  the backends, the Temper version asked for, and the release note;
- `resolvedDependencies`: the source commit, the compiler binary by
  SHA-256, and each dependency library by `dirHash`, the same records as
  `tools.json` and `dependencies.json`;
- `builder.id`: the reusable workflow, at its ref;
- subjects: the tarball by SHA-256, and each `temper.out/BACKEND` by
  `dirHash`, so a translation later published to npm or PyPI can be tied
  back to it by its files.

### The GitHub action

A reusable workflow, `temperlang/publish-action`, that a library calls at
a commit, with only data as inputs: the library's directory, the
backends, the Temper version.

1. **Trigger:** a release is published, tagged `vX.Y.Z`.  The tag must
   match `config.temper.md`'s `name` and `version`.  The release's body
   is the version's release notes.
2. **Test job:** `temper test` on each backend, in a fresh work root of
   the committed source, as `temper bundle` would.  Read-only permissions.
   It runs the library's code, so it never touches the bundle.
3. **Build job:** a fresh checkout, a compiler downloaded and checked
   against a known digest (never from the Actions cache), and
   `temper bundle --prod --no-test`, once the test job passes.  Read-only
   permissions.  It runs
   the compiler, which may evaluate library code at compile time, so it
   holds no tokens.
4. **Attest and publish job:** gets the bundle, checks the manifest,
   then with `id-token: write`, makes the provenance attestation, sends
   the bundle and attestation to the registry, and with
   `contents: write`, attaches them to the GitHub release.  It runs no
   library code.

### What the registry does

- Exchange the OIDC token for a short-lived publish token, after
  checking its claims against the library's trusted publisher, including
  `job_workflow_ref`.
- Check the run's conclusion is not failed, the bundle's digests, its
  size, and its tar entries (no absolute paths, no `..`, no links), and
  that the manifest's name and version match.
- Versions are immutable.  The same version with the same digests is a
  no-op; different digests are a conflict.
- Record the provenance, sign its own VSA, and show on the version's
  page what was verified: "built by publish-action v1 from commit …, with
  Temper … ", or "uploaded" for versions without provenance.

## Rationale

To be written.  Alternatives to weigh:

- Stored automation secrets (the spec's `LibraryAutomation`) instead of,
  or as well as, trusted publishing, for hosts without OIDC.
- A composite action instead of a reusable workflow: easier to adopt,
  but the caller's own steps share the job, so it can't reach Build L3.
- Hosting bundles at the code host (release assets) and storing only a
  URL, versus the registry storing them.  Private libraries' release
  assets need the host's credentials to download, and the registry, not
  the host, should decide who may download.
- Embedding signatures in the tarball, versus detached.
- What makes bundles:
  - a Python script, like `bundle.py`: Python is on every GitHub-hosted
    runner, and a standard-library script adds nothing to trust, but it's
    a second program that must agree with the compiler about its outputs;
  - a Rust tool of its own: small, a few megabytes, but it needs its own
    release, digests, and attestations, the pipeline `temper` needs anyway;
  - Rust built from source in the action: minutes a run, or the Actions
    cache, which is how the Ultralytics and TanStack builds were poisoned;
  - a JavaScript action, GitHub's own kind: an npm dependency tree in the
    publishing path;
  - the compiler, `temper bundle`: chosen, for the reasons above.

## Compatibility

A new format, so nothing to break yet.  `.tempermeta` should carry a
format version, and readers should ignore what they don't know.

## Implementation

First cut, to unblock publishing and seeding:

1. *Done:* `bundle.py`, in temperlang/publish-action, which makes a bundle
   from a library at a commit, reproducibly.
2. *Done:* Vale's publish path: it reads a bundle (`server/src/bundles.rs`),
   checks it and records the version (`model/publishing.temper.md`), and
   seeds a local database with Vale's own libraries through it.
3. *Mostly done:* `temper bundle`, with the format in a crate a registry
   can use too (`temper-bundle`); its bundles match `bundle.py`'s, file for
   file.  Still to do: SHA-256 in `.temper-manifest`.
4. The `publish-action` workflow, calling `temper bundle`.
5. `temper bump`, after config settling keeps where each export's value
   is.

Then, in any order: `tools.json`, `dependencies.json`, and
`workspace.json`; trusted publishing; the signature file with SLSA
provenance; attested Temper releases; verification summaries; rebuilding to
check reproducibility.

## Testing

To be written.  At least: bundle digests that don't change when only
compression or tar encoding does; a hostile-tarball suite for the
registry's checks; and the workflow run against a test library.

## Documentation

To be written: the bundle format, for registries and tools; the action,
for library maintainers.

## Open issues

- **How `temper bump` names a library with its bump specifier.**
  - `my-lib@1.0.1` builds on habits people already have: npm's
    `npm install my-lib@1.0.1`, pip's `my-lib==1.0.1`, and Go's
    `go get example.com/my-lib@v1.0.1`.  Go's is the closest precedent,
    since it *changes* a requirement to that version, as bump does.  But
    `@` reads as "at", not "to", and with a relative specifier
    (`my-lib@minor`) it reads less like a version than a tag.
  - `'my-lib -> 1.0.1'` says "to" plainly.  It needs quoting, since a
    shell reads `>` as a redirection (unquoted, it writes to a file named
    `1.0.1`), but quoting is a habit already, as for `find`'s patterns.
    As one argument it also leaves room for `'my-lib 1.0.0 -> 1.0.1'`,
    which bumps only if the current version is `1.0.0`.  That's useful in
    scripts and workflows, where a stale version means something went
    wrong.  Either way, a specifier with spaces after its commas is
    quoted whole: `'my-lib -> patch, pre+=wip'`.

- **The version translations carry.**  Builds write `0.0.1`, Kotlin
  Temper's default, into package files (`package.json`, `pyproject.toml`,
  …) for a library with no version, while its bundle is
  `0.0.0-unversioned`.  Builds could use `0.0.0-unversioned` too, which
  differs from Kotlin Temper.
- **Tags for several libraries in one repository:** `vX.Y.Z` names one
  version; a repository releasing libraries separately needs
  `NAME-vX.Y.Z` or similar, which `temper bump` and the workflow agree on.
- **Whether the workflow bumps after publishing,** to the next `-wip`.
  That needs it to push a commit, which its jobs otherwise never do.

- **What `temper.keep` holds,** and whether it belongs in a published
  bundle.
- **Where dependencies come from.**  Temper libraries don't declare
  versions of each other yet (see RFC 679); the vale work root uses
  submodules.  `dependencies.json` needs a way to name a dependency and its
  digest.
- **Libraries that share a repository,** like kelpto's four: one bundle
  each, or one for the repository?
- **`--prod`'s open questions,** from RFC 685: whether exported
  `@testonly` declarations are left out, and whether a production build
  skips test dependencies, which needs
  [RFC 679](../679-library-config/README.md)'s library config to say which
  they are.  That same distinction decides what `dependencies.json` lists.
  And whether `--prod` also drops anything else a published translation
  shouldn't carry, per backend, such as source maps.
- **How `temper bundle` reads a commit:** with the `git` command, or a
  Git library, and what it does outside a Git repository, where there's no
  commit to identify the source.
- **SBOMs.**  Which format, SPDX or CycloneDX, should list a bundle's
  dependencies, and should the bundle include one, or should the
  registry generate it?
- **Private libraries** and Sigstore: rely on the registry's VSA, or
  require GitHub Enterprise Cloud, or another Sigstore instance.
- **Other code hosts.**  GitLab and others have OIDC tokens too, but
  their claims differ.
- **Attested compilers.**  Temper's own releases would need to attest
  their binaries, so the chain runs from the compiler's source to a
  library's translation.
