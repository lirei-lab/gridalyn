# The Platform, In One Pass

Gridalyn is seven packages under `gridalyn/`. Each one imports only from the
packages below it (`foundation → twin → assets → simulation → operations →
projects → interfaces`), and tests enforce that rule:
`tests/test_layer_direction.py` and the `tests/test_*_boundaries.py` suite fail
the build on an upward import.

This page is the map. The seven layer pages under Reference, starting at
[Foundation](../reference/layers/foundation.md), walk the stack bottom to
top, one layer per page, each ending with a link to the next, so reading them
in order follows the direction the imports run.

## The stack

```mermaid
flowchart TB
    I["gridalyn/interfaces/<br/>CLI · reporting · visualization"]
    P["gridalyn/projects/<br/>StudyProject + Workflow contract · runner · sense checks"]
    O["gridalyn/operations/<br/>providers · locational clearing · dispatch · settlement"]
    S["gridalyn/simulation/<br/>power-flow builders · backends · surrogates · policies"]
    A["gridalyn/assets/<br/>building · load · EV · DER · thermal modeling + datagen"]
    T["gridalyn/twin/<br/>network model · adapters · semantic graph · observation"]
    F["gridalyn/foundation/<br/>governance · report contract · capabilities · workspace<br/>standard library only"]

    I --> P --> O --> S --> A --> T --> F

    classDef top fill:#e8eaf6,stroke:#3f51b5,color:#1a237e
    classDef mid fill:#e0f2f1,stroke:#00897b,color:#004d40
    classDef floor fill:#fff3e0,stroke:#ef6c00,color:#e65100,stroke-width:2px
    class I,P top
    class O,S,A,T mid
    class F floor
```

`foundation` is the floor: it depends on nothing else in this repository.
`interfaces` may import from `twin`, but `twin` may never import from
`interfaces`.

## The seven layers, one sentence each

| Layer | Answers | Covers | Example studies |
| --- | --- | --- | --- |
| [Foundation](../reference/layers/foundation.md) | How does a run prove what it did? | governance, the report contract, capability gating, workspace paths |  |
| [Twin](../reference/layers/twin.md) | What is the grid, canonically? | network model, identity, schema, observed state | `synthetic_geojson_feeder`, `measured_shadow_feeder` |
| [Assets](../reference/layers/assets.md) | What is connected to the grid? | buildings, EVs, DER, thermal models, synthetic data |  |
| [Simulation](../reference/layers/simulation.md) | Does it hold up physically? | power flow, backends, surrogates, policies | `ieee_33_bus_demo`, `rl_voltage_control_lightsim` |
| [Operations](../reference/layers/operations.md) | What can the grid absorb, and at what price? | providers, clearing, dispatch, settlement, agent protocols (`flex_trading`, OpenADR 3.1.0 `dr_program`) over simulated channels | `prosumer_battery_market`, `der_voltage_optimization`, `dr_agent_interaction`, `flex_trading_congestion` |
| [Projects](../reference/layers/projects.md) | How does a study reproduce itself? | `StudyProject`, `Workflow`, the runner, regression | `minimal_grid_project` |
| [Interfaces](../reference/layers/interfaces.md) | How does a person reach any of this? | CLI, reports, dashboard |  |

Start at [Foundation](../reference/layers/foundation.md) and follow each page's last section to the
next. Unfamiliar terms are collected in the [Glossary](../reference/glossary.md); every
public class and function this walk names is indexed by module, and rendered
from its live docstrings, in the [Python API Reference](../reference/python-api.md).

## Why this order, and not the org chart

A distribution-grid platform could be organized around use cases (studies,
markets, dashboards) or around this import stack. Gridalyn is organized around
the stack, deliberately: a use case can always be described in terms of the
layers it touches, but a layer described in terms of every use case that
touches it never settles into a stable contract. `operations/clearing`, for
example, is one page here regardless of how many studies call it.

Two prior efforts are visible in the platform's shape without being copied
wholesale: the durable utility network-model philosophy of platforms such as
Evolve, and the clean study/simulation separation of tools like Sienna. What
Gridalyn adds on top is treating providers, clearing, dispatch, settlement and
KPIs as a first-class platform layer (`operations`) rather than
per-study glue code: every study that needs a market reuses the same
`operations` contract instead of reimplementing it.

## What is stable, what is not

**Stable**: the `gridalyn` CLI entry points; the documented public surface of
each of the seven layers (the pages this section links to); the `project.yaml`
/ `workflow.yaml` contract under `projects/<name>/`; a twin instance's
declaration, `instances/<name>/twin.yaml`; the canonical report and manifest
shapes.

**Not public**: anything reached only through a private submodule path (for
example `gridalyn.simulation.simulators.powerflow.synthetic_network` rather
than `gridalyn.simulation`); generated caches and instance data, such as the
parquet the twin commands write under `instances/<name>/digital_twin/`, which
git ignores; retired paths kept only for git history.

## Where a new capability belongs

Ask which of the seven questions above it answers, and place it in that layer.
If it spans two layers, it is almost always because one of them is being asked
to do the other's job. The fix is usually to thin the higher layer down to
orchestration and push the behavior into the lower one, not to invent an
eighth layer.

If two projects independently need the same behavior, that behavior belongs in
`gridalyn/`, not duplicated in `projects/<name>/scripts/`. A project script's
job is to call the SDK and write declared artifacts, not to reimplement it.

## How the pieces fit

Reusable capability lives in the SDK; a study uses it; what the study writes
is what reports and the dashboard read:

```mermaid
flowchart LR
    A["SDK capability<br/>gridalyn/"] --> B["network model artifacts<br/>instances/default/digital_twin/"]
    B --> C["study<br/>one directory per study under projects/"] --> D["reports and apps<br/>outputs/reports/ · dashboard"]

    classDef sdk fill:#e0f2f1,stroke:#00897b,color:#004d40
    classDef art fill:#e8eaf6,stroke:#3f51b5,color:#1a237e
    classDef out fill:#fff3e0,stroke:#ef6c00,color:#e65100,stroke-width:2px
    class A sdk
    class B,C art
    class D out
```

## Where things live

| Path | What it holds |
| --- | --- |
| `gridalyn/` | The Python SDK, the only import namespace. Reusable logic belongs here. |
| `projects/<name>/` | One study each: its `project.yaml`, `workflow.yaml`, stage scripts, baseline and git-ignored `outputs/`. [The Studies](../start/studies.md) lists them. |
| `instances/<name>/digital_twin/` | A named network-model instance; `default` unless a `gridalyn twin` command is given `--instance <name>`. |
| `configs/` | Reusable grid and geography configuration. |
| `dashboard/` | Browser application that reads generated catalogs and reports. |
| `examples/` | Tutorial material, not study runtime logic. |
| `docs/` | This site's source. |

Generated caches, large data and derived artifacts stay out of git unless the
[Artifact Policy](../reference/artifact-policy.md) explicitly allows them. Start
a new study from the project contract and keep reusable behaviour in
`gridalyn/`, rather than editing generated outputs or growing study scripts
into library code.
