# Registries And Roles

A role is a contract that a component can serve: a power-flow backend, a
surrogate, a semantic capability, and so on. gridalyn ships components for
every role, and an extension adds its own the same way. This page lists every
role, what a component must be to serve it, how it is registered and selected,
and where a run records which one served, then every ID each shared default
registry holds. The six tables between generated-region markers come from the code by
`tools/generate_registry_reference.py`, and a test fails when one is stale; the
rest of the page is written by hand.

The Extend page [Extension Roles](../extend/extension-roles.md) is the recipe
for building and installing one.

## What serves each role

The component is what the role's registry stores. For a role whose registry
builds the component on demand, an extension registers a factory, usually the
class, and the registry calls it with the settings a caller passes. The
descriptor is what the registry records about an entry. A factory carries its
descriptor as a `DESCRIPTOR` attribute, and so does an observation producer,
except a network adapter's factory: it declares an `adapter_id` (or
`source_adapter`) attribute, from which the registry builds its descriptor. A
semantic capability is its own descriptor.

<!-- BEGIN GENERATED: extension-role-contracts by tools/generate_registry_reference.py; do not edit by hand -->

| Role | Component | Descriptor | Contract versions | Shipped entries that draw randomness |
| --- | --- | --- | --- | --- |
| `channel_model` | a factory returning `gridalyn.simulation.ChannelModel` | `gridalyn.simulation.ChannelModelDescriptor` | `1` | `bernoulli_loss`, `burst_outage`, `fixed_outage` |
| `market_engine` | a factory returning `gridalyn.operations.MarketEngine` | `gridalyn.operations.MarketEngineDescriptor` | `1` | none |
| `network_adapter` | a factory returning `gridalyn.twin.NetworkSourceAdapter` | `gridalyn.twin.NetworkAdapterDescriptor` | `1` | none |
| `observation_producer` | `gridalyn.twin.observation.registry.ObservationProducer` | `gridalyn.twin.ObservationProducerDescriptor` | `1` | none |
| `policy` | a factory returning `gridalyn.simulation.policies.Policy` | `gridalyn.simulation.policies.PolicyDescriptor` | `1` | none |
| `powerflow_backend` | a factory returning `gridalyn.simulation.PowerFlowBackend` | `gridalyn.simulation.PowerFlowBackendDescriptor` | `1` | none |
| `semantic_capability` | `gridalyn.twin.semantic.vocabulary.SemanticCapability` | `gridalyn.twin.semantic.vocabulary.SemanticCapability` | none; the declaration is versioned instead | none |
| `surrogate` | a factory returning `gridalyn.simulation.Surrogate` | `gridalyn.simulation.SurrogateDescriptor` | `1` | none |

<!-- END GENERATED: extension-role-contracts -->

A registration whose descriptor declares a contract version outside the
role's supported set is refused with `UnsupportedContractVersionError`, naming
the supported versions. There is no fallback.

## How each role is wired

<!-- BEGIN GENERATED: extension-role-wiring by tools/generate_registry_reference.py; do not edit by hand -->

| Role | Registry | Host registration | Selected in `project.yaml` | Recorded as |
| --- | --- | --- | --- | --- |
| `channel_model` | `gridalyn.simulation.ChannelModelRegistry` | `gridalyn.simulation.register_channel_model_extension` | `spec.simulation.channelModel.id` | `provenance.channel_model` in the run manifest, with its parameters and seed, when a study declares `spec.simulation.channelModel` |
| `market_engine` | `gridalyn.operations.engines.MarketEngineRegistry` | `gridalyn.operations.register_market_engine_extension` | `spec.simulation.marketEngine` | `provenance.market_engine` in the run manifest, when a study declares `spec.simulation.marketEngine` |
| `network_adapter` | `gridalyn.twin.NetworkAdapterRegistry` | `gridalyn.twin.register_network_adapter_extension` | none; a stage names the ID | `adapter_id` in the base's `metadata.json` |
| `observation_producer` | `gridalyn.twin.ObservationProducerRegistry` | `gridalyn.twin.register_observation_producer_extension` | none; a stage names the ID | not by ID; each observation's `NetworkObservation.provenance` states whether its values are `simulated` or `measured` |
| `policy` | `gridalyn.simulation.PolicyRegistry` | `gridalyn.simulation.register_policy_extension` | none; a stage names the ID | a shipped policy is not recorded in the run manifest; one an extension serves is, in `provenance.extension_use` |
| `powerflow_backend` | `gridalyn.simulation.PowerFlowBackendRegistry` | `gridalyn.simulation.register_powerflow_backend_extension` | `spec.simulation.powerflowBackend`, per stage `spec.simulation.powerflowBackendByStage` | `provenance.powerflow_backend` in the run manifest |
| `semantic_capability` | `gridalyn.twin.semantic.registry.SemanticCapabilityRegistry` | `gridalyn.twin.register_semantic_capability_extension` | none; a stage names the ID | `capabilities` in the semantic graph's manifest |
| `surrogate` | `gridalyn.simulation.SurrogateRegistry` | `gridalyn.simulation.register_surrogate_extension` | `spec.simulation.surrogate` | `provenance.surrogate` in the run manifest |

