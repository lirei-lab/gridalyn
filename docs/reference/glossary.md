# Glossary

One entry per term a reader meets in project YAML, report JSON, CLI output or
the SDK. Each is defined in full on the page it links to. Where one word names
several things, the entry separates them.

### apiVersion / kind

The two fields every Gridalyn YAML file opens with
(`apiVersion: gridalyn.io/v1alpha1`; `kind: StudyProject` or `kind: Workflow`).
See
[Project And Workflow YAML](project-yaml.md).

### artifact

A file a run produces, recorded with `file_reference(path, root)`. Which may
be committed: [Artifact Policy](artifact-policy.md). See
[Report And Run-Manifest Schema](report-schema.md#file-records).

### as_of

The instant a `NetworkObservation` describes; naive timestamps are rejected.
See [Twin](./layers/twin.md).

### backend

The power-flow solver a run used, resolved through `PowerFlowBackendRegistry`
and recorded in `provenance.powerflow_backend`. See
[Simulation](./layers/simulation.md).

### canonical reports

The summary reports of a twin instance, under
`instances/<instance>/digital_twin/reports/canonical/`. They have the platform
report shape but summarize the instance, not one study run. See
[Report And Run-Manifest Schema](report-schema.md).

### capability

Three distinct things share the word:

- **Optional-dependency capability** — a group of truly-optional modules in
  `OPTIONAL_CAPABILITY_MODULES`, checked by `require_capabilities`. See
  [Foundation](./layers/foundation.md).
- **Semantic capability** — an on-demand layer of the semantic graph
  (`flexibility`, `agent_interaction`, `metering`). See
  [Semantic Graph](./semantics/semantic-graph.md#profile-and-capabilities).
- **Twin build capability** — a layer `gridalyn twin build --capabilities`
  includes: `ev-hosting` or any semantic capability. See [CLI](cli.md).

### channel model

Whether, and when, a message between simulated agents arrives, resolved
through `ChannelModelRegistry`. A stochastic model draws only from its seed
and the message's identity, so the same seed reproduces the same deliveries.
See [Simulation](./layers/simulation.md).

### CI fixture study

A study CI runs end to end on every push and checks against its regression
baseline. See [The Studies](../start/studies.md#the-two-tiers).

### clearing

Deciding which flexibility providers relieve a network constraint, at what
price: `build_locational_clearing` in `operations/clearing/selection.py`.
See [Operations](./layers/operations.md).

### CLS

A name fragment for curtailment: the retired `cls:` namespace (each term
resolves to its `flexint:` replacement) and the soft and hard targets
`apply_spatial_cls` spreads over per-load matrices. The acronym is not expanded
in the code. See
[Flexint Vocabulary](./ontology/flexint.md).

### constraint zone

A `flexint:ConstraintZone`: the part of the network a flexibility offer
relieves. See
[Semantic Graph](./semantics/semantic-graph.md#flexibility).

### conversation

One run of an interaction protocol between concrete agents: a `Conversation`,
which rejects a message its protocol has no transition for. See [Operations](./layers/operations.md).

### curtailment contract

A `flexint:CurtailmentContract`: the agreement under which a provider's load
may be reduced, with `contract_mode` `soft` or `hard`. See
[Semantic Graph](./semantics/semantic-graph.md#flexibility).

### DER

Distributed energy resource: a battery, PV or other grid-connected device.
See [Assets](./layers/assets.md).

### digital shadow

What a *deployment* of the twin becomes when its operator feeds it real
measured data through the one-way ingest path. The SDK on its own is not one:
every producer it exercises in CI is simulated or a fixture. Use the term only
with that qualification. See [twin (network model)](#twin-network-model) and
[Feed Measured Data](../use/feed-measured-data.md).

### extension

A component registered into a per-role registry without editing `gridalyn`.
See
[Extension Roles](../extend/extension-roles.md).

### instance

A named twin on disk, `instances/<instance>/digital_twin/`; `default` unless
`--instance` or `GRIDALYN_INSTANCE` names another. Paths inside it come from
`ArtifactLayout`. See
[Twin](./layers/twin.md).

### layer facade

The public import surface of one of the seven layers. See [Python API](python-api.md).

### manifest

Four JSON records use the word; name the one you mean:

- **run manifest** — `outputs/manifests/project_run_manifest.json`, one per
  study run (see [run manifest](#run-manifest));
- **graph manifest** — `semantic/graph_manifest.json`, recording what a
  semantic graph was built from, including its capabilities;
- **twin build manifest** — `reports/digital_twin_build_manifest.json`, the
  steps and results of a `gridalyn twin build`;
- **report manifest** — an index of platform reports by `report_id`:
  `write_manifest` writes one, and the canonical reports keep theirs in
  `digital_twin_report_manifest.json`.

### metering point

A row of a deployment's metering-point table, emitted as one
`cim:UsagePoint` metering exactly one load. See
[Semantic Graph](./semantics/semantic-graph.md#metering).

### model identity

`ModelIdentity`: the header stamped on a canonical network model, with CGMES
`FullModel` semantics. See
[Twin](./layers/twin.md).

### observation producer

A function that produces `NetworkObservation`s, resolved through
`ObservationProducerRegistry`: `powerflow` (simulated) or `measured-ingest`.
See [Twin](./layers/twin.md).

### operational state

Which state a network snapshot represents (`base`, `normal`, `current`,
`planned` or `study_case`). Declared, never inferred: an `operational_state=`
argument wins over the manifest, which wins over `base`. See [Twin](./layers/twin.md).

### operator-verified study

A study too long-running, or needing data too private, for CI. An operator
runs it locally and checks it against its pinned results; its reproduce-and-pin
tests skip when its outputs are absent. See
[The Studies](../start/studies.md#the-two-tiers) and
[Operator Verification](../extend/operator-verification.md).

### pathBase

`spec.pathBase` in `project.yaml`: `project` (the default) or `repo`. It sets
the directory stage commands run from, and nothing else: declared paths stay
relative to the project directory. See
[Project And Workflow YAML](project-yaml.md#path-rules).

### platform report

The governed JSON envelope every artifact-producing stage emits through
`script.write_report(...)`. Not to be confused with the
[run manifest](#run-manifest). See
[Report And Run-Manifest Schema](report-schema.md#platform-report) and
[Reports And Figures](../use/reports-and-figures.md).

### policy

Which control policy decides an action, resolved through `PolicyRegistry`.
See [Simulation](./layers/simulation.md).

### project

A study's on-disk contract: the `project.yaml` (`kind: StudyProject`) and the
`workflow.yaml` it names, plus the stage scripts, inputs and baseline beside
them. The research question is the [study](#study); the project is how it is
declared. See [Projects](./layers/projects.md).

### protocol

A declared state machine of messages between roles (`flex_trading`,
`dr_program`). See
[Standards Alignment](./semantics/standards-alignment.md).

### provenance

How a value was produced. On a `NetworkObservation`, a required field
(`"simulated"` or `"measured"`); on a run, the run manifest's `provenance`
block. See [Twin](./layers/twin.md) and
[Projects](./layers/projects.md).

### receipt

A record in `docs/development/verification-receipts.json` of an operator
protocol that was run: what, at which commit, with what result. A `claim`
receipt goes stale when a file it watches changes; a `measurement` receipt
cannot. See [Operator Verification](../extend/operator-verification.md#receipts).

### regression baseline

A study's committed `baselines/results_baseline.json`, compared by
`gridalyn project regression`. Moving it is a deliberate re-base. See
[Report And Run-Manifest Schema](report-schema.md#regression-baseline) and
[Testing And Validation](../extend/testing-and-validation.md#the-check-ladder).

### role

What an agent does in a protocol, kept apart from the party that plays it.
See
[Operations](./layers/operations.md).

### run manifest

`outputs/manifests/project_run_manifest.json`, one per study run, written by
the runner. It is not a platform report. See
[Report And Run-Manifest Schema](report-schema.md#run-manifest).

### scenario

A named set of network, demand, or operational assumptions a study varies
between runs. See [Assets](./layers/assets.md).

### sense check

An objective-specific plausibility check run by
`gridalyn project sense-check`; a project with none fails. See
[Testing And Validation](../extend/testing-and-validation.md#sense-checks).

### settlement

Turning cleared flexibility selections into financial records
(`build_settlement_records`). See [Operations](./layers/operations.md).

### spec

The `spec:` block of a `project.yaml`, read through the typed loaders in
`gridalyn/projects/model_inputs.py`. See [Project And Workflow YAML](project-yaml.md).

### stage

One node of a workflow: an `id`, a shell `command` and the stages it
`needs`. Each runs as its own subprocess. See [Project And Workflow YAML](project-yaml.md#workflow-fields).

### study

The research unit: a question, its inputs and its pinned results, declared on
disk as a [project](#project). Studies come in two tiers,
[CI fixture](#ci-fixture-study) and [operator-verified](#operator-verified-study).
See [The Studies](../start/studies.md).

### StudyRun / ModelVersion

Frozen governance records built by `build_study_run` /
`build_model_version`. See
[Foundation](./layers/foundation.md).

### surrogate

A model that stands in for a power-flow solve, resolved through
`SurrogateRegistry`, with a declared error bound. See
[Simulation](./layers/simulation.md).

### twin (network model)

`gridalyn.twin`: a canonical, identified, schema-declared digital model of the
network with a one-way measured-state ingest path. It is not a digital twin; a
deployment fed real measured data is a [digital shadow](#digital-shadow).
See [Twin](./layers/twin.md).

### uncertainty

The optional platform-report block giving a `summary` number its interval;
omitted rather than left empty. See
[Report And Run-Manifest Schema](report-schema.md#uncertainty) and
[Reports And Figures](../use/reports-and-figures.md#uncertainty-optional-and-strict-when-present).

### workflow

The `workflow.yaml` (`kind: Workflow`) DAG of stages a project's run executes.
See [Project And Workflow YAML](project-yaml.md).
