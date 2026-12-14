# Operations

## What problem this layer solves

`operations` decides which flexibility providers relieve a network constraint,
at what price, and how the result is dispatched, settled, scored and checked.
[Run A Study](../../use/run-a-study.md) covers running one;
[Shipped Engines](#shipped-engines) names the study that clears with each.

## Where to import from

- `gridalyn.operations`: the facade. Engine contract and registry, clearing, allocation, records, constraints, settlement, KPIs, verification, DER voltage dispatch, the prosumer market, common interaction names.
- `gridalyn.operations.engines`: the engine role and `LocationalClearingEngine`, `ProsumerRealtimeEngine`.
- `gridalyn.operations.interaction`: agent interaction. `Conversation`, `ROLE_ALIGNMENT`, `PROTOCOLS` and the payload builders live only here.
- `gridalyn.operations.vocabulary`: vocabularies and guards, not re-exported.
- `gridalyn.operations.runs`: `OperationRun` and its builders.

## The market contract

### Market engines

A `MarketEngine` has a `descriptor` and `clear(**inputs) -> MarketOutcome`.
Same inputs, same outcome; randomness comes only from a factory `seed`.
`MarketEngineDescriptor.check_inputs` names missing inputs before anything runs.

`MarketEngineDescriptor`: `market_engine_id`, `name`, `mechanism`,
`contract_version`, `provider_types` (type → dispatch action),
`clearing_methods`, `operation_type` (or `None`: not recorded as a run),
`inputs`, `settles`.

`MarketOutcome`, in kW: `context` (a `FlexibilityOperationContext`), `events`
(relief required, selected, shortfall), `dispatch` (`DispatchInstruction`
rows), `settlement` (`SettlementRecord` rows, or `None`), `report` (JSON-native)
and `frames` (extra tables nothing downstream may require). Missing contract
columns or a wrong context type raise a `ValueError` naming the field.

### Records

Frozen dataclasses in `gridalyn/operations/domain.py`, each with a DataFrame
builder: `FlexibilityOffer` (`build_provider_offers`), `AggregatorPortfolio`
(`build_aggregator_portfolios`), `DispatchInstruction`
(`build_dispatch_instructions`), `SettlementRecord`
(`build_settlement_records`).

`FlexibilityOperationContext` (`gridalyn/operations/contracts.py`) scopes one
round: operation ID, scenario, clearing method, time step, market role,
semantic profile. `build_operation_context` builds it from locational tables.

`gridalyn/operations/constraints.py` holds `NetworkConstraint`
(`build_network_constraint_set`, `summarize_network_constraints`) and the
`NetworkConstraintModel` protocol (`p_limit_kw`, `thermal_model`,
`probabilistic_constraint_check(p_mean_kw, p_std_kw, *, ambient_c, epsilon)`).
`resolve_constraint_element(constraint_id, model)` resolves a `transformer:`,
`line:` or `bus:` ID in a twin `NetworkModel` to a `ConstraintElement` with
its CIM class and `model_version_id`, or raises a located `ValueError`.

### Vocabularies

Each is a `Literal` with a `parse_*` guard in
`gridalyn/operations/vocabulary.py`, called on record construction; an unknown
value raises a `ValueError` naming field, value and accepted set. Open fields
use `parse_declared_*`: shipped terms plus those a registered engine declares.

| Type | Shipped values | Open to registered engines | Carried by |
| --- | --- | --- | --- |
| `ProviderType` | `soft_cls_building`, `hard_cls_ev` | on `DispatchInstruction` and `FlexibilityOffer` | `FlexibilityOffer`, `DispatchInstruction`, the providers frame |
| `DispatchAction` | `soft_cls_limit`, `hard_cls_interrupt` | yes | `DispatchInstruction` |
| `ClearingMethod` | `surrogate`, `topology` | on the context and the run | `build_locational_clearing`, `FlexibilityOperationContext`, `OperationRun` |
| `MarketRole` | `dso_flexibility_clearing` | no; the platform gives it meaning | `FlexibilityOperationContext` |
| `OperationType` | `flexibility_clearing` | yes | `OperationRun` |
| `OperationStatus` | `completed` | no | `OperationRun.status` |

`DISPATCH_ACTION_BY_PROVIDER_TYPE` gives each provider type one action.
Registration refuses a conflicting action or a non-lowercase clearing method.
Locational clearing and portfolios accept only shipped provider types.

### What reads an outcome

Any engine's `MarketOutcome` feeds `build_operational_kpi_report(outcome,
constraints=)` (`gridalyn/operations/settlement.py`; an unproduced KPI is
`None`, not zero), `build_market_operation_run(outcome, descriptor=, ...)`
(`gridalyn/operations/runs.py`; no operation type, no run) and
[`build_flex_trading_messages`](#a-cleared-round-can-be-written-as-messages).
`build_operation_run`, `validate_operation_run` and `write_operation_run`
build, check and write an `OperationRun`.

## Registering and selecting an engine

Engines resolve by explicit ID; there is no discovery and no default. A study
sets `spec.simulation.marketEngine` and resolves it with
`script.market_engine()`; the seed comes from the study. External packages use
`register_market_engine_extension(factory, descriptor=)`.
`resolve_market_engine(market_engine_id)` works outside a study. The run
manifest records it under `provenance.market_engine`. See
[Registries And Roles](../registries.md) and
[Extension Roles](../../extend/extension-roles.md).

## Shipped engines

| Engine ID | Mechanism | Provider type → action | Clearing method | Operation type | Study that clears with it |
| --- | --- | --- | --- | --- | --- |
| `locational_clearing` | `merit_order` | `soft_cls_building` → `soft_cls_limit`, `hard_cls_ev` → `hard_cls_interrupt` | `surrogate`, `topology` | `flexibility_clearing` | none yet; `ev_hosting_flex` calls the selection core directly |
| `prosumer_realtime` | `uniform_price` | `prosumer_battery` → `battery_discharge` | `rolling_horizon_uniform_price_auction` | `prosumer_realtime_market` | `prosumer_battery_market` |

### Locational clearing

`LocationalClearingEngine` reads `requirements`, `providers`, `impact`,
`scenario_id`, `dt_h`. A study may instead call the selection core directly
under `clearingEngine: selection`. `gridalyn/operations/clearing/` holds
`selection.py` and `allocation.py`.

`build_locational_clearing(*, requirements, providers, impact, scenario_id,
dt_h, clearing_method="surrogate", max_selected_providers_per_event=1000,
provider_availability=None)` returns `(events, selections, report)`. Required
columns:

- `requirements`: `timestep`, `constraint_id`, `required_kw`.
- `providers`: `provider_id`, `scenario_id`, `provider_type`, `available_capacity_kw`, `base_cost_per_kw_h`, `selection_priority`.
- `impact`, surrogate: `provider_id`, `scenario_id`, `constraint_id`, `predicted_deliverability_factor`, `predicted_relief_kw`, `selection_score`.
- `impact`, topology: `provider_id`, `scenario_id`, `constraint_id`, `sensitivity_kw_per_kw`, `available_relief_kw`.

Ranking is deterministic: soft before hard, cost per kW of relief, then
`selection_priority`, rank score, `provider_id`. Uncovered need is
`shortfall_kw`. Without `provider_availability` every provider offers its full
`available_capacity_kw` at every step. A curtailable load sheds only what it
draws, so pass that frame (`provider_id`, `timestep`, `available_kw`) whenever
the draw varies: a provider then delivers at most its `available_kw`, and one
with no row at a step is unavailable (an EV not charging has nothing to
curtail).

```python
import pandas as pd

