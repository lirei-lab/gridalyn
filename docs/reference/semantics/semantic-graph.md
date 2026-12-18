# Semantic Graph

The semantic graph is an index over the twin's Parquet tables, not a
replacement for them. It adds stable IDs, ontology types, relationship axioms
and a validation report. The graph is Parquet plus pandas: CGMES is adopted as
fields and rules (`gridalyn/twin/adapters/authority.py`), never as
serialization; [Twin](../layers/twin.md) says why no RDF library is a dependency.

## Profile And Capabilities

The profile the build writes is:

```text
instances/default/digital_twin/semantic/profile_north_america.json
```

A core that is always emitted carries the generic grid model. Everything else
is a capability a project declares: `build_semantic_graph(capabilities=...)`,
`gridalyn semantic build --semantic-capabilities` or
`gridalyn twin build --capabilities`.

Capabilities are registered by explicit ID in
`gridalyn/twin/semantic/registry.py`, each declaring namespaces, types,
relationships, scenario count rules and claimed standards. An unknown ID raises
`UnknownSemanticCapabilityError`, naming the registered set. Extensions
register with `register_semantic_capability_extension`
([Extension Roles](../../extend/extension-roles.md#rules-for-a-semantic-capability)).
The manifest records them.

`primary_standards` in the profile lists the claimed standards by concern:

| Declared by | Concern | Standards |
| --- | --- | --- |
| core | `grid_topology` | IEC CIM, IEC 61970, IEC 61968, CIM100 |
| core | `buildings` | ASHRAE 223, Brick Schema |
| core | `metering` | Green Button, NAESB ESPI |
| `flexibility` | `building_flexibility` | EFOnt |
| `flexibility` | `ev_charging` | Brick Schema |
| `flexibility` | `flexibility_market` | gridalyn flexint |
| `agent_interaction` | `agent_interaction` | gridalyn flexint, FIPA ACL |
| `agent_interaction` | `demand_response` | OpenADR 3.1.0 |
| `agent_interaction` | `role_model` | USEF 2021 |
| `metering` | `usage_points` | IEC 61968-9 |

A claimed standard is not an emitted type. The core emits `cim:`, `brick:` and
`dt:` types only; `s223:` and `gb:` are bound but empty. SAREF is not in the
profile. Composition refuses a prefix bound to two IRIs, a relationship with two
predicates, and a type no active declaration lists. Identifiers are verified in
[Standards Alignment](standards-alignment.md).

### Flexibility

Reads `instances/default/digital_twin/flexibility/provider_registry.parquet` and
emits:

- Brick's `Electric_Vehicle_Charging_Station` for EV chargers;
- `flexint:` curtailment contracts (`contract_mode` `soft` or `hard`) and
  market entities: aggregators, portfolios, providers, offers, and constraint
  zones that each resolve to a CIM `PowerTransformer`, `ACLineSegment` or
  `ConnectivityNode`;
- an EFOnt crosswalk per soft contract: `ThermallyActivatedBuildingSystem`,
  `FlexibleOperation`, `EnergyFlexibility`, `EnergyFlexibilityKPI`.

### Agent Interaction

Reads the message log (`--interaction-log`) and emits agents, parties, roles,
one summary node per conversation (never a protocol state), and
`flexint:DemandResponseProgram` / `flexint:DemandResponseEvent`, aligned with
OpenADR 3.1.0 (no `openadr:` IRI). A conversation keeps the `constraint_id` its
request named. The restated log columns are pinned by
`tests/test_agent_interaction_capability.py`.

### Metering

Reads a metering-point table (`--metering-points`): `usage_point_id`, the
`load_id` it meters, and optionally `quantity`, `resolution_minutes`,
`source_dataset`. Each row emits one `cim:UsagePoint` with exactly one `METERS`
edge to the load's `cim:EnergyConsumer`; the bus follows from `CONNECTED_TO`.
No `EndDevice` is emitted. A repeated point, an unknown load or a taken
identifier is refused at build. With no table, nothing is emitted.

### Deprecated Terms

`resolve_deprecated_term` (`gridalyn/twin/semantic/profile.py`) maps retired
terms (`cls:`, `dt:` on `gridalyn.local`, `ieee2030_5:EVSE`, CIM18 `cim:`) to
their replacements; querying a retired type warns. `resolve_ingest_iri` accepts
CIM18 spellings only for the four core classes.

## Generated Artifacts

```text
instances/default/digital_twin/semantic/nodes.parquet
instances/default/digital_twin/semantic/edges.parquet
instances/default/digital_twin/semantic/graph_manifest.json
instances/default/digital_twin/semantic/validation_report.json
```

Stable IDs:

```text
building:123
bus:45
scenario:S4
contract:S4:building:123:soft_cls
energy_flexibility:S4:building:123:soft_cls
aggregator:S4:soft_cls
portfolio:S4:soft_cls
provider:S4:building:123:soft_cls
offer:S4:building:123:soft_cls
constraint-zone:S4:transformer:64
```

An id is `<kind>:<id>`, and the validator refuses a kind that is a bound prefix
(the EFOnt-typed kinds are `flexibility_resource:`, `flexible_operation:`,
`energy_flexibility:`, `flexibility_kpi:`).

## Node And Edge Schema

An edge is a row naming two nodes, so the graph is rebuilt, never mutated.

```mermaid
erDiagram
    NODE ||--o{ EDGE : "referenced as source_id"
    NODE ||--o{ EDGE : "referenced as target_id"

    NODE {
        string node_id PK
        string labels "semicolon-joined"
        string semantic_type
        string semantic_uri
        string source_standard
        string source_table "lineage"
        string source_id "lineage"
        string name "nullable"
        string scenario_id "nullable"
        string properties "JSON"
    }

    EDGE {
        string edge_id PK
        string source_id FK
        string target_id FK
        string relationship_type
        string semantic_uri
        string source_standard
        string source_table "lineage"
        string scenario_id "nullable"
        string properties "JSON"
    }
```

`labels` is `;`-joined; `properties` is a JSON string. On an edge, `source_id`
is the start node, so the source row's id sits in `properties` unless the edge
has properties of its own (the `terminal` of `CONNECTS` or `FEEDS`).

## Main Relationships

Each relationship has one predicate, a domain, a range and an optional
per-source cardinality, declared in `gridalyn/twin/semantic/profile.py` and
`gridalyn/twin/semantic/capabilities/`. `tests/test_semantic_axioms.py` checks
this table against them. These are constraints, not inferences: no reasoner
runs, and an endpoint outside the domain or range is a validation error.

| Relationship | Predicate | Domain → range | Per source | Declared by |
| --- | --- | --- | --- | --- |
| `CONNECTED_TO` | `dt:connectedTo` | `EnergyConsumer` → `ConnectivityNode` | exactly 1 | core |
| `CONNECTS` | `dt:connects` | `ACLineSegment` → `ConnectivityNode` | exactly 2 | core |
| `FEEDS` | `dt:feeds` | `PowerTransformer` → `ConnectivityNode` | exactly 2 | core |
| `HAS_LOAD` | `dt:hasLoad` | `Building` → `EnergyConsumer` | exactly 1 | core |
| `INCLUDES_ASSET` | `dt:includesAsset` | `Scenario` → `Building` (core); `Electric_Vehicle_Charging_Station` / `CurtailmentContract` / `FlexibilityAggregator` / `FlexibilityProvider` (flexibility) | — | core, flexibility |
| `OBSERVES` | `dt:observes` | `TimeSeriesDataset` → `Scenario` | — | core |
| `PRODUCED` | `dt:produced` | `SimulationRun` → `TimeSeriesDataset` | — | core |
| `AGGREGATES` | `flexint:aggregates` | `FlexibilityAggregator` → `FlexibilityProvider` | — | flexibility |
| `ALLOWS` | `efont:allows` | `ThermallyActivatedBuildingSystem` → `FlexibleOperation` | — | flexibility |
| `CONSTRAINT_ZONE_FOR` | `flexint:constraintZoneFor` | `ConstraintZone` → `PowerTransformer` / `ACLineSegment` / `ConnectivityNode` | — | flexibility |
| `DESCRIBES_FLEXIBILITY` | `flexint:describesFlexibility` | `CurtailmentContract` → `EnergyFlexibility` | — | flexibility |
| `ENABLES` | `efont:enables` | `FlexibleOperation` → `EnergyFlexibility` | — | flexibility |
| `ENABLES_CONTRACT` | `flexint:enablesContract` | `Electric_Vehicle_Charging_Station` → `CurtailmentContract` | — | flexibility |
| `HAS_EVSE` | `dt:hasEVSE` | `Building` → `Electric_Vehicle_Charging_Station` | — | flexibility |
| `HAS_FLEXIBILITY_RESOURCE` | `dt:hasFlexibilityResource` | `Building` / `FlexibilityProvider` → `ThermallyActivatedBuildingSystem` / `ScenarioDevice` | — | flexibility |
| `IMPLEMENTS_CONTRACT` | `flexint:implementsContract` | `FlexibilityProvider` → `CurtailmentContract` | exactly 1 | flexibility |
| `INCLUDES_PROVIDER` | `flexint:includesProvider` | `FlexibilityPortfolio` → `FlexibilityProvider` | — | flexibility |
| `LOCATED_IN_CONSTRAINT_ZONE` | `flexint:locatedInConstraintZone` | `FlexibilityProvider` → `ConstraintZone` | — | flexibility |
| `MANAGES_PORTFOLIO` | `flexint:managesPortfolio` | `FlexibilityAggregator` → `FlexibilityPortfolio` | exactly 1 | flexibility |
| `OFFERS` | `flexint:offers` | `FlexibilityProvider` → `FlexibilityOffer` | exactly 1 | flexibility |
| `PARTICIPATES_IN` | `flexint:participatesIn` | `Building` → `CurtailmentContract` | — | flexibility |
| `QUANTIFIES` | `efont:Quantifies` | `EnergyFlexibilityKPI` → `EnergyFlexibility` | — | flexibility |
| `TARGETS_CONSTRAINT` | `flexint:targetsConstraint` | `FlexibilityOffer` → `ConstraintZone` | — | flexibility |
| `ACTS_FOR` | `flexint:actsFor` | `Agent` → `Party` | exactly 1 | agent_interaction |
| `FOLLOWS_EVENT` | `flexint:followsEvent` | `Conversation` → `DemandResponseEvent` | — | agent_interaction |
| `PARTICIPATES_IN_CONVERSATION` | `flexint:participatesInConversation` | `Agent` → `Conversation` | — | agent_interaction |
| `PLAYS_ROLE` | `flexint:playsRole` | `Agent` → `Role` | — | agent_interaction |
| `SCHEDULES_EVENT` | `flexint:schedulesEvent` | `DemandResponseProgram` → `DemandResponseEvent` | — | agent_interaction |
| `METERS` | `cim:UsagePoint.Equipments` | `UsagePoint` → `EnergyConsumer` | exactly 1 | metering |

`CONNECTS`, `CONNECTED_TO` and `FEEDS` collapse CIM's `Terminal`. Terms:
[Digital-Twin Vocabulary](../ontology/digital-twin.md),
[Flexint Vocabulary](../ontology/flexint.md).

## Build And Validate

Run `gridalyn twin build` first (it needs the `sim` and `ops` extras; [Model A Network](../../use/model-a-network.md#plan-the-full-build)). Building rewrites `instances/default`;
`git checkout -- instances/` restores it.

```bash
uv run gridalyn semantic build --semantic-capabilities flexibility
```

```bash
uv run gridalyn semantic validate
```

Flags: [CLI reference](../cli.md#gridalyn-semantic-build). Omitting
`--semantic-capabilities` builds `flexibility`; an empty value builds the core.

The validator uses the capabilities `graph_manifest.json` records (none:
`flexibility`, with a warning) and checks:

- file size, SHA-256 and row count against `artifact_digests` (absent: a warning);
- edge endpoints exist; IDs are unique;
- types and relationships are declared in bound namespaces;
- predicates, domain, range and cardinality;
- scenario counts against the registry; a count with no rule is reported;
- power, voltage and current carry a unit.

Tests: `tests/test_semantic_graph.py`, `tests/test_semantic_axioms.py`.

## Query Repository

`SemanticGraphRepository` (`gridalyn/twin/semantic/repository.py`) is the
public read API; the pipeline itself does not call it. It reads a graph built as
[Build And Validate](#build-and-validate) describes.

```python
from gridalyn.twin import SemanticGraphRepository

repo = SemanticGraphRepository.from_parquet("instances/default/digital_twin/semantic")
node = repo.get_node("aggregator:S0:soft_cls")
print(node["semantic_type"], node["scenario_id"])
assets = repo.assets_in_scenario("S0", semantic_type="flexint:FlexibilityAggregator")
print(len(assets), "aggregators in scenario S0")
```
```text
flexint:FlexibilityAggregator S0
1 aggregators in scenario S0
```

Methods: `get_node`, `neighbors`, `get_asset_context`, `assets_in_scenario`,
`timeseries_for_asset`, `resolve_path`. `resolve_path` raises unless every hop
reaches exactly one node.

`gridalyn.twin.semantic.capabilities.metering` adds `query_metered_buses`
(`usage_point_id → bus_id`, the mapping `EntityJoin.from_mapping` takes) and
`query_metered_transformers` (`usage_point_id → transformer_id`, refusing
islanded buses and ties), tested in `tests/test_metering_queries.py`.

## Export To A Graph Database

`FederatedGraphAdapter.to_falkor_batches`
(`gridalyn/twin/db/federated_graph_adapter.py`) emits Cypher `UNWIND … MERGE`
batches without a database runtime; loading them is outside gridalyn. It reads
a graph built as [Build And Validate](#build-and-validate) describes.

```python
from gridalyn.twin.db.federated_graph_adapter import FederatedGraphAdapter

adapter = FederatedGraphAdapter.from_parquet("instances/default/digital_twin/semantic")
batches = adapter.to_falkor_batches(batch_size=500)
print(batches["nodes"][0]["cypher"])
print(batches["edges"][0]["cypher"])
```
```text
UNWIND $props AS p
MERGE (n:SemanticAsset:ACLineSegment:GridAsset {node_id: p.node_id})
SET n += p
UNWIND $props AS e
MATCH (source:SemanticAsset {node_id: e.source_id})
MATCH (target:SemanticAsset {node_id: e.target_id})
MERGE (source)-[r:SEMANTIC_RELATION {edge_id: e.edge_id}]->(target)
SET r += e
```

Nodes carry `SemanticAsset`, the `semantic_type` local name and each `labels`
entry. Edges are `SEMANTIC_RELATION`, with `relationship_type` as a property.
`properties` stays one JSON string. A node without `semantic_type` is refused.

```cypher
MATCH (o:FlexibilityOffer)-[r:SEMANTIC_RELATION]->(z:ConstraintZone)
WHERE r.relationship_type = 'TARGETS_CONSTRAINT'
RETURN z.node_id, count(o) AS offers
ORDER BY offers DESC
```
