# Development Workflow

For a collaborator changing the SDK, a study, the tests or these pages: the
path from a fresh clone to a pull request that CI accepts.

## Set Up

A check in an environment unlike CI's measures something else. Install the
`dev` extra and the git hooks first:

```bash
git clone https://github.com/lirei-lab/gridalyn-dev.git gridalyn
cd gridalyn
pip install -e ".[dev]"
pre-commit install
```

The `dev` extra carries every runtime extra plus the test, lint, type-check
and docs tools. `pre-commit install` sets up both hook stages, `pre-commit`
and `pre-push`. CI builds its environment from the committed `uv.lock` with
`uv sync --locked`. For the user-facing install, see
[Installation](../start/installation.md).

| Requirement | Why | Symptom if missing |
| --- | --- | --- |
| Python 3.12 in a `.venv` | An older `python3` cannot import the package. | Import errors, or a suite that will not collect. |
| `mypy==1.9.0` (`dev` and `typing` extras) | Another mypy version counts errors differently. | The pre-push ratchet names the fix: `pip install -e ".[typing]"`. |
| Network access | `tests/test_packaging_contract.py` builds a wheel with build isolation, resolving `setuptools>=77.0` from an index. | `no matching distribution`. |
| `setuptools>=77.0` | `pyproject.toml` uses the SPDX `license = "MIT"` form (PEP 639). | `invalid pyproject.toml config: 'project.license'`. |
| `datasets/hq/consumption.h5` | The gitignored Hydro-Québec set the building-diversity tests compare against. | Those tests skip, naming the dataset. |

A `uv` command can leave `uv.lock` modified: a re-lock from a different `uv`
version or a `pyproject.toml` edit. Unless you mean to land it on its own,
restore it:

```bash
git checkout -- uv.lock
```

## Where Files Belong

Generated files and study logic leak into changes. One job per path:

| Path | Holds | Keep out |
| --- | --- | --- |
| `gridalyn/` | The reusable SDK. | Study-specific orchestration, local outputs, generated reports. |
| `projects/<name>/project.yaml` | The study's contract: identity, inputs, outputs, validation. | Runtime state or implementation logic. |
| `projects/<name>/workflow.yaml` | Workflow stages and their commands. | Reusable algorithms. |
| `projects/<name>/scripts/` | Thin stage scripts. | Shared behaviour that belongs in `gridalyn/`. |
| `projects/<name>/outputs/` | Generated study artifacts (gitignored). | Hand-edited files. |
| `instances/<name>/digital_twin/` | A materialized twin instance. | Notebooks, drafts, scratch files. |
| `configs/` | Shared grid and geography configuration. | Tutorial output. |
| `examples/` | Tutorials and small learning scripts. | Anything a study depends on at run time. |
| `docs/` | This site's source. | The built site (`site/`, gitignored). |

`ArtifactLayout` owns both output layouts
([Foundation](../reference/layers/foundation.md)); what may be committed is the
[Artifact Policy](../reference/artifact-policy.md). No script writes into the
dashboard directly. Where new code goes is on
[Architecture Rules](architecture-rules.md).

`gridalyn twin build`, `gridalyn dashboard catalog` and `python -m
gridalyn.interfaces.reporting.digital_twin` rewrite **tracked** files under
`instances/default/` by design. Run `git status --short` after any of them, and commit regenerated artifacts only when the
change means to update them.

## Check Locally

Run the narrowest check that covers your change, then widen; which check
proves what is on [Testing And Validation](testing-and-validation.md).
Formatting, linting and type checking run as git hooks:

| Tool | Hook stage | Role |
|---|---|---|
| `black` | pre-commit | formatter, line length 88 |
| `isort` | pre-commit | import ordering, `--profile black` |
| `flake8` | pre-commit | PEP 8, complexity, `flake8-bugbear`, `flake8-docstrings` |
| `mypy` | pre-push | static types, `--disallow-untyped-defs`, as three ratchets |

Run the commit-stage hooks over the tree:

```bash
pre-commit run --all-files
```

Add `--hook-stage pre-push` to run the mypy ratchets instead.

- The tree passes `flake8` with both plugins; CI lints only changed files, so
  keep what you touch clean. Trust a clean result only if `flake8 --version`
  lists both.
- `black` is not clean across the tree: touching an unformatted file pulls its
  reformatting into your diff, and `--all-files` reformats every such file.
- A mypy ratchet fails only when its error count rises above its baseline; a baseline above the measured count is reported as slack.

## What CI Checks On Your Pull Request

`.github/workflows/ci.yml` runs on every pull request and push to `main`. On
a pull request, a `changes` job skips the `projects` job when nothing under
`gridalyn/`, `projects/`, `tests/`, `tools/`, packaging or workflows changed,
and the `dashboard` job when nothing under `dashboard/` or workflows did.

`python tools/verify_local.py` runs the `lint`, ratchet, receipt and test
gates locally, on the tests your change reaches; `--all` runs the whole suite.

