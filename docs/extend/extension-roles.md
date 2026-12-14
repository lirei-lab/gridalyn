# Extension Roles

This page is for a collaborator who writes an extension: a component outside
the `gridalyn` codebase that serves a role contract. It is never silent: it is
declared, versioned, and recorded in the run manifest's provenance.

## The Roles

Each role below is a contract. The generated
[Extension Roles Table](../reference/extension-roles.md) gives each one's
component type, descriptor, `project.yaml` key and provenance record.

- `powerflow_backend`: the solver that runs a power flow.
- `surrogate`: a stand-in for a power-flow solve, with an error bound.
- `policy`: a control policy that decides an action.
- `channel_model`: the communication channel between agents.
- `market_engine`: what clears, dispatches and settles flexibility.
- `network_adapter`: what turns a network source into canonical network
  snapshots for the twin.
- `observation_producer`: what produces the network's observed state,
  simulated or measured.
- `semantic_capability`: types, predicates and nodes added to the semantic
  graph.
- `interaction_protocol`: closed. No extension can serve it, and a declaration
  that claims it is refused.
- `provenance_only`: served by no role registry. The extension is only
  recorded in `provenance.extensions`.

Any other role name is refused at registration, naming every known role. The
known set is `EXTENSION_ROLES` in `gridalyn/foundation/platform/extensions.py`.

A component reaches a role in one of two ways:

- **Declared by a study.** The study lists an installed extension in
  `spec.inputs.extensions`. The run routes it to its role's registry, and the
  study selects it by ID like a shipped component.
- **Registered by host code.** A script or notebook calls
  `register_<role>_extension(...)`. That reaches the registry of the calling
  process, and no other.

## Try It

A complete extension and a study that declares it ship at
`examples/extensions/feeder_criticality/`. The extension adds one criticality
assessment per distribution transformer to the semantic graph. From the
repository root:

```bash
uv run python examples/extensions/feeder_criticality/run_example.py
```

The script exposes the entry point as an installation would, runs the study
in a temporary directory, and prints what the run recorded to stdout:

```text
{
  "extensions": [
    {
      "extension_id": "feeder_criticality",
      "role": "semantic_capability",
      "source": "entry_point",
      "version": "0.1.0"
    }
  ],
  "graph": {
    "capabilities": [
      "feeder_criticality"
    ],
    "contributed_extensions": [
      "feeder_criticality"
    ],
    "criticality_assessments": 2,
    "edge_count": 16,
    "node_count": 16
  },
  "status": "completed",
  "valid": true
}
```

With `--without-declaration`, the script removes the study's
`spec.inputs.extensions` entry but leaves the extension installed. The build
then fails with `UnknownSemanticCapabilityError`, because an undeclared
extension is never loaded. `tests/test_extension_semantic_capability.py` pins
both runs.

## What A Declaration Reaches

An installed component must not change a run unless the study asks for it.
The rule: the runner resolves the declared extensions before any stage runs and
hands each to its role's registry (`gridalyn/projects/extension_roles.py`). A
declaration that cannot be honoured fails the run up front. Each stage is its
own process, so `project_script()` resolves the same declarations again. A
stage then resolves a declared component by ID, through
`script.powerflow_backend()` or another resolver.

The registry checks what `factory()` returns. A component with no
`DESCRIPTOR` is a located `TypeError` naming the extension and its role; one
the role refuses raises that registry's own error.

A contribution is registered under `source="entry_point"` and its `version`.
Contributing the same extension twice is a no-op. An ID held by a different
source or version is refused, because one ID names one declaration.

For example, a `powerflow_backend` extension that is installed but not
declared is never loaded, so naming its ID fails before any stage runs:

```text
ValueError: <project>/project.yaml: spec.simulation.powerflowBackend names an unregistered backend 'acme_backend' (registered: lightsim2grid, pandapower_native)
```

`tests/test_extension_role_routing.py` runs that case and the declared one end
to end. Declared, the backend solves the stage, and the manifest records
`extension_source: entry_point` in `provenance.powerflow_backend`.

### Rules For A Semantic Capability

- **Checked, not trusted.** A factory that returns anything but a
  `gridalyn.twin.semantic.vocabulary.SemanticCapability` is a located
  `TypeError`. Its types and predicates must be declared, and the semantic
  validator checks domain, range and cardinality, as for a shipped one.
- **Node ids are `<kind>:<id>`, never a term of a bound namespace.** The
  example binds `crit:` for its terms and emits nodes as
  `criticality:<transformer>`. An id such as `crit:<transformer>` would expand
  to an IRI inside that namespace, so the validator refuses it.
- **Declared-only.** A build that asks for an undeclared capability fails,
  naming the registered ones.

In the example, `examples/extensions/feeder_criticality/feeder_criticality.py`
returns the capability from `factory`,
`examples/extensions/feeder_criticality/study/project.yaml` declares it, and
`examples/extensions/feeder_criticality/study/scripts/build_semantic_graph.py`
reports what was contributed through `script.resolve_extensions()`.

