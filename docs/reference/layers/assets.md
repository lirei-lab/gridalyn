# Assets

## What problem this layer solves

`assets` models what is connected to the network: buildings, EV chargers,
batteries, PV and other distributed energy resources. It has two parts: **modeling** (`gridalyn/assets/modeling/`, typed specs for
physical devices) and **datagen** (`gridalyn/assets/datagen/`, reproducible
synthetic time series, mainly residential load).

## The vocabulary

- **Feeder and network specs** — `RadialFeederSpec`
  (`gridalyn/assets/modeling/feeders.py`) describes a synthetic radial feeder
  as data: `name`, `bus_count`,
  `sn_mva`, `base_voltage_kv`, `slack_vm_pu`, `loads_mw`, `q_to_p_ratio`, the
  line parameters `line_length_km`, `line_r_ohm_per_km`, `line_x_ohm_per_km`,
  `line_c_nf_per_km`, `line_max_i_ka`, optional per-segment `line_lengths_km`,
  the drawing offset `bus_y_step`, and `metadata`. `IeeeBenchmarkFeederSpec` /
  `IEEE_33_BUS_BENCHMARK` carry the IEEE 33-bus case the same way.
- **DER and prosumer specs** — `BatteryAsset`, `PVAsset`, `ProsumerAsset`
  (`gridalyn/assets/modeling/energy_assets.py`), `DERDispatchAsset`
  (`gridalyn/assets/modeling/der_dispatch.py`) and `VoltageControlDERSpec`
  (`gridalyn/assets/modeling/voltage_control.py`) are the typed shapes a
  project declares its distributed resources in.
- **Transformer thermal limits** — `TransformerThermalModel` turns ambient
  temperature into a dynamic active-power limit (IEEE C57.91 steady-state
  inverse); `build_thermal_forecast` builds a `ThermalForecast` from a cold
  day of weather.
- **Building model tables** — `synthesize_building_model_tables`
  (`gridalyn/assets/modeling/synthesis.py`) fills the twin's building tables
  from a static per-archetype lookup (`gridalyn/assets/modeling/archetypes.py`,
  profile `north_america_residential_v1`). It has no time dimension. Its R, C
  and kW/m² values are deliberately independent of the RC simulator's: one
  sizes structural records, the other drives a simulation with pinned
  baselines. Do not merge them.
- **Load profiles** — per-dwelling kW time series from the `parametric` or
  `thermodynamic` engine. Generating them, choosing the engine and worked
  examples: [Generate Loads](../../use/generate-loads.md).

### The RC dwelling simulator

`gridalyn/assets/datagen/agents/` is the `thermodynamic` engine. Each
`Building` is a first-order RC air node heated by electric baseboards, plus an
appliance background, with parameters drawn per dwelling.

- **Archetype** — a `ThermalArchetype` is the population a fleet is sampled
  from (`R`, `C`, heating and cooling capacity, background load). Two ship:
    - `DEFAULT_ARCHETYPE` is derived from annual **energy**. It keeps no
      internal gains, no building mass and no conductance quantiles; `R` and
      `C` still vary between dwellings (`r_std`, `c_std`).
    - `QUEBEC_ALL_ELECTRIC` is derived from **installed capacity** (higher
      per-dwelling peak). It lets appliance electricity heat the air node (`internal_gain_fraction =
      0.6`), carries the building-mass node and the spread between dwellings,
      and sizes each heater to its own home. Its fit is recorded in
      `projects/ev_hosting_flex/CALIBRATION.md`, "Building-mass re-base".

    Quote a figure with the archetype it came from. A re-parameterised
    archetype consumes the same random draws in the same order.

    Heater sizing is set per archetype through `design_outdoor_c` and
    `heater_sizing_margin`: `p_heat_max` is the drawn capacity, floored at the
    steady-state loss at the design temperature, applied after the draw.
    `DEFAULT_ARCHETYPE` sizes at −25 °C with margin 1.0; `QUEBEC_ALL_ELECTRIC`
    at 1.3 times the loss at −30 °C, never below its 13 kW floor.

