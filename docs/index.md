# Gridalyn

Gridalyn is an open-source Python SDK for modeling, simulating and optimizing
multi-scale electric distribution systems and their distributed energy
resources: flexible building loads, EV chargers and energy storage.

It is built for researchers who need **reproducible, citable studies**. A
study is data, not code: two YAML files, a `StudyProject` contract and a
`Workflow`, drive synthetic data generation, a canonical network model, power
flow and flexibility operations, and every stage writes a governed platform
report. Re-running the two files reproduces the numbers, and a committed
baseline checks that they did.

## Access to the source

The documentation is public; the source repository is private until the
work it supports is published. At publication a citable snapshot (the code,
the study YAMLs and their pinned baselines) is released in
[lirei-lab/gridalyn](https://github.com/lirei-lab/gridalyn) and archived on
Zenodo with a DOI. Until then, collaborators with access clone
`github.com/lirei-lab/gridalyn-dev`; to request access, write to lirei.info@uqtr.ca.

## Your first result

With Python 3.12+, Git and [`uv`](https://github.com/astral-sh/uv) installed:

```bash
git clone https://github.com/lirei-lab/gridalyn-dev.git gridalyn
cd gridalyn
uv sync
uv run gridalyn quickstart my-first-study
```

![A terminal session: cloning gridalyn, running uv sync, then gridalyn quickstart scaffolding a study, running its two workflow stages and printing the figure and report it wrote](./assets/quickstart-recording.svg)

<sub>The `gridalyn quickstart` output is a real run, replayed with compressed
pacing; the clone and `uv sync` output is abridged.</sub>

The last command creates a small study, solves an AC power flow on the IEEE
33-bus feeder and writes a governed report and this figure, in seconds:

![Voltage profile of the IEEE 33-bus feeder written by gridalyn quickstart: voltage falls along the main feeder and its laterals, with the far end of the main feeder and of one lateral below the 0.95 p.u. limit](./assets/quickstart-voltage-profile.png)

The [Quickstart](./start/first-result.md) walks through what it wrote and how to
check it.

## Where to start

**[Start](./start/installation.md)** is one path, read in order: installation,
[your first result](./start/first-result.md), and the studies that ship with
the repository.

**[Use](./use/run-a-study.md)** is for running and adapting studies: run one
and read its outputs, build your own, model a network, feed measured data,
write reports and figures, reproduce a result, open the dashboard.

**[Extend](./extend/how-it-works.md)** is for changing the platform itself:
how its seven layers fit, `foundation → twin → assets → simulation →
operations → projects → interfaces`, extension roles, the development
workflow, conventions, operator verification and releasing.

**[Reference](./reference/cli.md)** covers the CLI, the Python API, the
project and workflow YAML contracts, the report schema, the artifact policy,
one page per layer, and the semantic graph.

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
| `projects/<name>/` | One study each: its `project.yaml`, `workflow.yaml`, stage scripts, baseline and git-ignored `outputs/`. [The Studies](./start/studies.md) lists them. |
| `instances/<name>/digital_twin/` | A named network-model instance; `default` unless a `gridalyn twin` command is given `--instance <name>`. |
| `configs/` | Reusable grid and geography configuration. |
| `dashboard/` | Browser application that reads generated catalogs and reports. |
| `examples/` | Tutorial material, not study runtime logic. |
| `docs/` | This site's source. |

Generated caches, large data and derived artifacts stay out of git unless the
[Artifact Policy](./reference/artifact-policy.md) explicitly allows them. Start
a new study from the project contract and keep reusable behaviour in
`gridalyn/`, rather than editing generated outputs or growing study scripts
into library code.


## What Is Gridalyn?

Gridalyn is an open-source Python SDK for studies of electric distribution
grids and the distributed energy resources on them: flexible building loads,
EV chargers and storage. It is built for researchers who need reproducible,
citable results.

A **study** is the research unit, and its **project** is the study's on-disk
contract: a `project.yaml` (kind `StudyProject`) that declares inputs,
scenarios and metrics, and a `workflow.yaml` (kind `Workflow`) that names the
stages computing them. The study is data, not code. Re-running the two files
reproduces the numbers, and `gridalyn project regression` checks them against
the baseline the study commits.

### What it does

Each capability lives in one layer of the SDK; [How It Works](./extend/how-it-works.md)
maps the seven layers, and Reference has one page per layer.

- **Synthetic data generation**: residential load profiles (space heating plus
  background load), weather, EV and thermal models, deterministic for a
  declared seed. See [Assets](./reference/layers/assets.md).
- **A canonical network model**: topology, ingest adapters (GeoJSON, CIM as
  Parquet), a declared column schema, a stamped model identity, and a semantic
  graph describing it. See [Twin](./reference/layers/twin.md) and the
  `synthetic_geojson_feeder` study.
- **Power flow**: pandapower or LightSim2Grid, selected through a backend
  registry, surrogates that state their own error bound, and control
  environments for learning agents. See
  [Simulation](./reference/layers/simulation.md) and the `ieee_33_bus_demo` and
  `rl_voltage_control_lightsim` studies.
- **Flexibility operations**: locational clearing, dispatch, settlement and
  KPIs, and voltage-constrained DER dispatch. See
  [Operations](./reference/layers/operations.md) and the `prosumer_battery_market`
  and `der_voltage_optimization` studies.
- **Agent interaction**: roles, messages and two protocols (`flex_trading`
  and the OpenADR 3.1.0 `dr_program`) exchanged over simulated communication
  channels with latency, loss and outages. See
  [Operations](./reference/layers/operations.md) and the `dr_agent_interaction`
  and `flex_trading_congestion` studies.
- **Measured-state ingest**: the one-way path from measured data into the
  network model. See [Twin](./reference/layers/twin.md) and the
  `measured_shadow_feeder` study.
- **Governed outputs**: every artifact-producing stage writes a platform
  report, and a headline number can carry an `uncertainty` block stating its
  method, sample size and interval. See
  [Report And Run-Manifest Schema](./reference/report-schema.md).
- **Execution and checks**: a runner that executes the stage DAG and records a
  run manifest with seeds, library versions and input hashes, plus sense
  checks and baseline regression. See [Projects](./reference/layers/projects.md)
  and the `minimal_grid_project` study.

Every study named here is listed, with its tier, on
[The Studies](./start/studies.md).

### Who it is for

Researchers who need a study that survives re-running: a load generator
validated against real data, the seed written down, and the pinned numbers
checked on every change. Contributors extending the SDK start from
[How It Works](./extend/how-it-works.md), then
[Development Workflow](./extend/development-workflow.md).

### Scope of v0.1

Gridalyn v0.1 is a network-model platform seed for research:

- synthetic data first;
- model-centric rather than script-centric;
- a North America semantic profile;
- project-governed workflows with canonical Parquet and JSON artifacts;
- import and export adapter contracts ready for richer utility data sources;
- a dashboard that reads generated catalogs and reports.

#### What it does not claim

**It is not a digital twin.** `gridalyn.twin` is a canonical, identified,
schema-declared digital model with a one-way, automated measured-state ingest
path. A deployment becomes a digital shadow when its operator feeds that path
real measured data; the SDK on its own is not one, because every producer it
exercises in CI is simulated or a fixture. Bidirectional flow, digital to
physical, is a non-goal, so treat "digital twin" in package and directory
names as a target. [Twin](./reference/layers/twin.md#what-problem-this-layer-solves)
gives the full statement; the at-scale proof of the measured path is an
operator-receipted protocol (see
[Operator Verification](./extend/operator-verification.md)).

**Out of scope:**

| Area | Why |
| --- | --- |
| Certified utility operations | Not certified for operational switching, planning approval, protection studies or regulatory reporting. |
| Full CIM service | The CIM path is a Parquet adapter contract, not a complete CIM RDF or service implementation. |
| Live utility integrations | GIS, AMI, SCADA, OMS, DERMS and market integrations are adapter targets, not shipped integrations. |
| Managed model server | The model repository is a local library; a hosted service can be built on top. |
| Full dashboard product | The dashboard is an artifact viewer and network-model explorer, not an operator console. |
| Publication workspace | Papers, presentations and compiled documents are outside the platform. |

Validate any operational decision support with utility-grade data, engineering
review and the applicable grid codes.

Next: [Installation](./start/installation.md)
