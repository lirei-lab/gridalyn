# Contributing

This section is for anyone changing the repository: the SDK under
`gridalyn/`, a study under `projects/`, the tests, or these pages. Each row
below owns one topic.

| Topic | Read it when |
| --- | --- |
| [Architecture Rules](conventions.md#architecture-rules) | You are deciding where new code goes, or a boundary test failed. |
| [Conventions](conventions.md) | You are naming a function or stage, formatting code, writing a package `__init__.py`, or raising an error. |
| [Development Workflow](development-workflow.md#development-workflow) | You are setting up, deciding what to commit, or reading a CI result on your pull request. |
| [Testing And Validation](development-workflow.md#testing-and-validation) | You need to know which check proves your change, and how to read it. |
| [Operator Verification](operator-verification.md) | You changed a generator, a simulation kernel or the runner, and need what CI cannot run. |
| [Releasing](releasing.md) | You are tagging a version or minting the DOI. |

## The short version

1. Set up with `pip install -e ".[dev]"` and `pre-commit install`
   ([Development Workflow](development-workflow.md#set-up)).
2. Put reusable behaviour in `gridalyn/`, in the lowest layer that can own
   it; keep study scripts thin ([Architecture Rules](conventions.md#architecture-rules)).
3. Run the narrowest check that covers the change, then widen
   ([Testing And Validation](development-workflow.md#when-to-run-which-check)).
4. Know which CI gate will judge the change and run it locally first
   ([What CI checks on your pull request](development-workflow.md#what-ci-checks-on-your-pull-request)).
5. If a study's pinned result moves, that is a deliberate re-base with a
   recorded reason, never a silent baseline update
   ([Recording a re-base](operator-verification.md#recording-a-re-base)).

`CONTRIBUTING.md` at the repository root is the same entry point for readers
on GitHub.

## Development Workflow

The path from a fresh clone to a green pull request: set up, keep generated
files out of the change, check locally, and know which CI gate will judge what.

### Set up

```bash
git clone https://github.com/lirei-lab/gridalyn-dev.git gridalyn
cd gridalyn
pip install -e ".[dev]"
pre-commit install
```

The `dev` extra carries every runtime extra plus the test, lint, type-check
and docs tools. `pre-commit install` sets up both hook stages the repository
declares, `pre-commit` and `pre-push`. `uv.lock` is committed; CI builds its
locked environment with `uv sync --locked`, and a `.venv` built that way is
what `tools/mypy_ratchet.py` prefers when it exists. For the user-facing
install, see [Installation](../start/installation.md).

| Requirement | Why | Symptom if missing |
| --- | --- | --- |
| Python 3.12 in a `.venv` | An older system `python3` cannot import the package. | Import errors, or a suite that will not collect. |
| `mypy==1.9.0` (in the `dev` and `typing` extras) | The ratchet compares an error *count*, and a different mypy version returns a different count for the same tree. | The pre-push ratchet names the fix: `pip install -e ".[typing]"`. |
| Network access | `tests/test_packaging_contract.py` builds a real wheel with pip build isolation, which resolves `setuptools>=77.0` from an index. | That test fails on `no matching distribution`. |
| `setuptools>=77.0` in the build environment | `pyproject.toml` uses the SPDX `license = "MIT"` form (PEP 639), which older setuptools rejects. | `invalid pyproject.toml config: 'project.license'`. |
| `datasets/hq/consumption.h5` | The Hydro-Québec validation set is gitignored; the building-diversity tests compare against it. | Those tests skip, with a reason naming the dataset. |

An offline wheel build works with `PIP_NO_INDEX=1 --no-build-isolation` only if
the environment already has `setuptools>=77.0`.

If a `uv` command leaves `uv.lock` modified, that is a re-lock (a different
`uv` version, or a `pyproject.toml` edit that forces re-resolution), not a
product of anything you ran. Unless you mean to land the re-lock as its own
change, restore it path-scoped:

```bash
git checkout -- uv.lock
```

### Where files belong

| Path | Holds | Keep out |
| --- | --- | --- |
| `gridalyn/` | The reusable SDK. | Study-specific orchestration, local outputs, generated reports. |
| `projects/<name>/project.yaml` | The study's identity, problem, inputs, outputs and validation expectations. | Runtime state or implementation logic. |
| `projects/<name>/workflow.yaml` | Ordered workflow stages and their commands. | Reusable modeling, solver or market algorithms. |
| `projects/<name>/scripts/` | Thin stage scripts. | Shared behaviour that belongs in `gridalyn/`. |
| `projects/<name>/outputs/` | Generated study artifacts (gitignored). | Hand-edited files. |
| `instances/<name>/digital_twin/` | A materialized twin instance consumed by the dashboard, reports and the semantic graph. | Notebooks, drafts, scratch files. |
| `configs/` | Shared grid and geography configuration. | Tutorial output. |
| `examples/` | Tutorials and small learning scripts. | Anything a study depends on at run time. |
| `docs/` | This site's source. | The built site (`site/`, gitignored). |

An artifact that proves one study's workflow goes under that study's
`outputs/`; one that belongs to a twin instance the dashboard, semantic graph
or reports read goes under `instances/<name>/digital_twin/`. The directory
layout of both is owned by `ArtifactLayout`, described in
[Foundation](../reference/layers/foundation.md); what may be committed at all is the
[Artifact Policy](../reference/artifact-policy.md). Dashboard-facing state
flows through those contracts (the catalog at
`instances/<name>/digital_twin/dashboard/catalog.json`, the semantic
artifacts, the canonical reports under
`instances/<name>/digital_twin/reports/canonical/`, and each study's platform
reports), never through a script writing into the dashboard directly.

Running studies and twin commands regenerates files, and a few commands
rewrite **tracked** files by design: `gridalyn twin build` rewrites files under
`instances/default/`, as do `gridalyn dashboard catalog` and `python -m
gridalyn.interfaces.reporting.digital_twin`. `gridalyn twin build --dry-run`
writes nothing, and the dashboard catalog and the canonical-report module
refuse to run, naming the missing files, when the generated twin artifacts
they read are absent rather than overwriting the tracked files with degraded
ones. Check `git status
--short` after running any of them, and commit regenerated artifacts only when
the change is meant to update them.

### Check locally

Run the narrowest check that covers your change first, then widen. Which
checks a given change needs, and how to read their results, is in
[Testing And Validation](development-workflow.md#testing-and-validation). Formatting, linting and
type checking run as git hooks:

| Tool | Hook stage | Role |
|---|---|---|
| `black` | pre-commit | formatter, line length 88 |
| `isort` | pre-commit | import ordering, `--profile black` |
| `flake8` | pre-commit | PEP 8, complexity, `flake8-bugbear`, `flake8-docstrings` |
| `mypy` | pre-push | static types, `--disallow-untyped-defs`, as three ratchets |

Run the commit-stage hooks over the whole tree:

```bash
pre-commit run --all-files
```

Add `--hook-stage pre-push` to run the mypy ratchets instead. Three notes on
these hooks:

- The tree passes `flake8` with both plugins. CI lints only the files a pull
  request changes, so a clean tree is a state to hold, not one the gate
  restores. Check that `flake8 --version` lists both plugins before trusting a
  clean local result.
- `black` is not clean across the tree. Touching an unformatted file pulls its
  reformatting into your diff, and `--all-files` reformats every such file.
- A mypy ratchet fails only when its error count rises above its baseline, not
  when the count is non-zero.

### What CI checks on your pull request

`.github/workflows/ci.yml` runs on every pull request and every push to
`main`. On a pull request, a `changes` job first classifies the diff: the
`projects` job is skipped when nothing under `gridalyn/`, `projects/`,
`tests/`, `tools/`, packaging or workflows changed, and the `dashboard` job
when nothing under `dashboard/` or workflows did. On `main` everything runs.

To run the `lint`, ratchet, receipt and test gates before you push, use
`python tools/verify_local.py`. It executes these jobs' own steps from
`ci.yml` on the tests your change reaches; `--all` runs the whole suite.

| Gate | Job | What trips it | Run it locally |
| --- | --- | --- | --- |
| Test suite | `test` | Any failing test, excluding the tests marked `governed_study_run`, `governed_study_outputs` or `mutates_repository`. Hypothesis runs its reduced `ci` profile here. The architecture and convention gates on [Architecture Rules](conventions.md#architecture-rules) and [Conventions](conventions.md) are part of this suite. | `HYPOTHESIS_PROFILE=ci python -m pytest -q -n 4 --dist loadfile -m "not governed_study_run and not governed_study_outputs and not mutates_repository"` |
| Repository-writing tests | `test` | A failing test marked `mutates_repository`. They run in one process after the parallel suite, because each writes into the working tree while it runs. | `python -m pytest -q -m mutates_repository` |
| mypy ratchet, SDK | `test` | Errors in `gridalyn/` above `.mypy-baseline` (114). | `python tools/mypy_ratchet.py` |
| mypy ratchet, studies | `test` | Errors in `projects/` above `.mypy-baseline-projects` (62). | `python tools/mypy_ratchet.py --target projects --baseline-file .mypy-baseline-projects` |
| mypy ratchet, twin | `test` | Errors in `gridalyn/twin/` above `.mypy-baseline-twin` (11). | `python tools/mypy_ratchet.py --target gridalyn/twin --baseline-file .mypy-baseline-twin` |
| Baseline citations | `test` | A number quoted beside a `.mypy-baseline*` file name in `docs/` that is not that file's count; a baseline file above its measured count is reported as slack. | `python -m pytest -q tests/test_mypy_ratchet.py` |
| Instruction ledger | `test` | A fenced code block in `docs/**/*.md` or `README.md` that is new, edited, or gone without its entry in `docs/development/instruction-ledger.json` being added, re-reviewed or removed. | `python tools/check_doc_instructions.py`; `--suggest` drafts entries for new blocks, which you then review |
| Doc path references | `test` | A repository path in the docs that should resolve and does not, or one the classifier cannot place. | `python -m pytest -q tests/test_doc_path_references.py`; `python tools/check_doc_paths.py --list UNCLASSIFIED` for detail |
| CLI reference | `test` | A command, option or default in the `gridalyn` parsers or the workflow scripts they pass arguments to that the generated tables in `docs/reference/cli.md` do not match. | `python tools/generate_cli_reference.py --check`; without `--check` it rewrites the tables |
| Project And Workflow YAML reference | `test` | `docs/reference/project-yaml.md` differing from what `tools/generate_yaml_reference.py` generates from `gridalyn/projects/schemas/` and `projects/ev_hosting_flex/workflow.yaml`, or the page's example project failing validation. | `python tools/generate_yaml_reference.py --check`; without `--check` it rewrites the page |
| Artifact policy reference | `test` | The generated lists on [Artifact Policy](../reference/artifact-policy.md) no longer matching `ArtifactPolicy` in `gridalyn/foundation/platform/artifacts.py`. | `python tools/generate_artifact_policy_reference.py --check`; drop `--check` to rewrite the lists |
| Study inventory | `test` | The generated table on [The Studies](../start/studies.md) no longer matching `projects/*/project.yaml`, the study loop of the `projects` job in `ci.yml`, or the extras each study's code needs. | `python tools/generate_studies_reference.py --check`; drop `--check` to rewrite the table |
| Registry tables | `test` | The generated registry tables on [Simulation](../reference/layers/simulation.md) and [Twin](../reference/layers/twin.md) no longer matching the IDs the default registries hold. | `python tools/generate_registry_reference.py --check`; drop `--check` to rewrite the tables |
| Verification receipts | `test` | A receipt for an operator protocol that is undeclared, incomplete, or pinned to a commit not in this history. A stale receipt is reported, not failed. | `python tools/verification_receipt.py --check` |
| Documented command smoke run | `projects` | A documented command that fails, or that leaves tracked files modified. | The command list is in the job's first step. |
| Fixture study runs | `projects` | A failing test marked `governed_study_run` (runs a fixture study in place) or `governed_study_outputs` (reads what those runs wrote). | `python -m pytest -q -m governed_study_run`, then `python -m pytest -q -m governed_study_outputs` |
| Fixture study baselines | `projects` | A fixture study whose regression against `baselines/results_baseline.json` has an invalid metric. | `gridalyn project run projects/<name>`, then `gridalyn project regression projects/<name>` |
| Twin instance reproduces | `projects` | `gridalyn twin build` not completing its full chain, or producing an instance that differs from the committed `instances/default/` beyond timestamps and a `1e-6` relative float tolerance. | `gridalyn twin build`, then `python tools/check_instance_reproducible.py`, then `git checkout -- instances/` to restore the tracked files the build rewrote |
| Dashboard | `dashboard` | A failing unit test or build in `dashboard/`. | `npm ci && npm test && npm run build` in `dashboard/` |
| Lint on changed files | `lint` (pull requests only) | `black`, `isort` or `flake8` findings in the files the pull request changes. The mypy ratchets are `pre-push` hooks, so this `pre-commit`-stage run does not include them; the `test` job runs them. | `pre-commit run --from-ref origin/main --to-ref HEAD` |
| Strict docs build | `docs` | A broken link, missing nav target or any other MkDocs warning. | `mkdocs build --strict -f docs/mkdocs.yml` |
| Mermaid diagrams | `docs` | A mermaid diagram in the docs that does not compile. `mkdocs build` cannot see this; the diagram is parsed in the reader's browser. | `npm install --no-save mermaid@11 jsdom && node tools/check_mermaid_diagrams.mjs` |

The `test` and `projects` jobs measure in a `.venv` synced `--locked` from
`uv.lock`, so a result is a claim about the declared environment. The
fixture-study list the `projects` job loops over is in `ci.yml`; the two
operator-verified studies are not in it, and what that leaves to you is on
[Operator Verification](operator-verification.md).

Every night the same workflow runs on `main` at full strength: the
Hypothesis property test runs its full example count instead of the `ci`
profile. A red nightly run opens its own tracker issue, separate from the one
for pushes to `main`, and only a green nightly run closes it, because a green push
runs the lighter gate and cannot vouch for what the full-strength run checks.

### Commit

```bash
git status --short
git add <intentional files>
git diff --cached --stat
git commit -m "Concise message"
```

Avoid a broad `git add .` after running studies: the working tree usually
holds regenerated artifacts that are not part of the change. For the same
reason, never `git stash` in a working tree with study outputs you want to
keep.

### Documentation changes

Documentation source lives under `docs/`; the built site goes to `site/`,
which is ignored. When a change moves the reader's path or a contract, update
the page that owns the topic rather than restating it elsewhere:

| Change | Owner page |
| --- | --- |
| A page added, moved or removed | the `nav` in `docs/mkdocs.yml`, plus a `redirects` entry for the old path |
| Layer placement | [The Platform, In One Pass](how-it-works.md) |
| Twin data layout | [Twin](../reference/layers/twin.md) |
| Project contract behaviour | [Projects](../reference/layers/projects.md) |
| The report or run-manifest contract | [Report And Run-Manifest Schema](../reference/report-schema.md) |
| Ontology or semantic graph | [Semantic Graph](../reference/semantics/semantic-graph.md) |
| Visualization and catalogs | [Interfaces](../reference/layers/interfaces.md) |
| Git, data and generated-output policy | [Artifact Policy](../reference/artifact-policy.md) |
| Verification commands | [Testing And Validation](development-workflow.md#testing-and-validation) |

Every fenced block you add or edit needs its instruction-ledger entry updated
in the same change; the gate above says how.

## Testing And Validation

Two kinds of evidence say a change is sound: the `pytest` suite, which tests
the SDK, and the check ladder, which asks a study whether its contract, its
outputs and its numbers still hold. This page owns both. Which of them CI runs
on a pull request is on
[Development Workflow](development-workflow.md#what-ci-checks-on-your-pull-request);
what CI leaves to you is on [Operator Verification](operator-verification.md).

### The check ladder

Each rung answers a different question. Do not read one as another: a study
can validate cleanly and still have moved every number.

| Command | Answers | Needs outputs on disk | Writes |
| --- | --- | --- | --- |
| `gridalyn validate` | Does the workspace hold together? Checks the artifact policy and every project contract under `projects/`. | No | Nothing |
| `gridalyn project validate <project>` | Are `project.yaml` and `workflow.yaml` well formed, with unique stage ids and every `needs:` naming a known stage? `--check-artifacts` adds the declared reports and figures. | Only with `--check-artifacts` | Nothing |
| `gridalyn project status <project>` | Which stages ran, and when? `--check-artifacts` adds the declared artifacts. | No; it reports what is missing | Nothing |
| `gridalyn project sense-check <project>` | Are the numbers plausible for what the study is for? | Yes | `outputs/reports/project_sense_check_report.json` (skip with `--no-write`) |
| `gridalyn project regression <project>` | Did a pinned number move? Compares each metric in `baselines/results_baseline.json` with the value at its `json_path`, and reports whether the outputs changed since the recorded run. | Yes | `outputs/reports/regression_report.json` |
| `gridalyn project verify <project>` | All of the above but regression, as one JSON payload with one `valid`: contract, status, required artifacts and sense checks. | Yes | The sense-check report (skip with `--no-write`) |
| `gridalyn project verify-all` | `verify` for every project under `projects/`. | Yes, for every study | Nothing, unless `--write` |

The whole ladder on a CI fixture study, from its own run:

```bash
gridalyn project run projects/minimal_grid_project
gridalyn project validate projects/minimal_grid_project --check-artifacts
gridalyn project sense-check projects/minimal_grid_project
gridalyn project regression projects/minimal_grid_project
gridalyn project verify projects/minimal_grid_project
```

Each check prints a JSON payload with a top-level `valid`.

`gridalyn validate` also takes `--project <path>` (repeatable),
`--check-project-artifacts` and `--regression`, to run the per-project rungs
from the workspace command.

#### Sense checks

Validation proves that a workflow is runnable and that its declared artifacts
exist. Sense checks go further and ask whether the numbers make sense for the
study's objective. Each study declares a `validation.senseChecker` and its
`objectiveArtifacts` in `project.yaml`; the checker adds objective checks to
the common artifact checks. For example, `minimal_grid_project` checks for five
buses, four lines, a converged power flow and a near-nominal voltage, and
`rl_voltage_control_lightsim` checks that the LightSim2Grid backend ran, the
reward improved and control reduced the voltage deviation. A study with
neither a registered checker nor declarative checks fails
`project_has_registered_sense_checks`, so no study passes vacuously. Only
checks of severity `error` make the report invalid; warnings do not.

#### Reading `verify-all`

**Expect a non-zero exit on a clean checkout.** Study outputs are gitignored,
so every study whose workflow has not run fails `project_manifest_exists` and
its required-artifact checks. `verify-all` reports `"valid": true` only once
every study has produced its outputs, including the operator-verified ones.
Read the per-project entries rather than the top-level `valid`: a study you
have run that still fails is the real signal.

### The test suite

```bash
python -m pytest -q
```

Run the narrowest file that covers a change first, for example:

```bash
python -m pytest -q tests/test_project_hygiene.py
```

Four markers, declared in `pyproject.toml`, change what a run includes:

| Marker | Meaning | Deselect with |
| --- | --- | --- |
| `governed_study_run` | Runs a CI fixture study end to end in place under `projects/`. | `-m "not governed_study_run"` |
| `governed_study_outputs` | Reads the outputs a `governed_study_run` test produced, so it must run after one. | `-m "not governed_study_outputs"` |
| `mutates_repository` | Writes into the working tree while it runs and restores it. CI runs these alone, after the parallel suite, so no other worker sees the transient file. | `-m "not mutates_repository"` |
| `slow` | A multi-minute test. | `-m "not slow"`, or `GRIDALYN_SKIP_SLOW=1` to skip it visibly |

#### A skip is not a pass

A skipped test is verification that did not happen, and in a summary count it
looks the same as a pass. `tests/conftest.py` prints every skipped test with
its reason at the end of a plain `pytest -q` run, without `-rs`, grouped by
reason, because one absent artifact usually skips many tests. Without the
gitignored Hydro-Québec dataset, the building-diversity tests print:

```text
================= 7 test(s) SKIPPED - verification did not run =================
[7] datasets/hq is gitignored; provide it locally to run this validation
      tests/test_building_diversity_vs_hq.py::test_diversity_curve_tracks_hq[12]
      tests/test_building_diversity_vs_hq.py::test_diversity_curve_tracks_hq[1]
      tests/test_building_diversity_vs_hq.py::test_diversity_curve_tracks_hq[2]
      tests/test_building_diversity_vs_hq.py::test_diversity_curve_tracks_hq[6]
      tests/test_building_diversity_vs_hq.py::test_hysteresis_is_energy_neutral_against_the_proportional_base
      tests/test_building_diversity_vs_hq.py::test_hysteresis_reproduces_measured_heating_cycling
      tests/test_building_diversity_vs_hq.py::test_windows_are_temperature_matched
7 skipped in 0.12s
```

Read that block before the summary line, and for each reason ask whether you
meant that verification not to run. `tests/test_skip_visibility.py` requires
every skip site to carry a reason specific enough to act on. On a clean
checkout the operator-verified studies' reproduce-and-pin tests skip this way;
[Operator Verification](operator-verification.md) is how to make them run.

### When to run which check

| Change | Run |
| --- | --- |
| Any change, before you push | `python tools/verify_local.py`: CI's fast gate on the tests your change reaches, in the locked environment. `--all` runs the whole suite as CI does. |
| Documentation only | `mkdocs build --strict -f docs/mkdocs.yml` and `python tools/check_doc_instructions.py` |
| A study's workflow or scripts | That study's run, then `project verify` and `project regression` |
| Core Python package | The affected test files, then `pytest -q`, then the regression of every study that uses the changed code |
| A generator or simulation kernel | All of the above, plus [Operator Verification](operator-verification.md) |
| Artifact policy or generated outputs | `gridalyn validate`, then `project status --check-artifacts` for the affected studies |
| Dashboard source | `npm ci`, `npm test` and `npm run build` in `dashboard/` |
| A module boundary | `tests/test_layer_direction.py`, `tests/test_import_hygiene.py` and `tests/test_project_hygiene.py` |