<!-- END GENERATED: extension-role-wiring -->

A study reaches every role in this table the same way: it lists the extension's
ID in `spec.inputs.extensions`. The runner routes it to the role's registry
before any stage runs, and `project_script()` routes it again in each stage
process, so a stage resolves it by ID like a shipped component. Host code
reaches a role through its host registration function instead, and that
registration lives only in the process that makes it.

Whatever the role, a component an extension serves also reaches the run
manifest: each stage that resolves one through its registry (`create`,
`resolve`, `implementation`) adds an entry to `provenance.extension_use`,
naming the stage, the role, the ID it resolved and the extension's identity
(`extension_id`, `extension_source`, and `extension_version` and `module_hash`
when known). An entry records that the stage resolved the component, not that
its results depend on it. A run that resolves only shipped components records
no such key.

## What every role shares

Every registry on this page is a `RoleRegistry`
(`gridalyn/foundation/platform/role_registry.py`), so these rules hold for all
of them:

- **Explicit IDs only.** Nothing is discovered: no plugin scan, no environment
  variable. A component is resolvable only once something registered it, and an
  installed extension that the study does not declare is never loaded.
- **One check order.** Registration checks the contract version, then that a
  `seed` parameter has no default, then the role's own rule, then the source,
  then whether the ID is taken. A failed
  check leaves the registry unchanged.
- **Attributed.** Each registration records its source: `core` for what
  gridalyn ships, `host` for host code, `entry_point` for a declared
  extension. It also records the version the extension declared.
- **One ID, one declaration.** Registering a taken ID is refused unless the
  caller passes `replace=True`. Routing a declared extension twice is a no-op,
  and an ID already held by a different source or version is refused.
- **Located errors.** An unknown ID names every registered ID. A component the
  registry cannot identify is refused with a message that names what to add:
  a `TypeError` when it carries no `DESCRIPTOR`, a `ValueError` for a network
  adapter that declares no ID. Routing a declared extension reports either as a
  `TypeError` naming the extension and its role.

## Every Registered ID

Each role resolved by explicit ID, its import location, its default and where
the run manifest records the choice:

<!-- BEGIN GENERATED: simulation-registries by tools/generate_registry_reference.py; do not edit by hand -->

| Registry | Import from | Default ID | Recorded as |
| --- | --- | --- | --- |
| `PowerFlowBackendRegistry` | `gridalyn.simulation` | `pandapower_native` | `provenance.powerflow_backend` in the run manifest |
| `SurrogateRegistry` | `gridalyn.simulation` | `network_impact_tabular_v1` | `provenance.surrogate` in the run manifest |
| `PolicyRegistry` | `gridalyn.simulation` | none; the caller names one | a shipped policy is not recorded in the run manifest; one an extension serves is, in `provenance.extension_use` |
| `ChannelModelRegistry` | `gridalyn.simulation` | `ideal` | `provenance.channel_model` in the run manifest, with its parameters and seed, when a study declares `spec.simulation.channelModel` |
| `ObservationProducerRegistry` | `gridalyn.twin` | none; the caller names one | not by ID; each observation's `NetworkObservation.provenance` states whether its values are `simulated` or `measured` |

<!-- END GENERATED: simulation-registries -->

Every ID each shared default registry holds, the default in bold:

<!-- BEGIN GENERATED: simulation-registry-ids by tools/generate_registry_reference.py; do not edit by hand -->