from gridalyn.operations import build_locational_clearing

requirements = pd.DataFrame(
    {"timestep": [0], "constraint_id": ["tx_1"], "required_kw": [30.0]}
)
providers = pd.DataFrame(
    {
        "provider_id": ["bldg_a", "ev_b"],
        "scenario_id": ["s1", "s1"],
        "provider_type": ["soft_cls_building", "hard_cls_ev"],
        "available_capacity_kw": [20.0, 50.0],
        "base_cost_per_kw_h": [3.0, 10.0],
        "selection_priority": [0, 0],
    }
)
impact = pd.DataFrame(
    {
        "provider_id": ["bldg_a", "ev_b"],
        "scenario_id": ["s1", "s1"],
        "constraint_id": ["tx_1", "tx_1"],
        "predicted_deliverability_factor": [1.0, 1.0],
        "predicted_relief_kw": [20.0, 50.0],
        "selection_score": [1.0, 1.0],
    }
)
events, selections, report = build_locational_clearing(
    requirements=requirements,
    providers=providers,
    impact=impact,
    scenario_id="s1",
    dt_h=0.25,
)
print(selections[["provider_id", "provider_type", "selected_kw"]].to_string(index=False))
print(events[["required_kw", "selected_relief_kw", "shortfall_kw"]].to_string(index=False))
```
```text
provider_id     provider_type  selected_kw
     bldg_a soft_cls_building         20.0
       ev_b       hard_cls_ev         10.0
 required_kw  selected_relief_kw  shortfall_kw
        30.0                30.0           0.0
