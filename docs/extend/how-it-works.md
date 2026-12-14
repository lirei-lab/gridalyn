# How It Works

This page is for a collaborator about to change gridalyn. It gives the map of
the seven layers, where a new capability belongs, and what checks the
placement.

## The Stack

A layer that imports from a higher one makes the stack impossible to reason
about piece by piece. The rule: gridalyn is seven packages under `gridalyn/`,
and each imports only from the packages below it (`foundation → twin → assets
→ simulation → operations → projects → interfaces`).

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

`foundation` is the floor: it depends on nothing else in this repository. For
example, `interfaces` may import from `twin`, but `twin` may never import from
`interfaces`. `tests/test_layer_direction.py` and the
`tests/test_*_boundaries.py` suite fail the build on an upward import.

## The Seven Layers

Each layer answers one question:

| Layer | Answers | Covers | Example studies |
| --- | --- | --- | --- |
| [Foundation](../reference/layers/foundation.md) | How does a run prove what it did? | governance, the report contract, capability gating, workspace paths |  |
| [Twin](../reference/layers/twin.md) | What is the grid, canonically? | network model, identity, schema, observed state | `synthetic_geojson_feeder`, `measured_shadow_feeder` |
| [Assets](../reference/layers/assets.md) | What is connected to the grid? | buildings, EVs, DER, thermal models, synthetic data |  |
| [Simulation](../reference/layers/simulation.md) | Does it hold up physically? | power flow, backends, surrogates, policies | `ieee_33_bus_demo`, `rl_voltage_control_lightsim` |
| [Operations](../reference/layers/operations.md) | What can the grid absorb, and at what price? | providers, clearing, dispatch, settlement, agent protocols (`flex_trading`, OpenADR 3.1.0 `dr_program`) over simulated channels | `prosumer_battery_market`, `der_voltage_optimization`, `dr_agent_interaction`, `flex_trading_congestion` |
| [Projects](../reference/layers/projects.md) | How does a study reproduce itself? | `StudyProject`, `Workflow`, the runner, regression | `minimal_grid_project` |
| [Interfaces](../reference/layers/interfaces.md) | How does a person reach any of this? | CLI, reports, dashboard |  |

The layer pages under Reference, starting at
[Foundation](../reference/layers/foundation.md), walk the stack bottom to top,
each ending with a link to the next. Terms are in the
[Glossary](../reference/glossary.md), and every public class and function is
rendered from its docstrings in the
[Python API Reference](../reference/python-api.md).

## Why The Stack, Not Use Cases

A layer described in terms of every use case that touches it never settles
into a stable contract. A use case can always be described by the layers it
touches. So gridalyn is organized around the stack: `operations/clearing` is
one contract, however many studies call it. Every study that needs a market
reuses `operations` instead of reimplementing it.

## What Is Stable

**Stable**: the `gridalyn` CLI entry points; the documented public surface of
each layer; the `project.yaml` / `workflow.yaml` contract under
`projects/<name>/`; a twin instance's declaration,
`instances/<name>/twin.yaml`; the canonical report and manifest shapes.

**Not public**: anything reached only through a private submodule path (for
example `gridalyn.simulation.simulators.powerflow.synthetic_network` rather
than `gridalyn.simulation`); generated caches and instance data under
`instances/<name>/digital_twin/`, which git ignores.

## Where A New Capability Belongs

Place it in the layer whose question it answers. If it seems to span two
layers, one of them is usually doing the other's job: thin the higher layer to
orchestration and push the behaviour down, rather than invent an eighth layer.

If two studies need the same behaviour, it belongs in `gridalyn/`, not
duplicated in `projects/<name>/scripts/`. A stage script calls the SDK and
writes declared artifacts; it does not reimplement it.

## How The Pieces Fit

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

## Where Things Live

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
[Artifact Policy](../reference/artifact-policy.md) allows them. Start a new
study from the project contract and keep reusable behaviour in `gridalyn/`,
rather than editing generated outputs or growing study scripts into library
code.

Next: [Extension Roles](extension-roles.md)