- **Controller** — `simulate_buildings(..., control=...)`:
  `"proportional"` (default) is a quantized 10-level law. `"hysteresis"` gives each dwelling 3–6 independently
  latching zones; use it to reproduce cycling.
- **Integrator** — `Building.step(..., integrator=...)`: `"euler"` (default)
  or `"exact"` (exact-discrete RC update). `simulate_buildings` takes the same
  `integrator=` and passes it on.
- **Solar gains** — `ThermalArchetype(solar_aperture_m2=...)` with
  `simulate_buildings(..., irradiance_wm2=...)` heats the air node at
  `solar_aperture_m2 × GHI / 1000` kW. Every shipped archetype keeps `0.0`,
  which is bit-identical to the model without sun. Irradiance must share the
  temperature series' index, with each value at its own timestamp: hour means
  labelled at their start or end need centring first
  (`load_annual_tmy_ghi`, `tools/fit_dwelling_year.py`). The synthetic weather
  source carries zero irradiance.
- **Daytime setback** — `make_buildings(..., setback=SetbackBehaviour(...))`
  gives each dwelling a stochastic weekday setback schedule.
  `HQ_MEASURED_SETBACK` carries distributions fitted to metered homes, with
  `adoption=0.0`; a study sets adoption. Setback draws use their own
  stream.
- **Building mass** — an archetype may add a second thermal node
  (`mass_capacitance_kwh_per_c`, `air_mass_resistance_c_per_kw`,
  `mass_conductance_share`, `solar_mass_fraction`). `R` still sets the
  steady-state loss; the mass matters when heat stops for hours. Off by
  default, on in `QUEBEC_ALL_ELECTRIC`, Euler integrator only.
- **Spread between dwellings** — `ThermalArchetype(conductance_quantiles=...)`
  multiplies each dwelling's envelope conductance by a draw from a
  piecewise-linear quantile function, given as `(probability, multiplier)`
  knots, on its own stream; no knots means no draw. With
  `design_outdoor_c` set, each heater is sized on the resulting conductance.
  `QUEBEC_ALL_ELECTRIC` carries `QUEBEC_CONDUCTANCE_QUANTILES`, fitted in
  `projects/ev_hosting_flex/CALIBRATION.md`.
- **Outages** — `simulate_buildings(..., outage=(start, end))` cuts heating and
  appliance load for the window; at restoration every calling thermostat draws
  at once. `measure_cold_load_pickup` compares that run with the same fleet
  without the outage: indoor drop, pickup peak per home by group size,
  recovery time and energy repaid. Judge a transformer on the pickup kW, not
  the ratio to normal load. `generate_restoration_fleet`
  (`gridalyn.assets.datagen.agents.restoration`) gives each feeder section its
  own window over the same dwellings and seeds, so staged and simultaneous
  runs differ by their windows alone. Feeder results: `cold_load_pickup_feeder`
  on [The Studies](../../start/studies.md).
- **Pickup through time** — `measure_pickup_curve` takes the same two runs and
  each dwelling's installed heating capacity. For each group size it returns
  the multiplier (group load over its no-outage load) at every step after
  restoration, one row per random group, with the time at or above 95 % of
  installed capacity and the return time (`inf` if it never returns). The outage end must fall on the `resample` grid; a group
  size larger than the fleet is measured at the fleet size.
  `fit_delayed_exponential` fits `peak_multiplier`, `undiversified_hours` and
  `decay_hours` and returns the fit with its root-mean-square error.
  `ClpuSurface` tabulates them over swept axes (`linear` interpolates,
  `exact` accepts only a swept level). A point outside the swept range, or
  one whose interpolation weights an empty cell, raises naming the point; a
  swept node beside an empty cell returns its own value. `holdout_rmse`
  carries the held-out error.
