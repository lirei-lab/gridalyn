# Twin

## What problem this layer solves

Every layer above this one needs one answer to "what does the grid look like,
and where did that answer come from." `twin` holds it: a canonical network
model with a declared schema, a stamped identity, and a contract for how
observed state enters it. It does not solve power flow or model building
behaviour.

**The name is aspirational.** Kritzinger's taxonomy separates *digital model*,
*digital shadow* and *digital twin* by how data moves between the physical and
digital sides. By that measure `gridalyn.twin` is a canonical, identified,
schema-declared digital model that ships a one-way measured-state ingest path.
A *deployment* becomes a digital shadow only when its operator feeds it
measured data through that path. Every producer the SDK exercises in CI is
simulated or a fixture. Digital → physical control is a non-goal.

## The vocabulary

- **The base**: the canonical tables (`buildings`, `grid_buses`, `grid_lines`,
  `grid_transformers`, `building_grid_connectivity`) plus a `metadata.json`
  manifest. Each table's schema is declared in
  `gridalyn/twin/network/schema.py` (`BASE_TABLE_SCHEMAS`), not guessed at
  read time. `NetworkModelRepository` reads the base into a `NetworkModel`.
- **`ModelIdentity`**: read from the manifest. `id` (`model_version_id`, a
  content digest), `created` (`created_at`) and `profile` (profile id joined
  to the schema version) carry CGMES `FullModel` header semantics.
  `scenario_time` is always `None`. `artifact_paths` and
  `governance_schema_version` claim no CGMES mapping.
- **`ModelAuthoritySet` / `ModelProfile`**
  (`gridalyn/twin/adapters/authority.py`): the CGMES authority-set and profile
  pattern as fields and rules over parquet. A profile's dependencies are
  derived from `BASE_TABLE_SCHEMAS`'s column references, not hand-declared.
- **Source adapters**: anything satisfying `NetworkSourceAdapter`.
  `load_snapshot()` returns a `NetworkModel`;
  `export(out_dir=..., root=..., operational_state=...)` writes the tables,
  the manifest and an adapter validation report, and returns a
  `NetworkExportResult`. Shipped adapters are registered by explicit ID in
  `default_network_adapter_registry()`; a host adds one with
  `register_network_adapter_extension`. An adapter with no footprint layer,
  such as `pandapower_topology`, exports `buildings` and
  `building_grid_connectivity` empty.
