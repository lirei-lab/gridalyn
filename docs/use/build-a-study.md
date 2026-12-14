# Build A Study

**Level 2 · a study.** Write your own `project.yaml` and `workflow.yaml` and run them. Read [Run And Read A Study](run-a-study.md) first.

You get a study of your own that runs, verifies and is held to a regression
baseline. `project.yaml` (`kind: StudyProject`) declares its inputs, scenarios
and what counts as a valid result; `workflow.yaml` (`kind: Workflow`) declares
the stages that produce it. Every step runs as written from the repository
root.

## 1. Scaffold From A Template

[Your First Result](../start/first-result.md) already scaffolded and ran
`my-first-study` from the same `powerflow-demo` template. Continue in it (pass
`my-first-study` as the project path below), or scaffold a fresh one under
`projects/`:

```bash
uv run gridalyn project init projects/my_study --template powerflow-demo
```

The project is named after its directory (`my_study`); pass `--name` to choose
another. The scaffold is:

```text
projects/my_study/
  project.yaml
  workflow.yaml
  README.md
  inputs/
  scripts/
    run_powerflow_study.py
  outputs/
    cache/
      matplotlib/
    data/
    figures/
    manifests/
    operations/
    reports/
```

`outputs/` is git-ignored: a run regenerates it.

Start from `powerflow-demo`: it runs a real power flow through
`project_script()`, so every later step has a working example to replace. The
other two templates are skeletons:

| Template | What it gives you | `verify` after a run |
| --- | --- | --- |
| `powerflow-demo` | An IEEE 33-bus power flow, a voltage-profile figure, a platform report and two sense checks. | passes |
| `grid-study` | One stage that writes a placeholder summary report, and one sense check. | passes |
| `minimal` | A placeholder workflow with no reports and no sense checks. | fails on `project_has_registered_sense_checks` until you declare a check |

`uv run gridalyn project init --list-templates` prints the same list.

