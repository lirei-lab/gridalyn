# Your First Result

**Level 1 · a notebook or one command.** Get a first result in seconds, from one command or a few lines of Python, without writing a project.

The shortest path from an installed checkout to a first result. Run every
command from the repository root, in the environment
[Installation](installation.md) set up.

## 1. Your first simulation in one command

```bash
uv run gridalyn quickstart my-first-study
```

This scaffolds a project from the `powerflow-demo` template (an IEEE 33-bus
power-flow study), runs its workflow with per-stage progress, and ends by
naming what it wrote:

```text
Quickstart complete. Artifacts:
  figure: my-first-study/outputs/figures/powerflow_demo_voltage_profile.png
  report: my-first-study/outputs/reports/powerflow_demo_report.json

Next steps:
  gridalyn project status my-first-study --check-artifacts
  gridalyn project verify my-first-study
  edit my-first-study/scripts/run_powerflow_study.py to make it yours
```

The figure is the voltage along the feeder: each dot a bus, each segment a
line, with the far ends of the main feeder and of one lateral below the
0.95 p.u. limit.

![Voltage profile of the IEEE 33-bus feeder written by gridalyn quickstart](../assets/quickstart-voltage-profile.png)

The command creates `my-first-study` in the current directory, so from the
repository root it is an untracked directory: delete it when you are done, or
pass a path outside the checkout.

The same study from Python, using only top-level imports. `init_project`
refuses a target directory that already exists, so this uses a second path;
run either the command above or this snippet, not both into one directory:

```python
import gridalyn

created = gridalyn.init_project("my-second-study", template="powerflow-demo")
gridalyn.run_workflow(created.root, echo=True)
print(gridalyn.project_verify(created.root)["valid"])
```

To scaffold without running, use `gridalyn project init <dir> --template
<name>`; `gridalyn project init --list-templates` lists the templates
(`minimal`, `grid-study`, `powerflow-demo`). Turning a scaffold into your own
study is [Build A Study](../use/build-a-study.md).

## 2. Change one number and run it again

The study declares one input you can change without touching code. Open the
`project.yaml` inside `my-first-study` and halve every load on the feeder:

```yaml
  inputs:
    raw: inputs
    loadScale: 0.5
```

Then run the study again:

```bash
uv run gridalyn project run my-first-study
```

Every bus is now back above the 0.95 p.u. limit, and the report records
`load_scale: 0.5` beside the new `min_voltage_pu`:

![Voltage profile of the IEEE 33-bus feeder with every load halved: all buses stay above the 0.95 p.u. limit](../assets/quickstart-voltage-profile-half-load.png)

Set it back to `1.0` for the feeder as published, or try `1.5`.

Running a full shipped study, and checking it against its baseline, is level 2:
[Run And Read A Study](../use/run-a-study.md).

## 3. Look around the workspace

```bash
uv run gridalyn --help
```

```bash
uv run gridalyn validate
```

`validate` checks the repository's artifact policy and every project contract
without running anything. Expected result: `"valid": true`. If it reports
tracked generated artifacts, read [Artifact Policy](../reference/artifact-policy.md)
before adding files to Git.

## 4. Ask a question from a notebook

A study does not have to start as a project directory. In Python, declare the
same thing in a few lines and run it: here, how many EVs the IEEE 33-bus
feeder takes before they add a voltage or loading violation it did not
already have, for five load-generation seeds.

```python
import gridalyn as gl

study = gl.Study("ieee33", seed=1).homes(320, resolution_minutes=60)
sweep = study.sweep(range(0, 41, 2), seeds=range(5))
hc = sweep.hosting_capacity()
print(hc.per_seed.to_string(index=False))
print(f"median {hc.median:g} EVs (range {hc.min}-{hc.max})")
```

```text
 seed  hosting_capacity  first_new_violation_evs  reached_grid_end
    0                14                       16             False
    1                 6                        8             False
    2                 4                        6             False
    3                 2                        4             False
    4                10                       12             False
median 6 EVs (range 2-14)
```

`hosting_capacity` counts only violations the feeder did not already have
with no EVs: this benchmark already sits below 0.95 p.u. at peak before any EV
is added, and a bus already below the limit can drop further without counting. `first_new_violation_evs` is the swept count that added one, so the
capacity lies between the two. The seed draws both the household load profiles
and the EV charging sessions, and it alone moves the answer from 2 to 14 EVs,
which is why the result is a spread per seed and never one number.

## 5. Save it as a study

The declaration is data, so a notebook study becomes a project without
rewriting it. `save` writes `project.yaml`, `workflow.yaml` and a stage script
that runs the same declaration:

```python
study.evs(6).save("my_ev_study")
```

```bash
uv run gridalyn project run my_ev_study
```

It lands beside `my-first-study`, not under `projects/`, which holds the
studies that ship. `my_ev_study/outputs/reports/study_result_report.json`
carries the same `summary` as `study.evs(6).run().to_dict()`;
`tests/test_study_save.py` checks that equality on a smaller study in CI. From here the study is a project like any other:
[Run And Read A Study](../use/run-a-study.md).

Next: [The Studies](studies.md)
