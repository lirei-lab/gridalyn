# Releasing

This page is for the collaborator who cuts a release. You get the checks before
the tag, the version rule, and the steps that mint the DOI. What a release
claims to be is described in
[What it is, and what it is not](../index.md#what-it-is-and-what-it-is-not).

## Before You Tag

**The rule.** Tag a commit on `main` whose CI run is green in every job (see
[What CI checks](development-workflow.md#what-ci-checks-on-your-pull-request)).
Then close the gaps CI leaves: run the [Operator Verification](operator-verification.md)
command.

**What enforces it.** Nothing blocks the tag: confirm with
`python tools/verification_receipt.py --check` that the operator-verified
studies' receipts are current at that commit. It reports a stale receipt
without failing, so read its output.

## The Version

**The problem.** A version written in three places can drift silently.

**The rule.** Bump all three together:

- `pyproject.toml` — `version` under `[project]`;
- `CITATION.cff` — `version`;
- `.zenodo.json` — `version`.

The tag is the version with a `v` prefix: `v0.1.0` for `0.1.0`.

**What enforces it.** `tests/test_citation_metadata.py` asserts that
`CITATION.cff` names the `pyproject.toml` version and that `.zenodo.json`
agrees with `CITATION.cff` on title, version and licence.

## The Changelog And The Release

**The problem.** A release that does not say what changed leaves every user to
read the history, and a release built by hand can ship a wheel nobody tested.

**The rule.** Every user-visible change is recorded under `## [Unreleased]` in
`CHANGELOG.md` as it merges. To release, move those entries under
`## [X.Y.Z] - YYYY-MM-DD`, bump the version in the three files above, merge,
and push the tag `vX.Y.Z` on that commit. The release workflow
(`.github/workflows/release.yml`) then builds the wheel and the sdist, checks
them, writes a CycloneDX SBOM of the runtime dependencies, and creates the
GitHub Release with that version's changelog section as its notes.

**What enforces it.** The workflow first runs `tools/release_notes.py`, which
refuses a tag that is not `v` plus the `pyproject.toml` version and a version
with no changelog section; `tests/test_release.py` pins both and the
workflow's steps. Every pull request also builds the distribution and runs it
installed, outside the checkout (`.github/workflows/package.yml`).

## Citation And DOI

**The problem.** Zenodo archives public repositories only. Development happens
in the private `github.com/lirei-lab/gridalyn-dev`; the public
<https://github.com/lirei-lab/gridalyn> carries only the documentation until
publication.

**The rule.** `CITATION.cff` is the citable record; `.zenodo.json` is the
deposition metadata Zenodo reads when a GitHub release is archived. Cut the
release **in the public repository**, after the citable snapshot (the code, the
study YAMLs and their pinned baselines, at the tagged commit) has been pushed
to it. Minting the DOI cannot be done from inside the repository, and it is
done once:

1. Sign in at <https://zenodo.org> with the GitHub account that owns
   <https://github.com/lirei-lab/gridalyn>, and enable the repository under
   *GitHub → Repositories*. Zenodo archives only releases created **after**
   the switch is on.
2. Push the snapshot to the public repository, then cut a GitHub release
   there whose tag matches the version. Zenodo archives the tarball and mints
   two DOIs: a **concept DOI** that always resolves to the newest version, and
   a **version DOI** for that release alone.
3. Put the concept DOI in `CITATION.cff` as a bare `doi:` field (the
   identifier, not a URL):

   ```yaml
   doi: 10.5281/zenodo.XXXXXXX
   ```

4. Re-run `uv run pytest -q tests/test_citation_metadata.py` and confirm every
   test passes with none skipped.

On every later release, bump the version in the three files and leave the
concept DOI unchanged: it is what a reference manager resolves.

**What enforces it.** `test_doi_when_present_is_well_formed` in
`tests/test_citation_metadata.py` skips while the `doi:` field is absent and
asserts its shape once it is present.

Next: [CLI Reference](../reference/cli.md)