- **Settling and undershoot** — `settling_hours(hours, multiplier)` returns
  the earliest time after which every step stays within `tolerance` of 1
  (10 % by default), and requires the last `sustain_minutes` (30 by default)
  inside the band. A curve not ending inside it, or a window shorter than
  that, gives `inf`; a value at the start of the last sustain window means
  "at or beyond the end". `undershoot_min_multiplier(hours,
  multiplier)` returns the lowest multiplier once the load first drops below
  its reference, or NaN if it never does. Both read one curve (a row of
  `measure_pickup_curve`'s output).
- **Other agents** — `make_dhw_tank_fleet` generates thermostatic electric
  hot-water tanks with staggered reheats; `make_cold_coupled_ev_fleet`
  generates EV charging load; `EVCharger` is a stateful *actuator* for
  control studies, not a load generator.

## The contract

`spec.inputs.loadGeneration` accepts exactly these keys; anything else is
rejected with an error that names the offending key and the supported set.

| Key | Required | Default | Meaning |
|---|---|---|---|
| `nUnits` | yes | — | Number of dwellings (columns). |
| `seed` | yes | — | Base seed. |
| `generator` | no | `parametric` | `parametric` or `thermodynamic`. |
| `day` | no | `peak` | `peak` (peak-demand day) or `cold` (coldest day) of the weather year. |
| `durationHours` | no | `24` | Length of the window. |
| `resolutionMinutes` | no | `15` | Time step. |
| `weather` | no | `synthetic` | Weather source. The SDK function defaults to `auto`; the project loader overrides it so a study is byte-stable across machines rather than depending on what PVGIS returns that day. |
| `multipliers` | no | — | Sub-mapping read by `load_generated_load_multipliers`, below. |

`multipliers` reduces the profiles to per-interval load multipliers:

| Key | Required | Default | Meaning |
|---|---|---|---|
| `intervals` | yes | — | Number of bins. |
| `peakMultiplier` | yes | — | Value the maximum bin is scaled to. |
| `intervalMinutes` | no | — | Bin length; required when `window` is `peak`. |
| `window` | no | `full` | `full` (the whole window) or `peak` (the sub-window around the peak). |

**The macro model that ran is on the record.** `lightgbm` is a base
dependency. Without its runtime or the packaged weights, the generator falls
back to an analytical macro model that gives different profiles from the same
seed, warning but still exiting 0. The run manifest's `provenance.macro_model`
records `expected` (`lgbm` or `analytical`), `lightgbm_runtime` and
`packaged_weights`. Compare runs only when it matches.

Downstream shaping goes through `aggregate_load_multipliers`,
`scale_profiles_to_peaks` and `coincident_peak_loads_mw`
(`gridalyn.assets.datagen`), not ad-hoc DataFrame arithmetic in a stage
script. `download_tmy` supplies weather; `select_peak_load_day` and
`select_cold_day` pick the window.

## Verifying it

An archetype handed to the parametric engine is refused, not silently
ignored:

```bash
uv run python -c "
from gridalyn.assets.datagen.agents import QUEBEC_ALL_ELECTRIC
from gridalyn.assets.datagen.api import generate_residential_load_profiles
try:
    generate_residential_load_profiles(
        6, seed=42, weather='synthetic', archetype=QUEBEC_ALL_ELECTRIC
    )
except ValueError as error:
    print(error)"
```
```text
  Peak-demand day (no-EV proxy): 2023-12-18  (occupied HDH = 35.22 °C, mean T = -18.3 °C)
archetype applies to generator_type='thermodynamic' only; the parametric engine is a trained macro-shape model with no RC envelope to re-parameterise. Pass generator_type='thermodynamic', or drop the archetype to accept the packaged model as calibrated.
```

Which macro model a project run used is in its run manifest:

```bash
uv run gridalyn project run projects/minimal_grid_project
python3 -c "
import json
m = json.load(open('projects/minimal_grid_project/outputs/manifests/project_run_manifest.json'))
print(m.get('provenance', {}).get('macro_model', 'not recorded by this project'))"
```

## Where this sits

`assets` sits on [Twin](twin.md): a building or DER is anchored to a bus or
transformer through the `building_grid_connectivity` table.
[Simulation](simulation.md) builds on `assets` and checks whether the network
plus what is connected to it is physically valid.