| Registry | ID | Implemented by | Needs extra | Description |
| --- | --- | --- | --- | --- |
| `PowerFlowBackendRegistry` | `lightsim2grid` | `gridalyn.simulation.backends.lightsim.LightSim2GridBackend` | `sim` | pandapower runpp via lightsim2grid (C++/Eigen KLU) |
| `PowerFlowBackendRegistry` | **`pandapower_native`** | `gridalyn.simulation.backends.pandapower_native.PandapowerNativeBackend` |  | pandapower Newton-Raphson (native runpp) |
| `SurrogateRegistry` | `network_impact_physics_lookup_v1` | `gridalyn.simulation.analytics.network_impact.physics_model.NetworkImpactPhysicsLookupSurrogate` |  | Physics-fitted tabular lookup (tabular_physics_lookup_v1); error bound `unmeasured` |
| `SurrogateRegistry` | **`network_impact_tabular_v1`** | `gridalyn.simulation.analytics.network_impact.surrogate.NetworkImpactTabularSurrogate` |  | Deterministic topology surrogate (tabular_deterministic_v1); error bound `unmeasured` |
| `PolicyRegistry` | `sensitivity_dispatch` | `gridalyn.simulation.policies.registry.SensitivityDispatchPolicy` |  | Local voltage-sensitivity dispatch (finite-difference, single bus) |
| `PolicyRegistry` | `tabular_rl` | `gridalyn.simulation.control.tabular_voltage.TabularRLPolicy` |  | Tabular Q-learning voltage-control policy (greedy lookup) |
| `ChannelModelRegistry` | `bernoulli_loss` | `gridalyn.simulation.channels.models.BernoulliLossChannel` |  | independent per-message loss |
| `ChannelModelRegistry` | `burst_outage` | `gridalyn.simulation.channels.models.BurstOutageChannel` |  | burst outage: endpoints down for exponential periods |
| `ChannelModelRegistry` | `fixed_latency` | `gridalyn.simulation.channels.models.FixedLatencyChannel` |  | fixed latency, no loss |
| `ChannelModelRegistry` | `fixed_outage` | `gridalyn.simulation.channels.models.FixedOutageChannel` |  | fixed outage: exact seeded subset of silent endpoints |
| `ChannelModelRegistry` | **`ideal`** | `gridalyn.simulation.channels.models.IdealChannel` |  | ideal channel: zero latency, no loss |
| `ObservationProducerRegistry` | `measured-ingest` | `gridalyn.twin.observation.ingest.read_measured_observations` |  | Reads tidy (timestamp, entity_id, quantity, value) measurement rows against a declared entity-to-bus join; one observation per instant, as_of stamped from the datum. |
| `ObservationProducerRegistry` | `powerflow` | `gridalyn.twin.observation.contract.observe_network` |  | Reads observed state off a solved network's result tables (res_bus / res_line); one observation per solved operating point. |

<!-- END GENERATED: simulation-registry-ids -->

Network source adapters, the default in bold (the adapter a base is exported
with when its twin instance names none):

<!-- BEGIN GENERATED: twin-network-adapters by tools/generate_registry_reference.py; do not edit by hand -->

| Adapter ID | Source standard | Source format | Declared CRS | Implemented by |
| --- | --- | --- | --- | --- |
| `cim_parquet` | `cim` | `cim-parquet` | none | `gridalyn.twin.adapters.cim.CimParquetAdapter` |
| `pandapower_topology` | `pandapower` | `pandapower-net` | none | `gridalyn.twin.adapters.network.PandapowerTopologyAdapter` |
| **`synthetic_pandapower`** | `pandapower` | `pandapower-cache` | `EPSG:4326` | `gridalyn.twin.adapters.network.SyntheticPandapowerAdapter` |

<!-- END GENERATED: twin-network-adapters -->

Observation producers:

<!-- BEGIN GENERATED: twin-observation-producers by tools/generate_registry_reference.py; do not edit by hand -->

| Producer ID | Provenance | Implemented by | Reads |
| --- | --- | --- | --- |
| `measured-ingest` | `measured` | `gridalyn.twin.observation.ingest.read_measured_observations` | Reads tidy (timestamp, entity_id, quantity, value) measurement rows against a declared entity-to-bus join; one observation per instant, as_of stamped from the datum. |
| `powerflow` | `simulated` | `gridalyn.twin.observation.contract.observe_network` | Reads observed state off a solved network's result tables (res_bus / res_line); one observation per solved operating point. |

<!-- END GENERATED: twin-observation-producers -->

## Determinism

Every role carries one obligation, stated on its contract: the same inputs and
the same settings must give an identical result. That is what lets a study's
results be re-run and matched against its baselines, and it holds for an
external component as it does for a shipped one.

A component that draws randomness does so only from a `seed` parameter named on
its factory (or, for an observation producer, on the callable).
`RoleRegistry.draws_randomness(id)` reads that name from the signature, so the
parameter must be spelled out: a seed behind `**kwargs` or a wrapper cannot be
seen, and the platform cannot supply or record it. The parameter may have no
default, and registration refuses one that has. A default would let a call
site that bypasses the study's seed draw with a value the manifest does not
record.

