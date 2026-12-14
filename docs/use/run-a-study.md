# Run And Read A Study

**Level 2 · a study.** Run a shipped study, check it against its baseline and read every file it writes. Start here once [Your First Result](../start/first-result.md) works.

You get one solved feeder on disk: a run manifest, platform reports, CSV
tables and a figure, each checked against the study's contract and baseline.
The example is `minimal_grid_project`, the smallest of the CI fixture studies:
a five-bus feeder solved once.

## Run It

From the repository root, run it, verify it, and compare it with its baseline:

```bash
uv run gridalyn project run projects/minimal_grid_project
uv run gridalyn project verify projects/minimal_grid_project
uv run gridalyn project regression projects/minimal_grid_project
```

- `run` executes the workflow's stages in dependency order, each as its own
  subprocess.
- `verify` checks the contract, the declared artifacts and the study's sense
  checks. It reads what a run already wrote, so on a study that has never run
  it exits non-zero.
- `regression` compares the declared metrics with the committed baseline in
  `projects/minimal_grid_project/baselines/results_baseline.json`, within
  explicit tolerances.

Every study goes through the same loop:

```mermaid
flowchart LR
    A["project contract<br/>project.yaml + workflow.yaml"]
    B["workflow stages<br/>run as subprocesses"]
    C["generated artifacts<br/>outputs/data · outputs/figures"]
    D["platform reports<br/>outputs/reports"]
    E["verify<br/>contract · artifacts · sense checks"]
    F["regression<br/>metrics vs baseline"]

    A --> B --> C --> D --> E --> F

    classDef contract fill:#e8eaf6,stroke:#3f51b5,color:#1a237e
    classDef work fill:#e0f2f1,stroke:#00897b,color:#004d40
    classDef check fill:#fff3e0,stroke:#ef6c00,color:#e65100,stroke-width:2px
    class A contract
    class B,C,D work
    class E,F check
```

## Check It Worked

It worked if all three commands exit zero, `verify` reports `"valid": true`,
and `regression` writes a passing `regression_report.json`. Expect one AC power
flow, three CSV tables, two platform reports (the power-flow report and the
sense-check report), one voltage-profile figure and a run manifest. When to run which
check is in
[Testing And Validation](../extend/development-workflow.md#testing-and-validation).

## Read What It Wrote

The files land under `projects/minimal_grid_project/outputs/`. The sections
below open each one; their formats are specified in
[Report And Run-Manifest Schema](../reference/report-schema.md).

```text
outputs/
  data/
    buses.csv
    lines.csv
    loads.csv
  figures/
    minimal_voltage_profile.png
  manifests/
    project_run_manifest.json
  reports/
    minimal_grid_report.json
    project_sense_check_report.json
    regression_report.json
```

The run wrote all but the last; `regression` wrote `regression_report.json`.
The first stage, `prepare_workspace`, also creates the `operations/` and
`cache/` directories every project gets.

## The Manifest: What Ran, And In What Order

```bash
python3 -m json.tool projects/minimal_grid_project/outputs/manifests/project_run_manifest.json
```

Three stages, in order, each with its own exit code (abridged to three keys
per stage):

```text
"stages": [
  {"id": "prepare_workspace", "status": "completed", "exit_code": 0},
  {"id": "run_minimal_powerflow", "status": "completed", "exit_code": 0},
  {"id": "validate_project_outputs", "status": "completed", "exit_code": 0}
]
```

The last stage is the study's sense check; it wrote
`project_sense_check_report.json`. The run's `"status": "completed"` means
every stage exited zero. One non-zero exit marks that stage and the run
`"failed"`.

Under `provenance`, the manifest records three facts the run does not print:
the power-flow backend, the macro load model the environment selects (LightGBM
when its runtime and packaged weights are present, the analytical fallback
otherwise), and the declared RNG seed (abridged):

```json
"provenance": {
  "powerflow_backend": {"backend_id": "pandapower_native"},
  "macro_model": {"expected": "lgbm", "lightgbm_runtime": true},
  "seeds": {"base": 7}
}
```

Compare two runs on two machines on these three facts before comparing their
numbers. Every key the manifest carries is listed under
[Run Manifest](../reference/report-schema.md#run-manifest).

## The Platform Report: The Run's Governed Summary

```bash
python3 -m json.tool projects/minimal_grid_project/outputs/reports/minimal_grid_report.json
```

This is the platform report of the `run_minimal_powerflow` stage. Read three
parts first:

- **`artifacts`** lists every file the stage produced, each with its byte count
  and SHA-256 fingerprint.
- **`summary`** is where the physics results landed.
- **`validation`** is the stage's own verdict: here, whether the power flow
  converged. The sense check records its verdict separately, in
  `project_sense_check_report.json`.

The `summary` and `validation`, abridged to the keys this page reads:

```json
"summary": {
  "bus_count": 5,
  "converged": true,
  "min_voltage_pu": 1.0097973462536918,
  "max_line_loading_percent": 2.834697084369379
},
"validation": {"valid": true, "errors": [], "warnings": []}
```

## The Data: The Network Itself

```python
import pandas as pd

buses = pd.read_csv("projects/minimal_grid_project/outputs/data/buses.csv")
columns = ["bus_id", "name", "vn_kv", "vm_pu", "va_degree", "p_mw", "q_mvar"]
print(buses[columns].to_string(index=False))
```

```text
 bus_id   name  vn_kv    vm_pu  va_degree      p_mw    q_mvar
      0 bus_00  12.47 1.010000   0.000000 -0.150021 -0.037264
      1 bus_01  12.47 1.009922  -0.001496  0.029972  0.007493
      2 bus_02  12.47 1.009860  -0.002692  0.044131  0.011033
      3 bus_03  12.47 1.009821  -0.003449  0.029890  0.007473
      4 bus_04  12.47 1.009797  -0.003906  0.046008  0.011502
```

The file also carries `type`, `zone`, `in_service` and a GeoJSON `geo` point
per bus, left out here because they are constant or long.

`vm_pu` is the solved voltage in per-unit. The lowest row (`bus_04`,
1.009797) is the `min_voltage_pu` the report quotes: the table and the summary
are the same solve.

These tables are pandapower's element tables joined to its power-flow
results; `lines.csv` carries `from_bus`/`to_bus` with the line results. They
are a study's working output, not the network model's canonical schema.
[Twin](../reference/layers/twin.md) declares that schema, with its own column
names (`from_bus_id`, `to_bus_id`).

## The Figure

`outputs/figures/minimal_voltage_profile.png` plots the `vm_pu` column per
bus. Open it and confirm the flat line matches the near-1.01 voltages above.

Every study writes this same output layout, at a larger scale.

Next: [Build A Study](build-a-study.md)
