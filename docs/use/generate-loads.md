# Generate Loads

**Level 2 · a study.** Generate per-dwelling load profiles for a study, and choose the engine that fits the question. Read [Build A Study](build-a-study.md) first.

You get a DataFrame of per-dwelling kW, one column per dwelling, from one of
two engines. The keys a project's
`spec.inputs.loadGeneration` block accepts are listed under
[The contract](../reference/layers/assets.md#the-contract).

## Choose The Engine

`generate_residential_load_profiles(generator=...)`
(`gridalyn/assets/datagen/api.py`), and `spec.inputs.loadGeneration.generator`
in a project, route through `GridLoadFacade` to one of:

| `generator` | What it is | Dwelling population |
|---|---|---|
| `"parametric"` (default) | Packaged LightGBM macro-shape models for heating and background, plus per-dwelling AR diversity. No physics. | Fixed by the trained weights. An `archetype=` is **refused** with a `ValueError`: there is no envelope to re-parameterise. |
| `"thermodynamic"` | Per-dwelling RC thermal simulator (`make_buildings` / `simulate_buildings`; its internals are under [The RC dwelling simulator](../reference/layers/assets.md#the-rc-dwelling-simulator)). | `DEFAULT_ARCHETYPE`, or the `ThermalArchetype` passed as `archetype=`. |

Both return heating kW and background kW separately and sum them into a
`(time_steps, n_units)` DataFrame. Both depend on the packaged background
weights: the thermodynamic engine draws its appliance background from the
same macro model, so the LightGBM runtime matters to it too.

`loadGeneration` has no `archetype` key, so a project that selects
`thermodynamic` in YAML gets `DEFAULT_ARCHETYPE`. A study that carries its own
calibration (`ev_hosting_flex`, `admm_thermal_consensus`,
`dr_agent_interaction`) calls the agents API directly and states its
archetype there.

### Which model for which question

- **The RC model** for anything that turns on coincidence, cycling or
  small-group peaks, with `control="hysteresis"`.
- **The EnergyPlus reference** for annual energy, per-end-use split or
  envelope response. It runs EnergyPlus through OpenStudio-HPXML over real
  NRCan Québec archetypes, in `tools/ochre_calibration/`, deliberately outside
  the SDK: the toolchain is ~1.6 GB and pins numpy below this repository's
  floor, so it cannot run in CI and hands over parquet instead. Nothing in the
  SDK calls it.
- **The metered record `datasets/hq`** when the two disagree; neither model
  is the arbiter for the other. `tests/test_building_diversity_vs_hq.py`
  encodes that comparison.
- **Not the parametric engine** for anything that turns on a diversified peak.
  Its homes draw their heating noise independently, so they peak together far
  less than measured ones: on a weather-matched cold week its coincidence
  factor runs 17–32 % below the metered curve from 6 to 24 homes, where
  the RC fleet sits within a few percent above it. It is a fixture-grade
  generator (fast, reproducible, right in shape and energy), and
  `tests/test_datagen_diversity.py` pins its coincidence factor so the gap
  cannot move unobserved.

The measured results are tracked as receipts in
`tools/ochre_calibration/receipts/`, each number with its source file: the
flexibility relief on a disjoint holdout, the RC model's error bound under full
curtailment (it understates relief, so read it as conservative, not accurate),
and the coincidence curve against `datasets/hq`.

The error bound also ships beside the model, as
`gridalyn.assets.datagen.agents.RC_CURTAILMENT_RELIEF_BOUND` (an `ErrorBound`,
equal to the receipt field for field). A study that takes flexibility relief
from the RC agents records it in the report that quotes the relief
(`inputs=[{"name": "rc_model_error_bound", "type": "error_bound",
**RC_CURTAILMENT_RELIEF_BOUND.as_dict()}]`), and
`tests/test_rc_error_bound_is_carried.py` fails a study that runs the agents
without it, unless it is exempted with the reason it takes no relief from
them.

The parametric engine's training data, feature set, weight digests and
temperature support are recorded in
`gridalyn/assets/datagen/models/weights/PROVENANCE.md`.
Below the coldest temperature it was trained on, a tree predicts a constant,
so the generator holds the tree at that edge and extends heating along a slope
fitted to the same metered record.

## Generate The Profiles

The parametric engine, as a project's `loadGeneration` block drives it:

```python
from gridalyn.assets.datagen.api import generate_residential_load_profiles

profiles = generate_residential_load_profiles(
    6, day="peak", seed=42, weather="synthetic"
)
print(profiles.shape, list(profiles.columns)[:3])
```
```text
  Peak-demand day (no-EV proxy): 2023-12-18  (occupied HDH = 35.22 °C, mean T = -18.3 °C)
(96, 6) ['unit_000', 'unit_001', 'unit_002']
```

Six units, one day at 15-minute resolution (96 = 24h × 4), columns
`unit_000`, `unit_001`, ... The output is deterministic for a fixed seed
under `weather="synthetic"`. The first line is the day selector's progress note, on
stderr, so stdout carries only what the snippet prints.

The RC simulator, with a stated archetype, latching thermostats and half the
dwellings setting back:

```python
from dataclasses import replace

import pandas as pd

from gridalyn.assets.datagen import download_tmy, select_cold_day
from gridalyn.assets.datagen.agents import (
    HQ_MEASURED_SETBACK,
    QUEBEC_ALL_ELECTRIC,
    make_buildings,
    simulate_buildings,
)

weather = select_cold_day(download_tmy(source="synthetic"))["temp_air"]
buildings = make_buildings(
    6,
    seed=42,
    archetype=QUEBEC_ALL_ELECTRIC,
    setback=replace(HQ_MEASURED_SETBACK, adoption=0.5),
)
runs = simulate_buildings(
    buildings, weather.resample("15min").mean(), control="hysteresis"
)
total_kw = pd.DataFrame({unit: run["p_total_kw"] for unit, run in runs.items()})
print(total_kw.shape, round(total_kw.sum(axis=1).max(), 1))
print([b.setback.adopts for b in buildings])
```
```text
  Coldest day: 2023-12-18  (daily mean -18.3 °C)
(96, 6) 62.5
[True, False, True, False, True, False]
```

`simulate_buildings` returns one DataFrame per dwelling, keyed by unit id,
with heating, cooling, background and total kW and the indoor temperature.
The last line shows which dwellings drew a setback schedule.

## Check It Worked

- Each snippet prints the shape and values shown under it; a different line
  means a different engine, archetype or seed ran, or that the LightGBM runtime
  is missing and the analytical macro model stood in.
- In a project run, `provenance.macro_model` in the run manifest names the
  macro model that ran. [Verifying it](../reference/layers/assets.md#verifying-it)
  shows how to read it, and how the parametric engine refuses an archetype.

Next: [Model A Network](model-a-network.md)
