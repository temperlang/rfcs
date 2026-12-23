# Proposal: What's in a published library

Author(s): Mike S.

Last updated: 2026-12-18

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
5. Registries should notice a publish whose workflow run failed
   (here, by [publishing in two phases](#what-the-registry-does)).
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

`VERSION` here is the version without build identifiers (`+…`).  Build
identifiers are informative, not normative: as SemVer has them, they don't
take part in precedence, so they don't tell versions apart.  `1.0.0+a` and
`1.0.0+b` are one version, `NAME-1.0.0`, to a bundle's name, a tag, a
GitHub release asset, and a registry's key, and a second upload of it with
different contents is a conflict, not another version.  `bundle.json`'s
`version` is the config's in full, build identifiers and all, for whoever
wants them, and the source's digest covers them, since the config is in
the snapshot.  No file or asset name holds a `+`, which GitHub may rename
and URLs mishandle.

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
    bundle.json        now: the format version, the name, the version, the
                       source's commit, each part's digest, and where
                       the extras' root is
    files.txt          now: one line per file, as `sha256sum` writes them
    tools.json         now: the compiler's version, its executable's
                       SHA-256, and the commit it was built from
    source/uncommitted now: the snapshot's files that aren't as that
                       commit has them, if any; such a bundle isn't
                       published
    dependencies.json  later: Temper libraries and host packages, by digest
    workspace.json     later: the work root's settings, the build's options
  legalese/            license, notice, and copyright files its extras
                       give, by their paths from the extras' root; for
                       readers
  readmes/             READMEs its extras give (`--bundle-extras`), by
                       their paths from the extras' root; for readers,
                       not built from
  workroot-snapshot/   the files the build read, by their paths under the
                       work root
  temper.out/BACKEND/  each backend's translation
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
  The parts are the directories outside `.tempermeta`:
  `workroot-snapshot`, the source; `legalese` and `readmes`, if any;
  and each `temper.out/BACKEND`.  Every file outside `.tempermeta` is in
  exactly one.
- **Names any system can hold.**  A bundle is unpacked on Windows,
  macOS, and Linux, sometimes into a Git checkout, so its names follow
  two sets of rules, in the crate `temper-file-names`, which the compiler,
  `temper bundle`, and registries share:
  - *Safety*, for every part, translations included: no empty, `.`, or
    `..` component, no backslash, no control characters, no invisible
    ones (Unicode's default-ignorable code points, which HFS+ drops and
    which make names look alike), Unicode NFC, no symbolic links, and no
    component that any system reads as `.git` or `.tempermeta` (`.GIT`,
    `.git.`, `.git::$INDEX_ALLOCATION`, `GIT~1`): a `.git` directory
    unpacked into a checkout can plant hooks that Git runs
    ([CVE-2014-9390](https://nvd.nist.gov/vuln/detail/CVE-2014-9390)).
  - *Portability*, for the snapshot, the READMEs, and legalese, so a
    library builds anywhere: what Windows allows (no `< > : " | ? *`, no
    component ending in a dot or space, no device name like `CON` or
    `aux.js`, nothing like a short name, `PROGRA~1`), and at most 255
    bytes a component.  Translations are exempt: a backend names files as its
    language does, and whether its language serves Windows is its
    author's call.

  And no two names in a part differ only in case or Unicode spelling.
  The compiler holds a library's files to these as it finds them, an
  error like a parse error whatever the command, so a library that can't
  be bundled finds out when it's built, not when it's published (Temper's
  [CLI docs](https://github.com/temperlang/temper/blob/main/docs/tools/cli.md#file-names)
  list them, and why).  `temper bundle` checks every part again before
  writing, and a registry again on upload, refusing what fails.
- **The source's identity is its commit**, `gitCommit`, SHA-1 or
  SHA-256 as the repository is, when every file the build read is
  byte for byte as that commit has it.  The snapshot's `dirHash` is of the
  exact bytes compiled, and lets a bundle be checked without Git.
- **A version is one bundle:** its source, its READMEs and legalese,
  and every backend's translation, built by the library's trusted
  publisher in one run.  A new compiler, a fixed translation, another backend, or an
  edited README is a new version, a patch if nothing else changed, and
  patch versions are cheap.  The alternative, a source bundle with
  translations published apart, is weighed under
  [Rationale](#one-bundle-per-version-or-translations-apart).
- **Two kinds of digest, for two questions.**  *Which version is this?*
  The tarball's SHA-256: it covers everything, and it's what's signed and
  attested, and what a registry stores the bytes by.  *What's in it, and
  does it match?*  The parts' `dirHash`es: a translation published to npm
  or PyPI is tied back to its bundle by its part's, and a rebuild is
  checked part by part, since a rebuild from the commit reproduces every
  part but `legalese` and `readmes`.
- **READMEs are for readers.**  They aren't built from and don't
  contribute to production code, so they may come from anywhere, inside
  the work root or not, and they aren't checked against the commit.
  They're a part of their own so that changing one changes no other
  part's digest.
- **Legalese is for readers too.**  License, notice, and copyright files
  usually sit at a repository's top, outside every library, and GitHub's
  terms apply them to the whole repository, so a project gives them once
  for every bundle.  Like READMEs, they aren't checked against the
  commit and are a part of their own.  A reader can tell `LICENSE-MIT`
  from `docs/NOTICE`; what they mean is left to readers, and to a
  registry's SPDX inference, not declared.
- **Extras are named from their root.**  The *extras' root* is the
  deepest directory holding the work root and all of a bundle's READMEs
  and legalese, and each is named by its path from there: with a work
  root of `src`, `LICENSE` beside it and `src/bar/README.md` are
  `legalese/LICENSE` and `readmes/src/bar/README.md`.  `bundle.json`'s
  `extras.parentsOfWorkRoot` says how many parents of the work root the
  root is, 1 here and 0 when every extra is inside the work root, so a
  tool can relate each to the repository: the work root's `..` that many
  times, then its path.  So nothing in a bundle names a machine's
  directories, and a bundle is the same from whatever directory it's
  made.  Extras whose only shared directory with the work root is the
  file system's root, or on another drive, are an error.  Each bundle
  has its own root, so one library's READMEs don't rename another's.
  Adding an extra above the root changes the count and every extra's
  name, which is honest: tools that care, as a registry choosing what to
  show, look at the latest version, not across versions.
- **The compiler makes bundles,** as `temper bundle`; see below.
- **A compiler is identified by its executable's SHA-256,** in
  `tools.json`.  The commit it was built from is there too, but only
  informs: a build from that commit may have had other changes, and
  compiler builds aren't yet reproducible, so a commit can't be checked
  against a binary.  A compiler is trusted when its digest is one of the
  binaries of a release the Temper team has attested (see
  [Implementation](#implementation)); any other digest is a build nobody
  else vouches for.  For a published bundle, the publishing workflow
  pins its compiler by that digest, so a registry can check `tools.json`
  against the pin.  `tools.json` says nothing that might be false: not
  whether the compiler's tree was modified, which its build can't know
  reliably.
- **`temper.out/BACKEND` is everything the compiler wrote** for the
  library on that backend, as the build returned it, not files read back:
  its translation, its translated tests until `--prod` leaves them out,
  and the host code it copied.  So what backend tools leave in
  `temper.out`, like `node_modules`, `__pycache__`, or Cargo's `target`,
  is never in it, and as `--prod` improves, so do bundles.  Host code
  isn't marked: a reviewer who wants only generated files can match
  `files.txt`'s digests of the snapshot's host files against the
  translation's, since a backend copies them unchanged.  If a backend
  ever moves or rewrites them, it can say so in a file of its own in its
  output, apart from bundling.
- **The tarball is written reproducibly:** entries sorted by name, each a
  regular file with mode `0644`, time 0, and no owners, and a gzip header
  with no time or name.  So no file is executable in a bundle, even a
  script that was in its checkout; a backend that needs one executable
  says so in its own packaging.  Nothing depends on the tarball's bytes
  but its own SHA-256, which is what a signature's subject is.
- **Nothing about the release is inside.**  Release commentary, like
  "Some bug fixes; see the release notes at URL", and who published it,
  don't change a translation, so they'd only stop two builds of one commit
  from matching.  They go beside the bundle: in the request to the
  registry now, and in the signed provenance later.

### `bundle.json`

`bundle.json` is the bundle's table of contents, in a canonical form, so
two builds that agree write the same bytes: UTF-8 JSON, keys sorted by
their UTF-8 bytes, two-space indents, and a final newline.  Every digest
is an in-toto [digest set](https://github.com/in-toto/attestation/blob/main/spec/v1/digest_set.md),
an object from an algorithm's registered name to a lower-case hex value,
so the same objects can go into in-toto statements and SLSA provenance
unchanged.

```json
{
  "extras": {
    "parentsOfWorkRoot": 1
  },
  "format": 1,
  "name": "my-lib",
  "parts": {
    "readmes": {
      "dirHash": "…"
    },
    "temper.out/js": {
      "dirHash": "…"
    },
    "workroot-snapshot": {
      "dirHash": "…"
    }
  },
  "source": {
    "gitCommit": "…"
  },
  "version": "1.2.0-beta.1+build.5"
}
```

- `extras`, when there are READMEs or legalese, says where their root
  is ([above](#the-bundle)).
- `format` is this layout's version.  Readers ignore keys they don't
  know.
- `version` is the config's, build identifiers and all; the bundle's name
  drops them.
- `source` names the commit the snapshot came from, when there is one:
  `gitCommit` for Git, including tools that keep Git's format, like
  Jujutsu; another version control system would add its own key.
  Nothing requires one: Temper isn't tied to Git, and a bundle without
  one is identified by its snapshot's `dirHash` alone.  A bundle whose
  `source/uncommitted` lists files can be made, but isn't published.
- `bundle.json` and `files.txt` aren't in `files.txt`, and no digest
  covers them but the tarball's.  A reader recomputes what they say
  rather than trusting them; see [Addressing](#addressing).

### Addressing

A bundle's address is its library and its version: `NAME` and `VERSION`
without build identifiers, and later the library's organization too.
The file name, `NAME-VERSION.tar.gz`, is that address.

- **One bundle per library.**  Libraries that share a repository, like
  kelpto's four, are built together, by one `temper bundle`, but each
  gets a bundle of its own, published under its own name.
- **Everything must agree, or the bundle is refused.**  The file name, the
  tarball's one top directory, `bundle.json`'s `name` and `version`, the
  version in the snapshot's `config.temper.md`, and the library and version
  the upload is for must all name the same library and version.  A
  registry never guesses which one was meant.
- **A registry trusts nothing a bundle says about itself.**  It recomputes
  `files.txt`, every part's `dirHash`, and the tarball's SHA-256, refuses a
  bundle whose own claims differ, and stores the bytes by the SHA-256 it
  computed.  A bundle that lies about its digests can't be mistaken for
  another.
- **Only a library's publisher writes its records.**  Records are keyed by
  library and version, and only that library's trusted publisher may add
  one, so a bundle that lies can harm only its own library.
- **Versions are immutable.**  The same version with the same tarball
  SHA-256 again is a no-op; with another, a conflict, even if only its
  build identifiers or READMEs differ.
- **What a registry builds itself is addressed apart.**  A translation it
  backfills (see [Rationale](#one-bundle-per-version-or-translations-apart))
  is kept beside the library's bundle, under the same library and
  version, and marked as the registry's, never mistaken for one the
  library published.

### `temper bundle`

Bundles are made by the compiler, not by a separate tool:

```
temper bundle -o DIR [--library NAME]... [--exclude-library NAME]... [--bundle-extras JSON] [--strict-rev] [-b BACKEND]... [--prod]
```

- **It takes the work root, as other commands do.**  It builds the work
  root once and writes a bundle for each library in it.  By default
  that's every library in the work root; `--library` names which
  instead, or `--exclude-library` which not, such as examples or tools a
  project doesn't publish.  No bundle is written if
  any library to bundle, or one it uses, fails to build, but it goes on
  past the first, saying what's wrong with each.
- **Extras are what's bundled but isn't source.**  `--bundle-extras`
  gives them as JSON: `legalese`, a list of paths for every bundle, and
  `libraries`, keyed by library name, whose only extra for now is
  `readmes`, a list of paths:

  ```json
  {
    "legalese": ["LICENSE-APACHE", "LICENSE-MIT", "NOTICE"],
    "libraries": {
      "foo-core": { "readmes": ["README.en.md", "README.fr.md"] },
      "foo-featurebar": { "readmes": ["src/bar/README.en.md"] }
    }
  }
  ```

  Extras may live outside the work root, as a README about a whole
  project does, or be files a scan for sources wouldn't find, so they're
  given, not found.  A key it doesn't know is an error, so a misspelling
  doesn't quietly leave something out.  If projects keep it in a file, a
  `--bundle-extras-file` can follow.
- **It finds what each library uses.**  Only the library and the libraries
  it uses, directly or not, are copied, each as the build read it, so other
  libraries in the work root can't change or break the bundle, and no list
  of dependencies has to be given.
- **It builds; it doesn't test.**  It builds the work root as it is, and
  bundles what that build read and wrote.  Running `temper test` first is
  wise, and the example workflow below does, but it isn't required, and
  `temper bundle` doesn't do it: a test run reads the files apart from the
  build, so it couldn't vouch for the bytes bundled anyway, and tests run
  the library's code in each backend's runtime, which can write anywhere
  the user can, including over a later build's outputs.  Keeping them out
  means the library's code never runs where the bundle is made, except as
  the compiler evaluates it.
- **Backends that aren't trusted can run last.**  Today every backend is
  part of the compiler, and trusted as it is.  If backends come from
  elsewhere, or one is suspect, a build can run the trusted backends first
  and capture what they wrote, and the snapshot, digests and all; then run
  the *extra* backends, in a process of their own that can't reach what's
  captured.  The bundle already keeps the text each backend wrote, not
  files read back, and each `temper.out/BACKEND` is a part with its own
  `dirHash`, so an extra backend can't change another's translation or the
  source, and a reader that doesn't trust it can check the other parts and
  ignore its part.  `bundle.json` would say which backends ran as extras.
  They're still in the one bundle, of the one version.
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
- **That tests passed isn't in the bundle.**  It's a fact about how the
  bundle was made, not about what's in it, like the release note, so a
  tested and an untested bundle of one commit are the same bytes.  It goes
  in the provenance later, with the test job's run.

- **It hashes what it compiled.**  The compiler reads every source file and
  writes every output, so it digests them as they are in memory rather
  than a second program finding the files afterwards and agreeing, or
  not, about what's in `temper.out`.  `temper.out/BACKEND/.temper-manifest`
  stays what it is, an aid to incremental builds, and isn't in a bundle.
- **`temper.keep` is source, as the build found it.**  RFC 677's drafts
  make it a library's committed API summary, which builds compare with
  the code and rewrite.  The snapshot is the state at the start of the
  build, not after it, so once the compiler reads `temper.keep`, the
  bytes it read are in `workroot-snapshot`, under the source's digest and
  the check against the commit, like any other file, and there's no part
  of its own.  A build that rewrites it leaves the working tree unlike
  the bundle; making sure such changes are committed before a release is
  tagged, and before any bump after it, is the workflow's job.  A
  registry can later check a release against the previous version's
  summary, refusing a bump smaller than the API changes need, once RFC
  677 settles the format.  Until the compiler reads it, the scan skips
  `temper.keep`, so it's in no bundle.
- **The snapshot is what the build read, checked against the commit.**
  `temper bundle` builds the work root as it is, so a maintainer can bundle
  an edit to see what it would publish.  It then compares every file it
  read, byte for byte, with the commit it should come from: the library's
  repository's `HEAD`, and for a dependency in a submodule, the commit
  `HEAD` records for that submodule, and so on down, so one commit
  determines the whole snapshot.  Files that differ (edited, untracked,
  converted by a checkout's line-ending or LFS filters) or that no such
  commit holds are listed in `.tempermeta/source/uncommitted`, and not
  otherwise reported, unless `--strict-rev` is given: then it aborts
  unless a locally installed `git` shows that no file the build read is
  untracked or unstaged.  `git status` alone isn't enough: it calls a tree clean whose
  bytes a checkout's filters changed, misses files marked
  `skip-worktree`, and can't speak for dependencies in other repositories.
  The publishing workflow refuses a bundle that lists any file.  Outside
  Git, nothing is compared and nothing is listed, so the snapshot's
  `dirHash` is the source's only identity.
- **Git is optional, and asked little.**  Temper doesn't need version
  control, and a project may use Git, something compatible like jj, or
  something else, such as Mercurial.  `temper bundle` asks Git only for
  the commit checked out, the top of the repository holding a file, its
  object format, and the ids a commit's tree lists; it never reads a
  file through Git, but hashes the bytes the build read as Git names a
  file's content, and compares ids.  Without Git, as where it isn't
  installed, bundles are the same but name no commit, and the compiler's
  tests check exactly that.  Release flows never need uncommitted files: `temper bump` is
  committed and tagged before the workflow checks out the tag.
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

A bundle's version is only ever what `config.temper.md` exports as
`version`; there's no flag to override it.  The config is in the
snapshot, so the source's digest covers the version, and a bundle can't
claim a version its source doesn't; changing it is `temper bump`'s job.  A
config that gives none is `0.0.0-unversioned`:
valid SemVer, a pre-release, so it sorts before every version a library
gives itself.  Anyone can bundle a library without first deciding on a
version, and the name says plainly what it is.  A config that gives
`0.0.0` is `0.0.0`.  The publishing workflow refuses both, and Vale
refuses unversioned bundles: a registry's versions are immutable, so a
second, different unversioned bundle couldn't be published anyway.  But
a fallback is better than an optional field: anyone can build a bundle,
see its whole structure, and work toward one Vale accepts.  Builds write
the same fallback into package files (`package.json`, `pyproject.toml`,
…), each in its language's spelling, rather than Kotlin Temper's `0.0.1`,
so a translation and its bundle agree on what it is.

Changing a version by hand is easy to get wrong, and the workflow
publishes whatever version each config says, so the compiler should do it:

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
  publishable.  Any step that asks whether to publish a pre-release, or
  a version with build identifiers, links to Temper's account of what each
  registry does with them
  ([pre-releases on package registries](https://github.com/temperlang/temper/blob/main/docs/backends/README.md#pre-releases)):
  a library cross-published to PyPI gets one pre-release of each release
  besides `alpha.N`, `beta.N`, and `rc.N`, since all are `.dev0` there and
  PyPI never takes a file name twice, and on PyPI and LuaRocks versions
  differing only in build identifiers are the same version.  `0.0.0` is
  valid SemVer, so refusing it is Temper's
  policy, not SemVer's: it keeps badly versioned releases out of projects'
  GitHub releases.  If any step fails, the workflow logs why and does
  nothing after it; only when every step before has passed does it build
  the bundle, attach it to the GitHub release, and send it to Vale.  It
  never bumps the version or pushes a commit: how and when a library's
  version changes is up to its project's members.  Temper documents
  example workflows, as in [Two ways projects branch](#two-ways-projects-branch),
  and how to fit `temper bump` into them, but projects encode their own
  processes, and can always bump by hand when a process goes awry.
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

A reusable workflow, `temperlang/publish-action`, that a repository calls
at a commit, with only data as inputs: the libraries it publishes, by
directory, so examples and internal libraries are never published by
accident; the backends; and the Temper version.

1. **Trigger:** a release is published.  One release can publish several
   libraries of a repository, each at its own version, so the workflow
   doesn't read versions from the tag but from each listed library's
   `config.temper.md` at the tagged commit.  It publishes each one whose
   version isn't on the registry yet and skips the rest, since an
   unchanged library rebuilt with a newer compiler would be other bytes
   under a published version.  It refuses `0.0.0`, `unversioned`, and
   `wip`, and fails if there's nothing to publish.  The release's body is
   the release notes for every version in it, and the release lists
   exactly what it published, one bundle asset per library version.

   **The tag is computed from the commit,** so anyone who knows what's in
   it can predict it, and the workflow refuses a release whose tag isn't
   the one its commit computes, which catches releasing the wrong commit.
   It's the `NAME-VERSION` of every library the repository publishes, at
   that commit, as its bundle is named (no build identifiers, and no
   `v`), sorted by their UTF-8 bytes and joined by commas:
   `acme--json-1.2.0` for one library, `acme--json-1.2.0,kelpto-0.3.0` for
   two.  Every listed library is in it, published before or not, so it
   depends on the commit alone, not on what the registry holds, and it's
   still new each time, since a release publishes at least one new
   version.  Each entry splits one way, as a bundle's name does: names
   have no `.` and versions do.  A comma is in no name or version, and
   Git, URLs, and shells take it, where `/` would nest one tag inside
   another's name (`a-1.0.0` and `a-1.0.0/b-2.0.0` can't both be tags),
   `+` reads as SemVer's build identifiers, and `_` and `--` mean
   something in names.  Dates won't do: two releases can share one, and
   which date it is depends on the time zone.  The compiler computes the
   tag, as `temper bump` prints it after bumping, so maintainers, the
   workflow, and the registry agree on it.
2. **Test job,** recommended, not required: `temper test` on each
   backend, on a checkout of the same commit.  Read-only permissions.  It
   runs the library's code, so it never touches the bundle.  A library
   can drop it, as when its tests run on every push anyway.
3. **Build job:** a fresh checkout, a compiler downloaded and checked
   against a known digest (never from the Actions cache), and
   `temper bundle --prod --strict-rev -o DIR`, choosing the repository's libraries that are
   listed (`--library`) and passing the project's extras, once the test job, if
   any, passes.  Read-only
   permissions.  It runs
   the compiler, which may evaluate library code at compile time, so it
   holds no tokens.  That code could write anything into the bundle, but
   anything it could write could as well have been in the source, which
   the bundle holds and its provenance attests, so it adds no risk a
   reviewer can't already see.
4. **Attest and publish job:** gets the bundles and checks them; with
   `id-token: write`, makes their provenance attestations; with
   `contents: write`, attaches them to the GitHub release; then proposes
   them to the registry and, last, commits them, as below.  It runs no
   library code.

### What the registry does

- Exchange the OIDC token for a short-lived publish token, after
  checking its claims against the library's trusted publisher, including
  `job_workflow_ref`.
- Check the bundle's digests, its size, its tar entries (no absolute
  paths, no `..`, no links, and [names any system can hold](#the-bundle)),
  and [that its names agree](#addressing).
- **Publish in two phases,** since what's published comes from inside a
  run that could still fail after sending it:
  1. *Propose.*  The workflow sends, for each library version in the
     release, its name and version, its bundle's URL, and the bundle's
     SHA-256.  The registry fetches each bundle, checks it, and stores it
     as one *tentative update*, answering with the update's identifier,
     which is unpredictable.  A tentative update isn't served, resolved,
     or shown as latest.
  2. *Commit.*  When the workflow has done everything else, it calls back
     with that identifier: "commit it".  Only then are the versions
     published, all together.  A run that fails before its last step
     never commits, and an update not committed within a deadline is
     discarded, so a release is published whole or not at all.  The
     commit must come with an OIDC token from the same run, by
     repository, `run_id`, and `run_attempt`, as well as the identifier,
     so nothing but that run can commit it.

  Bundles come from the GitHub release's assets, so GitHub stores the
  file and a request stays small.  The registry fetches only URLs of the
  trusted publisher's own repository's releases, never an arbitrary one,
  which would let a request make it fetch from inside its own network.
  It keeps its own copy of each committed bundle, checked against the
  SHA-256 it was given, and may serve it or redirect to GitHub, which it
  checks still has those bytes: a release asset can be deleted or
  replaced, and a published version mustn't change or vanish.  A private
  repository's assets need GitHub credentials to download, so for those
  the workflow sends the bundles themselves.
- Versions are immutable once committed.  The same version with the same
  tarball SHA-256 is a no-op; with another, a conflict.
- Record the provenance, sign its own VSA, and show on the version's
  page what was verified: "built by publish-action v1 from commit …, with
  Temper … ", or "uploaded" for versions without provenance.

## Rationale

### One bundle per version, or translations apart

There are two ways to tie a version to its translations:

- **A, one bundle** (chosen): a version is one tarball holding its source,
  its READMEs and legalese, and every backend's translation.  Its SHA-256 is the
  version's identity, signed and attested.  `tools.json` is inside, since
  what's known only once the build has run goes with the translations,
  and here they're in the bundle.
- **B, a source bundle and translations apart:** a version is its source,
  READMEs, and legalese, and their digest is its identity.  Each translation is its
  own artifact, naming the source by name, version, and digest, with the
  compiler that made it in its own `tools.json`.  A backend can be added,
  or a translation rebuilt with a newer compiler, without a new version.

A, mostly because of provenance:

1. **Registries attest files, and under A a version is one file.**  PyPI
   takes one subject per attestation, a file's SHA-256, and GitHub's
   artifact attestations are keyed by a file's digest too.  Under A a
   version needs one build provenance and one publish attestation.  Under
   B it needs one for the source and one for each translation, and a
   verifier must check each translation names the right source.
2. **B's gain is a builder we'd trust less.**  What B allows that A
   doesn't is someone other than the library's trusted publisher adding
   translations later, say the registry, with a newer compiler.  But that
   translation's provenance names that builder, not the library's
   workflow at a commit, so trust in a version splits between two
   builders.  If only the library's own workflow may build translations,
   B's gain is gone: a later translation takes a new run in the library's
   repository either way, and a new patch version costs little more.
3. **Cross-publishing needs the library's own workflow.**  npm's and
   PyPI's provenance ties a package to the repository whose workflow
   published it, which a translation built elsewhere can't have.  Under A
   the library's workflow publishes `temper.out/BACKEND` from its own
   bundle, in the same run.
4. **Rebuilding stays possible, as a check.**  A registry can rebuild a
   bundle with the compiler `tools.json` names, compare the bytes, and
   sign a verification summary saying so, without its build replacing
   the library's.
5. **One version, one set of bytes from its publisher.**  What the
   library published is one thing, never added to.  What a registry
   builds itself, as below, is kept apart and labeled as the registry's.

B's one structural advantage, that a translation's inputs, the source's
digest and the compiler, are its provenance's natural
`resolvedDependencies`, A has too: the bundle's provenance lists the
commit and the compiler.

What A costs: a version's backends are fixed once it's published, and a
backend that won't build holds back the release, or is left out of that
version.  Neither is worse than a new patch version.

But patch versions are cheap only for the library's owners, and only one
at a time: versions are minted serially, each after the last, by whoever
holds the library's version line.  So a registry can't mint them on a
library's behalf.  When a backend, say Zig, joins the backends supported
by default, Vale can't publish a new patch of every library to add it: it
would race the owners' own releases, and claim versions they didn't make.

Vale has this problem however bundles are made.  Once Zig is supported by
default, it must be able to give a Zig translation of any library, at any
version, on demand.  So it backfills: it builds the translation itself,
from the version's published source, the snapshot in its bundle, with a
compiler it names, and serves it as its own.  Its provenance names Vale's
builder, not the library's workflow, and the version's page says which
translations the library published and which Vale built.  A backfilled
translation sits beside the library's bundle, never in it, and how Vale
backfills is independent of the library's GitHub releases, which stay as
the library made them.  Under B, Vale would backfill the same way; B
would only file the result beside the library's own translations, under
a provenance that still isn't the library's.  So backfilling doesn't
argue for B.  The library's next release, from its own workflow with
Zig among the defaults, builds Zig like any other backend.

### Other alternatives

To be written.  Alternatives to weigh:

- Stored automation secrets (the spec's `LibraryAutomation`) instead of,
  or as well as, trusted publishing, for hosts without OIDC.
- A composite action instead of a reusable workflow: easier to adopt,
  but the caller's own steps share the job, so it can't reach Build L3.
- Hosting bundles at the code host (release assets) and storing only a
  URL, versus the registry storing them.  Chosen: the registry fetches
  from the release and keeps its own copy, since an asset can be deleted
  or replaced; it may still redirect downloads to GitHub.  Private
  libraries' release assets need the host's credentials to download, and
  the registry, not the host, should decide who may download.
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
   can use too (`temper-bundle`): a bundle for each library in the work
   root, or those chosen, `bundle.json` with each part's digest and the
   commit, `tools.json`, the check against the commit, with Git
   optional, extras, and names without build identifiers.  Its digests
   agree with `bundle.py`'s for the same files, though `bundle.py`
   predates the current layout.  Still to
   do: Vale reading the current layout (it expects `source/README.md`,
   not `readmes/`, `legalese/`, and `extras`), and its upload checks
   calling `temper-file-names` rather than its own.
4. The `publish-action` workflow, calling `temper bundle`.
5. `temper bump`, after config settling keeps where each export's value
   is.

Then, in any order: `dependencies.json` and
`workspace.json`; trusted publishing; the signature file with SLSA
provenance; attested Temper releases, where the release workflow attests
each platform's binary with `actions/attest-build-provenance`, so a
compiler's digest leads to the commit and run that built it; verification
summaries; rebuilding to check reproducibility.

## Testing

To be written in full.  At least: bundle digests that don't change when
only compression or tar encoding does; a hostile-tarball suite for the
registry's checks; and the workflow run against a test library.

### Reproducibility

Rebuilding to check a bundle, whether by Vale for a verification summary
or by anyone else, only works if the compiler is deterministic, and
nondeterminism is cheapest to find on the change that introduces it, not
on the first independent rebuild.  So Temper's own CI should give
confidence that a bundle depends only on the compiler and the library's
source, and not on:

- **The run.**  The same compiler and work root bundled twice give the
  same bundle, byte for byte: no hash-map iteration order, thread
  scheduling, or random seed shows in the output.
- **Where it's built.**  The work root's path, the current directory,
  and the output directory don't appear in it, as absolute paths in
  source maps would.
- **When it's built.**  No timestamp or clock reading gets in; the
  tarball's times are 0.
- **The environment.**  The time zone, the locale, `HOME`, the user, and
  the umask change nothing.  A Turkish locale (`LANG=tr_TR.UTF-8`) in
  particular flushes out case conversion that should be locale-blind,
  where `I` doesn't lower to `i`.
- **The file system.**  The order a directory lists its entries in, and
  whether names are case-sensitive, change nothing.
- **The platform.**  Ideally a bundle is the same on Linux, macOS, and
  Windows: `/` in every name, and LF line endings everywhere, which the
  backends' rendering already writes, even where Windows would use CRLF;
  and no floating-point or integer formatting that differs by CPU.
- **How the source arrived.**  Bundling the snapshot unpacked from a
  bundle, or a fresh clone of its commit, gives the same parts, all but
  `legalese` and `readmes`.

The first check is a test in Temper's repository: copy a few libraries
(test fixtures, std) into two directories, bundle each with different
time zones, locales, and home directories, one of them Turkish, and
compare the parts' digests in `bundle.json`, naming the files that
differ from the two `files.txt`s when they don't match.  It runs on each
platform CI already covers.  Comparing bundles across platforms, by
having each job in the matrix publish its `bundle.json` for a last job to
compare, comes later, as the matrix grows.  Today every backend
translates in the compiler's own process; a backend that ran its
language's tools to build would be left out of these tests until its
tools were shown to be deterministic too.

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


- **The registry's release check,** comparing a version's `temper.keep`
  API summary with the previous version's, waits on RFC 677's format.
- **Where dependencies come from.**  Temper libraries don't declare
  versions of each other yet (see RFC 679); the vale work root uses
  submodules.  `dependencies.json` needs a way to name a dependency and its
  digest.
- **`--prod`'s open questions,** from RFC 685: whether exported
  `@testonly` declarations are left out, and whether a production build
  skips test dependencies, which needs
  [RFC 679](../679-library-config/README.md)'s library config to say which
  they are.  That same distinction decides what `dependencies.json` lists.
  And whether `--prod` also drops anything else a published translation
  shouldn't carry, per backend, such as source maps.
- **SBOMs.**  Which format, SPDX or CycloneDX, should list a bundle's
  dependencies, and should the bundle include one, or should the
  registry generate it?
- **Private libraries** and Sigstore: rely on the registry's VSA, or
  require GitHub Enterprise Cloud, or another Sigstore instance.
- **Git LFS needs testing,** but no special defense.  A repository using
  LFS commits pointer files, and the compiler never fetches what they
  point to, so an LFS-tracked file is never valid Temper source; at most
  a bundle carries pointers, or, where a checkout fetched the content,
  the check against the commit lists those files.  Keeping the pointed-to
  content available is the project's own concern, and a bundle grown
  large by fetched content is one more overlarge upload, which Vale must
  bound anyway.
- **Long release tags.**  A tag listing many libraries grows long, and
  tags kept as loose files under `.git/refs/tags` are limited to about
  255 bytes by file systems, roughly eight to ten libraries.  Options: a
  tag still computed from the content but not readable, as `release-`
  and the start of the SHA-256 of the full list, with the readable list
  in the release's title; or letting a repository give its own tag; or
  both.
- **Organizations in library names.**  Whether a library's name can
  include an organization's, as `org/name`, and how an organization is
  owned.  Nothing here needs organizations yet, but the format should
  leave room for one without changing:
  - *Reserve the syntax now.*  Tentatively, an organization's name and
    a library's are joined by `--`, as `acme--json`, once library names
    are relaxed to what [is-a-slug](https://github.com/temperlang/is-a-slug)
    accepts.  No slug holds two separators in a row, so the first `--`
    always splits the two; it's plain ASCII, so it's the same in source,
    configs, file names (`acme--json-1.2.0.tar.gz`), GitHub release assets,
    tags, URLs, and shells, where `/`, `:`, `@`, `+`, and `.` each break
    somewhere (`/` already separates a library from its modules in
    `import("std/json")`, and `.` from a version in `NAME-VERSION`).  Only
    ASCII `--` separates: two of the Unicode hyphens slugs allow are
    already no slug.  The compiler would accept the syntax, and the public
    Vale refuse it until it supports organizations.  `bundle.json` would
    carry the organization as its own key, `org`, only when there is one,
    so bundles without one don't change.  Each backend maps it as its
    registry allows: npm's `@scope/name`, Maven's group ID, and Go's
    module path have a place for it; on PyPI, which treats runs of `-`,
    `_`, and `.` as one `-`, and crates.io, which treats `-` and `_`
    alike, it can only be a prefix that doesn't round-trip.
  - *Who may make an organization.*  Vale would need an organization to
    have administrators, who set its metadata and permissions and edit a
    group of creators, who alone may reserve library names in it.  The
    risk is squatting: early users taking names matching real
    organizations they don't represent, which is much of
    [Sieber's case](https://internals.rust-lang.org/t/blog-post-no-namespaces-in-rust-is-a-feature/13040)
    for flat names.  A way out: an organization's name is either
    - *entered by the administrator of an on-premises Vale*, for its own
      use, or
    - *on the public Vale, a domain name the reserver proves they
      control,* under a real top-level domain, by a DNS record, as GitHub
      [verifies an organization's domain](https://docs.github.com/en/organizations/managing-organization-settings/verifying-or-approving-a-domain-for-your-organization)
      and Maven Central verifies a group ID's.

    Then nobody can squat a public organization name they couldn't
    already squat as a domain, and on-premises names, single slugs, are
    never public ones, which have a dot, so the two can't collide; a
    company that means to publish uses its domain from the start.  Still
    to settle: domain names aren't slugs (labels may start with a digit,
    and internationalized ones are `xn--…` in DNS, which holds `--`), so
    an organization would be a domain in its Unicode form, with no `--`
    in a label, and `NAME-VERSION` would split after the organization's
    `--`; and what happens when a domain lapses or changes hands.  The
    organization should stay with its administrators, since re-verifying
    against whoever holds the domain now would let someone take it over
    by buying an expired domain, a risk researchers have shown for npm
    maintainers whose email domains lapsed.  Rust's accepted alternative,
    [RFC 3243](https://rust-lang.github.io/rfcs/3243-packages-as-optional-namespaces.html),
    roots a namespace in an existing package instead (`serde::derive`,
    published by `serde`'s owners or those they allow), so there's no
    second kind of name to squat; as of its
    [2026 project goal](https://rust-lang.github.io/rust-project-goals/2026/open-namespaces.html)
    it's approved but not yet in crates.io.
  - *Hosted on a company's premises.*  A company might run its own Vale
    for its closed-source Temper libraries, which fetches open-source
    ones from the public Vale.  Then a name that's in both is ambiguous,
    the shape of the
    [dependency confusion](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610)
    attacks on npm and PyPI, where a public package shadowed a private
    one of the same name.  An organization in its private libraries'
    names removes the ambiguity.  The remaining risk is the company's
    own: a private library later open-sourced to the public Vale must
    not reuse a version number with different bytes, or one version
    would name two things.
    Organization names act as a trusted path: a name under the company's
    organization can only come from its own Vale.  Editors could add a
    second signal: the language server knows which server each import
    resolved to, so the IDE plugin could style an import from the public
    Vale differently from a company-internal one, making an unexpected
    source visible where the import is written.
  - *Background:* flat registries are the common case: RubyGems, PyPI,
    crates.io, Hex, Hackage, CRAN, and LuaRocks
    ([Andrew Nesbitt's survey](https://nesbitt.io/2026/02/14/package-management-namespaces)).
    The case for flat names is put in
    [Sam Sieber's "No Namespaces in Rust is a Feature"](https://internals.rust-lang.org/t/blog-post-no-namespaces-in-rust-is-a-feature/13040)
    (stability, continuity, one shared identity per name), and Rust's
    designs to date are collected in a
    [survey of organizational ownership and namespace designs for Cargo and crates.io](https://internals.rust-lang.org/t/survey-of-organizational-ownership-and-registry-namespace-designs-for-cargo-and-crates-io/24027).
- **Other code hosts.**  GitLab and others have OIDC tokens too, but
  their claims differ.
- **How Vale backfills translations** for a backend newly supported by
  default: ahead of time or on demand; which compiler it uses, and
  whether it rebuilds when that compiler changes; how a backfilled
  translation is attested and shown apart from the library's own; whether
  a library can opt out; and what a user sees when a backfill won't build.
- **Reproducible compilers.**  Until compiler builds are reproducible,
  a compiler someone builds from source, a distribution's or their own,
  has a digest no release attests, so its bundles can't be tied to a
  commit; packagers could attest their own builds.
