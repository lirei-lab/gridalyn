# Report And Run-Manifest Schema

A study run leaves [platform reports](#platform-report), a
[run manifest](#run-manifest) and a [regression report](#regression-report).
The twin's
[canonical reports](#canonical-reports-of-the-twin) are platform reports
written by the twin build. To write a report from a stage, see
[Reports And Figures](../use/reports-and-figures.md).

## Platform Report

A platform report is a stage's own account of its run, at
`outputs/reports/<report_id>.json`. The contract is version `1.0`
(`SCHEMA_VERSION` in `gridalyn/foundation/platform/reports.py`).

### Fields

Required (`REQUIRED_REPORT_FIELDS`, checked by `validate_report`):

- `report_id`: string; the first argument of `script.write_report`;
- `schema_version`: must equal `"1.0"`;
- `created_at`: ISO 8601 UTC timestamp, set at build time;
- `source_domain`: string; in a stage, the study name;
- `inputs`, `artifacts`: lists of [file records](#file-records), default `[]`;
- `summary`: object, default `{}`;
- `validation`: object, default `{"valid": true, "errors": [], "warnings": []}`.

Always emitted by `build_report`, not checked:

- `project`: object, default `{}`; in a stage, `{"name": <study>}`;
- `governance`: `model_version_id` and `study_run_id`, each a string or
  `null`; both `null` from `script.write_report`.

Optional: `uncertainty`, keyed by `summary` metric ([Uncertainty](#uncertainty)).

`validate_report` checks presence, the types above for `report_id`,
`inputs`, `artifacts`, `summary` and `validation`, the `schema_version` value,
and the [uncertainty rules](#rules); nothing else, not extra top-level fields.
`write_report` raises `ValueError` with every message before writing.

`gridalyn project status` re-validates the reports listed under
`spec.validation.requiredReports`. Keep reports small: series and samples go
to `outputs/data/`, listed in `artifacts`.

### File Records

`file_reference(path, root)` builds each `inputs` and `artifacts` entry:
`path` (relative to `root` when inside it), plus `bytes` and `sha256` when the
file exists, or `exists: false` when it does not. A missing file is recorded,
not raised. `script.file_reference` and `script.write_json` return the same
record rooted at the study directory. Extra keys are allowed.

### Uncertainty

`uncertainty` maps a `summary` metric to its interval. Each entry has:

- `method`: `monte_carlo`, `bootstrap`, `empirical_quantile` or `analytic`;
- `n`: the number of draws behind the interval;
- `point`: the headline value, as `summary` carries it;
- `interval`: `[low, high]`;
- `level`: the coverage, such as `0.9`;
- `seed`, `note` (optional, not validated): the draws' seed; free text.

#### Rules

`validate_uncertainty` (`gridalyn/foundation/platform/uncertainty.py`)
rejects a block unless:

- it is a non-empty object; a stage with nothing to report omits the field;
- each entry is an object;
- `method` is in `METHODS`;
- `n` is an integer, not a boolean, of at least 2 (`MIN_DRAWS`);
- `level` is strictly between 0 and 1;
- `interval` is two finite numbers with `low <= high`;
- `low <= point <= high`;
- the metric is a `summary` key and `point` equals its value (tolerance
  `1e-9`, relative and absolute).

Each broken rule gives one message:

```python
from gridalyn.foundation import validate_report

payload = {
    "report_id": "peak_report",
    "schema_version": "1.0",
    "created_at": "2026-01-01T00:00:00+00:00",
    "source_domain": "my_case",
    "inputs": [],
    "artifacts": [],
    "summary": {"peak_kw": 41.0},
    "validation": {"valid": True, "errors": [], "warnings": []},
    "uncertainty": {
        "peak_kw": {"method": "guess", "n": 1, "point": 42.0,
                    "interval": [36.9, 46.3], "level": 90},
    },
}
for error in validate_report(payload):
    print(error)
```

```text
uncertainty.peak_kw.method is 'guess' (known: monte_carlo, bootstrap, empirical_quantile, analytic)
uncertainty.peak_kw.n must be an integer >= 2, got 1
uncertainty.peak_kw.level must be within (0, 1), got 90
uncertainty.peak_kw.point 42.0 disagrees with summary.peak_kw 41.0 -- the interval must qualify the number the report actually carries
```

Build the block with `estimate_from_samples` and `build_uncertainty` (which
refuses an empty list or a repeated metric), both from `gridalyn.foundation`;
see the [guide](../use/reports-and-figures.md#uncertainty-optional-and-strict-when-present).

### On Disk

Outside a study, call the foundation `write_report` with a `ReportMetadata`:

```python
from gridalyn.foundation import ReportMetadata, file_reference, write_report

write_report(
    "reports/feeder_summary_report.json",
    metadata=ReportMetadata(report_id="feeder_summary_report", source_domain="my_tool"),
    inputs=[file_reference("network.geojson")],
    summary={"feeder_count": 0},
)
```

With `network.geojson` present, it writes:

```json
{
  "artifacts": [],
  "created_at": "2026-09-23T15:11:39.787700+00:00",
  "governance": {
    "model_version_id": null,
    "study_run_id": null
  },
  "inputs": [
    {
      "bytes": 46,
      "path": "network.geojson",
      "sha256": "40731612d393519f9ce8894e0a22139bce972cb36b00166016106230d200d110"
    }
  ],
  "project": {},
  "report_id": "feeder_summary_report",
  "schema_version": "1.0",
  "source_domain": "my_tool",
  "summary": {
    "feeder_count": 0
  },
  "validation": {
    "errors": [],
    "valid": true,
    "warnings": []
  }
}
```

`build_report` returns the payload unwritten; `read_json_report` reads one
back.

### Canonical Reports Of The Twin

The canonical reports in `instances/<name>/digital_twin/reports/canonical/` are
platform reports with `source_domain: "digital_twin"`, a `project` of `name`,
`title` and `stage`, and a `name` on each artifact. The
`digital_twin_report_manifest.json` beside them is an index, not a platform
report: `report_id`, `schema_version`, `created_at`, `source_domain`,
`reports`, and `skipped` (report id to absent inputs) when one was not built.

The `generate_canonical_reports` step of `gridalyn twin build`
([Model A Network](../use/model-a-network.md)) writes a report when every input
is present, and skips it when every input is absent and no report is at its
destination. Otherwise it refuses,
naming each missing file and the command that produces it, as in a fresh
checkout, which lacks the Parquet inputs.

!!! warning "Regenerating them rewrites tracked files"
    The `default` instance's canonical reports are tracked. A twin build from
    the repository root, or `python -m gridalyn.interfaces.reporting.digital_twin`
    after one, rewrites them, timestamps included. Build under a
    scratch `--root`, or restore with
    `git checkout -- instances/default/digital_twin/reports/canonical/`.

## Run Manifest

Only the runner (`gridalyn/projects/runner.py`) writes the run manifest,
`outputs/manifests/project_run_manifest.json`. It is rewritten after each
stage, so a killed run keeps its finished stages.

### Top-Level Keys

- `project` (`name`, `version`, `path`), `workflow` (`name`, `path`),
  `dry_run`;
- `git_commit`: `HEAD`, or `null` outside a git repository;
- `started_at`, `ended_at`: ISO 8601 UTC; `ended_at` is `null` while running;
- `status`: `running`, then `completed` or `failed`; `planned` on a dry run;
- `stages`: one record per stage, in execution order;
- [`provenance`](#provenance), [`study_run`](#study-run-record);
- `artifacts`: path to [file record](#file-records) for every file under
  `outputs/{json,reports,data,cache,figures,operations,flexibility}` at close;
  absent on a dry run;
- `stage_filter`: on a `--stage` run, the selected stages and dependencies;
- `primary_manifest`: on a `--stage` run that preserved a full run's record,
  that record's path;
- `partial_runs_since`: on a full run's record, per later `--stage` run its
  `manifest`, `started_at`, `git_commit`, `stages`;
- `provenance_error`, `artifacts_error`, `study_run_error`: the exception, when
  that block failed to build.

A stage record has `id`, `command` (verbatim, before `{python}` resolves),
`status` (`planned`, `running`, `completed`, `failed`), `started_at`,
`ended_at`, `exit_code`. A stage that exits 0 without a declared output is
`failed` with `error: "declared output missing"`. A `--stage` run after a
completed full run writes `project_run_manifest.partial.json` instead.

### Provenance

- `python_version`, `pythonhashseed`;
- `seeds`: `base` (`spec.simulation.seed`), `streams`
  (`spec.simulation.seeds`), `declared`, `stage_count`; recorded, not derived;
- `macro_model`: `expected` (`lgbm` or `analytical`), `lightgbm_runtime`,
  `packaged_weights`;
- `powerflow_backend`: descriptor (`backend_id`, `name`, `capability`,
  `settings`, `contract_version`), `by_stage`, `declared_source`,
  `registered`, `available`;
- `surrogate`: `status` (`none reached`, then `reached`), `reached_by`,
  `surrogate_id` with `error_bound` and `contract_version` (only when exactly
  one answered, else `null`), `declared_source`, `registered`;
- `clearing_engine`: `name` (`spec.simulation.clearingEngine` or `null`),
  `declared`, `version` of numpy, scipy, pandapower;
- `topology_stack`: the scikit-learn version;
- `input_hashes`: file records of `tmy_csv` (`inputs/tmy_trois_rivieres.csv`)
  and `regression_baseline` (`baselines/results_baseline.json`) when present;
- `extensions`: per registered extension, `extension_id`, `role`, `name`,
  `version`, `contract_version`, `source`, `entry_point_group`,
  `module_hash`; `[]` when none;
- `channel_model` (if `spec.simulation.channelModel`): descriptor,
  `parameters`, `seed_stream`, `declared_source`, `registered`;
- `market_engine` (if `spec.simulation.marketEngine`): descriptor
  (`market_engine_id`, `name`, `mechanism`, `provider_types`,
  `clearing_methods`, `operation_type`, `inputs`, `settles`,
  `contract_version`), `declared_source`, `registered`;
- `extension_use` (if a stage resolved an extension-served component): per
  stage and component, `stage`, `role`, `entry_id`, `extension_id`,
  `extension_source`, `extension_version`, `module_hash`.

A component that draws randomness adds `seed_stream` and `seed` (a channel
model records `parameters.seed`). `declared_source` is the YAML key that
selected it, such as `spec.simulation.powerflowBackend`, or
`registry default (study declares none)`. An
extension-served component adds `extension_id`,
`extension_source`, and when known `extension_version` and `module_hash`.

### Study-Run Record

`study_run` carries `run_id`, `schema_version`, `project_id`,
`project_version`, `workflow_id`, `dry_run`, `status`, `started_at`,
`ended_at`, `git_commit`, `stage_count`, `completed_stage_count`,
`planned_stage_count`, `failed_stage_count`, and `lineage` (absolute
`project_path`, `project_root`, `workflow_path`).

## Regression Baseline

`baselines/results_baseline.json` pins a study's numbers. Two
`minimal_grid_project` metrics, every optional key filled:

```json
{
  "metric_tolerance": {
    "absolute": 1e-06,
    "note": "Why the tolerances are what they are."
  },
  "metrics": [
    {
      "expected": true,
      "id": "summary.powerflow_converged",
      "json_path": ["summary", "powerflow_converged"],
      "source": "outputs/reports/minimal_grid_report.json",
      "tolerance": 0
    },
    {
      "expected": 1.0097973462536918,
      "id": "summary.min_voltage_pu",
      "json_path": ["summary", "min_voltage_pu"],
      "source": "outputs/reports/minimal_grid_report.json",
      "tolerance": 0.001
    }
  ],
  "project": "minimal_grid_project"
}
```

- `metrics`: each an `id`, a `source` relative to the study directory, a
  `json_path` of keys and list indices, `expected`, and optional `tolerance`;
- `metric_tolerance.absolute`: the default tolerance, `1e-6` when absent;
- `project` (optional): sets the `report_id` `<project>_regression`, default
  the study directory name.

Other keys are free text. Booleans match exactly, numbers within
`tolerance`, anything else by equality. A missing `source`, an
unresolved `json_path` or an empty `metrics` fails.

## Regression Report

`gridalyn project regression` writes `outputs/reports/regression_report.json`,
a comparison record, not a platform report. Abridged, from
`minimal_grid_project`:

```json
{
  "artifact_drift": {
    "changed": [],
    "checked_against": "outputs/manifests/project_run_manifest.json",
    "full_run_git_commit": "89ea72c96487f200ecb64771f1dd84d880d36ba2",
    "missing": [],
    "partial_runs_since_full": 0,
    "recorded": 5,
    "run_git_commit": "89ea72c96487f200ecb64771f1dd84d880d36ba2",
    "run_started_at": "2026-09-23T15:09:43.860811+00:00"
  },
  "baseline": "baselines/results_baseline.json",
  "checked_count": 3,
  "checks": [
    {
      "actual": 1.0097973462536918,
      "expected": 1.0097973462536918,
      "id": "summary.min_voltage_pu",
      "json_path": [
        "summary",
        "min_voltage_pu"
      ],
      "source": "outputs/reports/minimal_grid_report.json",
      "tolerance": 0.001,
      "valid": true
    }
  ],
  "created_at": "2026-09-23T15:09:57.193091+00:00",
  "errors": [],
  "project": "minimal_grid_project",
  "report_id": "minimal_grid_project_regression",
  "schema_version": "1.0",
  "valid": true,
  "valid_count": 3,
  "warnings": []
}
```

- `baseline`: the baseline path;
- `checked_count`, `valid_count`: metrics checked and held;
- `checks`: per metric, its baseline fields plus `valid`; `actual` and
  `tolerance` when the source resolved; `error` when it failed;
- `valid`, `errors`: whether every metric held, and why not;
- `warnings`: whether outputs come from one run; never affect `valid`;
- `artifact_drift`: `null` without a run manifest; else `checked_against`,
  `run_git_commit`, `run_started_at`, `full_run_git_commit`,
  `partial_runs_since_full`, `recorded`, `changed`, `missing`.

`artifact_drift` compares files on disk with the latest run manifest's
`artifacts`, skipping this report and `project_sense_check_report.json`. See
also [Testing And Validation](../extend/testing-and-validation.md).