```

`run_flexibility_clearing_operation` takes the core's arguments except
`provider_availability`, adds `model_version_id` and
`study_run_id` and returns the fuller report;
`build_operational_kpi_report` of the engine's outcome gives the same KPIs. Around it: `build_constraint_requirements`,
`build_provider_registry`, `build_network_sensitivity`,
`select_providers_for_constraint`, `write_locational_clearing_outputs`,
`allocate_reduction`, `allocate_addition_by_headroom`, `apply_spatial_cls`
(`SpatialClsResult`). `materialize_flexibility_operation_artifacts` writes
records, `reports/operational_kpi_report.json` (a platform report, see
[Report And Run-Manifest Schema](../report-schema.md)) and
`operation_run.json` without re-clearing. Checks: the clearing scorecard,
`build_locational_clearing_verification_report` (physical replay),
`build_shadow_report`, `validate_cls_output_consistency`.

### Prosumer real-time market

`ProsumerRealtimeEngine` reads `prosumers`, `build_feeder`, `config`,
`scenario_id` and runs `run_prosumer_realtime_market`
(`gridalyn/operations/prosumer_realtime.py`) unchanged: per interval
`build_interval_forecast`, `clear_prosumer_interval`, `run_prosumer_powerflow`.
The engine converts to kW and USD: each over-limit interval is one event on
`feeder_head_import_limit`, each cleared battery one instruction settled at the
uniform price. A prosumer without `aggregator_id` gets the scenario's
unassigned aggregator. Native tables stay in `frames`: `clearing`,
`battery_dispatch`, `forecast`, `offers`, `powerflow`.

## Operations that are not market engines

`run_der_voltage_dispatch(build_feeder, der_assets, config)`
(`gridalyn/operations/der_voltage.py`) is a voltage-constrained PV and battery
dispatch verified by AC power flow. No `MarketOutcome`. It needs `cvxpy` (the
`ops` extra) and raises `MissingCapabilityError` without it.
`DERVoltageDispatchConfig` holds the voltage band and weights;
`DERVoltageDispatchResult` holds the tables and both network observations.

## Agent interaction

`gridalyn.operations.interaction` models agent messages. Its protocol set is
closed: a declaration claiming the `interaction_protocol` role is refused, so
a conversation's legality never depends on what is installed.

`ROLE_ALIGNMENT` (USEF 2021 / OpenADR 3.1.0): `distribution_operator` DSO / —;
`aggregator` AGR / VEN; `program_administrator` — / BL; `active_customer`
Active Customer / VEN.

A `Message` carries a FIPA act and canonical-JSON payload; its id is the
content SHA-256, so an edited log row is refused. A `ProtocolSpec` is a state
machine; both `PROTOCOLS` start in `idle`.

`flex_trading` (UFTP 3.1.0 names, gridalyn payloads), act and transition:

- `FlexRequest` `cfp` DSO → AGR: `idle` → `requested`.
- `FlexOffer` `propose` AGR → DSO: `requested`/`offered` → `offered`.
- `FlexOfferRevocation` `cancel` AGR → DSO: `offered` → `revoked`.
- `FlexOrder` `accept-proposal` DSO → AGR: `offered` → `ordered`.
- `FlexOrderResponse` `agree` AGR → DSO: `ordered` → `acknowledged`.
- `FlexSettlement` `inform` DSO → AGR: `ordered`/`acknowledged` → `settled`.

An offer never ordered stays `offered`: UFTP has no rejection. An operator
that counts only acknowledged relief holds a lower bound on it. A lost order
is the one loss the operator cannot see: it counts on relief that is not
coming.

`dr_program` (OpenADR 3.1.0 payloads verbatim; additions must carry `flexint:`):

- `event` `inform` BL → VEN: `idle` → `notified`; an update keeps `notified`.
- `report` `inform` VEN → BL: while `active` or `completed`.
- `flexint:EventCancellation` `cancel` BL → VEN: `idle`/`notified`/`active` → `cancelled`.
- `flexint:OptOut` `refuse` VEN → BL: `notified`/`active` → `opted_out`.

`flexint:activeFrom`/`flexint:activeUntil` drive `active` and `completed`
in simulated time. A cancellation or opt-out delivered after a terminal state
is absorbed there.
See [Standards alignment](../semantics/standards-alignment.md).

A `Conversation` raises a `ValueError` naming state and accepted messages on
an illegal message. `MessageBus` delivers over a channel model (see
[Simulation](simulation.md)). `write_message_log` and
`build_conversation_book` write and replay the log; `write_interaction_report`
sets `validation.valid` false on mismatch. `measure_standard_conformance`
lands under `standard_conformance`.

### A cleared round can be written as messages

`build_flex_trading_messages(outcome, offers=, operator=)` and
`run_message_transcript` write any outcome as `flex_trading` messages, without
changing clearing.

## Verifying it

```bash
uv run python - <<'EOF'
import pkgutil