Stage commands run from the project directory, and every path the contract
declares is relative to it; see
[Path Rules](../reference/project-yaml.md#path-rules).

## 2. Run The Scaffold As It Is

Before changing anything, prove the loop works (skip `run` in
`my-first-study`, which has already run):

```bash
uv run gridalyn project validate projects/my_study
uv run gridalyn project plan projects/my_study
uv run gridalyn project run projects/my_study
uv run gridalyn project status projects/my_study --check-artifacts
uv run gridalyn project verify projects/my_study
```

`validate` checks the contract and `plan` prints the stage order without
running anything. `status --check-artifacts` and `verify` read what `run`
wrote, so keep the order: before the first run they fail naming the missing
reports. The baseline comparison is `regression`, step 7. The full check
ladder is in
[Testing And Validation](../extend/development-workflow.md#testing-and-validation).

## 3. Declare Your Inputs

Model inputs live in `project.yaml` under `spec.inputs`, and scenarios under
`spec.problem.scenarios`. Stage scripts never parse them by hand: a typed
`load_*` loader in `gridalyn/projects/model_inputs.py` owns each input's key
mapping, defaults and error text.

Add a radial feeder to `spec.inputs`, next to the scaffolded `raw: inputs`:

```yaml
spec:
  inputs:
    raw: inputs
    sourceNetwork:
      model:
        type: radial_feeder
        name: my_feeder
        busCount: 5
        snMva: 1.0
        baseVoltageKv: 12.66
        slackVmPu: 1.0
        loadsMw:
          1: 0.4
          2: 0.3
          3: 0.4
          4: 0.2
```

`load_radial_feeder_spec` reads it. Then replace the scaffolded
`spec.problem.scenarios` with a baseline and a demand-growth case:

```yaml
spec:
  problem:
    scenarios:
      - id: baseline
        role: powerflow_baseline
        description: Declared loads, no growth.
      - id: load_growth_20
        role: demand_growth_case
        description: Uniform 20 percent demand growth.
        parameters:
          loadMultiplier: 1.2
```

`load_standard_powerflow_scenarios` reads each scenario's `parameters`
(`loadMultiplier`, `pvBuses`, `pvMwPerBus`, `evBuses`, `evMwPerBus`). Keep the
`baseline` id: the scaffolded `spec.experiments` entry references it, and
`validate` rejects an unknown scenario. Reword `spec.problem.dataset` and
`objective`, which still describe the template's benchmark.

Other loaders cover DER and prosumer assets, voltage-control DER specs,
generated load profiles, numeric profile arrays, measurement sources and
demand-response programs; [Projects](../reference/layers/projects.md) lists
them all. If no loader fits your input, add one to `model_inputs.py` rather
than parsing the mapping in a stage script.

## 4. Write A Stage Script

Create `run_feeder_study.py` in the project's `scripts/` directory:

```python
"""Solve the declared feeder under every declared scenario."""

from __future__ import annotations

from gridalyn.projects.model_inputs import load_standard_powerflow_scenarios
from gridalyn.projects.scripting import project_script
from gridalyn.simulation import (
    build_radial_pandapower_feeder,
    run_standard_powerflow_scenario,
    write_voltage_profile_figure,
)


def main() -> int:
    script = project_script()
    feeder = script.load_radial_feeder_spec()  # spec.inputs.sourceNetwork
    results, figures = {}, []
    for scenario in load_standard_powerflow_scenarios(script.project):
        net = build_radial_pandapower_feeder(feeder)
        results[scenario.scenario_id], _ = run_standard_powerflow_scenario(
            net, scenario
        )
        figures.append(
            write_voltage_profile_figure(
                net,
                script.figures_dir / f"{scenario.scenario_id}_voltage_profile.png",
                title=f"{script.name} - {scenario.scenario_id}",
            )
        )

    script.write_report(
        "feeder_study_report",  # -> outputs/reports/feeder_study_report.json
        inputs=[script.file_reference(script.project.path)],
        artifacts=[script.file_reference(path) for path in figures],
        summary={
            "converged": all(r["converged"] for r in results.values()),
            "min_voltage_pu": min(r["min_voltage_pu"] for r in results.values()),
            "scenarios": results,
        },
    )
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

`project_script()` loads the surrounding `project.yaml`, creates the
`outputs/*` directories and configures headless matplotlib. Use its path
properties (`figures_dir`, `reports_dir`, ...) instead of hand-built paths.
Its `load_*` methods call the typed loaders from step 3; a loader the script
does not wrap is imported from `gridalyn.projects.model_inputs` directly.
`script.write_report` writes a platform report, and `script.file_reference`
records a file's path, size and `sha256`. What a report should carry is in
[Reports And Figures](reports-and-figures.md).

## 5. Wire The Stage In

Replace `spec.stages` in `workflow.yaml`, swapping the template's
`run_powerflow_study` stage for yours, and delete the template's
`run_powerflow_study.py` script:

```yaml
spec:
  stages:
    - id: prepare_workspace
      command: "{python} -m gridalyn.interfaces.cli.project prepare-workspace ."
      outputs:
        - outputs/data
        - outputs/figures
        - outputs/manifests
        - outputs/operations
        - outputs/reports
    - id: run_feeder_study
      needs:
        - prepare_workspace
      command: "{python} scripts/run_feeder_study.py"
      outputs:
        - outputs/reports/feeder_study_report.json
        - outputs/figures/baseline_voltage_profile.png
        - outputs/figures/load_growth_20_voltage_profile.png
```

Write stage commands as `"{python} scripts/<name>.py"`, quoted: the runner
substitutes the workflow's own interpreter, so every stage runs in the same
environment. See
[The `{python}` Placeholder](../reference/project-yaml.md#the-python-placeholder).

Then replace `spec.validation` in `project.yaml` with what your stage
produces and what a plausible result looks like:

```yaml
spec:
  validation:
    requiredReports:
      - outputs/reports/feeder_study_report.json
    requiredFigures:
      - outputs/figures/baseline_voltage_profile.png
      - outputs/figures/load_growth_20_voltage_profile.png
    senseChecks:
      - id: feeder_study_converged
        report: outputs/reports/feeder_study_report.json
        field: summary.converged
        equals: true
      - id: feeder_voltage_in_band
        report: outputs/reports/feeder_study_report.json
        field: summary.min_voltage_pu
        min: 0.95
```

Without sense checks, `verify` fails on `project_has_registered_sense_checks`.
Declare them as `senseChecks` like these, as a
`senseChecker: scripts/<file>.py:<function>` for checks that need code, or
both.

## 6. Run And Verify

While iterating, run one stage and the stages it `needs`:

```bash
uv run gridalyn project run projects/my_study --stage run_feeder_study
```

An unknown stage id fails, listing the available ones. A `--stage` run writes `project_run_manifest.partial.json` and leaves the full
run's manifest in place. Then run the whole workflow and verify it:

```bash
uv run gridalyn project run projects/my_study
uv run gridalyn project verify projects/my_study
```

It worked if `verify` prints one JSON payload with a top-level
`"valid": true`. It also writes the sense-check results to
`outputs/reports/project_sense_check_report.json`.

## 7. Pin A Regression Baseline

Once the results are the ones you mean to keep, pin them. Create
`baselines/results_baseline.json` in the project directory, copying each
`expected` value from the `summary` of
`outputs/reports/feeder_study_report.json` (every study under `projects/`
carries one in its `baselines/` directory to copy the shape from):

```json
{
  "metrics": [
    {
      "id": "summary.converged",
      "source": "outputs/reports/feeder_study_report.json",
      "json_path": ["summary", "converged"],
      "expected": true,
      "tolerance": 0
    },
    {
      "id": "summary.min_voltage_pu",
      "source": "outputs/reports/feeder_study_report.json",
      "json_path": ["summary", "min_voltage_pu"],
      "expected": 0.9933,
      "tolerance": 0.001
    }
  ]
}
```

Then compare:

```bash
uv run gridalyn project regression projects/my_study
```

It passes when every metric sits within its tolerance; the comparison rules
are under
[Regression Baseline](../reference/report-schema.md#regression-baseline).

Set tolerances by physical significance, not solver precision: power-flow
results shift slightly across library versions, which is why the CI fixture
studies pin voltages to `1e-3` p.u. When a result moves on purpose, update the
baseline in the same change and record why in the study's README.

## Where Things Belong

Each stage answers four questions, each in one place:

| Question | Where it is declared |
| --- | --- |
| What command runs? | the stage's `command` in `workflow.yaml` |
| What must run first? | the stage's `needs` |
| What does it produce? | the stage's `outputs` |
| How is the result checked? | `spec.validation` in `project.yaml`, and `baselines/results_baseline.json` |

Prefer small stages with explicit outputs, so every number traces back to a
declared artifact. Code splits by reuse:

| Code | Location |
| --- | --- |
| Reusable modeling, simulation, analytics or market logic | `gridalyn/` |
| Study-specific orchestration and input binding | `projects/<name>/scripts/` |
| Generated data, reports, figures and operation records | `projects/<name>/outputs/` |
| How to run and interpret the study, and how to obtain large external inputs | `projects/<name>/README.md` |

Move reusable logic out of a stage script into `gridalyn/`. Do not import
another project's scripts: that makes it a hidden dependency.

For every stage field, see
[Project And Workflow YAML](../reference/project-yaml.md). To copy patterns,
see [The Studies](../start/studies.md). The helper prefixes are in
[Conventions](../extend/conventions.md).

Next: [Generate Loads](generate-loads.md)