- **`PandapowerGridBuilder`** and `build_power_grid_and_network`
  (`gridalyn/twin/adapters/pandapower_builder.py`): turn footprints into a
  grid graph and a pandapower network, topology only, no solve. A grid config
  may declare a sourced conductor catalog
  (`gridalyn/twin/adapters/conductor_catalogs.py`); see
  [Networks From GeoJSON](../../use/network-from-geojson.md#a-north-american-conductor-catalog-opt-in).
- **`TwinInstance`** (the YAML `kind`; the class is `TwinInstanceContract`): `instances/<name>/twin.yaml`, naming the adapter,
  footprints, grid config, expected row counts and pinned weather file. Parsed
  by `load_twin_instance`; see [Model A Network](../../use/model-a-network.md).
- **`NetworkGeography`**: `resolve_network_geography` reports the CRS
  (`crs_source: declared`, or `EPSG:4326` as `assumed`), the extent, which
  artifacts carry coordinates, and which geometries are derived (a line is the
  segment between its buses; a building is its footprint's centroid).
- **The semantic graph**: `build_semantic_graph` emits node and edge tables,
  each row with a resolved IRI (`semantic_uri`), under
  `north_america_profile()`. Extra vocabulary arrives only through
  capabilities declared by ID (`flexibility`, `agent_interaction`,
  `metering`, in `gridalyn/twin/semantic/registry.py`); an unregistered ID
  raises. See [Semantic Graph](../semantics/semantic-graph.md).
- **`NetworkObservation`**: a reading of network state with a **required**
  `provenance: Literal["simulated", "measured"]` and an `as_of` instant.
  Producers resolve by explicit ID through
  `gridalyn/twin/observation/registry.py`, never by `entry_points`.
  `observe_network` stamps `as_of` only when the caller passes it.
  `read_measured_observations` stamps it from the datum, rejects naive
  timestamps, and reads `voltage_pu` → `bus_voltage_pu` and
  `active_power_mw` → `bus_active_power_mw`, load-positive.
- **`ObservationPublication`**: `resolve_observation_publication` says
  whether an instance carries measured observations in
  `instances/<name>/digital_twin/observations/`
  (`ArtifactLayout(...).observations`). Its `provenance` is `measured` only
  when measurement exports and a declared `entity_join` are both present;
  otherwise it names what is missing.

## What is registered

Every registered network adapter and observation producer, and what each role
requires, is on [Registries And Roles](../registries.md), generated from the
live registries.

The two provenance lanes:

```mermaid
flowchart LR
    subgraph SIM["provenance = simulated"]
        direction TB
        A["a solved network<br/>res_bus · res_line"] --> B["powerflow"]
    end
    subgraph MEA["provenance = measured"]
        direction TB
        C["tidy rows<br/>timestamp · entity_id · quantity · value"] --> D["measured-ingest"]
    end

    B --> O["NetworkObservation<br/>provenance required · as_of"]
    D --> O
    O --> U["assets · simulation · operations"]

    classDef sim fill:#e0f2f1,stroke:#00897b,color:#004d40
    classDef mea fill:#fff3e0,stroke:#ef6c00,color:#e65100,stroke-width:2px
    classDef contract fill:#e8eaf6,stroke:#3f51b5,color:#1a237e
    class A,B sim
    class C,D mea
    class O,U contract
```

Only the measured lane can make a deployment a shadow, and only for what it
measures. The `measured_shadow_feeder` study is one in a narrow sense: active
power only (every voltage and loading is `simulated`), one week replayed rather
than streamed, and homes placed by a seeded draw, its headline a median over
placements. Feeding the lane is
[Feed Measured Data](../../use/feed-measured-data.md).

## The contract

**Solved is simulated.** A voltage or loading solved from measured injections
is `provenance="simulated"`. Only the observation the ingest emits is
`measured`; a report that solves on it names it as input through
`file_reference`. There is no third provenance value.

**Authority partition.** `validate_authority_partition` runs at the top of
every adapter's `load_snapshot()`. It raises unless the declared authority
sets partition the canonical artifacts exactly.

**Loading is not checking.** `NetworkModelRepository.load_model()` returns
what is on disk; an absent parquet file loads as an empty frame.
`validate_integrity()` is the check:

- an **absent** artifact is an error;
- a **present but empty** one is a warning;
- an **intact** one is checked for required columns, declared dtypes, bus
  endpoints of lines, transformers and connectivity, and building and load
  references.

Row counts and a SHA-256 per artifact are written to the manifest at export
(`write_base_metadata`); loading does not recompute them.

**A missing manifest is never a silent success.** The `provenance` policy
decides:

- `"warn"` (default): returns the model with `provenance_status="absent"` and
  emits `MissingProvenanceWarning`;
- `"require"`: raises `FileNotFoundError`;
- `"ignore"`: silent, for the manifest's own writer; the manifest is not
  consulted for operational state either.

**Operational state is declared, never inferred.** It is one of `base`,
`normal`, `current`, `planned` or `study_case`. Under `"warn"` and
`"require"`, a manifest value outside that set raises a `ValueError` naming
the manifest path and the valid set, whatever the caller passed. Precedence:
an explicit `operational_state=` argument, then the manifest's value, then
`base`.

A non-`base` state reaches disk only through
`write_base_metadata(..., operational_state=...)` or an adapter's
`export(..., operational_state=...)`; both reject unknown states.
`NetworkExportResult` reports the state read back through the repository.
A `NetworkModel` built in memory by an adapter carries
`operational_state=None`.

```mermaid
flowchart TB
    START(["NetworkModelRepository.load_model"])
    Q0{"manifest records<br/>operational_state?"}
    V{"a declared state?"}
    Q1{"operational_state=<br/>passed to the repository?"}
    Q2{"manifest value present?"}
    A1["the passed state"]
    A2["the manifest's state"]
    A3["base"]
    BAD["ValueError naming the manifest path<br/>and the valid states"]

    START --> Q0
    Q0 -->|yes| V
    Q0 -->|"no, or provenance='ignore'"| Q1
    V -->|no| BAD
    V -->|yes| Q1
    Q1 -->|yes| A1
    Q1 -->|no| Q2
    Q2 -->|yes| A2
    Q2 -->|no| A3

    classDef ask fill:#e8eaf6,stroke:#3f51b5,color:#1a237e
    classDef ok fill:#e0f2f1,stroke:#00897b,color:#004d40
    classDef fallback fill:#fff3e0,stroke:#ef6c00,color:#e65100
    classDef bad fill:#ffebee,stroke:#c62828,color:#b71c1c
    class Q0,V,Q1,Q2 ask
    class A1,A2 ok
    class A3 fallback
    class BAD bad
```

**No `rdflib`.** CGMES is adopted as fields and rules, never as serialization.
`rdflib` is not a dependency or an extra, and its real imports under
`gridalyn/` are pinned at zero by an AST scan. Serializing the twin to RDF
would add a second representation that nothing reads.

## Using it

The base parquet files are not committed; build them first, as
[Model A Network](../../use/model-a-network.md#rebuild-an-instance) describes.
From the workspace root:

```python
from pathlib import Path

from gridalyn.foundation import ArtifactLayout, WorkspaceRoot
from gridalyn.twin import NetworkModelRepository

layout = ArtifactLayout(WorkspaceRoot(Path.cwd()))
repository = NetworkModelRepository.from_parquet(layout.base)
model = repository.load_model()
report = repository.validate_integrity()
print(model.provenance_status, model.operational_state)
print("valid:", report.valid, "errors:", len(report.errors))
```
```text
declared base
valid: True errors: 0
```

Before the base is built, the same code reports `valid: False`, with one
absent-artifact error per table.

Observing a solved network needs no instance:

```python
import pandapower as pp
import pandapower.networks as pn

from gridalyn.twin import observe_network

net = pn.case33bw()
pp.runpp(net)
observation = observe_network(net)
print(observation.provenance, observation.converged, observation.as_of)
print(round(observation.min_voltage_pu, 4), round(observation.total_line_loss_mw, 4))
```
```text
simulated True None
0.9131 0.2027
```

`as_of` is `None` because the net carries no clock.

Joining measurements to buses through the semantic graph, with the
`metering` capability (usage point → `METERS` → load → `CONNECTED_TO` → bus):

```python
from pathlib import Path

import pandas as pd

from gridalyn.foundation import ArtifactLayout, WorkspaceRoot
from gridalyn.twin import (
    EntityJoin,
    NetworkModelRepository,
    SemanticGraphRepository,
    build_semantic_graph,
    read_measured_observations,
    validate_semantic_graph,
)
from gridalyn.twin.semantic.capabilities.metering import query_metered_buses
from gridalyn.twin.semantic.profile import profile_with_capabilities

layout = ArtifactLayout(WorkspaceRoot(Path.cwd()))
model = NetworkModelRepository.from_parquet(layout.base).load_model()

# One usage point per building load: the deployment's metering declaration.
loads = model.buildings["load_id"].astype(str)
points = pd.DataFrame({"usage_point_id": "up:" + loads, "load_id": loads})
nodes, edges, manifest = build_semantic_graph(
    buses=model.buses,
    lines=model.lines,
    transformers=model.transformers,
    buildings=model.buildings,
    connectivity=model.connectivity,
    metering_points=points,
    capabilities={"metering"},
)
report = validate_semantic_graph(nodes, edges, profile_with_capabilities({"metering"}))
print("graph valid:", report["valid"], manifest["capabilities"])

# The join is read off the graph: usage point -> METERS -> load -> CONNECTED_TO -> bus.
join = EntityJoin.from_mapping(query_metered_buses(SemanticGraphRepository(nodes, edges)))

# Two homes, one instant, in kW converted to MW by the caller.
rows = pd.DataFrame(
    {
        "timestamp": pd.Timestamp("2019-01-17 07:00", tz="America/Montreal"),
        "entity_id": ["up:" + loads.iloc[0], "up:" + loads.iloc[1]],
        "quantity": "active_power_mw",
        "value": [4.2 / 1000, 3.1 / 1000],
    }
)
(observation,) = read_measured_observations(rows, join=join)
print(observation.provenance, observation.as_of, round(observation.total_active_power_mw, 4))
```
```text
graph valid: True ['metering']
measured 2019-01-17 12:00:00+00:00 0.0073
```

Reading an operator's export and attaching it to an instance is
[Feed Measured Data](../../use/feed-measured-data.md).

## Verifying it

```bash
python3 -c "
from gridalyn.twin.network.schema import BASE_TABLE_SCHEMAS
print(sorted(BASE_TABLE_SCHEMAS))"
```
```text
['building_grid_connectivity', 'buildings', 'grid_buses', 'grid_lines', 'grid_transformers']
```

The registry tables on [Registries And Roles](../registries.md) are
generated; this exits non-zero when they drift:

```bash
uv run python tools/generate_registry_reference.py --check
```

The contract is pinned by `tests/test_twin_schema_contract.py`,
`tests/test_network_model_repository.py`, `tests/test_cgmes_semantics.py`
(authority partition, the `rdflib` pin), `tests/test_observation_contract.py`,
`tests/test_measured_ingest.py` and
`tests/test_twin_observation_publication.py`.

## Where this sits

`twin` sits on [Foundation](foundation.md): `ArtifactLayout` for paths,
`build_model_version` for identity, the report contract for the adapter
validation report, and `require_capabilities("geo", ...)` for its one
optional dependency, `osmnx` (`gridalyn/twin/geoprocess/`).
[Assets](assets.md) builds on it, anchoring buildings, EVs and DER to bus and
transformer identities.
