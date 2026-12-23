# Operator Verification

This page is for a collaborator who touched a generator, a simulation
kernel, the workflow runner, or anything a study's baseline depends on. You get
the command that proves what CI cannot, and how to read and record its result.
For everyday work, [Testing And Validation](testing-and-validation.md) is the
shorter path.

## What CI Cannot Cover

**The problem.** The operator-verified studies' outputs
(`projects/ev_hosting_flex/outputs/`, `projects/admm_thermal_consensus/outputs/`)
are gitignored. Their reproduce-and-pin tests skip when those outputs are
absent, as in `tests/test_ev_hosting_flex_annual.py`:

```python
@pytest.mark.skipif(not (_DATA / "base_annual.npy").is_file(), reason=_SKIP_REASON)
```

In CI these tests skip and the job reports green. CI cannot close the gap: a
cold `ev_hosting_flex` regeneration takes hours (the `flagship-reproduce`
receipt records the last measured run).

**The rule.** An operator runs the command below before pushing. It also
compares the CI fixture studies' baselines before CI does, and measures
coverage. CI holds a coverage floor on its own combined measurement (the
`coverage` job in `.github/workflows/ci.yml`, the value in `.coverage-floor`);
this run's figure is the comparison, not the gate.

**What enforces it.** Nothing in CI; the run is recorded as a
[receipt](#receipts).

## The Command

Copy the whole block.

```bash
set -euo pipefail
cd "$(git rev-parse --show-toplevel)"

# --- 0. The declared environment, with the capabilities the studies need. ---
# `--frozen` fails on a stale uv.lock instead of re-resolving it. Without the
# `sim` and `ops` extras ev_hosting_flex falls back to other code paths, still
# exits 0, and moves its pinned numbers.
uv sync --frozen --extra sim --extra ops --extra dev
PY=.venv/bin/python
"$PY" --version                            # must print Python 3.12.x
"$PY" -m gridalyn.interfaces.cli.gridalyn doctor   # ops and sim must read ok

# --- 1. Regenerate the operator-verified studies' gitignored outputs. -------
# ev_hosting_flex takes hours cold, admm_thermal_consensus minutes. Stages run
# under this same interpreter through the `{python}` placeholder.
for study in admm_thermal_consensus ev_hosting_flex; do
  "$PY" -m gridalyn.interfaces.cli.project run        "projects/${study}"
  "$PY" -m gridalyn.interfaces.cli.project regression "projects/${study}"
done

# --- 2. Full suite, with coverage. --------------------------------------
# With step 1's outputs on disk the reproduce-and-pin tests RUN instead of
# skipping. Read the SKIPPED block at the end, not just the summary counts.
"$PY" -m pytest -q --durations=15 \
  --cov=gridalyn --cov-report=term-missing --cov-report=xml

# --- 3. CI fixture studies end to end (the list the CI `projects` job runs). -
for study in minimal_grid_project synthetic_geojson_feeder ieee_33_bus_demo \
             der_voltage_optimization prosumer_battery_market \
             rl_voltage_control_lightsim dr_agent_interaction \
             flex_trading_congestion cold_load_pickup_feeder; do
  "$PY" -m gridalyn.interfaces.cli.project run        "projects/${study}"
  "$PY" -m gridalyn.interfaces.cli.project regression "projects/${study}"
done

# --- 4. The invariant that protects reproducibility: no baseline moved. ----
git diff --name-only -- 'projects/*/baselines'
```

Step 4 must print **nothing**. A printed path means a pinned result changed:
either a defect or a deliberate re-base, recorded as the next section says.

If you cannot afford step 1's hours, run `admm_thermal_consensus` only and say
so. Record a partial run as partial; never claim a full run you did not make.

### Two Further Legs For `ev_hosting_flex`

- **Determinism.** The study's tests must pass under two hash seeds:
  `PYTHONHASHSEED=0 python -m pytest -q tests/ -k ev_hosting_flex`, then the
  same with `PYTHONHASHSEED=1`. On an operator machine this regenerates the
  study's outputs in place, so run it only as part of this protocol. The run
  manifest records the seed as `provenance.pythonhashseed`.
- **No network.** The study reads its weather only from the committed
  `projects/ev_hosting_flex/inputs/tmy_trois_rivieres.csv` and never fetches
  from PVGIS. Confirm that no fetch appears in the stage output and that the
  run manifest's `provenance.python_version` reads 3.12.x.

## Recording A Re-Base

**The rule.** A deliberate re-base is recorded in the study's own files, never
left as an unexplained diff.

- **Every study** records the sha256 of its `results_baseline.json` in
  `baselines/REBASE_LOG.md`, newest entry last. A re-base appends an entry
  saying what moved and why, with the new digest. The rule forbids silence,
  not change; the log does not verify the new numbers, so review the entry.
- **`ev_hosting_flex`** also keeps a chronological `CALIBRATION.md`: append a
  dated section; do not revise earlier ones. Update the gated tables at
  the top. When a change retires code an earlier section documents, banner
  that section as retired.

**What enforces it.** `tests/test_baseline_rebase_declared.py` recomputes each
digest. `tools/check_calibration_claims.py` checks the `CALIBRATION.md` tables
against the pins and the declared `studyConfig`. It reads only the "Current
headline figures" table, so a moved pin that table does not cite passes in a
clean checkout, where the reproduce-and-pin tests skip. Nothing checks the
retired-section banner.

## Reading The Result

- **Skips first.** A skip is verification that did not happen. Read the
  SKIPPED block as
  [Testing And Validation](testing-and-validation.md#a-skip-is-not-a-pass)
  describes, and decide for each reason whether you meant it.
- **Failures.** Record them before you fix them; never report only the green
  run.
- **Regression comparisons.** Each report's `checked_count` and `valid_count`
  must be equal for every study, with an empty `errors` list.
- **Coverage.** Compare the `gridalyn` percentage with the previous run.
  `projects/*/scripts/` is not measured. Code run inside workflow stages is
  measured too, through the `patch = ["subprocess"]` setting in
  `[tool.coverage.run]` (`pyproject.toml`), which needs coverage 7.10 or
  later.

## Receipts

**The rule.** What an operator ran is recorded in
`docs/development/verification-receipts.json`: what was run, at which commit,
and what came out.

**Example.** `python tools/verification_receipt.py --check` prints each
receipt, its commit, and whether it is current, listing a stale one's moved
watched files, furthest-behind first.

**What enforces it.** CI checks that every receipt is declared, complete, and
pinned to a commit in this history.

**STALE is not drift.** A receipt goes stale when a watched path changes after
its commit: the protocol is unverified against the current tree. Only a re-run
says whether a number moved.

A receipt has a **role**:

- A `claim` (the default) asserts something about the current tree, such as
  that the flagship reproduces its pins, and goes stale when a watched file
  moves. `docs-instruction-sweep` is a claim: it vouches that every documented
  instruction works.
- A `measurement` records a dated observation kept for provenance, such as a
  coverage figure; it asserts nothing about the current tree and cannot go
  stale.

For `ev_hosting_flex` and `admm_thermal_consensus` the `watched` list is
derived: exactly the files a full regeneration loads (the stage modules the
study's `workflow.yaml` names, imported in a clean interpreter), plus the
project, the workflow DAG, the committed inputs and the pins.
`tests/test_heavy_study_receipts.py` requires equality and prints the
replacement list when they drift. `ev_hosting_flex` is receipted as
`flagship-subset` and `flagship-reproduce`, `admm_thermal_consensus` as
`admm-reproduce`.

## Staged Regeneration Of `ev_hosting_flex`

The study is verified by protocol rather than one opaque run:

- `python tools/flagship_verify.py` runs a shape-covering subset: every stage
  except those in `HEAVY_STAGES` (`analyze_congestion_risk`,
  `analyze_credibility`, `analyze_cold_insurance`,
  `analyze_voltage_risk_network`) and every stage that needs one of them, then
  checks the baseline. It is the fast proof on generator and kernel changes,
  recorded on the `flagship-subset` receipt.
- `python tools/flagship_verify.py --include-heavy` is the full regeneration,
  hours cold, recorded on the `flagship-reproduce` receipt.

Each run records per-stage entries (name, status, duration, and a reason when
skipped). A receipt may carry that list: each stage needs a `name` and a
`status` (`ok`, `skipped` or `failed`), and any per-stage `commit` must exist
in this history and lead to HEAD.

A subset PASS also passes pins owned by stages it did not re-run, by reading
intact files. The reproduction claim rests only on the stages executed.

## Twin Consumer Identity

**The problem.** No study reads `gridalyn/twin`, so no baseline moves when a
twin change alters what a consumer sees.

**The rule.** After a change to `gridalyn/twin`, run
`python tools/r7_twin_consumer_identity.py <before-ref> <after-ref>`, recorded
on the `r7-twin-consumer-identity` receipt.

**What it does.** It checks out each ref into its own git worktree and captures
`NetworkModelRepository.load_model()`, `.validate_integrity()` and
`build_dashboard_catalog()` over the same base directory. It classifies the
digests' difference as `identical`, `additive` or `regressed`. The base stays
fixed, because a regenerated base would change the digest by itself.

**What the digest covers**, and only this: `load_model()`'s six counts,
`source_adapter`, `source_standard`, `provenance_status`, every
`ModelIdentity` field, and a content SHA-256 of each of the five canonical
tables (columns, dtypes, rows); `validate_integrity()`'s `valid`, `errors`,
`warnings` and `summary`; and the whole `build_dashboard_catalog()` mapping
minus `created_at`.

**Two controls.** A *determinism* control captures the same ref twice in two
worktrees and requires an identical digest. A *vacuity* control fails unless
each capture imported `gridalyn` from inside its ref's worktree, so a capture
that read the main checkout fails instead of matching itself.

**Stripped fields.** `created_at` is stripped, because
`build_dashboard_catalog` derives it from `datetime.now()`. `identity.created`
is **not**: it comes from the base manifest, so it is constant for a fixed
base, and code that stopped propagating it is a real difference.

**What enforces it.** The receipt's `watched` list is exactly the code the
capture loads (the `gridalyn` modules its imports pull in, plus the tool),
pinned by `tests/test_r7_twin_consumer_identity.py`, which prints the
replacement list when they drift. A `STALE` receipt after such a change is the
signal to re-run.

CI cannot run it: the base parquets are gitignored, and the protocol needs
full history and two worktrees. The base is deliberately not watched; whether
it is what the code builds is checked on every push by
`tools/check_instance_reproducible.py`.

Next: [Releasing](releasing.md)
