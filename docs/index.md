# Gridalyn

Gridalyn answers questions about electric distribution grids and the
distributed energy resources on them (flexible building loads, EV chargers and
storage), and every answer can be re-run and cited. It is an open-source Python
SDK for researchers: a study is data, not code, its seeds and library versions
are recorded, and a committed baseline checks that a re-run gives the same
numbers.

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

[Your First Result](./start/first-result.md) walks through what it wrote and how
to check it.

## Three ways to use it

You can stop at any level; each builds on the one before.

| Level | What you write | Start here |
| --- | --- | --- |
| 1. A question in a notebook | A few lines of Python; no project directory | [Your First Result](./start/first-result.md#4-ask-a-question-from-a-notebook) |
| 2. A study | `project.yaml` and `workflow.yaml`, run by the workflow runner | [Run And Read A Study](./use/run-a-study.md) |
| 3. A published study | The study's governed reports and figures, so a reader can check and cite it, and re-run it against its committed baseline | [Reports And Figures](./use/reports-and-figures.md) |

## What it is, and what it is not

Gridalyn v0.1 is a network-model platform seed for research: synthetic data
first, model-centric, a North America semantic profile, project-governed
workflows with Parquet and JSON artifacts, adapter contracts for richer utility
data, and a dashboard over generated catalogs. Every artifact-producing stage
writes a platform report, and a headline number can carry an `uncertainty`
block with its method, sample size and interval
([Report And Run-Manifest Schema](./reference/report-schema.md)).

`gridalyn.twin` is a digital *model* with a measured-state ingest path, not a
digital twin: a deployment becomes a digital shadow only when its operator
feeds that path real measurements
([Twin](./reference/layers/twin.md#what-problem-this-layer-solves) gives the
full statement, and the at-scale proof of the measured path is an
[operator-receipted protocol](./extend/operator-verification.md)). Gridalyn is
a research platform, and these are outside it:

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

## Where to start

- **[Start](./start/installation.md)**: installation, your first result, and
  the studies that ship with the repository, read in order.
- **[Use](./use/run-a-study.md)**: running, building and publishing studies,
  from level 2 to level 3.
- **[Extend](./extend/how-it-works.md)**: how the seven layers fit, and how to
  change the platform.
- **[Reference](./reference/cli.md)**: the CLI, the YAML contracts, the report
  schema and one page per layer.

Next: [Installation](./start/installation.md)