| Gate | Job | What trips it | Run it locally |
| --- | --- | --- | --- |
| Test suite | `test` | A failing unmarked test (markers on [Testing And Validation](testing-and-validation.md#the-test-suite)), with Hypothesis on its reduced `ci` profile. | `HYPOTHESIS_PROFILE=ci python -m pytest -q -n 4 --dist loadfile -m "not governed_study_run and not governed_study_outputs and not mutates_repository"` |
| Repository-writing tests | `test` | A failing `mutates_repository` test, run after the parallel suite. | `python -m pytest -q -m mutates_repository` |
| mypy ratchet, SDK | `test` | Errors in `gridalyn/` above `.mypy-baseline` (114). | `python tools/mypy_ratchet.py` |
| mypy ratchet, studies | `test` | Errors in `projects/` above `.mypy-baseline-projects` (62). | `python tools/mypy_ratchet.py --target projects --baseline-file .mypy-baseline-projects` |
| mypy ratchet, twin | `test` | Errors in `gridalyn/twin/` above `.mypy-baseline-twin` (11). | `python tools/mypy_ratchet.py --target gridalyn/twin --baseline-file .mypy-baseline-twin` |
| Baseline citations | `test` | A number cited beside a `.mypy-baseline*` file in `docs/` that differs from its count. | `python -m pytest -q tests/test_mypy_ratchet.py` |
| Instruction ledger | `test` | A fenced block in `docs/` or `README.md` changed without its entry in `docs/development/instruction-ledger.json`. | `python tools/check_doc_instructions.py`; `--suggest` drafts entries for you to review |
| Doc path references | `test` | A repository path in the docs that does not resolve. | `python -m pytest -q tests/test_doc_path_references.py` |
| Generated references | `test` | A generated table on [CLI Reference](../reference/cli.md), [Project And Workflow YAML](../reference/project-yaml.md), [Artifact Policy](../reference/artifact-policy.md), [The Studies](../start/studies.md), [Simulation](../reference/layers/simulation.md) or [Twin](../reference/layers/twin.md) no longer matching its source. | `python tools/generate_cli_reference.py --check`, likewise `generate_yaml_reference.py`, `generate_artifact_policy_reference.py`, `generate_studies_reference.py`, `generate_registry_reference.py`; without `--check` each rewrites |
| Verification receipts | `test` | An operator receipt undeclared, incomplete, or pinned to a commit outside this history. A stale receipt is reported, not failed. | `python tools/verification_receipt.py --check` |
| Documented command smoke run | `projects` | A documented command failing or leaving the tree dirty. | The job's smoke-run step lists them. |
| Fixture study runs | `projects` | A failing `governed_study_run` or `governed_study_outputs` test. | `python -m pytest -q -m governed_study_run`, then `python -m pytest -q -m governed_study_outputs` |
| Fixture study baselines | `projects` | An invalid metric against `baselines/results_baseline.json`. | `gridalyn project run projects/<name>`, then `gridalyn project regression projects/<name>` |
| Twin instance reproduces | `projects` | `gridalyn twin build` failing, or differing from the committed `instances/default/` beyond timestamps and float tolerance. | `gridalyn twin build`, then `python tools/check_instance_reproducible.py`, then `git checkout -- instances/` |
| Dashboard | `dashboard` | A failing unit test or build in `dashboard/`. | `npm ci && npm test && npm run build` in `dashboard/` |
| Lint on changed files | `lint` (pull requests only) | `black`, `isort` or `flake8` findings in changed files. | `pre-commit run --from-ref origin/main --to-ref HEAD` |
| Strict docs build | `docs` | A broken link, missing nav target or any other MkDocs warning. | `mkdocs build --strict -f docs/mkdocs.yml` |
| Mermaid diagrams | `docs` | A mermaid diagram that does not compile; `mkdocs build` cannot see this. | `npm install --no-save mermaid@11 jsdom && node tools/check_mermaid_diagrams.mjs` |

A `test` or `projects` result is a claim about the `--locked` environment.
The operator-verified studies are not in the `projects` job; what that leaves
to you is on [Operator Verification](operator-verification.md).

Nightly, the workflow runs on `main` with Hypothesis at full strength. A red
nightly run opens its own issue, which only a green nightly run closes.

## Commit

After running studies, `git add .` sweeps in regenerated artifacts. Stage
only the files you mean:

```bash
git status --short
git add <intentional files>
git diff --cached --stat
git commit -m "Concise message"
```

Never `git stash` in a working tree with study outputs you want to keep.

## Documentation Changes

A topic restated on two pages drifts. Update the page that owns it:

| Change | Owner page |
| --- | --- |
| A page added, moved or removed | the `nav` in `docs/mkdocs.yml`, plus a `redirects` entry for the old path |
| Layer placement | [How It Works](how-it-works.md) |
| Twin data layout | [Twin](../reference/layers/twin.md) |
| Project contract | [Projects](../reference/layers/projects.md) |
| Report or run-manifest contract | [Report And Run-Manifest Schema](../reference/report-schema.md) |
| Semantic graph | [Semantic Graph](../reference/semantics/semantic-graph.md) |
| Visualization, catalogs | [Interfaces](../reference/layers/interfaces.md) |
| Generated-output policy | [Artifact Policy](../reference/artifact-policy.md) |
| Verification commands | [Testing And Validation](testing-and-validation.md) |

Every fenced block you add or edit needs its ledger entry in the same change;
the Instruction ledger gate enforces it.

Next: [Testing And Validation](testing-and-validation.md)