## The Market Engine Role

A market decides who is dispatched and paid, so it must be a recorded choice,
not an ambient default. The rule: a study declares
`spec.simulation.marketEngine: <id>`, and there is no default engine.

Two engines ship as `core`, and an extension engine registers into the same
registry; every engine returns a `MarketOutcome`.
[Operations](../reference/layers/operations.md#market-engines) owns the engine
contract and the vocabulary checks registration applies.

For example, `projects/prosumer_battery_market/project.yaml` declares
`marketEngine: prosumer_realtime`, and
`projects/prosumer_battery_market/scripts/run_realtime_market.py` calls
`script.market_engine().clear(...)`. The manifest records the engine in
`provenance.market_engine`, with `declared_source`, the registered IDs, its
extension identity and its seed. `provenance.clearing_engine` is a separate
record. `tests/test_market_engine.py` and `tests/test_engine_declared_vocabularies.py`
enforce this.

## Determinism

An external component has no code review, so a hidden random draw would make
a study impossible to re-run. The rule, stated on every role's contract: the
same inputs and settings give an identical result.

A component that draws randomness names a `seed` parameter on its factory (or
on the callable, for an observation producer). The parameter has no default,
and registration refuses one that has. A seed behind `**kwargs` is invisible
to `RoleRegistry.draws_randomness`
(`gridalyn/foundation/platform/role_registry.py`), so the platform cannot
supply or record it.

The seed comes from a named stream in `spec.simulation.seeds`, which the
manifest records. A seeded component with no declared stream fails before any
stage runs. Which key names the stream for each role, and what each records,
is the table under
[Determinism](../reference/extension-roles.md#determinism).
`tests/test_role_determinism.py` enforces the rule.

## Author An Extension

`gridalyn extension new` scaffolds a package that follows the loader's module
convention:

```bash
uv run gridalyn extension new grid_labels --role semantic_capability --target my-extensions
```

```text
scaffolded extension 'grid_labels' at my-extensions/grid_labels
next: install the package, then run `gridalyn extension validate grid_labels`
```

It writes three files into `<target>/<name>/`:

- `<name>.py` exposes `descriptor`, an `ExtensionDescriptor` with
  `extension_id`, `role`, `name`, `version` and `contract_version`, and
  `factory`, which returns the role's component. The scaffolded factory
  returns `None`; replace it, or routing fails with the `TypeError` above. An
  extension that needs an optional capability declares
  `REQUIRED_CAPABILITIES`, such as `("sim",)`.
- `pyproject.toml` wires the entry point under
  `[project.entry-points."gridalyn.extensions"]` as `<name> = "<module>"`.
- `test_<name>.py` checks that the `contract_version` is supported and the
  factory is callable.

`--role` defaults to `powerflow_backend` and refuses `interaction_protocol` or
an unknown role before writing anything. `examples/extensions/hello_world/` is
an unmodified scaffold with role `provenance_only`.

An unsupported `contract_version` is refused with no fallback.
`tests/test_extension_cli.py` checks the scaffold, and
`tests/test_extensions.py` the generic `ExtensionRegistry`.

## Install And Validate

After installing the package, check both sides of discovery:

- `gridalyn extension list` reports every installed extension without
  importing it.
- `gridalyn extension validate <id>...` loads exactly the named IDs. It exits
  non-zero when an ID is not installed, its module breaks the convention, or
  its `REQUIRED_CAPABILITIES` cannot be met (`MissingCapabilityError`).

A study declares IDs in `spec.inputs.extensions`, as bare IDs in the
`gridalyn.extensions` group or as `{id, group}` mappings.

## Register From Host Code

Every role registry has a host API, `register_<role>_extension`, that
registers with `source="host"`. Each accepts an optional `registry=`, and all
but the semantic capability's refuse an unsupported `contract_version` with
`UnsupportedContractVersionError`.

A host registration lives only in the process that made it, and a workflow
stage is a separate process. `examples/extensions/pilot/run_pilot.py`
registers a backend and calls `run_workflow` in the same process, so the run
manifest names that backend.

## Provenance

- `provenance.extensions` snapshots the generic registry in the runner's
  process, which includes every declared extension. A study that declares
  nothing records `extensions: []`.
- Every role records an extension's identity in one shape: `extension_id`,
  `extension_source`, and `extension_version` and `module_hash` when known. A
  shipped component records none of these keys.
- `provenance.extension_use` lists every stage that resolved an extension's
  component through its role registry, for any role. It records resolution,
  not influence.

`tests/test_extension_identity_in_manifest.py` pins these records.

## Extensible Capabilities

An external package may add capability keys through the
`gridalyn.capabilities` entry-point group, exposing `CAPABILITY_MODULES`.
`require_capabilities` merges them additively. A declaration may not redefine
a core key, declare an empty capability, or name a base dependency.
`tests/test_capability_contract.py` checks the format.

Next: [Development Workflow](development-workflow.md)