The seed always comes from a named stream in `spec.simulation.seeds`, which the
manifest records under `provenance.seeds`. How the component gets it depends on
how it is selected:

| Selected by | Where the stream is named | Recorded in |
| --- | --- | --- |
| `spec.simulation.powerflowBackend`, `powerflowBackendByStage`, `surrogate` or `marketEngine` | `spec.simulation.seedStreams.<role>`; `script.powerflow_backend()`, `script.surrogate()` and `script.market_engine()` pass the seed | `seed_stream` and `seed` in the role's provenance record |
| `spec.simulation.channelModel` | `spec.simulation.channelModel.seedStream`; `script.channel_model()` passes the seed | `seed_stream` and `parameters.seed` in `provenance.channel_model` |
| A stage, by ID | The stage reads `script.simulation_seed(stream)` and passes it | `provenance.seeds` only |

For the first two rows the rule is checked before any stage runs: a selected
component that draws randomness with no stream is refused, and so is a stream
given to components that draw none. A stage cannot pass `seed=` to those
accessors at run time. A call site that resolves a backend or surrogate by ID
without going through them passes no seed: the SDK functions that take a
`backend_id`, and a study's own helper that calls
`resolve_powerflow_backend` directly. A component that draws randomness fails
there with its factory's `TypeError`, because its seed has no default.

Registration cannot observe whether a component honours this. It reads the
signature, not the behaviour.

## Where roles differ

The differences in public methods (`create`, `resolve`, `get`) are declared in
`tests/test_registry_parity.py`, which fails if a registry gains a public
method that the others lack and that is not declared there. The other
differences are registration rules of one registry.

| Role | Difference | Why |
| --- | --- | --- |
| `surrogate` | A descriptor without an error bound is refused (`UnboundedSurrogateError`). | A decision taken on a surrogate's estimate has to be traceable to a known accuracy. |
| `surrogate` | `create` returns a wrapper that records, once, that the surrogate answered. | Provenance records a prediction, not a construction. |
| `observation_producer` | `resolve(id)` returns the registered callable itself, with no `create`. | A producer is a function, not something to instantiate. |
| `semantic_capability` | The capability is its own descriptor, it has no contract version, and gridalyn's own capabilities record a version too. | A capability's version is part of what a graph means. |
| `semantic_capability` | `resolve(ids)` takes a set of IDs and names every unknown one at once. | A graph build declares several capabilities together. |
| `semantic_capability` | An ID must match `^[a-z][a-z0-9_-]*$`; any other is refused with a located `ValueError`. | `gridalyn/twin/semantic/registry.py` records no reason. |

## Roles an extension cannot serve

- **`interaction_protocol`** is closed by design. A declaration that claims it
  is refused with a `ValueError`. The protocol set in
  `gridalyn/operations/interaction/conversations.py` decides which message may
  follow which, and a conversation's legality must not depend on what happens
  to be installed.
- **`provenance_only`** is served by no role registry. An extension that
  declares it is loaded into the generic extension registry and recorded in
  `provenance.extensions`, and nothing resolves it.

Any other role name is refused when the extension is registered, with a
`ValueError` naming every known role, so a misspelt role fails instead of
silently doing nothing. The known set is `EXTENSION_ROLES` in
`gridalyn/foundation/platform/extensions.py`: the roles in the tables above,
plus `interaction_protocol` and `provenance_only`.

## Components that are not roles

A role exists when there is something to plug in and a run must record which
one it used. These are not roles yet:

- **A time-series driver.** Each study writes the loop that advances its
  simulation in its own scripts, and the loops share no contract. It becomes a
  role when two studies need the same loop.
- **A load generator.** `spec.inputs.loadGeneration.generator` picks one the
  SDK ships, and `provenance.macro_model` records which ran. It becomes a role
  when an external generator is worth plugging in, recording the same fact.
- **An agent.** Building, EV and aggregator behaviour is SDK classes a study
  parameterises, such as a `ThermalArchetype`. It becomes a role when a study
  needs behaviour those parameters cannot express.

## Stability

The role names, the component and descriptor types, the host registration
functions and the `project.yaml` keys on this page are public contracts. Each
role that declares a contract version keeps its own supported set next to its
contract, such as `SUPPORTED_BACKEND_CONTRACT_VERSIONS` in
`gridalyn/simulation/backends/contract.py`, so one role's contract can move to a
new version without breaking every other role's extensions; the table above
lists each role's set. `SUPPORTED_CONTRACT_VERSIONS` in
`gridalyn/foundation/platform/extensions.py` versions the generic extension
engine itself, the `ExtensionDescriptor` an extension package declares.