import gridalyn.operations.clearing as clearing
from gridalyn.operations.engines import default_market_engine_registry
from gridalyn.operations.interaction import PROTOCOLS
from gridalyn.operations.vocabulary import DISPATCH_ACTION_BY_PROVIDER_TYPE

print(sorted(module.name for module in pkgutil.iter_modules(clearing.__path__)))
print(DISPATCH_ACTION_BY_PROVIDER_TYPE)
for descriptor in default_market_engine_registry().list_descriptors():
    print(descriptor.market_engine_id, dict(descriptor.provider_types))
for protocol_id, spec in sorted(PROTOCOLS.items()):
    print(protocol_id, spec.initial, spec.states)
EOF
```
```text
['allocation', 'selection']
{'soft_cls_building': 'soft_cls_limit', 'hard_cls_ev': 'hard_cls_interrupt'}
locational_clearing {'soft_cls_building': 'soft_cls_limit', 'hard_cls_ev': 'hard_cls_interrupt'}
prosumer_realtime {'prosumer_battery': 'battery_discharge'}
dr_program idle ('idle', 'notified', 'active', 'completed', 'cancelled', 'opted_out')
flex_trading idle ('idle', 'requested', 'offered', 'revoked', 'ordered', 'acknowledged', 'settled')
```

Tests: `tests/test_operations_contract.py`, `tests/test_operations_boundaries.py`,
`tests/test_market_engine.py`, `tests/test_engine_declared_vocabularies.py`,
`tests/test_market_outcome_consumers.py`, `tests/test_operation_run_contract.py`,
`tests/test_operations_vocabulary.py`, `tests/test_flexibility_operation_domain_contracts.py`,
`tests/test_constraint_element_resolution.py`, `tests/test_locational_flexibility_clearing.py`,
`tests/test_locational_clearing_verification.py`, `tests/test_provider_selection_shadow_report.py`,
`tests/test_prosumer_market_engine.py`, `tests/test_der_voltage_capability.py`,
`tests/test_agent_interaction.py`, `tests/test_agent_interaction_capability.py`,
`tests/test_flexibility_operation_contracts.py`, `tests/test_flexibility_operation_kpis.py`,
`tests/test_flexibility_provider_registry.py`, `tests/test_spatial_cls_allocation.py`,
`tests/test_flexibility_clearing_benchmark.py`, `tests/test_prosumer_realtime_market.py`.

## Where this sits

Above [Simulation](simulation.md), below [Projects](projects.md).
